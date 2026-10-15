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

## The GET_ALL_KEYS contract

`getAll()` reads a FIXED light-key list (DEFAULTS minus `history` plus three options settings), never `get(null)` — the latter deserialized ≤8MB images plus every snapshot on every turn/attach/explain. **A new key that getAll consumers must see goes into the list; targeted-read keys stay out.**

## Image lifecycle: pixels are never destroyed (ADR-0013, hard constraint)

**A bubble shows what was sent** — stored image pixels are never deleted or degraded (session snapshots include bytes too, ADR-0005). And since 2026-10-14 (KV-cache ruling, ADR-0013 amendment) they ride to the MODEL verbatim too: provider prefix caches hit only on byte-identical prefixes, so the old request-side compaction was removed — any mid-history rewrite busted the cached state for the whole suffix after it, later text included:

- `imagesSeen` stamping is LEGACY BOOKKEEPING only: entries still get stamped post-answer (older snapshots carry the flag), but `prepareHistoryForModel` merely strips the flag from request bodies — images ride as pixels on every turn, and later turns keep seeing figure pixels (the old "labels only" tradeoff is reversed; cache-hit pricing — DeepSeek ~1/10, Anthropic 0.1x, OpenAI 0.5x — makes verbatim cheaper than the re-prefill the rewrite caused).
- `boundUnseenImageBytes`: panel-open hygiene — parked unseen pixels capped at 8MB by DOWNSCALING the oldest to thumbnails (never labels: an entry that loses pixels loses its bubble picture). The newest image-bearing entry is always spared.
- Agent providers need zero changes: `buildAgentTurn` only collects the (never-answered, never-stamped) trailing page-context run.

## Request-side context slimming

- **Context aging — REMOVED (2026-10-14)**: `ageStaleAttachments` is deleted; `sendHistory = history` verbatim in handleChat. The remaining rewrites are one-time and deterministic, never per-turn: `stubOversizedAttachments` (context-overflow self-rescue) and `boundUnseenImageBytes` below.
- **Attach auto-summarize**: above-threshold attachments get one LLM compression pass after storing; multimodal `image_url` blocks survive the rewrite.
- **Overflow rescue**: a turn failing on context overflow rebuilds the request with large attaches trimmed and retries once; storage is rewritten ONLY after the retried turn succeeds — the raw attachment survives failure.

## SW wake hygiene

Site caches live in `chrome.storage.session`; restore is lazy (first `siteCacheCtx` call pays the read) and validates tab liveness (which also killed the restore-vs-close race); purge listeners register on demand. Nothing that cold-starts the SW should be permanent.

---

> Source of truth: AGENTS.md storage.js / 批E / "History image lifecycle" / "Large-context latency" sections; ADR-0005 / 0012 / 0013. Synced 2026-10-14 (KV-cache ruling).

>
> Related: [Architecture](Architecture) · [Security Model](Security-Model)
