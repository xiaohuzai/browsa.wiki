# 아키텍처

[English](Architecture) | [中文](Architecture-zh) | [日本語](Architecture-ja) | **한국어** | [Español](Architecture-es) | [Português](Architecture-pt) | [Русский](Architecture-ru)

browsa는 사이드 패널 채팅 UI를 가진 Chrome MV3 확장 프로그램이다. **확장 소스 코드에는 빌드 단계가 없다** — Chrome이 모든 JS 파일을 직접 로드한다; 유일한 빌드(`build/build.mjs`)는 벤더 라이브러리를 esbuild로 번들한다.

## 한 메시지의 여정

```
page content scripts (MAIN-world interceptors / ISOLATED-world selection toolbar)
        │  chrome.runtime.sendMessage / port
        ▼
background.js (service worker, single message router)
        │  handle() switch — case bodies live in lib/handlers/*
        ▼
sidepanel.js (the UI orchestrator)
        ▲
        ├── browsa-nav      long-lived port: NAVIGATED / XHS pushes / SELECTION_ACTION
        ├── browsa-chat     fresh per turn: main chat stream (chunk protocol)
        └── browsa-subchat  fresh per send: detail-thread stream
```

- `background.js`는 **유일한** `chrome.runtime.onMessage` 라우터이다. 하나의 `handle()` 스위치가 테스트가 임포트하는 단일 익스포트 디스패처로 남는다; 가장 큰 케이스 본문들은 `lib/handlers/`에 산다 (chat / subchat / session / attach 계열 / mermaid-repair / provider-resolver / approval-relay / agent-stream-session / prompt-assembly / site-cache-store …).
- 스트림 상태(`streamPorts` / `streamState` / `chatControllers` / 승인 대기 Map들 …)는 `lib/state.js`에 한 번만 살고, `background.js`가 이를 재익스포트한다 — `../background.js`에서 임포트하는 테스트는 같은 Map 인스턴스를 얻는다.

## 포트 수명 주기: 상시 vs 턴 단위 (의도된 차이)

- **`browsa-nav`는 장수명이다**: 패널 init에서 한 번 연결되고, SW 재시작 후에는 `connectNavPort()` 패턴으로 재연결된다(1초 백오프; 새 포트 객체에는 **모든 onMessage 리스너를 다시 붙여야 한다**). 이 포트는 "패널이 지켜보는 탭 무엇이든"을 의미한다 — `NAV_FOLLOW`로 새 tabId 아래 재등록하는 것이 정확히 이 포트의 의미론이다.
- **`browsa-chat` / `browsa-subchat`은 턴마다 / 전송마다 새로 연다**: 한 턴 = 한 포트. SW가 잠들어 생긴 끊김은 자가 치유가 필요 없다 — 다음 전송이 새 포트를 열면 된다. 의도된 설계: 한 턴의 수명 주기가 다음 턴으로 새어 나가지 않는다.

## 응답 엔벨로프 (역사적 버그 계열 — 어느 층을 읽고 있는지 확인하라)

- 대부분의 핸들러: 성공 `{ ok: true, data }` / 던진 에러 `{ ok: false, error, code, hint }`.
- 일부(`APPROVAL_RESPOND` / `CLARIFY_RESPOND` …)는 중계 실패를 내부에서 잡아 `data` 안에 **내부** `{ ok, ... }`를 반환한다.
- 가정하기 전에 실제 케이스를 읽어라. 엔벨로프를 잘못 읽는 것은 2026-08 전 저장소 스윕에서 발견된 실제 버그의 한 계열 전체다 (예: `LOAD_SESSION`은 미스 시 **-1**을 반환한다 — 0은 합법적인 빈 세션이다; 내부 `res.data.ok`가 진짜 성공 플래그다).

## 세션 전환 시 백그라운드 스트림 (2026-09-24)

대화를 전환해도 실행 중인 턴은 취소되지 않는다. 한 줄 라우팅 규칙: **패널이 스트림을 지켜보는 동안 턴은 LIVE 히스토리에 쓰고(`bg === false`), 백그라운드로 가면 ORIGIN 세션의 스냅숏에 쓴다.** `persistTurnEntry`가 단일 기록자다; `REASSIGN_STREAM_SESSION`(전환-이탈 시 자동 저장)과 `STREAM_PEEK`(복귀 시 재부착)만이 `bg`를 바꾸는 두 메시지다. 스트리밍 텍스트가 있는 중단 턴은 origin에 `{ interrupted: true }`로 구제된다(Esc / 유휴 타임아웃 / 네트워크 끊김); 명시적 히스토리 파괴는 `salvage: false`를 쓴다.

## SW 사망 구제: 실행 중 턴의 영속 기록 (2026-10-13)

keepalive 알람(30초 주기 vs Chrome의 30초 유휴 종료)은 best-effort다 — SW는 그래도 스트리밍 도중에 죽을 수 있고(메모리 압박, 확장 리로드), 그렇게 되면 모든 Map이 함께 죽는다: 아무것도 영속되지 않고, 에러도 없으며, 다시 연 패널의 `STREAM_PEEK`는 "스트리밍 중 아님"이라고 답한다. 실제 필드 손실(OpenSquilla 턴, 2026-10-13)이 영속 미러를 이끌어 냈다: `initStreamState`가 `chrome.storage.session` 레코드를 심고(인덱스 키 `browsa.inflightTurns` + 탭별 `browsa.inflightTurn.<tabId>`), 델타는 디바운스로(1초, acc 꼬리는 512KB 상한) 여기에 플러시되며, 모든 종료 경로가 그것을 삭제한다. 다음 SW 기상 시 `salvageDurableTurns()`가(모듈 평가 시점에 시작되고 메모이즈된다; `STREAM_PEEK`는 "스트리밍 중 아님"을 답하기 전에 같은 프로미스를 기다린다) 부분 텍스트를 `{ interrupted: true }` 엔트리로 **동일한** origin/bg 라우팅을 통해 추가하고(`persistTurnEntry`의 `fromDurable` — 이것이 없으면 백그라운드 턴의 구제물이 라이브 히스토리로 새어 나간다), peek는 `recovered: true`를 **탭당 한 번만 읽히도록** 답해 패널이 정확히 한 번 재렌더링하게 한다. 패널이 이미 사라진 턴에서 (중단이 아닌) 실제 에러가 나면 ERROR 톰스톤을 남기고 streamState를 지운다 — 이전에는 그 상태가 좀비로 남아, 다시 열면 죽은 스트림을 이어받아 영원한 스피너에 빠졌다. 구제는 비어 있지 않을 때만 수행된다(첫 델타 전에 죽으면 구제할 것이 없다 — 사용자 턴은 이미 히스토리에 있다).

완료 윈도 경쟁(2026-10-14 필드 보고)은 구제의 형제다: 턴은 패널 재구축 창 **안에서** 완료될 수 있다 — DONE은 `renderHistory`의 초기 히스토리 읽기 이후에 저장소에 도착하고, STREAM_PEEK는 `clearStreamState` 이후에 답한다 — 그래서 답장은 영속되었는데 어느 경로도 붙잡지 못한다. 수정은 같은 톰스톤을 탄다: PEEK의 스트리밍 중 아님 분기는 이제 `terminalTombstones`를 **비소비적으로** 확인하고(`peekTerminalTombstone`; 다른 곳의 1회 소비 의미론은 그대로다) `{ inFlight: false, justFinished: true }`를 답해, `recovered`와 같은 경로로 패널을 정확히 한 번 재렌더링한다.

## MV3 서비스 워커 함정 (SW 측 코드를 쓰기 전에 읽어라)

- SW는 ~30초 유휴 후 잠든다. **모듈 수준 Map은 재시작마다 리셋된다** — 영속 상태를 거기에 저장하지 마라.
- SW 안의 `setTimeout`은 메시지 처리가 반환된 후에는 신뢰할 수 없다 — `chrome.alarms`나 `chrome.storage.session`을 써라.
- **온디맨드 리스너 등록**이 하우스 스타일이다: 세 개의 `chrome.webNavigation` 리스너는 navPort가 존재하는 동안에만 등록되고, `tabs.onRemoved`는 필요할 때 등록되며, 스트림-GC 알람은 `streamState`가 비어 있지 않은 동안에만 존재한다 — 그렇지 않으면 모든 내비게이션/탭 닫기가 no-op 하나 하려고 SW를 콜드 스타트한다(644KB 모듈 파싱).
- `chrome.storage.session`은 브라우저 세션 안에서 SW 재시작을 넘어 살아남는다(사이트 캐시 복원, 대기 중인 SELECTION_ACTION …).

## 탭 전환

`chrome.tabs.onActivated`는 **DOM을 건드려서는 안 된다** — Chrome은 탭 전환 전체에 걸쳐 사이드 패널 문서를 살아 있게 유지한다. `currentTabId`와 페이지-메타 텍스트를 갱신하고 `NAV_FOLLOW`를 보내라. 스트림 중단은 스트림 자신의 탭(`streamTabIdOf()`)을 겨냥한다, 패널의 현재 탭이 아니다.

## 모듈 지도

| 경로 | 책임 |
|---|---|
| `background.js` | SW; `handle()` 디스패치 + 인라인 소형 케이스(ATTACH_PAGE …) |
| `lib/handlers/*` | 큰 케이스 본문: chat / subchat / session / attach-* / approval-relay / provider-resolver / stream-dispatch / agent-stream-session / site-cache-store / attach-store / attach-modes |
| `lib/state.js` | 스트림 상태 Map + pushChunk 프로토콜 + 터미널 톰스톤 |
| `lib/llm-client.js` | 와이어 프로토콜 층: 하나의 `openSseStream()` 골격 위의 네 스트림 |
| `lib/message-builder.js` | 프로바이더별 요청 형태 + `ageStaleAttachments` |
| `lib/agent-turn.js` / `lib/image-budget.js` | 공유 에이전트-턴 층(텍스트/이미지 예산/백필) |
| `lib/prompt-assembly.js` | `CAPABILITY_HINTS_ENTRIES` — 단일 렌더-계약 텍스트 소스 |
| `lib/storage.js` | chrome.storage.local 래퍼; 전역 히스토리 + 분할 세션 키 |
| `lib/sidepanel/*` | 26개 UI 측 모듈(렌더 파이프라인, 세션 드로어, 디테일 스레드, 타임라인 …) |
| `lib/content-scripts/*` | MAIN 월드 사이트 인터셉터 + ISOLATED 선택 툴바; 사이트별 지식은 `SITES.md` |
| `lib/page-extractor.js` … | 첨부/추출 층(reader/dom/full/auto 캐스케이드 + 사이트 빠른 경로 + PDF/Office/ASR 핸드오프) |

## 2026-10-11 사이트 바이트-이미지 사건 (배선 감사 방법)

사용자 보고: 「小红书图文笔记只有文字」. MAIN-world fetcher들은 v0.20부터 노트/트윗/갤러리 바이트를 수집해 왔지만, **전송** 측은 죽어 있었다: `buildMessages`의 v0.20 시절 `pageContext`/`withImage` 비전 분기는 v0.21.0이 요청 조립을 히스토리 재구축으로 옮기면서 호출자를 잃었고(모든 호출부가 `pageContext: null`을 넘겼다), 이 수정에서 파라미터가 물리적으로 제거되었다 — 그때부터 수집된 바이트는 저장 시점에 조용히 버려지고 있었다. PR #223은 **추출** 측을 재구축했지만(XHR 빠른 경로 + EdgeEver 장면 랭킹) 전송 측을 다시 배선하지는 않았고, README는 이미 「小红书笔记连配图一起附加」를 주장하고 있었다.

수정은 첨부 엔트리를 탄다: `ctx.imageBase64List`가 ATTACH_PAGE 꼬리에서(`siteImageBytes`) `interleaveImageParts`를 거쳐 엔트리의 멀티모달 콘텐츠로 변환된다 — `[text, ...image_url]` 무앵커 형태다(합성 텍스트는 개수 줄만 담고 `[图N]` 앵커는 없다). 같은 날 세 구멍이 더 막혔다: `synthesizeTwitterResult`/`synthesizeRedditResult`는 配图 줄을 위해 바이트를 세면서도 결과에 실어 보내지 않았다(이제 `extra.imageBase64List`); XHS XHR 빠른 경로는 `meta`/`mode` 없이 반환해 `buildPageContextText`가 저장 시점에 `meta.url`에서 크래시했다 — 인터셉터가 잡은 모든 XHS 첨부가 하드 에러였고, 그동안 사용자들은 모르는 채 더 느린 INITIAL_STATE 폴링 경로로 서빙받고 있었다(빠른 경로는 이제 공유 결과 껍데기에서 `fromXhr.meta`/`fromXhr.mode`를 찍는다); 그리고 후속 필드 테스트(15장 노트 → browsa가 5장 설명)가 **수집** 측 상한을 드러냈다 — 상한은 이제 **예산** 기반이다(후보 ≤18 = XHS의 노트당 최대치; `SITE_IMAGES_BUDGET_CHARS` 4.5M; SW 측 순수 함수 `capFetchedImages`가 권위자다), MAIN-world fetcher들은 첫 예산 초과에서 멈춘다. 에이전트 턴도 맞춰 올라갔다(`AGENT_TURN_MAX_IMAGES` 8→18, 예산 3M→4.5M) — agent-bridge 0.8.0의 16MB 본문에 맞춘 크기다 — **순서가 중요하다: 브리지를 먼저 풀고(npm 0.8.0), browsa가 나중이다**; 구버전 브리지는 문서가 아니라 `bridgeStream`의 단일 400 재시도(처음 8장 + 모델면 부족분 노트)로 런타임에 처리된다. 다운스트림에서 squilla 게이트웨이는 자체 계약을 유지하며(업스트림 0.5.6 기준 ≤16 첨부 / ≤5MB — browsa의 10은 통합 시절의 낡은 미러였고 2026-10-16에 재정렬되었다; data: URL만; 버려진 이미지는 조용히가 아니라 모델면 노트로 드러난다), 아티클 그림(`lib/page-images.js`)은 같은 상수를 공유한다 — 하나의 엔트리 형태 위에 두 상한 체제를 두는 것은 정당화될 수 없었다.

같은 날 사건 계열에 대한 전 저장소 감사(사용자: 「别的功能会不会也这样改坏」): (1) 메시지-채널 그래프 — SW+패널+content script 전역의 모든 `type:` 리터럴 대 수신자: 깨끗함, 죽은 채널 없음(`NAV_HELLO_ACK`은 패널이 절대 읽지 않는 fire-and-forget ack — 무해); (2) ctx-필드 그래프 — 라이브-와이어 누락 하나(selection-markdown이 소비자 0인 `ctx.selectedFormat`을 찍었다; `ctx.format`으로 수정하고 `test/attach-selection-markdown.test.mjs`가 핀으로 고정)와 무해한 쓰기 전용 메타데이터 필드 세 개를 그대로 둠; (3) `GET_XHS_NOTE`은 2026-10-01 이후 프로덕션 발신자가 없지만 삭제를 시도했다가 **되돌렸다** — background-handler.test.mjs의 보안 핀 뒤에 있는 테스트 이음새다(tabId는 클라이언트가 공급한 `msg.tabId`가 아니라 `sender.tab.id`에서 유도된다); 그 역할을 명시한 주석이 붙어 있다. 잔여(라이브 미검증): xhscdn의 페이지 내 `fetch(url, {mode:'cors'})`는 CDN이 ACAO를 보낸다고 가정한다; CORS가 조여지면 다음 지렛대는 SW 측 fetch(host_permissions가 CORS를 우회한다) + `media-headers.js` DNR 레시피다; 진단은 SW 콘솔의 `N site images` 카운트와 페이지 콘솔의 `browsa[xhs]: fetched N/M` 줄로 한다.

## 2026-10-16 트윗 신디케이션 폴백 ("추출 실패"의 정의)

사용자 보고: `x.com/.../status/…`를 첨부하면 Jina Reader 출력이 나왔다 — Log in/Sign up 잡음의 로그인 벽이고 모든 이미지가 빠져 있었다. 근본 원인: 페이지 내 X 추출(`activeXFetch`가 `window.__INITIAL_STATE__` / `data-testid` DOM을 읽는데, X가 둘 다 적극적으로 깨뜨린다)이 빈 결과였고, auto 모드의 "200자 미만 = 추출 실패" 휴리스틱이 조용히 r.jina.ai로 떨어졌다 — X가 로그인 벽을 내주는 익명 서버-측 fetcher다. 로그인해도 소용없다: 페이지 내 경로는 인증된 API가 아니라 페이지 내부 구조를 소비한다. 두 수정이 함께 들어왔다:

- **트윗 URL은 로그인 없는 권위 출처를 얻는다**: `tryXActiveFallback`의 빈 경로가 이제 `cdn.syndication.twimg.com/tweet-result`를 호출한다 — X 자체의 임베드 데이터 소스다(로그인 없음, 쿠키 없음, DOM 렌더링 없음: 전문, 작성자, 카운트, `mediaDetails` 원본 이미지 URL; 토큰은 react-tweet의 공개 공식이고 테스트에서 리터럴로 핀 고정; `display_text_range`가 모델이 열 수 없는 꼬리 t.co 링크를 잘라낸다; 사진은 SW 측에서 다운로드되어 `imageBase64List`로 실린다). 트윗 URL에 명시적 jina 모드를 써도 사이트 경로를 먼저 실행한다 — r.jina.ai가 트윗을 서빙해서는 절대 안 된다. 이 엔드포인트는 보이는 답글을 담지 않는다; 답글은 페이지 내 경로에 남는다.
- **"추출 실패"에 실제 정의가 생겼다**: `autoJinaFallbackWarranted`(page-extractor의 순수 함수)가 맨 길이 검사를 두 층으로 대체한다 — 절대 바닥(<200자; 기존 구제는 모두 보존)에 상대적 부족(페이지 자체의 `body.innerText` 부피 >2000이고 추출량이 그 20% 미만 — 페이월/JS-과중 페이지는 이전보다 더 많이 구제되고, 진짜 짧은 페이지는 더 이상 오발동하지 않는다)을 더했고, 사이트-합성 결과(`siteSynthesized`, `makeSynthResult` 길목에서 찍힌다)는 절대 폴백하지 않는다 — 짧은 트윗은 본질적으로 짧다. 프로브 불가 → 상대 층 비활성, fail-open.

같은 날 정렬: browsa의 squilla 첨부 상한 10→16을 업스트림 0.5.6 게이트웨이 계약에 맞춤(로컬 체크아웃을 최신 main으로 fast-forward해 검증). 동작 기준선은 다섯 방식으로 변이 검증되었다(폴백 제거 / 선점 제거 / 토큰 공식 오염 / 사이트 게이트 제거 / 부족 층 제거 — 각각 정확히 자기 테스트만 빨간불): `attach-site-images`「X syndication 兜底」절 + `lib-page-extractor` 진리표 + `site-synthesizers` 매퍼 케이스. AGENTS.md「X/Twitter syndication fallback」에 판결이 있다.


방법론 교훈(사용자가 요구한 배선-테스트 최소 기준, 2026-10-11): **데이터를 층 경계 너머로 옮기는 리팩터 후에는 단위 스위트만이 아니라 형태-락스텝 배선 테스트를 다시 돌려라** — 저장 반쪽은 실제 `handle()`을 통과하는 `test/attach-site-images.test.mjs`가, 와이어 반쪽은 `chat-rebuild-channels`의 "Channel 0"이(저장된 형태의 엔트리는 모든 프로토콜에서 그 픽셀을 드러내야 한다), 바이트-수반은 `site-synthesizers.test.mjs`가 핀으로 고정한다; 두 반쪽은 문서화된 엔트리 형태에서 만나고, 어느 쪽이든 표류하는 리팩터는 빨간불이 된다.

**형제 회귀, 텍스트 측 (2026-10-15, 사용자 보고 「知乎专栏图片 attach 不上去」)**: #223의 Zhihu 전문(全文) 폴백은 반대 형태의 실패를 겪었다 — 추출은 성공했지만 콘텐츠 HTML이 평범한 `textContent` 스트리핑을 거쳐, 이미지 URL이 content script에서 죽었고 합성 `zhihu` 모드(`ATTACH_MODE_CAPS`에 없음)에는 그림 채널이 아예 없었다. 수정은 Zhihu를 바이트-리스트 파이프라인이 아니라 아티클-그림 파이프라인으로 수렴시킨다: `zhihu-content-script.js`의 `htmlToArticleText`가 API HTML을 문서 순서대로 순회하며 `![alt](url)`을 방출하고(data-actualsrc/data-original이 80px `src` 변형보다 우선, 모든 그림의 `<noscript>` 쌍둥이는 건너뛰고, markdown을 깨뜨리는 alt 문자는 정리), `ATTACH_MODE_CAPS.zhihu = { inlineImages: true }`가 reader/auto가 쓰는 동일한 `inlinePageImages` 다운로드 경로를 먹인다. 새로운 골칫거리: **zhimg.com은 브라우저처럼 보이지도 않고 zhihu Referer도 없는 요청을 거부한다** — 동일 IP 진리표, 2026-10-15: curl UA × 없음 403, curl UA × zhihu Referer 200, 브라우저 UA × 없음 200; 실제 확장 SW fetch는 **오늘날** 브라우저 유사성만으로 통과하지만, 그 휴리스틱이 조여지면 조용히 fail-open으로 퇴화하므로, 명시적 계약을 핀으로 고정했다: background의 inlineImages 분기는 `lib/page-images.js`의 `IMAGE_CDN_REFERER_GATES` 표를 확인하고, 히트하면 세션 DNR 규칙을 등록한다(`lib/sidepanel/media-headers.js`의 `registerPageImageReferer`, 고정 ruleId 9000001, initiatorDomains는 확장 자신으로 스코프), 다운로드에 사이트 Referer를 주입하고 `finally`에서 제거한다. 상시 규칙: CDN의 Referer 동작은 게이트 표에 추가하기 전에 측정으로 검증하라. 같은 날 형제 감사가 나머지 계열을 배선했다: **juejin**은 caps 행만 필요했다(`mark_content`는 네이티브 Markdown; byteimg 서명 URL은 인증을 URL에 넣는다 — UA/Referer 게이트 없음을 측정으로 확인), **geektime**은 정확히 Zhihu와 같은 형태(`textContent` 스트리핑)라서 동일한 자급식 `htmlToArticleText` 변환기를 얻었고 두 인터셉터 바인딩에 소스-락스텝 핀이 붙었다(그림은 프로토콜-상대 `//static001.geekbang.org` URL이고 `collectMarkdownImages`가 페이지 base 기준으로 해석한다), **xueqiu**는 이제 게시물 이미지를 두 출처에서 유지한다(인라인 `<img>`는 제자리 변환 + `image_info_list[].filename` — RSSHub가 읽는 필드 — 는 `xqimg.imedao.com` URL로 append; CDN은 실제 사진으로 미검증, fail-open이 덮고, 진짜 403이 나오기 전에는 게이트 없음). **dedao는 미배선으로 남는다, 알려진 공백이지만 회귀는 아니다**: 그 `content` 필드는 원시 그대로 통과하고(HTML을 깎지도 변환하지도 않는다), 고치려면 형태를 핀으로 고정할 실제 유료 콘텐츠 샘플이 필요하다 — 눈먼 재작성 금지. 변이 검증된 최소 기준: `attach-site-images`(handle() 수준: 앵커+바이트+게이트 수명 주기, 게이트 없는 호스트는 건드리지 않음, 전부 실패해도 fail-open이고 규칙은 여전히 정리됨; 여기에 2026-10-15 사용자 「写上测试用例把底兜住」 이후 **체인 절**이 추가됐다 — 네트워크만 스텁하고 jsdom이 구동하는 실제 `activeZhihuFetch`/`extractZhihuArticle`이 실제 ATTACH_PAGE에 입력을 주며, 수동 경로의 toText 바인딩에는 소스-락스텝 핀이 붙는다. 이것이 인코딩하는 교훈: 저장 배선 테스트는 구조상 추출 결과를 스텁하므로 추출 측 능력 상실이 초록불로 통과한다 — 사이트 능력에는 네트워크만 스텁하는 체인 테스트 하나가 필요하다), `site-content-scripts`(변환기, jsdom), `lib-page-images`(게이트 표), `lib-attach-modes`(caps 집합).

## 지연-저장 첨부 계열 (2026-09-20 리팩터)

다섯 개의 지연-저장 케이스(`ATTACH_SCREENSHOT_CONFIRM` / `ATTACH_PDF_CONFIRM` / `ATTACH_OFFICE_CONFIRM` / `ATTACH_ASR_CONFIRM` / `ASR_FRESH_URLS`)가 `lib/handlers/attach-confirm-handler.js`로 그대로 옮겨졌다(`handleAttachConfirm` + `ATTACH_CONFIRM_TYPES`; `handle()`은 하나의 `has()` 검사로 라우팅한다). 이들은 한 계열이다 — 각자 사이드 패널이 시작한 지연 첨부 파이프라인을 끝내고 결과를 저장한다 — 그리고 저장 레시피(attachId 스탬프 / 엔트리 조립 / append / boundUnseenImageBytes / summarize 킥)는 `lib/handlers/attach-store.js`의 `storeAttachment()`에 한 번만 산다. 행동 핀(같은 confirm 테스트들): 스크린샷은 `summarize:false`를 넘긴다; ASR은 `summarizeText`를 넘긴다(힌트 이전의 트랜스크립트라서 VIDEO_NOTE_HINT가 임계값 경계를 기울일 수 없다); office는 ext가 falsy일 때 형식 노트를 생략한다. 다섯 개의 인라인 모드-능력 목록 + 지연 디스패치 키는 하나의 표 `lib/attach-modes.js`(`ATTACH_MODE_CAPS` + `DEFERRED_HANDOFFS`)이며, ATTACH_PAGE와 attach-orchestrator가 똑같이 읽는다; asr-pending은 의도적으로 표 행이 **아니다**(그 핸드오프는 행동적이다 — `all.asr` 설정이 필요하다). `lib/constants.js`가 공유 `VIDEO_NOTE_HINT`/`PAGE_CONTEXT_PREFIX`를 소유한다.

## PDF 그림 추출 (비전 첨부, 2026-09) — 두 가지 디버깅 이야기

wasm markdown 변환기와 pdf.js `getTextContent()`는 둘 다 텍스트 전용이다: 래스터 이미지와 벡터 다이어그램은 조용히 버려진다. 옵트인 `opts.extractFigures` 경로(`extractPdfFigures`)는 그림이 있는 페이지를 감지하고, 실제 그림 영역을 **잘라내며**(전체 페이지 렌더가 아니다), 각각을 캡션과 짝지어 `figureImages`를 `[{url, caption, page}]`로 반환한다. 감지(`classifyPageOps`, 순수 함수, 페이지당 `getOperatorList()` 한 번, 렌더링 없음): 페이지는 래스터 이미지 op가 하나라도 있거나, 벡터 페인트 op가 ≥40이면서 텍스트 op가 <40이면(다이어그램 시그니처) 그림-보유로 판정된다. 유일한 미탐 — 고텍스트 벡터 페이지(vec≥40 **그리고** text≥40, 축 레이블 때문에 텍스트가 넘어간 matplotlib 차트) — 은 그 모호한 페이지들**에서만** `getTextContent()`로 "Figure N" 캡션을 프로브해 해결한다(비용을 한정한다; 캡션이 없는 고텍스트 벡터 페이지 — 표, 괘선 의사코드 — 는 올바르게 배제되며, 순진한 vecOps-전용 게이트는 이들을 거짓으로 받아들여 예산 아래에서 진짜 그림을 밀어낼 것이다).

**선택은 밀도가 아니라 문서 순서(페이지 오름차순)다** — 이전 signal-desc 설계에서 나온 실제 버그다: 신호(이미지 op ×3 + 벡터 op)가 벡터 차트(50–200)를 래스터 그림(3–6)보다 지배하게 만들어, 빠듯한 예산이 **모든** 래스터 그림을 잘라냈다. 읽기 순서 선택은 그림 유형 전반에서 더 공평하다; 무엇이 떨어질지는 밀도가 아니라 예산이 결정한다(예측 가능하게 마지막 장의 그림들). 예산: `FIGURE_MAX_IMAGES=30`(그림 하나가 턴마다 재전송되는 ~1K 토큰 이미지다), 스캔 ≤ `FIGURE_MAX_SCAN_PAGES=200`, 페이지당 ≤ `FIGURE_MAX_PER_PAGE=2`; `Array.sort`는 Chrome 114+에서 안정적이라 선택 순서 = 출력 순서다.

**이야기 1 — ×25 페이지 밖 bbox (하나의 근본 원인, 세 개의 "별개" 버그)**: `extractFigureBboxes`는 operator list 위에서 그래픽스-상태 CTM 스택을 추적한다; 첫 구현은 **앞에서 곱했다**(pre-multiply, `args × CTM`, PDF 교과서 관례). Canvas/pdf.js operator 의미론은 **뒤에서 곱하는** 것(post-multiply, `CTM' = CTM × args`)이다: 앞곱은 스케일을 translate에 합성해 모든 bbox를 페이지 밖으로 약 25배 날려 보냈고, 그래서 모든 그림이 전체-페이지 폴백 렌더로 퇴화했다. 보이는 증상 — 중복된 동일 썸네일, "Figure 1.1" 미감지, 그림이 전체 페이지로 렌더됨 — 은 세 개의 버그처럼 보였지만 **전부** 이 하나였다. 수정: `multiplyMatrix(stack[last], args)`(표준 곱, 열-벡터 관례), 실제 operator list로 엔드-투-엔드 검증(book.pdf 13/15/22/51페이지; bbox가 페이지 안 10–15% 지점에 안착해 크롭 경로를 탔다). 추적된 bbox는 "default user space"(왼쪽 아래 원점, 회전 전 — pdf.js는 MediaBox/CropBox/`/Rotate`를 operator list에 **굽지 않는다**; 렌더 시 viewport가 적용한다)에 산다 — `getTextContent()` 항목 위치가 사는 **같은** 공간이라서 bbox와 캡션을 viewport 변환 없이 직접 매칭할 수 있다. `dedupeBoxesByName`(병합 전 + 페이지당 상한)은 XObject objId로 동일-이미지 중복을 버린다(`paintImageXObject`의 `args[0]` — 두 번 페인트, 하나의 이미지: 반복 로고/워터마크 또는 두 번 참조된 그림; 가장 큰 면적의 배치를 유지; mask/inline 변형은 이름을 갖지 않는다); 마지막의 두 번째 콘텐츠-기반 그물이 바이트-동일 JPEG를 버린다(다른 objId 아래 같은 픽셀; `toDataURL`은 결정적이다). `mergeBoxes`는 하위 패널 a/b/c 배치를 하나의 크롭으로 접는다(고정점 루프).

**이야기 2 — 거기 없던 캡션**: `findCaptions`는 각 그림을 `^(figure|fig\.?|table|图|表)\s*\d+`에 매칭되는 가장 가까운 텍스트 런과 짝짓는다. 첫 메트릭은 점-대-**중심** 거리를 쟀다 — 하지만 캡션은 페이지 여백/그림 왼쪽 가장자리에 왼쪽 정렬로 앉지, 아래 중앙에 있지 않다; book.pdf 15페이지에서 그림 왼쪽 가장자리 19u 아래의 "Figure 1.1"은 중심까지 119u로 측정되어 거부되었고, 캡션-앵커링 다리 전체가 조용히 끊겼다. 메트릭은 가장 가까운 **가장자리**까지의 점-대-**사각형** 거리이고, maxDist = 페이지 높이의 15%로 게이트된다.

렌더링: 페이지당 한 번 `FIGURE_RENDER_WIDTH=1000px`로 렌더(배율 상한 2×, 흰 배경 채움 — PDF에는 배경이 없다; 투명 페이지는 JPEG에서 검정 위 검정으로 렌더될 것이다); 페이지 면적 <2%인 bbox는 건너뛰고(장식), ≥60%이거나 크롭이 퇴화했을 때(<20px — 잘못된 bbox) 전체-페이지 렌더; 각 그림의 가장 긴 변은 `FIGURE_MAX_LONG_EDGE=1568px`로 축소된다(비전 토큰 비용은 해상도에 비례하고, 그림은 히스토리에서 매 턴 재전송되므로 상한이 세션 전체에 걸쳐 복리로 작용한다). 호출마다 새 바이트 버퍼 — pdf.js는 주어진 버퍼를 분리(detach)한다.

**저장 형태는 ATTACH_SCREENSHOT_CONFIRM을 정확히 따른다**: `## Figures` 절이 `finalText` 안에 캡션을 순서대로 나열한다; 엔트리의 `content`는 `[{type:'text'}, …{type:'image_url'}]`가 되고 이미지 블록은 그림 절과 **같은** 순서다(캡션↔이미지 짝짓기가 살아남는다); 그림이 없거나 비어 있으면 평문 문자열 형태를 유지해 히스토리가 균일하게 남는다. Hermes는 `buildRunsConversationHistory` → `input_image`로 그림을 받는다; 비전이 아닌 백엔드는 무시한다. `maybeSummarizeAttachment`는 기존 `image_url` 블록을 재작성 동안 보존한다(`[{text: condensed}, …original blocks]`) — 요약기가 캡션을 응축해 없애면 엔트리는 "응축된 본문 + 순서대로의 무라벨 이미지"로 퇴화하며, 그래도 텍스트-전용 PDF보다 나쁘지 않다.

**알려진 한계(의도된 중간 경로)**: 캡션 앵커링은 페이지 마커 **없이** 그림↔텍스트 대응을 준다 — wasm `processPdf()`는 페이지 경계가 **없는** 하나의 markdown 덩어리를 반환하고(`\n\n`은 문단 나눔과 구별할 수 없다; 2페이지 픽스처로 벤더 wasm을 프로브해 확인), 페이지별 추출(`processPdf(bytes, {pages:[i]})`)은 호출마다 PDF 전체를 다시 파싱한다(측정상 한 번 호출의 약 10배 — 확장 불가). pdf.js의 페이지별 텍스트는 저렴하고 진짜 마커+인터리브를 줄 수 있지만 wasm의 표/제목 품질을 희생한다. 번호 캡션이 없는 그림은 페이지-라벨 앵커로 폴백한다; 다단 읽기 순서는 재구성하지 않는다(단일 컬럼 y-정렬, v1과 동일).

테스트: `test/lib-pdf-extractor-figures.test.mjs`(합성 fn/text 배열 위의 순수 매트릭스; save/restore 테스트는 관례를 구별하므로 앞곱으로의 회귀가 잡힌다) + `attach-pdf-confirm`(저장 형태, 평문 문자열 정규화, 요약을 견디는 그림); 실제 렌더 경로는 브라우저가 필요하다(주입된 `opts._extractFigures` 이음새). ⚠ `FIGURE_TIMEOUT_MS=90_000`의 타이머는 `finally`에서 반드시 정리해야 한다 — 대기 중인 90초 타이머가 Node 테스트 러너를 멈춰 세운다.

## 디테일 스레드 (追问 카드): 패리티 표면과 경계

사이드-대화 카드는 완전히 자급식이지만(임포트 시 자체 `mouseup`/`scroll` 리스너) 의도적으로 builder/stream/chrome 층에서만 메인 채팅의 기계장치를 재사용한다. 렌더링은 메인 채팅의 `makeStreamRenderer`를 통과한다(2026-09-11, 사설 누적 루프를 대체): 추론 모델의 사고는 **모든** apiStyle에서 델타 스트림에 인라인으로 도착하므로(llm-client가 `<thinking>…</thinking>`으로 감싼다), 라이브 접이식 블록에 빠진 것은 UI뿐이었고, 카드는 페이스된 리빌과 스트림 중간의 깔끔한 해체를 위한 `.destroy()`를 얻는다.

**정지 버튼**: 턴 중에는 전송 버튼이 ■로 바뀐다(컴포저와 같은 교체/펄스); 클릭하면 `SUBCHAT_ABORT`를 보내고 카드를 **유지한다** — 부분 텍스트는 제자리에서 마무리되고(`subMessages`는 user/assistant 교대를 유지해 스레드가 계속될 수 있다), 텍스트가 0이면 빈 버블을 제거하고 답변되지 않은 사용자 턴을 되돌린다(fail() 의미론). 이전에는 유일한 중단 경로가 카드 닫기였고, 그것은 스레드 전체를 버렸다.

**답변 출처 명패**: `SUBCHAT_DONE`은 CHAT이 쓰는 **동일한** `providerEntryLabel` + `resolveReplyModelOrEndpoint` 쌍으로 계산한 `providerLabel`/`providerKey`를 싣는다(접미사 매핑은 provider-resolver.js에 한 번만 산다). `subchat-handler`는 `isHermes`로 분기해서는 **안 된다** — `test/subchat.test.mjs`가 그 토큰을 금지하고 `pushSubChatChunk(… SUBCHAT_DONE …)` 소스 줄을 정규식으로 고정한다(줄을 바꾸면 정규식도 락스텝으로 바꿔라). 칩은 버블의 **첫** 자식으로 앞에 붙는다, 메인 채팅과 같은 관례다.

**스크롤 격리**: `.detail-thread-messages`는 `overscroll-behavior: contain`을 설정한다 — 카드는 `#messages` 안의 중첩 스크롤러이고, 이것이 없으면 휠 입력이 두 스크롤러의 경계를 넘어 연쇄했다(사용자 보고 "스크롤 커플링": 긴 카드를 읽으면 메인 대화가 끌려가고, 카드가 메인 영역을 향한 입력을 삼켰다).

**에이전트 과정 표면화 (2026-09-11/12/13)**: subchat-handler의 세 에이전트 분기(Hermes runs / opencode / bridge)가 모두 `SUBCHAT_TOOL_PROGRESS` / `SUBCHAT_APPROVAL` / `SUBCHAT_CLARIFY`를 푸시한다; 카드는 메인 패널과 같은 버블-이전 진행 줄과 승인/명확화 카드를 렌더하며, tabId 대신 `data-sub-id`로 핀 고정된다(모든 크롬이 `turn-chrome.js` + `tool-tier.js`로 수렴 — 카드 내 복제 없음). 답장은 SUBCHAT 키의 쌍둥이 `SUBCHAT_APPROVAL_RESPOND`/`SUBCHAT_CLARIFY_RESPOND`로 중계된다; 대기 항목은 subchat-handler 자체의 reqKey 키 Map에 산다(`agentPendingKey(subId)` — 2026-10-15 스태킹, 아래 참조). finalize/stop/fail은 `clearTurnChrome(el)`을 실행한다. 思考中… Ns 대기 표시기는 전송부터 첫 이벤트까지 돈다(에이전트 프로바이더는 요청마다 새 에이전트를 만들므로, 카드는 이전에 prefill+추론 창 내내 조용했다). 턴 종료 패리티: TOOL_PROGRESS 텍스트가 누적되고 DONE이 같은 `<details class="tool-history">` 블록으로 접는다(중단은 버림; 접기는 DONE 전용), 그리고 `SUBCHAT_DONE`은 OpenAI와 Hermes-runs 두 어휘 모두로 `usage`를 실어 같은 토큰 칩을 t/s + 소요 시간과 함께 렌더한다.

**동시 승인 스태킹 (2026-10-15, qoder 필드 보고)**: 승인/명확화 대기 항목은 예전에 표면당 **단일 슬롯**이었고(`pendingApprovals.set(tabId, …)`) `showApprovalCard`는 `removeAgentCards()`로 열렸다 — 두 번째 동시 승인 이벤트가 첫 항목을 덮어썼고(그 requestId는 영원히 유실, 에이전트는 멈춘다), 옛 카드는 DOM에서 사라졌으며, 좁은 경쟁이 A 요청을 위한 답변을 B 요청의 id로 잘못 중계할 수 있었다. 브리지가 먼저 어댑터들의 승인을 직렬화했다(agent-bridge v0.9.0 — 라이브 트리거는 제거했지만 호환 층이지 치유는 아니었다); 그 다음 browsa가 근본을 고쳤다: 모든 대기 항목은 `agentPendingKey(scope)`(`<tabId|subId>::<seq>`)로 키가 붙고, APPROVAL/CLARIFY 청크는 `reqKey`를 싣고, 카드는 **쌓이며**(reqKey별 중복 제거, 마지막 카드 뒤에 삽입해 요청 순서를 보존), `APPROVAL_RESPOND`/`CLARIFY_RESPOND`는 reqKey로 라우팅하고 성공 시 삭제한다(실패하면 항목과 카드 모두 재시도 가능하게 남는다), 턴 종료/중단은 스코프별로 쓸어내며, STREAM_PEEK의 실행 중 분기는 `pendingAgentCards`를 반환해 승인 도중 다시 연 패널이 대기 카드를 다시 마운트하게 한다 — 대신 유휴-정지로만 거둬들일 수 있는 답 불가능한 턴을 남기지 않는다. 동작 기준선: approval-clarify.test.mjs(reqKey 라우팅 / 성공 시 삭제 / peek 재생 / 생성 지점 핀) + lib-detail-thread.test.mjs(두 이벤트 → 두 카드 → 각자 자기 reqKey에 응답; 변이 검증).

**입력-히스토리 회상 (2026-09-21, 사용자 지시; ADR-0006)**: 카드 입력은 **자체** ↑/↓ 회상 스코프를 가진다(`createInputHistory({storageKey:'subchatInputHistory'})`, 모듈 수준이라 모든 카드가 공유한다 — 카드별 빈 목록을 가진 새 카드에서는 ↑가 무용지물이 될 것이다), 메인 컴포저와의 분리는 **설계상**이다: 카드에서 ↑는 追问 질문만 회상하고 메인 채팅 전송은 절대 회상하지 않는다. `send()`는 `pushInputHistory(q)`를 호출한 다음 `resetHistoryNav(input)`을 호출하고 **그 후에** 입력을 지운다 — 순서가 중요하다: 리셋이 pre-nav 드래프트를 값에 되쓰므로, 순서를 뒤집으면 비운 입력이 다시 채워진다. 드래프트 영속화는 없다(이 회상 목록이 카드 기능이 만드는 유일한 chrome.storage 쓰기다; 대화 내용은 영속화되지 않는다).

**이미지 지원 (2026-09-25)**: 붙여넣은 이미지는 공유 `lib/sidepanel/image-drop.js` 파이프라인으로 수집되어 SUBCHAT의 `images` 필드로 실린다; subchat-handler는 프로바이더별로 전달한다 — LLM 스타일은 **동일한** message-builder 생성자를 통과하고(방언별 멀티모달 형태; 텍스트-전용 출력은 바이트-동일하게 유지), opencode/bridge는 `images`를 직접 받으며, **squilla는 의도적으로 버린다**(게이트웨이 계약은 붙여넣은 이미지를 browsa 측에 남긴다, 메인 채팅의 squilla 분기와 같다).

**CHAT과 의도적으로 비-병합**: `appendToHistory` 없음, subId별 에이전트 세션, 스코프된 컨텍스트(전체 히스토리가 아니라 인용 + 질문) — 그 격리가 追问의 제품 약속이지 기술 부채가 아니다; 재사용은 builder/stream/chrome 층에서만 일어난다.

**jsdom 테스트 함정**: 턴을 DONE/정지/닫기 **없이** 끝내는 테스트는 턴 포트의 20초 `SW_PING` setInterval을 누수시켜 `node --test`를 매달리게 한다 — 모든 디테일 스레드 테스트는 턴을 해체해야 한다(DONE 방출, ■ 클릭, 또는 카드 닫기).

**인용 수식의 추출과 렌더링 (2026-09-26, 사용자 보고)**: 선택 텍스트 캡처가 `sel.toString()`에서 math-copy.js의 `selectionTextWithMath(sel)`로 바뀌었다 — 수식(수식 내부에서 끌어 만든 부분 선택 포함)은 수식 전체로 스냅되어 LaTeX로 직렬화된다; 수식에 대한 `sel.toString()`은 토큰마다 개행이 붙은 MathML 조각을 반환하고, 그 망가진 텍스트가 인용 블록 표시 소스이자 **동시에** SUBCHAT 모델 컨텍스트였다. 수식을 건드리지 않으면 `toString()`과 바이트-동일하다. 인용 블록은 마운트 후 render.js의 `renderMathInPlainText(quoteEl)`를 실행한다 — 의도적으로 renderSafe가 **아니다**(전체 Markdown은 인용된 평문을 재해석할 것이다); 구분자는 자기 추출 산물만 매칭하고, 홀로 있는 `$`는 건드리지 않는다. 커널 `mathifiedSelectionFragment`는 복사 경로와 공유되며, 범위의 **클론**을 확장한다 — 옛 복사 경로는 라이브 선택을 확장해서, 수식의 절반을 복사하면 사용자의 보이는 선택이 점프했다.

## 추출 전 정리: 패스를 강화한 세 사건

`preExtractCleanup`(firecrawl의 페이지 내 "actions" 시스템에서 개념을 감사했다 — 그 구현은 전부 원격 Playwright 서비스에 살아 있어서 browsa가 처음부터 재구현했다)는 메인 추출 전에 주입되는 비동기 MAIN-world 함수이고, 3.5초 하드 예산 아래 네 단계로 동작한다: (1) 쿠키/동의 배너 닫기, (2) 접힌 "read more" 절 펼치기, (3) 스크롤해야 나타나는 블록들을 뷰포트로 차례로 통과시킨 뒤 지연 로딩 콘텐츠를 위해 맨 아래로 스크롤, (4) 가상화된 피드 항목 복원. 모든 실패 모드는 기존 추출 동작으로의 fail-open이다 — 새로운 멈춤 상태는 결코 없다.

**사건 1 — hfviewer.com (2026-09-16, "Frame with ID 0 was removed")**: 사이트의 브랜드 링크는 `<a id="brand" aria-expanded="false" href="/">`였다 — 어떤 nav/header 밖에 있어서(그래서 `inChrome` 제외에 걸리지 않았다) 위험 단어도 없었고, Step 2가 그것을 클릭해 첨부 도중 탭이 홈으로 내비게이션됐다. 라이브로 검증했다(Playwright + 실제 확장, 후보를 하나씩 클릭) — 일곱 후보 중 내비게이션하는 유일한 후보였고, 가드가 있으면 같은 첨부가 글을 반환한다. 수정: **`safeClick`은 내비게이션할 수 있는 앵커를 거부한다** — `href`가 존재하고 `#`/`javascript:`가 아닌 `<a>`는 절대 클릭되지 않는다, `interactiveSnapshot`이 이미 자기 컨트롤에 적용하는 같은 술어다. `safeClick`은 **두** 단계의 단일 길목이므로, Step 1의 수락-버튼 패스도 같은 노출을 잃는다.

**사건 2 — labuladong.online (2026-09-16, 같은 날, 세 게이트 모두 강화)**: 페이지에는 78개의 `[aria-expanded=false]` 후보가 있었다 — 76개는 header/nav 안(건너뜀)이고 크롬 밖에서 텍스트를 가진 **유일한** 후보는 사이드바의 「清除阅读历史」 버튼이었다(`<aside>`가 `inChrome`에 없었다), 그것을 클릭하자 파괴적 확인 다이얼로그가 떴고 Readability가 그 다이얼로그를 글(32자)로 점수화해, auto 캐스케이드가 124K자 전체-텍스트 벽으로 붕괴했다. 추가된 가드: `inChrome`을 `isChromeNoise`와 정렬(`aside`, `[role="complementary"]`, `[role="search"]`); `DANGER_WORDS`에 파괴적 동사 清除/清空/重置/注销/退出登录/格式化 + 단어-경계가 있는 영어를 추가(`\bclear\b`, `\breset\b`, `\berase\b`, `\bwipe\b`, `\bformat\b`, log out/sign out — 경계 덕분에 "clear"를 단순히 포함하는 라벨은 거부되지 않는다); 그리고 모든 펼치기 클릭 후 `dismissOpenDialogs()`가 보이는 `dialog[open]`/`[role=dialog]`/`[role=alertdialog]`를 닫는다 — 명시적으로 cancel 라벨이 붙은 컨트롤을 우선하고(안전 어휘로 앵커링, 맨 confirm/ok는 절대 아님), 아니면 프로그래매틱 닫기 + 합성 Escape — 그리고 패스를 **중단**하며, `return actions` 전에 스윕을 한 번 반복한다; `expandedCount`는 다이얼로그를 연 클릭에 대해 롤백되고 `dialogsDismissed` 텔레메트리 키는 0이 아닐 때만 나타난다(`feedItemsRestored`와 같은 관례). 제로-델타 탈출은 다이얼로그 열림 자체를 잡지 못한다: React 앱은 다이얼로그 텍스트를 DOM에 숨겨 미리 렌더하므로, 다이얼로그가 열려도 `textContent`는 변하지 않는다. 열린 채 남는 알려진 한계: 그 사이트는 글 섹션을 `window.scrollTo`가 절대 움직이지 못하는 내부 `overflow-y-auto h-screen` 컨테이너 안에서 지연 렌더한다 — reader는 첨부 시점에 렌더된 것만 캡처한다(Feishu-빠른-경로 계열의 문제; 내부-스크롤러 패스는 미래 작업이며, 조용히 재시도되지 않는다).

**사건 3 — antmicro.com/platforms/renode (2026-12-18, 2겹; auto 모드가 조용히 DOM-tree 출력으로 떨어짐)**: 이 페이지는 `<body>`가 전체를 `<div style="display:contents">`로 감싼 SvelteKit 앱이다. `display:contents` 요소는 박스를 만들지 않으므로 사양상 `offsetWidth`/`offsetHeight`는 0이다. `extractInPageWorld`의 숨김-마크 패스는 이 래퍼를 치수 0인 숨김 박스로 판정했고, 클론은 모든 글자를 잃었으며, Readability는 아무것도 반환하지 않았고, auto 모드는 DOM-tree 출력으로 떨어졌다. 수정: 치수 0 조항은 `display:contents`를 건너뛴다 — 그 조항만 건너뛸 뿐 서브트리 전체를 건너뛰지는 않는다. 글자를 가진 자손은 여전히 하나씩 판정되므로 이런 래퍼 아래의 숨김 텍스트는 그대로 걷어낸다(실제 함수를 실행하는 테스트로 고정; 이전 CSS-hidden 테스트는 루프를 다시 구현한 것이라 이것을 볼 수 없었다). 래퍼를 살린 뒤 reader 모드는 약 7.4K자 중 797자만 반환했다 — 2겹째: 이 사이트는 IntersectionObserver가 스크롤해 줄 때까지 폴드 아래 약 30개 블록을 `opacity:0`으로 유지하고, 숨김-마크 패스는 아직 투명한 텍스트를 옳게 걷어낸다. 그래서 3단계는 lazy-load 라운드 앞에 **리빌 스윕**을 얻었으며, 최소 300자를 문턱으로 한다: 후보는 글자를 갖고, computed `opacity:0`이며, 레이아웃 박스가 있고, 뷰포트보다 완전히 아래에 있는(폴드 위는 사용자가 이미 지나간 곳; 뷰포트와 교차하는 블록은 비활성 캐러셀 슬라이드 같은 영구 투명 오버레이; 크기 0인 박스는 접힌 아코디언·탭 패널로, 클릭으로 열리지 스크롤해서 보인다고 열리지 않는다) 가장 바깥 요소다. 각 스텝은 다음 후보를 뷰포트 안에 완전히 넣고 멈춘다 — 키가 큰 것은 아래 가장자리에 맞춰 100% 가시를 기다리는 observer라도 발화하게 한다; 그 스텝이 이미 덮는 후보는 건너뛴다 — 그리고 애니메이션 3프레임을 기다린다(프레임 1에서 페이지의 observer 작업을 큐에 넣고, 작업은 프레임 2 전에 돌고, 바뀐 클래스는 프레임 3에서 스타일이 적용된다). 프레임 단위 대기가 효과를 낸다: 고정 90 ms 슬립은 그 페이지에 필요한 20스텝 중 19스텝만 3.5초 예산에 넣었고 매번 마지막 섹션을 잃었다. **숨겨진 문서에서는 스윕하지 않는다**: 애니메이션 프레임도 IntersectionObserver 콜백도 없으면 아무것도 나타나지 않는다. 백그라운드 타이머가 약 1초에 한 번으로 제한되는 가운데 스윕은 예산 3.1초를 쓰고도 아무것도 나타내지 못했으며 lazy-load 라운드의 몫까지 빼앗았다(실제 확장, 페이지 탭을 다른 탭 뒤에 둔 상태; 가드를 넣으면 그 라운드가 먼저 돌고 attach 시작 0.9초 뒤 위치가 복원된다). 페이지네이션 walker와 인터랙션 사본은 `active:false`로 탭을 열므로 스윕하지 않는다. 실제 확장을 unpacked로 불러와 페이지 탭을 앞에 두고 4가지 설정(그대로, 스타일시트 `scroll-behavior:smooth`, 같은 것을 inline으로, 가로로 300 px 이동한 상태에서 시작)에서 검증했다: 각각 7448자이며 페이지는 발견했던 그대로 남았다.

**스크롤 억제는 `opacity`를 써야 하며, `visibility`는 절대 안 된다** (같은 사이트에서): 스크롤 단계가 실행될 때(2026-09-14 이후 신호-게이트됨 — 사용자 보고가 "첨부할 때 페이지가 스스로 동작하는 것을 지켜보는 것"이 불편하다고 했다, 그래서 스크롤-리빌/지연 로딩/가상화 신호가 없는 페이지는 아예 스크롤하지 않는다) 문서는 잠시 페인트-억제된다. 원래 억제는 **상속되는** `visibility`를 썼다 — 모든 요소의 계산된 스타일을 뒤집고, 스크롤-리빌 사이트들은 바로 그 속성에 맞춰 안무한다: 경쟁이 스크롤 후 글 서브트리를 계산된 `visibility:hidden`에 붙잡아 두어, 사용자 페이지를 비우고 **동시에** `extractInPageWorld`의 숨김-마크 패스를 눈멀게 했다(그 패스는 그러고 나서 올바르게 글을 숨김으로 처리해 reader 모드를 죽였다). `<html>`의 `opacity:0`은 어떤 자손의 계산된 스타일도 건드리지 않고 서브트리 전체를 아무것도 그리지 않게 한다; `finally`에서 8초 페이지-월드 `setTimeout` 페일세이프와 함께 복원된다; 원래 `scrollY`/`scrollX`는 항상 복원된다; 페이지가 계속 자라는 동안 최대 `MAX_ROUNDS=3`까지.

**이 단계의 모든 스크롤은 `behavior: 'instant'`를 요청하고, 이 단계는 페이지 스타일을 절대 건드리지 않는다(2026-12-18)**: CSS `scroll-behavior: smooth`에서는 매 `scrollTo`가 애니메이션하므로, 스윕의 3프레임 스텝은 뷰포트가 도착하기 전에 다음으로 넘어가고 위치 복원은 추출이 시작할 때 아직 진행 중이었다 — 위 페이지에서 실측: 블록 11개가 투명한 채로 남고 7448자 중 4978자만 얻었으며 페이지는 8374 px 아래에 놓여 있었다. `scrollTo({ behavior: 'instant' })`는 페이지 CSS가 뭐라 하든 즉시 이동한다. 첫 수정은 `<html>`에 inline으로 `scroll-behavior`를 덮어썼다가 나중에 제거했는데, 실제 브라우저에서 그렇게 하면 페이지가 스스로 거기에 둔 선언이 지워졌다(페이지 자체의 inline `smooth`가 `auto`로 떨어짐). 그래서 같은 날 교체했다. 사용자가 페이지를 가로로 스크롤해 둔 경우에도 스윕은 왼쪽 가장자리에서 돈다 — 300 px 오프셋에서는 블록 2개가 더 끝내 나타나지 않았다(옮겨진 뷰포트가 이들을 잘라 내고, 완전 가시를 기다리는 observer는 발화하지 않는다) — 그리고 복원은 두 축을 모두 되돌린다; 옛 복원은 항상 가로 위치를 0으로 만들었다.

하우스키핑 판결: 이 패스는 사용자 대상 설정 없이 **무조건** 실행된다(짧게 존재했던 `autoCleanBeforeExtract` 토글은 명시적 사용자 요청으로 제거되었다 — 아무도 요청하지 않은 스위치 대신 기본값을 하드코딩하라); `runGenericExtraction` 안에서만 실행된다(YouTube/Bilibili/XHS의 사이트 빠른 경로, PDF/스크린샷/선택 텍스트는 모두 `extractActiveTab`에서 여기에 도달하기 전에 조기 반환한다); 그리고 `loadSiblingFn` 헬퍼-추출 정규식은 `async function` 선언을 받아들여야 한다 — 원래 `function NAME(…)` 패턴은 키워드를 빠뜨렸고, 그러면 `preExtractCleanup`의 await-사용 본문이 테스트 런타임에 SyntaxError가 되었을 것이다(`(?:async\s+)?function` — 하위 호환, 미래의 모든 비동기 MAIN-world 주입에 이롭다).

## 2026-10-17 전 저장소 최적화 스윕

전체 감사 패스(패널 UI, background/storage, 렌더링, content script, 테스트/빌드/의존성)가 구조적 수정 묶음을 착륙시켰다. 미래의 기여자가 조용히 되돌려서는 안 되는 결정들:

**CHAT 핸들러의 턴별 상태 소유권.** 두 번째 턴이 같은 `tabId`로 `handleChat`에 도달할 수 있다(패널의 실행 중 게이트가 `await` 앞에 있어서 이중 전송이 빠져나갈 수 있다; 재생/재할당된 턴이 다른 경로다). 두 턴은 같은 탭별 슬롯(`chatControllers`, `streamState`, `idleTimerResetters`, `activeRunIds`)에 쓴다. 옛 `finally`는 이들을 무조건 삭제했고, 그래서 **첫** 턴의 정리가 **더 새로운** 턴의 취소 핸들(Esc가 더 이상 그것을 중단하지 못했다), 유휴 리셋터(긴 도구 호출이 5분에 죽었다), 누적 텍스트(재개 시 빈 버블이 보였다)를 파괴했다. `initStreamState`는 이제 상태 레코드를 반환하고 모든 정리 지점이 `ownsStream()` / `ownsController()`로 게이트된다; Hermes 실행은 공유 슬롯을 신뢰하는 대신 이 턴 자신의 `ownRunRecord`를 유지한다. 두 개의 실제 동시 턴을 구동하는 `test/chat-turn-ownership.test.mjs`가 핀으로 고정한다.

**공유 SSE 골격의 리더 수명 주기.** `openSseStream`의 읽기 루프는 `try/finally`로 감싸이고 `reader.cancel()`을 호출한다. 치명적 프로바이더 이벤트(`run.failed` / `response.failed` / `error`)는 `parseEvent` 안에서, 즉 루프가 읽기 사이에 멈춰 있는 동안 던져진다 — 래퍼 이전에는 HTTP 본문이 열린 채 남았고(서버가 계속 생성하고 과금할 수 있었다) 리더가 서비스 워커가 재활용될 때까지 떠돌았다.

**하나의 line-SSE 전송.** bridge-client의 `POST /turns` 스트림과 opencode-client의 `/event` 스트림은 각자 같은 루프를 손으로 만들었다(호출자의 중단 프로미스와 `reader.read()`를 경쟁시키고, 증분 디코드하고, `\n`으로 나누고, 꼬리 `\r`을 벗기고, 각 줄을 디스패치). `lib/sse-reader.js`의 `readSseLines`가 그 전송을 소유한다; 클라이언트별로 다른 것은 이벤트 어휘뿐이다. llm-client의 `sseEventName()`도 마찬가지로 chat / responses / anthropic 파서 전역에서 `event:` 줄의 단일 추출기다.

**MAIN-world content script는 하나의 릴레이를 공유한다.** 열 개의 사이트 인터셉터가 바이트-동일한 `relayToHost`를 들고 있었다 — 와이어 형태 변경 하나를 열 번 반복해야 했다, v0.19.1 MAIN-world 마이그레이션 동안 이미 이 채널을 한 번 죽인 표류 계열이다. 이제 `lib/content-scripts/site-common.js`가 그것을 소유하고 manifest가 모든 사이트 엔트리에 **먼저** 주입한다; 순서는 `site-content-scripts.test.mjs`가 단언한다(누락/순서 어긋난 엔트리는 모든 인터셉터가 첫 푸시에서 던지게 만들 것이다).

**저장소: 세션-저장소 스캔용 인덱스와 더 작은 검색 다이제스트.** 에이전트-신원 부팅은 `chrome.storage.session.get(null)`을 썼는데, 이것은 같은 저장소를 공유하는 사이트-캐시 항목과 영속 실행 중 턴 레코드(탭당 ≤512KB 꼬리)까지 역직렬화했다. 이제 `browsa.agentSessionKeys` 인덱스가 그 스캔을 한정한다; 전체 읽기는 일회성 레거시 마이그레이션으로만 살아남는다. 별도로, 저장된 세션마다의 `textDigest` 상한이 100K → 16K로 떨어졌다: 100K에서는 50세션 전체 인덱스가 ~5M 문자에 달했고 모든 append/pin/rename이 인덱스 전체를 다시 썼다, 분할-키 레이아웃의 이득을 갉아먹으면서.

**사이트-캐시 선택은 호스트 인지적이다.** 항목은 `tabId`만으로 키가 붙고 모든 사이트의 푸시가 같은 탭에 착륙하므로, "레지스트리 첫 히트 승리"는 탭 내 내비게이션 후 낡은 YouTube 항목이 살아 있는 Zhihu 항목을 가리는 것을 허용했다 — 그러면 합성기의 호스트 가드가 그것을 거부하고 첨부는 조용히 액티브 fetch로 퇴화했다. `getSiteCache(tabId, url)`가 현재 호스트와 일치하는 소스를 고르고 그 탭의 불일치 항목을 낡은 것으로 버린다.

**origin 대화가 삭제된 백그라운드 턴.** 라우팅 규칙은 "턴이 **시작된** 대화에 쓴다"이다. 그 대화가 더 이상 존재하지 않을 때, 옛 폴백은 LIVE 히스토리에 덧붙였다 — 답장을 사용자가 전환한 **어느** 대화에든 쓰는 것, 정확히 라우팅이 방지하려고 존재하는 교차-세션 누수다 — 반면 그냥 버리는 것은 상시 never-silently-drop-a-turn 규칙과 모순된다. `storage.rescueOrphanedTurn(originId, entry)`가 origin을 원래 id로 재생성한다(드로어에 "Recovered turn (…)"로 나열된다), 그래서 텍스트는 살아남고 화면에 나타날 수는 없다.

**`:has()` 없이 버블 넓히기.** 여섯 렌더러는 어시스턴트 버블이 확정된 폭을 가져야 한다(오직 펜스뿐인 답장은 그렇지 않으면 퍼센트-크기 뷰어를 가느다란 조각으로 붕괴시킨다). 이것은 예전에 여섯 개의 `.msg.assistant:has(.xxx)` 규칙이었다; 스트리밍은 매 프레임 버블을 변이시키고, 각 변이는 브라우저가 조상에서 그 규칙들을 다시 매칭하게 만들었다. 이제 렌더러가 펜스를 자기 래퍼로 교체할 때 버블에 `.has-live-diagram`을 찍는다(`markBubbleWide`); `render-contract-lockstep`이 여섯 호출 지점을 모두 단언하고 `:has()`로의 회귀를 금지한다.

**빌드, 패키징, 노출.** 모든 벤더 소스는 `devDependencies`에 선언되고 이제 소스가 빠지면 빌드가 **실패**한다(조용히 건너뛰면 CSP 패치가 그 버전과 맞지 않을 수 있는 낡은 번들이 남았다). `build/entries/marked-entry.mjs`는 marked 16의 이름 있는 익스포트를 호출 가능한 기본값 위에 다시 붙여, 렌더러와 그 테스트가 의존하는 `import marked from …` 계약을 보존한다. `package.mjs`는 개발 자료를 세 개의 스토어 패키지에 조용히 쓸어 담던 거부 목록 대신 **허용 목록**(manifest 참조 + 고정 런타임 루트)을 열거한다; 독립 검증기가 아티팩트를 다시 확인한다. Pages 배포는 `*.md`(내부 전략 노트가 공개 인덱싱되고 있었다)와 참조되지 않는 프로모 마스터를 제외한다. `web_accessible_resources`는 아이콘과 로케일 사전으로 줄었다 — Readability/Turndown은 서비스 워커가 fetch해 파일로 주입하며, 페이지가 파일 URL로 로드하는 일은 결코 없다. `connect-src`의 `ws://`는 루프백(OpenSquilla 게이트웨이 기본값)으로 좁혀지고 `wss://*`는 원격 게이트웨이를 위해 유지된다.

**Reader 모드 라이브러리 주입은 더 이상 eval하지 않는다.** `ensureReadabilityInjected`는 주입된 함수 안에서 `fetch` + 간접 `eval`을 썼고, 이것은 **페이지**의 `script-src`를 따른다; `unsafe-eval`이 없는 사이트(GitHub 등)에서는 던졌고 reader/auto 모드가 조용히 DOM-트리 덤프로 퇴화했다. 이제 벤더 번들을 `chrome.scripting.executeScript({ files })`로 주입하며, 페이지 CSP가 이것을 지배하지 않는다(소스 핀이 eval을 배제한다).

---

> 원본 출처: AGENTS.md "Message flow", "Port lifecycle", "MV3 service worker gotchas", "Background streams across session switches" 절; CONTEXT.md 용어집.
> 권위판: [Architecture(영어)](Architecture) / [Architecture-zh(중국어)](Architecture-zh) — AI 초벌 번역 스냅숏, 동기화 2026-10-17(누락 8개 절 번역 추가). 2026-12-19 재동기화: 추출 전 정리 절(세 번째 사건, 스크롤-리빌 스윕).
