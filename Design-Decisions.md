# Design Decisions — "why doesn't browsa do X"

**English** | [中文](Design-Decisions-zh) | [日本語](Design-Decisions-ja) | [한국어](Design-Decisions-ko) | [Español](Design-Decisions-es) | [Português](Design-Decisions-pt) | [Русский](Design-Decisions-ru)

These decisions are SETTLED. Each one has a real failure/argument history behind it; do not re-propose without new facts. The formal records live in [docs/adr](https://github.com/xiaohuzai/browsa/tree/main/docs/adr) — this page is the human-readable index.

## Product boundaries

| Decision | One-line reason | Record |
|---|---|---|
| Media download UI removed, do not restore | header injection onto `chrome.downloads` requests is unreliable + YouTube PO-token anti-bot; browsa users have cat-catch/yt-dlp. The ASR pipeline's own fetch machinery is unaffected | [ADR-0001](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0001-media-download-ui-removed.md) |
| No per-tab session auto-switching | switching conversations on tab switches takes control from the user; global single conversation + explicit new sessions is the default | [ADR-0002](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0002-session-organization-explicit.md) |
| No per-message "context receipts" | built and removed as not useful; the attach chip's 检查/撤销 buttons remain the only sent-content inspection | same ADR |
| tabCapture "record while playing" ASR fallback rejected | real-time capture duration = playback duration; paused/skipped segments are silence — an unplayed video can't be transcribed, killing the core case | AGENTS.md 2026-09-28 |
| Generic page "write/act" direction shelved | the copy-paste baseline covers single-blob writing; the rest is episodic; "做好太复杂" — a restart needs a concrete form/batch flow copy-paste can't handle | project roadmap notes |
| Learning direction yes, "quiz me / perception bar" forms no | the FORMS were rejected, not the direction; any restart aligns on form first | learning-pivot notes |

## Data & privacy

| Decision | One-line reason | Record |
|---|---|---|
| Stored image pixels are NEVER destroyed | bubbles show what was sent (user-report driven); compression only on the request side (imagesSeen labels) | [ADR-0013](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0013-history-images-display-fidelity.md) |
| Session snapshots keep image bytes (no stripping) | a restored session's first turn re-sends actual pixels so pixel-level follow-ups stay answerable | [ADR-0005](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0005-saved-sessions-keep-image-bytes.md) |

## Protocol & architecture

| Decision | One-line reason | Record |
|---|---|---|
| thinking defaults to omit; the runs echo guard is correct | `reasoning.available` replays the answer — displaying it duplicates | [ADR-0004](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0004-thinking-default-omit-and-echo-guard.md) |
| The detail thread deliberately diverges from the turn-request ladder | isolated sessions/scoping are the product promise, not tech debt | [ADR-0007](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0007-subchat-diverges-from-turn-request.md) |
| One input-history recall scope per input surface | ↑ in a follow-up card recalls follow-ups, never main-chat sends | [ADR-0006](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0006-input-history-recall-scopes.md) |
| MAIN-world injected functions keep their helpers nested | `executeScript` serializes one function; a real-Chrome ReferenceError taught this | [ADR-0009](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0009-main-world-nested-helpers.md) |
| Vendor loading constraints (Mol* RAW copy / office wasm not pre-warmed / real-extension verification) | three standing rules | [ADR-0008](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0008-vendor-loading-constraints.md) |
| CAPABILITY_HINTS size frozen; renderers render automatically, no buttons | the hints are an interface contract, not few-shot; buttons are decorative | [ADR-0010](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0010-capability-hints-frozen-renderers-auto.md) |
| Streaming block-commit; no vendor incremental parser | keeps HTML shapes byte-identical; O(n) achieved | [ADR-0011](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0011-streaming-render-block-commit.md) |
| Efficiency-audit wontfix list | trade-offs settled (getAll key list, etc.); don't re-report | [ADR-0012](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0012-efficiency-pass-wontfix-list.md) |
| Porting rule: techniques yes, signature features no | youtube-digest's bilingual subtitle view was built and reverted — a learning tool's signature isn't browsa's | [ADR-0003](https://github.com/xiaohuzai/browsa/blob/main/docs/adr/0003-techniques-not-signature-features.md) |
| Model output contracts prefer formats with training prior | the ```nn lesson: an invented spec has no prior → the model guesses → silent degradation; replaced by ```dot | render-contract notes |
| Vega-Lite NOT adopted — echarts is the sole data-chart slot (2026-10-23) | two renderers = a nondeterministic model choice + split UX; popularity is one-sided (echarts 3.63M vs vega-lite 73K weekly downloads); vega expressions default to `new Function`, needing the interpreter shim under MV3 CSP. Revisit only on a concrete echarts-gap ask (faceting / linked dashboards) | render-contract notes |

## Two standing rules for side-panel features

1. **Any panel feature that makes its own LLM call must either support all four apiStyles or fail VISIBLY** — the paper reading-aid card was removed because it silently skipped Hermes (protocol-branching cost > marginal value).
2. **No settings toggles nobody asked for**: `autoCleanBeforeExtract` was explicitly removed by user decision — behavior is simply fixed.

---

> Source of truth: docs/adr/0001-0013 in full; the do-not-re-propose entries across AGENTS.md. Synced 2026-10-01.

>
> Related: [Contributing](Contributing) · [Home](Home)
