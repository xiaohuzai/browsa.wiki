# Providers and Agents

**English** | [中文](Providers-and-Agents-zh) | [日本語](Providers-and-Agents-ja) | [한국어](Providers-and-Agents-ko) | [Español](Providers-and-Agents-es) | [Português](Providers-and-Agents-pt) | [Русский](Providers-and-Agents-ru)

## Four wire protocols (apiStyle)

`lib/llm-client.js` is the protocol layer. All four streams share one `openSseStream()` skeleton (fetch / error classification / budget negotiation / abort / SSE framing / finalization); each protocol keeps only `buildRequest` + pure event parsers. SSE `data:` payload extraction is single-sourced (`sseDataPayload`, multi-data-line join per spec):

| apiStyle | Endpoint | Notes |
|---|---|---|
| `chat` | `/v1/chat/completions` | also parses DeepSeek-style `reasoning_content` |
| `responses` | `/v1/responses` | native `input_*` multimodal spelling |
| `anthropic` | `/v1/messages` | explicit `cache_control` on two breakpoints (system + last message) — Anthropic has no implicit prefix caching |
| `runs` | Hermes `/v1/runs` | agent protocol: approvals / clarifications / tools / thinking events |

`thinking: 'inline' | 'omit'` (default omit) controls whether reasoning text rides ONE `<thinking>` block inline in the delta stream; **only the main chat and detail thread use inline**. The runs `reasoning.available` field is an answer replay, not thinking — the echo guard must drop it (ADR-0004).

## The turn-request ladder

The per-provider request shape is rebuilt four times in the main chat (initial / overflow rebuild / continuation / timestamp rewrite), unified as `createTurnRequest` (prepare / rebuildFrom / continueWith / rewriteWith) — chat-handler keeps the WHEN, the ladder owns the HOW. **The detail thread deliberately does not use it** (isolated-session semantics, ADR-0007).

## Output budget & truncation

- Default `max_tokens` 32768; servers that REJECT an over-cap budget with a 400 get one `renegotiateOutputCap` retry with the cap parsed from the error text.
- `finish_reason === 'length'` → ONE silent continuation pass (anti-repetition instruction, deltas swallowed); still truncated → DONE carries `outputTruncated`, the panel toasts + shows a one-click "continue" button. There is deliberately NO manual max_tokens field — "a knob that requires per-model knowledge is a design bug".

## The four agents

| Agent | Channel | Sessions |
|---|---|---|
| Hermes | `/v1/runs` | server-side (sessionId in storage); current-turn parts use canonical `text`/`image_url`, `conversation_history` is strings-only (strict-layer 422, verified 2026-09-24) |
| OpenCode | `opencode serve` HTTP | server-side; random port by default → recommend fixed `--port` |
| OpenSquilla | local gateway `ws://…/ws` | one gateway session per conversation (`webchat` kind — the app sidebar hides cli-kind chats; webchat is visible and pickable there); >60K-char attaches upload as a `page-context.md` document; origin allowlist — see Security Model |
| Agent Bridge | `@xiaohuzai/agent-bridge` local daemon | adapts codex/claude/pi/gemini/dsh/workbuddy behind one HTTP protocol; subscription logins work as model sources (dsh: DeepSeek API key — verified end-to-end; the desktop account login alone does not carry CLI-side turns; workbuddy: pure client of the running WorkBuddy AI desktop app — installed, signed in, kept running; local worker gateway auto-discovered (`workbuddyPort` override), no credentials touched, live-verified 2026-10-08) |

The shared layer `lib/agent-turn.js`: an agent turn sends ONLY the user's current turn + the trailing page-context run (the transcript lives server-side; history is never resent). Images go through `pickTurnImages` (≤8 images / ≤3MiB URL budget; attach-time and send-time gates mirror each other). Switching to an agent provider mid-conversation offers 「带上当前对话继续」= a one-shot `backfill` (plain-text transcript, 200K-char tail cap).

**Squilla stream text routing (2026-10-07)**: `session.event.text_delta` carries `presentation` — `intermediate` (post-tool narration) folds into the `<thinking>` channel; pre-tool preamble (streamed as `answer` on purpose, upstream issue #358) is retroactively folded at the first tool boundary; `answer_generation_reset` (ensemble/fallback) drops the stale answer run and splices the authoritative snapshot. The corrected `full` rides DONE — `SUBCHAT_DONE` carries it too, so the detail-thread card renders it and feeds it to the next turn's transcript.

## Cross-entry handoff: agent-side session naming & ID (2026-10-01)

For agent providers the transcript already lives server-side (agent turns send only the current turn) — "let the agent's own UI take over" needs **discoverability**, not data movement. Two pieces:

- **Automatic naming**: after a successful Hermes turn, one-shot `PATCH /api/sessions/{id}` (upstream-original API; the server sanitizes titles and rejects exact conflicts) sets the title to `browsa:` + the first line of the current turn's user text (48-char cap). Stamp-once semantics (`hermesSessionTitled_<provider>`, same lifecycle as the session id): **success AND 4xx stamp** (a title conflict must not become a per-turn retry loop); only transport failures (status 0) stay unstamped for the next successful turn. The PATCH times out at 10s and its await races a 2.5s cap so DONE is never hung. Channels today: Hermes (`PATCH /api/sessions/{id}`) and **bridge/codex** (the daemon's `POST /threads/{id}/title` → app-server `thread/name/set`, live-verified on codex 0.149.1 — the name persists into codex's state DB and `codex resume` resolves by name or id; Picker-visibility verdicts for the six bridge agents (codex/claude/pi/gemini source-verified 2026-10-01; dsh added 2026-10-09; workbuddy added 2026-10-10 per the agent-bridge #74/#75 ledger, live turns on macOS 2026-10-08): **codex** ✓ (picker predicate `has_user_event = 1 AND title <> ''` — real turns satisfy it; global state DB, no cwd scoping; named via the daemon's `POST /threads/{id}/title` → app-server `thread/name/set`). **claude** ✓ since the bridge's `transcriptFix: 'claude'` rewrites the self-stamped `entrypoint: sdk-*` to `cli` on disk after every settled turn (agent-bridge #56, Mac-confirmed) — no client rename channel (claude-agent-acp auto-titles), resume works from the picker or by ID. **pi** ✓ (ACP sessions land in pi's own cwd-scoped store the picker reads; scope toggle + named filter; pi's native `set_session_name` RPC writes a `session_info` name entry — pi-acp only exposes it as the in-turn `/name` command, not yet wired to the bridge). **gemini** ✓ (the list excludes only `kind:"subagent"`; bridge sessions are `kind:"main"`; store `~/.gemini/tmp/<cwd>/chats/`, cwd-scoped; no naming channel — the title comes from the first user message). **dsh** ✓ (the bridge idempently appends each new session id into the dsh workspace member table `~/.dsh/storages/workspace.json` — agent-bridge #86 — and since agent-bridge #89 CREATES the workspace record when none owns the entry cwd (dsh-workspace domain v2 shape read from dsh 0.2.0-rc.2 source; realpath-canonical paths; version-gated), so the desktop/Web UI's session list shows it with zero manual setup; sessions share the desktop's store — credentials are key-only standalone (`refs.DEEPSEEK_API_KEY` in `~/.dsh/.credentials.yaml`; `deepseek-account` route unverified through the bridge) — re-registered every turn as self-healing; no rename channel — the title comes from the first user message). **workbuddy** ✗ (the desktop app's own UI does not list conversations started through the bridge — ACP's client-owned session model; the gateway keeps sessions in MEMORY only, so restarting the WorkBuddy app resets every conversation's server-side context and the next turn automatically continues in a fresh session with an in-stream note; browsa-side history is unaffected; no rename channel). squilla ✓ (2026-10-07: v4 WS `sessions.rename {key, displayName}`, gateway ≥0.5.5 — rename verified live against a source-built gateway). The session is sidebar-visible too: new browsa sessions are created with `sessions.create kind:'webchat'` (key `agent:main:webchat:*` — the app's sidebar deliberately HIDES cli-kind chats; a webchat key classifies as a normal app chat and appears in the list, live-verified `surface=webchat, sessionKind=chat`). The large-input admission rewrite keys on the SEND-TIME `_source` hints, not the session key (cli hints ride along; a 30,086-char inline message passed with `message_len=30086, attachments_count=0` — the 0.5.4 preview-only trap does not re-arm). Pre-existing cli sessions keep working from browsa (just not browsable in the app). opencode unverified. The detail thread's dedicated sessions are deliberately NOT titled and stay kind:'cli' (kept out of the sidebar).)
- **Session-ID display**: `storage.getAgentSessionInfo` single-owns the per-kind session-key shapes (bridge keyed per endpoint via `activeModel || baseUrl`); the sessions drawer renders an "Agent session" line (short id + copy) above the list, hidden for LLM providers / when no session exists.

## Approval / clarify relay

Agent tool approvals and clarification prompts relay through `lib/handlers/approval-relay.js` (main chat keyed by tabId, detail thread by subId). The pending-entry shape IS the dispatch interface. On the UI side, `turn-chrome.js` is the turn chrome shared by both surfaces (wait indicator, tool progress, approval/clarify cards, usage chip).

## Provider selection UI (settled rules)

- The dropdown lists only CONFIGURED providers, reachable-first (stable sort); zero configured → one disabled placeholder.
- If the stored activeProvider isn't configured, the first configured one is auto-selected AND persisted (state repair, not preference); the first reachable ping also auto-switches (once).
- Multi-model providers: comma-separated model IDs; one dropdown entry per model; `resolveChatModel` honors activeModel only while it still belongs to that provider.
- Both groups (LLM / agent) render as tabbed cards (agent group collapsed by default; tab order [bridge, opencode, hermes] is test-pinned).

## CAPABILITY_HINTS economics (ADR-0010 — do not re-propose shrinking)

Every CHAT turn's system prompt = user systemPrompt + reply-language line + `CAPABILITY_HINTS` + `CHOICE_REQUEST_HINT`; it must stay a **byte-stable prefix** (per-turn keyword gating breaks the KV prompt cache from position 0). Every remaining entry paid for itself with a real rendering bug — don't "tighten" a why-clause without reading its AGENTS.md history. The fix for a missed format is a better hint, not runtime detection.

---

> Source of truth: AGENTS.md "Provider API styles", chat/subchat-handler, provider-resolver, per-agent sections; ADR-0004 / 0007 / 0010. Synced 2026-10-07 (squilla stream text routing).
