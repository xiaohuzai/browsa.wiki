# Security Model

**English** | [中文](Security-Model-zh) | [日本語](Security-Model-ja) | [한국어](Security-Model-ko) | [Español](Security-Model-es) | [Português](Security-Model-pt) | [Русский](Security-Model-ru)

browsa feeds arbitrary web content to models, renders model output inside an extension page, and sends cookie-bearing requests to CDNs on the user's behalf — the security boundaries all sit on those three chains. Principle: **fail open to "keep the raw artifact", never silently produce wrong data**.

## MV3 CSP and vendor patches

- Extension-page CSP: `script-src 'self' 'wasm-unsafe-eval'` — no `new Function`/eval; WASM instantiation allowed.
- Mol*/RDKit embind glue builds class factories via eval → build.mjs patches the vendor at copy time (hand-written invokers; eager init made lazy). Patch regexes anchor on stable strings and THROW THE BUILD when a molstar upgrade stops matching.
- **Verification-environment lesson**: dev-preview is a plain http page whose default CSP allows eval — it **cannot catch CSP violations**. After any vendor swap, run inside the REAL extension (`launchPersistentContext --load-extension`, xvfb) and assert canvas/svg exist + zero CSP/EvalError console output.

## DOMPurify (model output is hostile input)

- Do NOT pass `ALLOWED_URI_REGEXP` as a `sanitize()` option — DOMPurify applies it to the VALUE of every allowed attribute not on its own safe list, stripping `<ol start="N">`'s bare number (real bug: broken list numbering). URI checks go through a `uponSanitizeAttribute` hook scoped to an explicit `URI_ATTRS` set.
- DOMPurify's data: allow-list does not cover `data:image/svg+xml` (can carry scripts) — a once-registered hook blocks it at module load.
- mermaid needs `securityLevel:'loose'` (KaTeX in node labels), so its SVG MUST pass the vendored `sanitizeMermaidSvg` (sanitization + degenerate-render rejection) — load-bearing security.

## The minimal-sufficient permission set

- `<all_urls>` host_permissions: extension-context fetches are CORS-exempt (Ark / AlphaFold / RCSB / raw.githubusercontent rely on this), DNR injects CDN request headers, scripts inject into any tab. There is no backend proxy, so this is necessary.
- `activeTab` removed (it never works from a side panel; injections pass explicit tabIds).
- `unlimitedStorage`: keyframe/page-image data URLs live in history (until first request-side compaction) — the default 10MB quota was genuinely reached once.
- The extension private key backup lives OUTSIDE the repo (`/root/workspace/browsa-keys/`, never committed).

## The DNR header recipe (`lib/sidepanel/media-headers.js`)

ASR downloads need CDN-accepted `Referer`/`Origin`/cookies. Session-scoped DNR rules filter on the CDN domain (`bilivideo` / `googlevideo`) + `initiatorDomains: [this extension's ID]`, rewriting the chrome-extension Origin into the site's own. BOTH platforms need it (the "YouTube needs no headers, POT is in the URL" assumption was wrong — every fresh stream 403'd in live testing).


## SSRF gate for page-figure downloads and the storage lock (2026-10-23)

- **A figure URL is page content**: the `![alt](url)` in article markdown can point anywhere, and a bare extension-SW fetch fires requests on the page's behalf — a malicious page can probe or attack an internal network (cloud metadata 169.254.169.254, admin panels). `isBlockedPageImageUrl` in `lib/page-images.js` rejects before download: all private IPv4 ranges (CGNAT 100.64/10, link-local 169.254/16 included), IPv6 internal classes as a whole (fc00::/7, fe80::/10, `::ffff:`-mapped in both dotted and hex spellings), `localhost`/`*.localhost`/`metadata.google.internal`/`*.internal`-style private suffixes, single-label hosts, embedded URL credentials. **Hardened 2026-11-03**: trailing-dot FQDNs are stripped before suffix checks (`metadata.google.internal.` / `localhost.` bypassed) and `::`/16 is blocked as a class (`[::127.0.0.1]` resolves to `::7f00:1`, an IPv4-translated loopback the old classes missed — both verified empirically). The same envelope now serves the X syndication image download too (`site-fallbacks.js` reuses the gated fetcher instead of a bare `fetch` + uncapped `blob()`). Paired with `redirect:'error'` (manual redirect hides Location, per-hop checking is impossible), `credentials:'omit'` + `no-referrer`, a content-type precheck, and a streaming size cap that cancels mid-read. Blocked figures degrade like any failed download: the markdown keeps `![alt](url)`. DNS rebinding is outside the gate (the SW never sees resolution results). Borrowed from usememos/web-clipper's attachment-download defenses.
- **storage.local is open to extension pages only**: in MV3 a content script can read storage.local by default (it holds every provider API key and the full history). The background calls `setAccessLevel({accessLevel:'TRUSTED_CONTEXTS'})` at startup; content-script settings needs go through messages (selection-toolbar fetches via `CONTENT_SETTINGS_GET` plus a `CONTENT_SETTINGS` broadcast), and no file under `lib/content-scripts/` may reference `chrome.storage` (security-contracts source pin).
- **The page→SW relay is type-whitelisted (2026-11-03)**: site-relay shares the ISOLATED world's postMessage channel with the page, and `handle()` has no sender-type gate — a hostile page could forge `CLEAR_HISTORY` / `APPROVAL_RESPOND` through the unrestricted relay. `RELAY_TYPES` in site-relay.js forwards only the site-data vocabulary. The whitelist is a hand-copy of `SITE_MESSAGE_MAP`'s keys (the ISOLATED world cannot import the SW registry), so `site-relay-lockstep` pins set EQUALITY both directions — a subset-only pin let the whitelist silently grow a privileged type with all tests green (mutation-verified). The deeper envelope redesign (one `SITE_DATA` type, registry-only dispatch) was surfaced by the review and deliberately deferred: the whitelist just landed and the three-list sync burden is now test-pinned.

---

## MAIN-world extraction: injection defenses

Pages can hide instructions meant for an LLM reader. Three layers:
1. `<template>` elements and HTML comments are stripped before Readability parses;
2. CSS-hidden elements (display/visibility/opacity/font-size:0/zero-size boxes — `display:contents` is exempt from the zero-size clause, since it generates no box at all; judging it hidden once stripped a whole page wrapped in it, 2026-12-18) are marked on the LIVE document, stripped from the clone, then un-marked (the page is never left mutated); only elements with non-empty textContent are checked (bounded cost);
3. Output text strips zero-width chars, control characters, and UNPAIRED UTF-16 surrogates (pair-aware regex — a blanket strip would kill legitimate emoji).

`chrome.scripting.executeScript` serializes exactly ONE function — helpers must be nested inside the injected function (ADR-0009; `countImages` was a module-level sibling and threw ReferenceError in real Chrome while tests, which concatenated the bodies, saw nothing).

## Pre-extraction page automation (`preExtractCleanup`) safety gates

- Cookie-consent clicks: container-gated + danger-word veto (purchase/delete/pay/clear/reset … in both languages).
- Read-more expansion: never clicks any navigable `<a href>` (real incident: a brand link navigated the tab mid-attach); chrome regions excluded (nav/aside/[role=…], hardened after the GitHub mega-menu and labuladong incidents); dialogs opened by a click are dismissed via cancel-labelled controls and the pass stops.
- **The click-safety policy is data with one owner (2026-11-03)**: the danger-word list and chrome-exclusion selectors used to be hand-copied into four injected functions (drift already happened once — clickIndexed sat on an older short list), guarded by a source-text lockstep. They are now module-level constants in page-extractor.js injected via `executeScript`'s `args` — ADR-0009 forbids shared sibling FUNCTIONS (only one function body is serialized), not serializable DATA, and the `inject(args)` channel already existed. **The veto reads the same label surface the enumerator uses**: `interactiveSnapshot` numbers controls by aria-label, so `clickIndexed`/`safeClick` veto on textContent + aria-label — an icon-only `<button aria-label="删除账户">` with empty text was enumerated, fed to the model, and clicked with the veto blind (reproduced; the click runs with the user's cookies).
- Scrolling is SIGNAL-GATED (only when scroll-reveal, lazy-load or virtualization signals exist — pages keeping ≥300 chars at `opacity:0` below the fold get a reveal sweep first, never in a hidden document: nothing reveals there); paint suppression uses `opacity:0` on `<html>` (never `visibility` — pages' own reveal choreography can wedge it); every scroll is `behavior: 'instant'` and the phase never edits the page's styles; scrollX and scrollY always restored.
- GitHub `/blob/` URLs take a raw fast-path that bypasses page automation entirely (opened menus polluted the cloned DOM — real case).

## The three extension-origin forms (read before any gateway origin allowlist)

| Install form | Extension ID |
|---|---|
| Chrome Web Store | `kghjmmajnpbkljankbbjbmnhfdocaeho` (CWS-fixed) |
| Repo-directory load (manifest carries key) | `apoodheofdhglelbnmggeokbhampbmgn` (derived from key) |
| Release-zip unpack | path-derived, DIFFERENT PER MACHINE (packaging strips the key) |

The ID shown in `chrome://extensions` is the only ground truth. Local gateways use `ws://` (wss is rejected); gateway config is read once at startup.

---

> Source of truth: AGENTS.md sanitizer-gotchas, preExtractCleanup, DNR, extension-ID sections; ADR-0008 / 0009. Synced 2026-12-19 (display:contents exemption in the hidden-mark pass; scroll-reveal sweep, instant scrolling, both-axis restore). Synced 2026-11-03 (SSRF trailing-dot/`::` hardening + syndication envelope reuse; site-relay type whitelist + equality lockstep; click-safety policy as injected data + aria-label veto surface). Synced 2026-10-23.

>
> Related: [Rendering Pipeline](Rendering-Pipeline) · [Architecture](Architecture)
