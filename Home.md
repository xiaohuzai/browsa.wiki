# browsa Wiki

**English** | [中文](Home-zh) | [日本語](Home-ja) | [한국어](Home-ko) | [Español](Home-es) | [Português](Home-pt) | [Русский](Home-ru)

browsa is a Chrome MV3 side-panel chat extension: it moves *your own* model and agent endpoints — cloud, local, or self-hosted — into a side panel next to any web page, and attaches the page you are reading (article, PDF, video, audio) as model context. No account, no telemetry, no build step for the extension source.

This wiki is the **developer / architecture documentation**. User-facing documentation lives elsewhere:

| What you want | Where to go |
|---|---|
| Install & use browsa | [README](https://github.com/xiaohuzai/browsa#readme) · [Chinese README](https://github.com/xiaohuzai/browsa/blob/main/README.zh-CN.md) |
| Connect a model or agent (providers guide) | [docs/guide/providers](https://xiaohuzai.github.io/browsa/guide/providers.html) (en: `/en/guide/providers.html`) |
| Privacy & permissions as shown to users | [docs site](https://xiaohuzai.github.io/browsa/) |
| Change a decision that looks wrong | [docs/adr](https://github.com/xiaohuzai/browsa/tree/main/docs/adr) first — most "why doesn't browsa do X" questions were decided deliberately |

## Architecture pages (中文版见侧栏 / see sidebar)

- [Architecture](Architecture) — the journey of one message: content scripts → service worker → ports → providers → streaming render back into the panel. Port lifecycle, response envelope, MV3 service-worker gotchas.
- [Rendering Pipeline](Rendering-Pipeline) — marked + DOMPurify + KaTeX worker, streaming block-commit, the six fenced live renderers (mermaid / echarts / markmap / smiles / pdb / dot) and their vendor contracts.
- [Storage Model](Storage-Model) — the global flat history, session snapshots (light index + body keys), the request-side image lifecycle, context aging.
- [Providers and Agents](Providers-and-Agents) — the four wire protocols (`chat` / `responses` / `anthropic` / `runs`), the agent providers (Hermes / OpenCode / OpenSquilla / Agent Bridge), approval & clarify relay, output-budget negotiation.
- [ASR and Video Analysis](ASR-and-Video-Analysis) — the audio/video attach pipeline: download → transcode → Files API → poll → Responses stream, keyframe markers, subtitle-source preference.
- [Security Model](Security-Model) — MV3 CSP and vendor patches, DOMPurify hooks, MAIN-world extraction defenses, DNR header injection, extension-ID/origin rules.
- [Design Decisions](Design-Decisions) — the "why doesn't browsa do X" list. Every entry is a settled decision with its reason; do not re-propose without new facts.
- [Contributing](Contributing) — dev setup, test layout and its constraints, the lockstep-test discipline, dev-preview harness, release flow.

## Conventions of this wiki

- **Bilingual by pairs.** Every page has a `…-zh` twin; the pair is linked at the top of each page. The two are semantic mirrors, not literal translations (same rule as the READMEs).
- **The wiki explains; the AGENTS.md family governs.** Since 2026-10-24 the repo's agent instructions are layered (agents.md spec: nested files, nearest-wins): a compact root [AGENTS.md](https://github.com/xiaohuzai/browsa/blob/main/AGENTS.md) (commands, architecture one-pager, P0 invariant index, docs/release discipline) plus subsystem files `lib/handlers/AGENTS.md`, `lib/sidepanel/AGENTS.md`, `lib/content-scripts/AGENTS.md`, `test/AGENTS.md`. Each wiki page carries a **Source of truth** footer pointing at the AGENTS.md sections / ADRs it summarizes (older footers naming a root section resolve to the nearest family file). When they ever disagree, the AGENTS.md family (and the ADRs) wins, and the wiki page should be fixed.
- **Sync rule**: an architecture-level change that has a wiki page updates that page in the same PR (the same discipline the READMEs already follow).
