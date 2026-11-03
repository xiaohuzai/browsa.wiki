# Storage Model

**English** | [中文](Storage-Model-zh) | [日本語](Storage-Model-ja) | [한국어](Storage-Model-ko) | [Español](Storage-Model-es) | [Português](Storage-Model-pt) | [Русский](Storage-Model-ru)

All user data lives in `chrome.storage.local`, wrapped by `lib/storage.js`. No account, no server.

## Global flat history

- `history` is a **global single-conversation** flat message array (not per-tab) — the intended product default: a new topic = the user explicitly opens a new session from the drawer. Per-tab auto-switching was explicitly rejected (ADR-0002); do not re-propose.
- Entry shape: `{role, content}`; `content` is a string or (multimodal) `[{type:'text'}, {type:'image_url'}]`; attach entries carry the `PAGE_CONTEXT_PREFIX` header; video entries are stamped `videoSrc` (the precondition for clickable timestamp pills).
- **One send = exactly one user bubble** is an invariant (edit&resend / regenerate remove the old bubble first).

## Session snapshots: light index + body keys (批E, 2026-09-30)

- `savedSessions` itself is a LIGHT INDEX `[{id,name,createdAt,pinned,textDigest}]`; snapshot bytes live in per-session `session_<id>` keys. Every session function funnels through `readSessionIndex()`, which migrates legacy single-key snapshots on the spot (bodies written BEFORE the index rewrite; idempotent, crash-safe).
- Drawer search matches names + `textDigest` (text-only digest, capped at 100K chars/session — content past the cap isn't searchable; documented trade).
- `session_<id>` keys are targeted reads and deliberately NOT in `GET_ALL_KEYS`.
- **Loading a session drops the ownership pointer inside the same lock (2026-11-03)**: `loadSession` writes `history`, `activeSessionId` and the agent identity as one locked batch. Before, the pointer was written by the panel AFTER the LOAD_SESSION response — in that window history already belonged to session B while the pointer still named A, and an in-flight `SAVE_SESSION(A)` (switch-away auto-save, a lost response, a fast double-click) poured B's history and agent identity into A's snapshot.

## The GET_ALL_KEYS contract

`getAll()` reads a FIXED light-key list (DEFAULTS minus `history` plus three options settings), never `get(null)` — the latter deserialized ≤8MB images plus every snapshot on every turn/attach/explain. **A new key that getAll consumers must see goes into the list; targeted-read keys stay out.** The contract now has a test hook (2026-11-03): `approvalChime` was written by options and read from `cachedCfg` but missing from the list, so the checkbox re-reported "on" after every reopen — a lockstep test now pins "keys options consumes ⊆ getAll's key surface" instead of relying on the author remembering.

## Image lifecycle: pixels are never destroyed (ADR-0013, hard constraint)

**A bubble shows what was sent** — stored image pixels are never deleted or degraded (session snapshots include bytes too, ADR-0005). And since 2026-10-14 (KV-cache ruling, ADR-0013 amendment) they ride to the MODEL verbatim too: provider prefix caches hit only on byte-identical prefixes, so the old request-side compaction was removed — any mid-history rewrite busted the cached state for the whole suffix after it, later text included:

- `imagesSeen` stamping is LEGACY BOOKKEEPING only: entries still get stamped post-answer (older snapshots carry the flag), but `prepareHistoryForModel` merely strips the flag from request bodies — images ride as pixels on every turn, and later turns keep seeing figure pixels (the old "labels only" tradeoff is reversed; cache-hit pricing — DeepSeek ~1/10, Anthropic 0.1x, OpenAI 0.5x — makes verbatim cheaper than the re-prefill the rewrite caused).
- `boundUnseenImageBytes`: panel-open hygiene — parked unseen pixels capped at 8MB by DOWNSCALING the oldest to thumbnails (never labels: an entry that loses pixels loses its bubble picture). The newest image-bearing entry is always spared.
- Agent providers need zero changes: `buildAgentTurn` only collects the (never-answered, never-stamped) trailing page-context run.

## Turn steps ledger (2026-10-23)

Assistant history entries may carry a `steps` array — the turn's tool ledger: which tools ran, what they touched, and whether each call succeeded (`{ k:'tool', name, target, summary, ok, ts }`, plus `{ k:'note' }` for agent narration). Before it, a provider switch inherited only "I fixed it" with no file names — the exact hole Orca's `worker_done --files-modified` closes for multi-agent handoffs (study: `docs/orca-multi-agent-context-study.md`).

- Single source of truth: `lib/message-builder.js` (`makeTurnStep`/`pushTurnStep`/`formatStepsForTurn`/`stepsNoteForEntry`); caps 50 steps/turn, 200 chars/step, 1200 chars/entry rendered note (head-trimmed by whole lines, deterministic per entry).
- **Never enters a request body**: `prepareHistoryForModel` strips `TURN_STEPS_FIELD` alongside the legacy `IMAGE_SEEN_FLAG` — LLM legs pay no tokens for it and strict-schema providers never 400 on the unknown key.
- Two visibility paths, either alone is half the feature: agent→LLM via `prepareHistoryForModel` deterministically annotating the STORED assistant entry (`stepsNoteForEntry` → `[browsa: 该回合执行过]` tail note); →agent via `buildAgentBackfill` carrying the ledger (with `providerLabel`) on the one-shot handoff.
- **KV-cache invariant**: the note lives on the stored entry and is recomputed deterministically — attaching it to the outgoing user turn would make turn N's body differ from turn N+1's, busting the prefix cache from that index on (the 2026-10-14 ruling's exact failure mode).
- Step identity is (kind, name); `target` is merged, never matched (bridge relabels a failed call's detail with " (failed)"); only a start→done pair may collapse — a second completed call is a real second invocation whose failure must survive.
- All three terminal paths persist the ledger (success / abort-salvage / SW-death durable salvage); tool events also schedule the durable-turn flush.

## Request-side context slimming

- **Context aging — REMOVED (2026-10-14)**: `ageStaleAttachments` is deleted; `sendHistory = history` verbatim in handleChat. The remaining rewrites are one-time and deterministic, never per-turn: `stubOversizedAttachments` (context-overflow self-rescue) and `boundUnseenImageBytes` below.
- **Attach auto-summarize**: above-threshold attachments get one LLM compression pass after storing; multimodal `image_url` blocks survive the rewrite.
- **Overflow rescue**: a turn failing on context overflow rebuilds the request with large attaches trimmed and retries once; storage is rewritten ONLY after the retried turn succeeds — the raw attachment survives failure. **Pixels survive the stub too (2026-11-03, ADR-0013)**: the persisted stub keeps the original `image_url` parts alongside the stub text (the bubble must keep showing what was sent); the REQUEST side re-detects already-stubbed entries by a shared sentinel (`OVERFLOW_STUB_SENTINEL`, generation and recognition same-source) and strips their images. The first cut of the pixel-preserving stub regressed exactly here: recognition keyed on `text.length < minChars`, which a ~300-char stub never satisfies — images re-sent every turn, `changed=0`, the session permanently overflows for that provider. Continuation after overflow rebuilds from the trimmed `activeHistory`, not the original `sendHistory` (same batch).

## Options provider table: row-level merge with one owner (2026-11-03)

The provider table's read-merge-write strategy lives in `lib/provider-merge.js` (`mergeProviderRow`, a pure function), not in the options page's DOM wiring — testing a merge used to require loading options.html + jsdom + simulated clicks. The base is the LATEST stored table plus built-in default rows storage doesn't hold: stored rows always win (concurrent edits/adds), a row another settings page DELETED never resurrects from the page snapshot (the lost-delete hole the first three lost-update fixes missed), and built-in agent rows come from the imported `DEFAULT_PROVIDERS` list — never guessed by type. The caller must abandon the write when the storage read fails (passing null as an empty table would wipe every user row). Ping truth got the same two-part fix: `lib/provider-ping.js` owns the aggregation rule as a pure function (any endpoint reachable ⇒ reachable; all tested endpoints unreachable ⇒ unreachable; never tested ⇒ null — previously hand-written in rowPingBridge and pingCard, with the panel dropdown re-deriving it a third time), and the `pingStates` read-modify-write goes through `storage.mutatePingStates` (chained, returns the authoritative stored table) — the two fire-and-forget get→then→set paths were the same lost-update class the provider table just fixed three times.

## SW wake hygiene

Site caches live in `chrome.storage.session`; restore is lazy (first `siteCacheCtx` call pays the read) and validates tab liveness (which also killed the restore-vs-close race); purge listeners register on demand. Nothing that cold-starts the SW should be permanent.

---

> Source of truth: AGENTS.md storage.js / 批E / "History image lifecycle" / "Turn step ledger" / "Large-context latency" sections; ADR-0005 / 0012 / 0013. Synced 2026-11-03 (GET_ALL_KEYS lockstep; loadSession ownership pointer in-lock; overflow stub pixel preservation + sentinel re-detection; provider-row merge + ping aggregation single owners). Synced 2026-10-24 (turn steps ledger).

>
> Related: [Architecture](Architecture) · [Security Model](Security-Model)
