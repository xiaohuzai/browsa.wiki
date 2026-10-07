# ASR and Video Analysis

**English** | [中文](ASR-and-Video-Analysis-zh) | [日本語](ASR-and-Video-Analysis-ja) | [한국어](ASR-and-Video-Analysis-ko) | [Español](ASR-and-Video-Analysis-es) | [Português](ASR-and-Video-Analysis-pt) | [Русский](ASR-and-Video-Analysis-ru)

Attach a subtitle-less Bilibili / YouTube video and browsa fetches the audio in-page, runs cloud ASR, and produces a `[mm:ss]` transcript — or runs 视听精读 (audiovisual deep-read): a figure-and-text document of speech + visuals. Providers are pluggable: **Alibaba Cloud Bailian (default, 2026-10-07)** and Volcengine Ark, selected in a settings dropdown that a metadata registry drives.

## Why "download → upload file" and not URL direct-pass

**URL direct-pass is dead for BOTH platforms**: Bilibili signs CDN URLs to the user's session IP (the Ark server can't fetch them); YouTube adds PO-token + session + cookie binding (server-side fetches 403). The browser — the client whose IP matches the signature — must fetch the bytes itself and upload them to the Files API. This is a root-cause conclusion, not one option among several.

## The pipeline (eight steps)

1. `ATTACH_PAGE` returns `{mode:'asr-pending'}` (deferred-storage handoff).
2. `buildAsrPendingCtx` dispatches by platform: Bilibili re-injects its content script to read streams; YouTube calls MAIN-world `__browsaFetchFreshYouTubeStreams` (a fresh `/player` request minting a current PO token).
3. Stream selection: lowest-bitrate pure audio (it gets transcoded anyway) but REJECT streams shorter than 90% of the true duration (real truncated-stream incident); prefer AAC-LC (`decodeAudioData` may reject HE-AAC).
4. DNR header injection (`lib/sidepanel/media-headers.js`): Bilibili needs `Referer`; YouTube ALSO needs `Origin` rewrite + cookies (googlevideo 403s header-less extension fetches — verified live).
5. **Decode to 16kHz mono WAV (Ark path)**: a Bilibili m4s is a video-less fMP4 MP4; Ark classifies files BY CONTENT as "video" → `Invalid video_url` → status failed. WAV is the empirically proven format. Web Audio decode + hand-written linear-interpolation resample (pure, Node-testable). The decode doubles as the truncation check on ALL providers (decoded duration ≥90% of the video); on Bailian the WAV is discarded after the check and the ORIGINAL bytes (m4s/m4a, ~¼ the size) are uploaded instead — DashScope's OSS is dumb storage with no content classification.
6. Upload — adapter-dispatched. **Ark**: Files API ≤512MB multipart, `expire_at` = 30 days; `browsaArkFileCache` stores file_ids (key = base|key-fingerprint|assetId) so the same video skips re-upload within 30 days (liveness-probed before reuse). **Bailian**: getPolicy → OSS multipart → `oss://` key (≤1GB, 48h, bound to the upload-time model — the cache key appends `|provider:model` and the TTL drops to 48h; no liveness probe exists).
7. Transcribe, streaming. **Ark**: poll file preprocessing → `/responses` (`input_audio.file_id`). **Bailian**: no polling; omni models ride `/chat/completions` with `input_audio.data = oss://` + the `X-DashScope-OssResourceResolve` header; the filetrans family (`*-filetrans`/fun-asr/paraformer) submits an async task (`X-DashScope-Async`) → polls `/api/v1/tasks/{id}` → converts the result JSON's sentence timestamps + speaker ids into the same `[mm:ss] [说话人N]` lines DETERMINISTICALLY — native millisecond timestamps and native diarization instead of prompt discipline, 12h ceiling, and inline hotwords (`parameters.vocabulary`).
8. `ATTACH_ASR_CONFIRM` stores the transcript + `videoSrc` stamp (the precondition for timestamp pills / the timeline drawer; detail-thread cards inherit the host bubble's stamp, so card-generated timestamps seek too — 2026-10-07).

## Truncation defenses — never silently store a partial transcript (four layers, incident-driven)

1. Explicit `max_output_tokens: 65536` on `/responses` (the model's default output cap silently cuts mid-audio).
2. Parse the SSE `incomplete` / `finish_reason:'length'` signals → `truncated:true`.
3. Completeness gate: last timestamp < 90% of video duration → throw, fail open to plain text + toast (NOT stored).
4. Hole gate: `largestTranscriptGapSec` interval-merges the timeline; a gap > 300s rejects (an 81-minute video once lost an hour in the middle).

## Video deep-read (the video itself goes to the model)

`input_video` (+ optional separate `input_audio`), `max_output_tokens 65536`, streaming figure-and-text output. Prompt discipline (calibrated against real runs): label speakers whenever ANY second voice appears, append identifiable names, compress ad reads to one line, keyframe screenshots ONLY when the argument depends on seeing them (soft density hint + explicit do-not-capture list; the only hard ceiling is the client-side `SAFETY_KEYFRAME_CAP` 24 — a pathological-output guard, not a quality knob). `[图N]` markers share one anchoring protocol with page images and the timeline drawer.

## Platform notes

- **Bilibili**: `/x/player/wbi/v2` track list + CDN subtitle JSON fetched actively — independent of the CC toggle. Multi-part (`?p=`) videos key the whole subtitle/summary/chapter fetch on the CURRENT page's cid (2026-10-07 fix: the old `pages[0]` pick fed P1's subtitles to P2+ attaches); creator chapters (`view_points`) ride the same player response.
- **YouTube**: the WEB client's caption URLs are POT-gated (direct fetches of `captionTracks.baseUrl` return empty bodies) and the interceptor captures material only if CC was on at least once. Stage 2b2 (2026-10-06) asks InnerTube's `/player` as MOBILE clients (ANDROID → ANDROID_VR → IOS, exp=xpe gated tracks filtered) — those caption URLs serve real bodies to plain fetches, and an OK response with zero tracks is the authoritative no-captions verdict. Fallback stage 2c still drives the player's caption module (the brief caption flash is expected) when the mobile route is refused; a tracklist-empty verdict is negative-cached per videoId.
- **Xiaoyuzhou (podcasts, 2026-10-06)**: audio comes from the episode's `enclosure` direct link (SPA interceptor cache) or the page's `og:audio` meta fallback, both host-whitelisted; transcripts are stored WITHOUT a `videoSrc` stamp (pure audio — no seek target), so timeline pills stay plain text.- "No subtitles" is judged from the structured `noTranscript` flag, NOT the `## 字幕` text marker (auto mode's silent Jina fallback swallows text markers — real bug).

## Multi-provider adapter architecture (2026-10-07)

`lib/asr-providers.js` (metadata registry — dropdown, defaults, doc links, zero UI changes per provider) + `ASR_ADAPTERS` in `attach-asr.js`: `{transcribeAudio, analyzeVideo, upload, poll, alive, fileCacheTtlSec, ping}` — a provider owns its whole file lifecycle, with Ark as the fallback for unknown ids (fallback ≠ default; pre-`provider`-field configs are inferred back to Ark from their residue fields). Protocol adapters live per-vendor: `attach-asr-qwen.js` (Bailian: omni chat + filetrans task API) and the Ark adapter in `attach-asr.js`; the shared SSE streaming layer and prompt builders — the transcript contract both providers must satisfy — live in `asr-shared.js`. Defaults (2026-10-07): provider Bailian, transcription `qwen-audio-3.1-asr-flash-filetrans` (dedicated ASR: native timestamps, native speaker diarization, 12h/2GB, inline hotwords), audiovisual reading `qwen3.8-omni-flash`; a settings-side Test-connection button probes key/endpoint/model (Bailian's probe also exercises the upload policy). An audio-only filetrans model in the 精读-model slot withholds the video option from the mode card rather than failing mid-run. History preserved: the first Qwen adapter (2026-08-31, third-party proxy) was removed after a day when browser→OSS proved unstable — resurrected 2026-10-07 against the OFFICIAL Bailian endpoints and verified live (fMP4 accepted, 147-line transcript); the tabCapture record-while-playing fallback remains rejected (paused/skipped segments are silence — an unplayed video can't be transcribed).

---

> Source of truth: AGENTS.md "Video ASR subtitles (multi-provider)"; the attach-asr.js / attach-asr-qwen.js / asr-shared.js header comments. Synced 2026-10-07 (Bailian adapter live: omni chat + filetrans task API, hotwords, original-byte upload, default-provider flip).
