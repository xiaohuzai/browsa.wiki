# アーキテクチャ

[English](Architecture) | [中文](Architecture-zh) | **日本語** | [한국어](Architecture-ko) | [Español](Architecture-es) | [Português](Architecture-pt) | [Русский](Architecture-ru)

browsa はサイドパネル型チャット UI を持つ Chrome MV3 拡張。**拡張のソースにはビルド工程がない** — すべての JS ファイルを Chrome が直接読み込む。唯一のビルド（`build/build.mjs`）はベンダーライブラリを esbuild でバンドルするもの。

## 1 つのメッセージの旅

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

- `background.js` が `chrome.runtime.onMessage` の**唯一の**ルータ。1 つの `handle()` switch が、テストが import する単一の export ディスパッチャとして残っており、最大級の case 本体は `lib/handlers/` に置かれている（chat / subchat / session / attach ファミリ / mermaid-repair / provider-resolver / approval-relay / agent-stream-session / prompt-assembly / site-cache-store …）。
- ストリーム状態（`streamPorts` / `streamState` / `chatControllers` / 承認待ち Map など）は `lib/state.js` に 1 回だけ定義され、`background.js` が再 export する — `../background.js` から import するテストは同じ Map インスタンスを受け取る。

## ポートのライフサイクル: 恒久 vs ターン毎（意図的に異なる）

- **`browsa-nav` は長寿命**: パネルの init 時に 1 回接続し、SW 再起動の後は `connectNavPort()` パターンで再接続する（1 秒バックオフ。新しいポートオブジェクトには **onMessage リスナーをすべて付け直す必要がある**）。意味するところは「パネルが監視しているタブ」 — `NAV_FOLLOW` で新しい tabId の下に再登録するのがまさにそのセマンティクス。
- **`browsa-chat` / `browsa-subchat` はターン毎／送信毎に新規オープン**: 1 ターン = 1 ポート。SW のスリープに起因する切断に自己修復は不要 — 次の送信が新しいポートを開ける。意図的: ターンのライフサイクルが次のターンへ漏出しない。

## レスポンスエンベロープ（過去のバグファミリ — どの層を読んでいるか確認すること）

- ほとんどのハンドラ: 成功 `{ ok: true, data }` / 送出されたエラー `{ ok: false, error, code, hint }`。
- 一部（`APPROVAL_RESPOND` / `CLARIFY_RESPOND` など）はリレー失敗を内部で捕捉し、`data` の内側に**内層の** `{ ok, ... }` を返す。
- 決めつける前に実際の case を読む。エンベロープの読み違えは、2026-08 の全リポジトリ sweep で見つかった現実のバグファミリそのもの（例: `LOAD_SESSION` はミス時に **-1** を返す — 0 は合法的な空セッション。真の成功フラグは内層の `res.data.ok`）。

## セッション切替をまたぐバックグラウンドストリーム（2026-09-24）

会話の切替は、実行中のターンをもうキャンセルしない。ルーティング規則は 1 行で: **パネルがストリームを見ている間、ターンは LIVE 履歴に書き込み（`bg === false`）、バックグラウンドに回った時点で ORIGIN セッションのスナップショットに書き込む。** 書き手は `persistTurnEntry` の 1 か所だけ。`bg` を変更するメッセージは、`REASSIGN_STREAM_SESSION`（切替時の自動保存）と `STREAM_PEEK`（切替戻り時の再アタッチ）の 2 つだけ。ストリーム済みテキストのある中断ターンは `{ interrupted: true }` として origin に救済される（Esc / アイドルタイムアウト / ネットワーク断）。明示的な履歴破棄は `salvage: false` を使う。

## SW 死からの救済: 永続化された実行中ターン記録（2026-10-13）

キープアライブアラーム（30 秒周期 vs Chrome の 30 秒アイドル kill）はベストエフォートにすぎない — SW はストリーム中でも死に得る（メモリ圧迫、拡張のリロード）。そうなるとすべての Map が一緒に消える: 何も永続化されず、エラーもなく、開き直したパネルの `STREAM_PEEK` は「実行中ではない」と答える。実際のフィールド損失（OpenSquilla のターン、2026-10-13）が永続ミラーを生んだ: `initStreamState` が `chrome.storage.session` レコード（インデックスキー `browsa.inflightTurns` + タブ毎の `browsa.inflightTurn.<tabId>`）を seed し、delta はデバウンス付きでそこへ flush され（1 秒、acc の末尾は 512KB でキャップ）、すべての終端パスがそれを削除する。次の SW 起床時に `salvageDurableTurns()`（モジュール評価時に起動、memoize 済み。`STREAM_PEEK` は「実行中ではない」と答える前に同じ promise を await する）が、部分テキストを**同じ** origin/bg ルーティング（`persistTurnEntry` の `fromDurable` — これがないとバックグラウンド化したターンの救済が LIVE 履歴へ漏れる）で `{ interrupted: true }` エントリとして追記し、peek は `recovered: true` を**タブ毎に 1 回だけ読む**形で返すので、パネルはちょうど 1 回だけ再描画される。パネルがすでに消えたターンで本物の（中断ではない）エラーが起きた場合は ERROR をトゥームストーンし、streamState をクリアする — 以前は状態がゾンビとして残り、開き直すと死んだストリームを再開して永遠のスピナーになっていた。救済は非空のときだけ（最初の delta 前の死には救済するものが何もない — ユーザーターンはすでに履歴にある）。

完了ウィンドウの競合（2026-10-14 のフィールド報告）は救済の兄弟問題: ターンはパネル再構築のウィンドウ内で**完了**し得る — DONE は `renderHistory` の init 時の履歴読み込みの後にストレージへ着地し、`STREAM_PEEK` は `clearStreamState` の後に答える — そのため返信は永続化されているのに、どちらの経路にも拾われない。修正は同じトゥームストーンに乗る: PEEK の非実行中分岐が `terminalTombstones` を**非消費的に**チェックし（`peekTerminalTombstone`。他の場所の take-once セマンティクスは不変）、`{ inFlight: false, justFinished: true }` と答えて、`recovered` と同じ経路でパネルをちょうど 1 回再描画する。

## MV3 service worker の注意点（SW 側コードを書く前に読むこと）

- SW は約 30 秒のアイドルでスリープする。**モジュールレベルの Map は再起動のたびにリセットされる** — 恒久的な状態をそこに置かないこと。
- SW 内の `setTimeout` は、メッセージ処理が返った後は信頼できない — `chrome.alarms` か `chrome.storage.session` を使う。
- **オンデマンドのリスナー登録**がハウススタイル: `chrome.webNavigation` の 3 リスナーは navPort が存在する間だけ登録され、`tabs.onRemoved` は必要時に登録され、ストリーム GC アラームは `streamState` が空でない間だけ存在する — さもないとすべてのナビゲーション／タブクローズが、何もしないだけのために SW をコールドスタートさせる（644KB のモジュールパース）。
- `chrome.storage.session` は、ブラウザセッション内なら SW 再起動をまたいで生き残る（サイトキャッシュ復元、保留中の SELECTION_ACTION …）。

## タブ切替

`chrome.tabs.onActivated` は **DOM に触れてはならない** — Chrome はタブ切替をまたいでサイドパネルのドキュメントを生かし続ける。`currentTabId` とページメタテキストを更新し、`NAV_FOLLOW` を送る。ストリームの中断はストリーム自身のタブ（`streamTabIdOf()`）に向ける。パネルの現在タブに向けてはならない。

## モジュールマップ

| パス | 責務 |
|---|---|
| `background.js` | SW。`handle()` ディスパッチ + インラインの小さな case（ATTACH_PAGE …） |
| `lib/handlers/*` | 大きい case 本体: chat / subchat / session / attach-* / approval-relay / provider-resolver / stream-dispatch / agent-stream-session / site-cache-store / attach-store / attach-modes |
| `lib/state.js` | ストリーム状態 Map + pushChunk プロトコル + 終端トゥームストーン |
| `lib/llm-client.js` | ワイヤプロトコル層: 1 つの `openSseStream()` 骨格の上に 4 ストリーム |
| `lib/message-builder.js` | プロバイダ毎のリクエスト形状 + `ageStaleAttachments` |
| `lib/agent-turn.js` / `lib/image-budget.js` | 共有エージェントターン層（テキスト／画像のバジェット／バックフィル） |
| `lib/prompt-assembly.js` | `CAPABILITY_HINTS_ENTRIES` — 描画契約テキストの唯一のソース |
| `lib/storage.js` | chrome.storage.local ラッパ。グローバル履歴 + 分割セッションキー |
| `lib/sidepanel/*` | UI 側 26 モジュール（描画パイプライン、セッションドロワー、ディテールスレッド、タイムライン …） |
| `lib/content-scripts/*` | MAIN ワールドのサイトインターセプタ + ISOLATED 選択ツールバー。サイト毎の知識は `SITES.md` |
| `lib/page-extractor.js` … | 添付・抽出層（reader/dom/full/auto カスケード + サイト高速パス + PDF/Office/ASR ハンドオフ） |

## 2026-10-11 サイトバイト画像インシデント（配線監査の手法）

ユーザー報告: 「小红书图文笔记只有文字」（小红书の画像付きノートなのに文字しかない）。MAIN ワールドのフェッチャは v0.20 からノート／ツイート／ギャラリーのバイトを収集していたが、**送信側**が死んでいた: `buildMessages` の v0.20 時代の `pageContext`/`withImage` vision 分岐は、v0.21.0 がリクエスト組み立てを履歴再構築へ移した時点で呼び出し元を失い（すべての呼び出し箇所が `pageContext: null` を渡していた）、今回の修正でパラメータごと物理削除された — 取得したバイトはそれ以来ずっと、保存時点で黙って捨てられていた。PR #223 は**抽出側**（XHR 高速パス + EdgeEver のシーンランキング）を作り直したが送信側を再配線せず、一方 README はすでに「小红书笔记连配图一起附加」と謳っていた。

修正は attach エントリに乗る: ATTACH_PAGE の末尾で `ctx.imageBase64List` が（`siteImageBytes` 経由で）`interleaveImageParts` によりエントリのマルチモーダル content へ変換される — `[text, ...image_url]` のアンカーなし形状（合成テキストは件数行だけを持ち、`[图N]` アンカーは持たない）。同日、さらに 3 つの穴が塞がれた: `synthesizeTwitterResult`/`synthesizeRedditResult` は画像行のためにバイトを数えていたが結果に載せていなかった（現在は `extra.imageBase64List`）。XHS の XHR 高速パスは `meta`/`mode` を付けずに返していたため、保存時に `buildPageContextText` が `meta.url` でクラッシュしていた — インターセプタがヒットした XHS attach はすべてハードエラーになっていた一方、ユーザーは知らずに遅い INITIAL_STATE ポーリング経路で処理されていた（高速パスは現在、共有結果シェルから `fromXhr.meta`/`fromXhr.mode` を刻印する）。さらに追跡フィールドテスト（15 枚のノート → browsa は 5 枚と説明）が**フェッチ側**のキャップを露呈した — キャップは現在**バジェットベース**（候補 ≤18 = XHS の 1 ノートあたり最大数、`SITE_IMAGES_BUDGET_CHARS` 4.5M、SW 側の純粋関数 `capFetchedImages` が権威）で、MAIN ワールドのフェッチャは最初のバジェット超過で停止する。エージェントターンも合わせて引き上げられた（`AGENT_TURN_MAX_IMAGES` 8→18、バジェット 3M→4.5M）。agent-bridge 0.8.0 の 16MB body に合わせたサイズで — **順序が重要: 先に bridge を緩和（npm 0.8.0）、次に browsa** — 古い bridge はドキュメントではなく実行時に `bridgeStream` の 1 回限りの 400 リトライで処理する（最初の 8 枚 + モデル向けの不足注記）。下流では squilla のゲートウェイが独自の契約を保つ（upstream 0.5.6 時点で添付 ≤16 / ≤5MB — browsa の 10 は統合期の古いミラーで、2026-10-16 に再整合。data: URL のみ。落ちた画像はモデル向け注記として表面化し、決して黙って消えない）。記事図（`lib/page-images.js`）も同じ定数を共有する — 1 つのエントリ形状に 2 つのキャップ体制を置く理由はなかった。

同日、このインシデントクラスに対するリポジトリ全体監査を実施（ユーザー: 「别的功能会不会也这样改坏」）: (1) メッセージチャネルグラフ — SW + パネル + content scripts をまたぐすべての `type:` リテラルと受信側の突き合わせ: クリーン、死んだチャネルなし（`NAV_HELLO_ACK` はパネルが決して読まない fire-and-forget の ack で無害）。(2) ctx フィールドグラフ — 生きた配線の見落としが 1 件（selection-markdown が消費者ゼロの `ctx.selectedFormat` を刻印していた。`ctx.format` に修正し、`test/attach-selection-markdown.test.mjs` で固定）プラス無害な書き込み専用メタデータフィールド 3 つはそのまま残した。(3) `GET_XHS_NOTE` は 2026-10-01 以降本番の送信元を持たないが、削除は試みられたものの**差し戻された** — これは background-handler.test.mjs のセキュリティ pin が依存するテストシームである（tabId はクライアント供給の `msg.tabId` ではなく `sender.tab.id` に由来する）。その役割を記したコメントが付いている。残留（実機未検証）: xhscdn に対するページ内 `fetch(url, {mode:'cors'})` は CDN が ACAO を返すことを前提にしている。CORS が厳格化した場合、次のレバーは SW 側 fetch（host_permissions が CORS を迂回）+ `media-headers.js` の DNR レシピ。診断は SW コンソールの `N site images` カウントとページコンソールの `browsa[xhs]: fetched N/M` 行で行う。

## 2026-10-16 ツイート syndication フォールバック（「抽出失敗」の定義）

ユーザー報告: `x.com/.../status/…` を attach すると Jina Reader の出力が返ってきた — Log in/Sign up のノイズだらけのログインウォールで、画像はすべて欠落。根本原因: ページ内 X 抽出（`activeXFetch` は `window.__INITIAL_STATE__` と `data-testid` DOM を読むが、X はその両方を積極的に壊す）が空の結果を返し、auto モードの「200 文字未満 = 抽出失敗」ヒューリスティックが黙って r.jina.ai へフォールスルーしていた — X がログインウォールを返す匿名のサーバーサイドフェッチャである。ログインしても助からない: ページ内経路は認証済み API ではなくページ内部構造を消費する。2 つの修正が同時に着地した:

- **ツイート URL にはログイン不要の権威ソースを用意**: `tryXActiveFallback` の空パスは現在 `cdn.syndication.twimg.com/tweet-result` を呼ぶ — X 自身の埋め込みデータソースである（ログイン不要、Cookie 不要、DOM レンダリング不要: 全文、著者、カウント、`mediaDetails` の原画像 URL。トークンは react-tweet の公開式で、テストではリテラルとして固定。`display_text_range` がモデルに開けない末尾の t.co リンクを削る。写真は SW 側でダウンロードされ `imageBase64List` に乗る）。ツイート URL で明示的に jina モードを指定した場合もサイト経路を先に実行する — r.jina.ai がツイートを返してよいことは決してない。このエンドポイントに可視の返信は含まれない。返信はページ内経路が担当する。
- **「抽出失敗」に実質的な定義を与えた**: page-extractor の純粋関数 `autoJinaFallbackWarranted` が、素朴な長さチェックを 2 層に置き換える — 絶対フロア（<200 文字。従来の救済はすべて維持）に加え、相対的不足（ページ自身の `body.innerText` が 2000 超で、抽出結果がその 20% 未満 — ペイウォール／JS 依存ページは以前より多く救済され、本当に短いページはもう誤発動しない）。そしてサイト合成の結果（`siteSynthesized`、`makeSynthResult` のチョークポイントで刻印）は決してフォールバックしない — 短いツイートは本質的に短いのだ。プローブが利用不可 → 相対層は不活性、fail-open。

同日の整合: browsa の squilla 添付キャップを upstream 0.5.6 のゲートウェイ契約に合わせて 10→16（ローカルチェックアウトを latest main へ fast-forward して確認）。挙動のフロアは 5 通りに変異検証済み（フォールバックを外す／先取りを外す／トークン式を壊す／サイトゲートを外す／不足層を外す — それぞれが自分のテストだけを赤にする）: `attach-site-images` の「X syndication 兜底」節 + `lib-page-extractor` の真理値表 + `site-synthesizers` のマッパーケース。裁定は AGENTS.md「X/Twitter syndication fallback」。

手法の教訓（ユーザーが命じた配線テストのフロア、2026-10-11）: **層の境界をまたいでデータを動かすリファクタの後は、ユニットスイートだけでなく形状ロックステップの配線テストを再実行すること** — 保存側の半分は実際の `handle()` を通す `test/attach-site-images.test.mjs` が、配線側の半分は `chat-rebuild-channels` の「Channel 0」が固定する（保存形状のエントリがすべてのプロトコルでピクセルを表面化しなければならない）。バイト随行は `site-synthesizers.test.mjs`。両半分は文書化されたエントリ形状で出会うので、どちらかがドリフトするリファクタは赤くなる。

**姉妹リグレッション、テキスト側（2026-10-15、ユーザー報告「知乎专栏图片 attach 不上去」）**: #223 の知乎全文フォールバックは逆の失敗形だった — 抽出は成功するが content HTML が素朴な `textContent` 剥ぎ取りを通るため、content script の時点で画像 URL が死に、合成モード `zhihu`（`ATTACH_MODE_CAPS` に行がない）には図のチャネルがまったく無かった。修正は知乎をバイトリストではなく記事図パイプラインに合流させる: `zhihu-content-script.js` の `htmlToArticleText` が API HTML を文書順に走査して `![alt](url)` を出力し（data-actualsrc/data-original を 80px の `src` 変種より優先、各図の `<noscript>` 双子はスキップ、Markdown を壊す alt 文字はサニタイズ）、`ATTACH_MODE_CAPS.zhihu = { inlineImages: true }` が reader/auto と同じ `inlinePageImages` ダウンロード経路に供給する。新たなひねり: **zhimg.com はブラウザに見えないか知乎の Referer を持たないリクエストを拒否する** — 同一 IP の真理値表、2026-10-15: curl UA × none 403、curl UA × zhihu Referer 200、browser UA × none 200。実際の拡張 SW fetch は**今日は**ブラウザらしさだけで通るが、そのヒューリスティックが厳格化すると黙って fail-open に劣化するため、明示的な契約を固定する: background の inlineImages 分岐は `lib/page-images.js` の `IMAGE_CDN_REFERER_GATES` テーブルを参照し、ヒット時にはセッション DNR ルール（`lib/sidepanel/media-headers.js` の `registerPageImageReferer`、固定 ruleId 9000001、initiatorDomains は拡張自身にスコープ）を登録してダウンロードにサイト Referer を注入し、`finally` で削除する。恒久ルール: CDN をゲートテーブルに追加する前に、その Referer 挙動を実測で確認すること。同日の姉妹監査でファミリの残りも配線された: **juejin** は caps 行だけで足りた（`mark_content` はネイティブ Markdown、byteimg の署名 URL は認証を URL に持つ — UA/Referer ゲートは実測でなし）。**geektime** はまさに知乎と同じ形（`textContent` 剥ぎ取り）で、同じ自己完結型 `htmlToArticleText` コンバータと、両インターセプタバインディングに対するソースロックステップ pin を得た（図はプロトコル相対の `//static001.geekbang.org` URL で、`collectMarkdownImages` がページベースに対して解決する）。**xueqiu** は投稿画像を 2 つのソースから保持する（インライン `<img>` のその場変換 + RSSHub が読むフィールド `image_info_list[].filename` を `xqimg.imedao.com` URL として追記。CDN は実画像に対して未検証、fail-open がカバーし、実際の 403 が出るまでゲートなし）。**dedao は未配線のまま — 既知のギャップでありリグレッションではない**: `content` フィールドは生のまま通過する（HTML を剥ぎも変換もしない）ため、修正には形状を固定できる実際の有料コンテンツサンプルが必要 — 闇雲に書き換えないこと。変異検証済みのフロア: `attach-site-images`（handle() レベル: アンカー + バイト + ゲートのライフサイクル、非ゲートホストは不変、全失敗時はルールを掃除したまま fail-open。さらにユーザーの 2026-10-15 「写上测试用例把底兜住」を受けて**チェーン節** — ネットワークだけを stub した jsdom 駆動の本物 `activeZhihuFetch`/`extractZhihuArticle` が本物の ATTACH_PAGE に供給され、パッシブ経路の toText バインディングにソースロックステップ pin。これが符号化する教訓: 保存配線テストは構造上抽出結果を stub するので、抽出側の能力喪失はそのまま緑で通り抜ける — サイト能力にはネットワーク stub のみのチェーンテストが 1 本必要）、`site-content-scripts`（コンバータ、jsdom）、`lib-page-images`（ゲートテーブル）、`lib-attach-modes`（caps セット）。

## 遅延ストレージ型 attach ファミリ（2026-09-20 リファクタ）

5 つの遅延ストレージ case（`ATTACH_SCREENSHOT_CONFIRM` / `ATTACH_PDF_CONFIRM` / `ATTACH_OFFICE_CONFIRM` / `ATTACH_ASR_CONFIRM` / `ASR_FRESH_URLS`）はそのまま `lib/handlers/attach-confirm-handler.js` へ移った（`handleAttachConfirm` + `ATTACH_CONFIRM_TYPES`。`handle()` は 1 つの `has()` チェックでルーティングする）。これらは 1 つのファミリである — それぞれがサイドパネルが開始した遅延 attach パイプラインを完了して結果を保存する — そして保存レシピ（attachId 刻印／エントリ組み立て／append／boundUnseenImageBytes／要約キック）は `lib/handlers/attach-store.js` の `storeAttachment()` に 1 回だけ存在する。挙動 pin（同じ confirm テスト）: screenshot は `summarize:false`、ASR は `summarizeText`（ヒント前のトランスクリプト。VIDEO_NOTE_HINT がしきい値の端を押し動かせないように）、office は ext が falsy のとき形式注記を省く。5 つのインライン mode-capability リスト + 遅延ディスパッチキーは 1 つのテーブル `lib/attach-modes.js`（`ATTACH_MODE_CAPS` + `DEFERRED_HANDOFFS`）になり、ATTACH_PAGE と attach-orchestrator の双方が読む。asr-pending は意図的にテーブル行に**しない**（そのハンドオフは挙動的で、`all.asr` 設定を必要とする）。共有の `VIDEO_NOTE_HINT`/`PAGE_CONTEXT_PREFIX` は `lib/constants.js` が所有する。

## PDF 図版抽出（vision attach、2026-09） — 2 つのデバッグ物語

wasm Markdown コンバータも pdf.js の `getTextContent()` もテキスト専用である: ラスタ画像とベクター図は黙って捨てられる。オプトインの `opts.extractFigures` 経路（`extractPdfFigures`）は図を含むページを検出し、実際の図領域を**クロップ**し（ページ全体のレンダリングではない）、各図をキャプションと対にし、`figureImages` を `[{url, caption, page}]` として返す。検出（`classifyPageOps`、純粋関数、ページ毎に 1 回の `getOperatorList()`、レンダリングなし）: ページがラスタ画像 op を 1 つでも持つ、**または**ベクター描画 op が 40 以上かつテキスト op が 40 未満（図のシグネチャ）なら図ありと判定する。唯一の見逃し — テキストの多いベクターページ（vec≥40 かつ text≥40。軸ラベルがテキストを押し上げた matplotlib チャートなど）— は、そうした曖昧なページ**だけ**で `getTextContent()` に「Figure N」キャプションを探ることで解決する（コストを限定するため。キャプションのない高テキストベクターページ — 表や罫線付き疑似コード — は正しく除外される。素朴な vecOps のみのゲートはそれらを誤って受け入れ、バジェット下で本物の図を押し出してしまう）。

**選択は密度順ではなく文書順（ページ昇順）** — 以前の signal 降順設計による実際のバグ: signal（image op ×3 + vector op）ではベクターチャート（50〜200）がラスタ図（3〜6）を圧倒し、厳しいバジェットが**すべての**ラスタ図を切っていた。読書順の選択は図の種類をまたいで公平である。何が落ちるかを決めるのは密度ではなくバジェットだ（予測どおり、終盤章の図が落ちる）。バジェット: `FIGURE_MAX_IMAGES=30`（各図は毎ターン再送される約 1K トークンの画像）、スキャン ≤ `FIGURE_MAX_SCAN_PAGES=200`、ページあたり ≤ `FIGURE_MAX_PER_PAGE=2`。Chrome 114+ では `Array.sort` が安定なので、選択順 = 出力順になる。

**物語 1 — ページ外へ ×25 ずれる bbox（1 つの根本原因、3 つの「別々」のバグ）**: `extractFigureBboxes` は operator リスト上でグラフィックス状態の CTM スタックを追跡する。最初の実装は**前置**乗算（`args × CTM`、PDF 教科書の慣習）だった。Canvas/pdf.js の operator セマンティクスは**後置**乗算（`CTM' = CTM × args`）である: 前置するとスケールが translate に合成され、すべての bbox がページ外へ約 25 倍ずれ、全図がページ全体のフォールバックレンダリングに退化した。目に見えた症状 — 同一サムネイルの重複、「Figure 1.1」が検出されない、図がページ全体でレンダリングされる — は 3 つのバグに見えたが、**すべて**これ 1 つだった。修正: `multiplyMatrix(stack[last], args)`（標準的な積、列ベクトル規約）。実際の operator リスト（book.pdf の 13/15/22/51 ページ。bbox はページ内 10〜15% に着地しクロップ経路を通った）に対して端から端まで検証した。追跡される bbox は「デフォルトユーザー空間」（左下原点、回転前 — pdf.js は MediaBox/CropBox/`/Rotate` を operator リストに焼き込ま**ない**。ビューポートがレンダリング時に適用する）にあり、これは `getTextContent()` のアイテム位置と同じ空間である — だからこそビューポート変換なしで bbox とキャプションを直接マッチできる。`dedupeBoxesByName`（マージ前 + ページ毎キャップの前）は同一画像の重複を XObject objId（`paintImageXObject` の `args[0]` — 2 回の描画、1 つの画像: 繰り返し現れるロゴ／ウォーターマークや 2 回参照された図。最大面積の配置を残す。mask/inline 変種は名前を持たない）で落とす。最後にコンテンツベースの第 2 の網がバイト同一の JPEG を落とす（異なる objId の下の同じピクセル。`toDataURL` は決定的）。`mergeBoxes` はサブパネル a/b/c の配置を 1 つのクロップに畳み込む（不動点ループ）。

**物語 2 — そこに無かったキャプション**: `findCaptions` は各図を `^(figure|fig\.?|table|图|表)\s*\d+` にマッチする最も近いテキストランと対にする。最初の計量は点から**中心**までの距離だった — しかしキャプションはページマージン／図の左端に左揃えで座り、図の下に中央揃えでは並ばない。book.pdf の 15 ページでは、図の左端から 19u 下の「Figure 1.1」が中心まで 119u と計測されて拒否され、キャプションアンカーの橋全体が黙って壊れた。計量は点から**矩形**の最も近い**辺**までの距離で、maxDist = ページ高の 15% でゲートする。

レンダリング: ページ毎に 1 回、`FIGURE_RENDER_WIDTH=1000px` でレンダリングする（スケール上限 2 倍、白背景で塗る — PDF には背景がない。透明ページは JPEG で黒地に黒になる）。ページ面積の 2% 未満の bbox（装飾）はスキップし、60% 以上またはクロップが退化している（<20px — 誤った bbox）場合はページ全体をレンダリングする。各図の長辺は `FIGURE_MAX_LONG_EDGE=1568px` に縮小する（vision トークンコストは解像度に比例し、**かつ**図は履歴から毎ターン再送されるので、キャップはセッション全体で複利的に効く）。呼び出し毎に新しいバイトバッファを使う — pdf.js は渡されたバッファを detach する。

**保存形状は ATTACH_SCREENSHOT_CONFIRM を正確に踏襲する**: `## Figures` 節が `finalText` 内にキャプションを順番に列挙し、エントリの `content` は `[{type:'text'}, …{type:'image_url'}]` になる。画像ブロックは figures 節と**同じ**順序で並ぶ（キャプション↔画像の対が生き残る）。図が空／存在しない場合はプレーン文字列形状を保ち、履歴が均一に保たれる。Hermes は `buildRunsConversationHistory` → `input_image` で図を受け取る。vision 非対応バックエンドはそれらを無視する。`maybeSummarizeAttachment` は書き換えの際に既存の `image_url` ブロックを保持する（`[{text: condensed}, …original blocks]`）— 要約器がキャプションを畳み込んで消した場合、エントリは「圧縮本文 + 順序どおりのラベルなし画像」に劣化するが、テキストのみの PDF より悪くはない。

**既知の制限（意図的な中間解）**: キャプションアンカーはページマーカー**なし**で図↔テキストの対応を与える — なぜなら wasm の `processPdf()` はページ境界の**ない** 1 つの Markdown ブロブを返し（`\n\n` が段落区切りと区別できない。2 ページのフィクスチャでベンダー wasm を探って確認済み）、ページ毎抽出（`processPdf(bytes, {pages:[i]})`）は呼び出し毎に PDF 全体を再パースする（実測で 1 回の約 10 倍 — スケールしない）。pdf.js のページ毎テキストは安価で真のマーカー + インターリーブを与えるが、wasm の表／見出し品質を犠牲にする。番号付きキャプションのない図はページラベルアンカーにフォールバックする。多段組の読み順は再構築しない（単段の y ソート、v1 と同じ）。

テスト: `test/lib-pdf-extractor-figures.test.mjs`（合成 fn/text 配列に対する純粋な行列。save/restore テストは慣習を識別するので、前置への退行が捕まる）+ `attach-pdf-confirm`（保存形状、素の文字列の正規化、図が要約を生き残ること）。実際のレンダリング経路にはブラウザが必要（注入された `opts._extractFigures` シーム）。⚠ `FIGURE_TIMEOUT_MS=90_000` のタイマーは `finally` で必ずクリアすること — 保留中の 90 秒タイマーは Node のテストランナーを止めてしまう。

## ディテールスレッド（追问カード）: パリティ面と境界

サイド会話カードは完全に自己完結している（import 時に独自の `mouseup`/`scroll` リスナーを持つ）が、builder/stream/chrome 層でのみメインチャットの機構を意図的に再利用する。描画はメインチャットの `makeStreamRenderer` を通る（2026-09-11、私有の蓄積ループを置き換え）: reasoning モデルの思考は**すべての** apiStyle で delta ストリームにインラインで届く（llm-client が `<thinking>…</thinking>` で包む）ので、ライブ折りたたみに欠けていたのは UI だけだった。さらにカードはペース付き reveal と、ストリーム途中のきれいな撤去のための `.destroy()` を得る。

**停止ボタン**: ターン中は送信ボタンが ■ に切り替わり（コンポーザと同じ切替／パルス）、クリックすると `SUBCHAT_ABORT` を送ってカードを**保持する** — 部分テキストはその場で確定し（`subMessages` は user/assistant の交互を保つのでスレッドを続けられる）、テキストがゼロなら空バブルを削除して未回答のユーザーターンをポップする（fail() セマンティクス）。以前は唯一の中断経路がカードを閉じることで、スレッド全体が破棄されていた。

**返信元の銘牌**: `SUBCHAT_DONE` は CHAT が使うのと**同じ** `providerEntryLabel` + `resolveReplyModelOrEndpoint` の組で計算した `providerLabel`/`providerKey` を運ぶ（サフィックスのマッピングは provider-resolver.js に 1 か所だけ存在する）。`subchat-handler` は `isHermes` で分岐しては**ならない** — `test/subchat.test.mjs` はそのトークンを禁じ、**かつ** `pushSubChatChunk(… SUBCHAT_DONE …)` のソース行そのものを正規表現でロックする（行を変えるなら正規表現もロックステップで変える）。チップはバブルの**最初の**子として前置され、メインチャットと同じ慣習である。

**スクロールの封じ込め**: `.detail-thread-messages` は `overscroll-behavior: contain` を設定する — カードは `#messages` 内のネストしたスクローラであり、これがないとホイール操作が両スクローラの境界を越えて連鎖した（ユーザー報告の「スクロール連動」: 長いカードを読むとメイン会話が引きずられ、メイン領域に向けた操作がカードに飲み込まれた）。

**エージェントプロセスの表面化（2026-09-11/12/13）**: subchat-handler の 3 つすべての agent 分岐（Hermes runs / opencode / bridge）が `SUBCHAT_TOOL_PROGRESS` / `SUBCHAT_APPROVAL` / `SUBCHAT_CLARIFY` を push する。カードはメインパネルと同じバブル前プログレス行と承認／確認カードを描画し、tabId ではなく `data-sub-id` に pin する（chrome はすべて `turn-chrome.js` + `tool-tier.js` に収束済み — カード内コピーなし）。返信は SUBCHAT キーの双子 `SUBCHAT_APPROVAL_RESPOND`/`SUBCHAT_CLARIFY_RESPOND` で中継され、保留エントリは subchat-handler 自身の reqKey キー付き Map に住む（`agentPendingKey(subId)` — 2026-10-15 のスタッキング、後述）。finalize/stop/fail は `clearTurnChrome(el)` を実行する。思考中… Ns の待機インジケータは送信から最初のイベントまで動く（agent プロバイダはリクエスト毎に新しい agent を構築するため、以前はカードが prefill + reasoning のウィンドウ全体で沈黙していた）。ターン終了時のパリティ: TOOL_PROGRESS のテキストが蓄積され、DONE が同じ `<details class="tool-history">` ブロックに畳み込む（中断は破棄、畳み込みは DONE のみ）。`SUBCHAT_DONE` は OpenAI と Hermes-runs の**両方**の語彙で `usage` を運び、t/s + 時間の同じトークンチップとして描画される。

**並行承認のスタッキング（2026-10-15、qoder のフィールド報告）**: 承認／確認の保留エントリは以前、surface 毎に**単一スロット**（`pendingApprovals.set(tabId, …)`）で、`showApprovalCard` は `removeAgentCards()` で開いていた — 2 つ目の並行承認イベントが 1 つ目のエントリを上書きし（requestId は永久に失われ、エージェントは停止する）、古いカードは DOM から消え、狭い競合ではリクエスト A 宛ての応答がリクエスト B の id へ中継され得た。bridge はまず自身のアダプタの承認を直列化した（agent-bridge v0.9.0 — これでライブのトリガーは消えたが、互換層であって根治ではなかった）。次に browsa が根本を修正した: すべての保留エントリは `agentPendingKey(scope)`（`<tabId|subId>::<seq>`）でキー付けされ、APPROVAL/CLARIFY チャンクは `reqKey` を運び、カードは**スタック**し（reqKey 毎に重複排除、最後のカードの後に挿入してリクエスト順を保つ）、`APPROVAL_RESPOND`/`CLARIFY_RESPOND` は reqKey でルーティングして成功時に削除する（失敗時はエントリとカードの両方を再試行可能なまま残す）。ターン終了／中断は scope で掃除し、STREAM_PEEK の実行中分岐は `pendingAgentCards` を返すので、承認待ちの途中でパネルを開き直すと待機中のカードが再マウントされ、idle-stop でしか回収できない回答不能ターンが残らない。挙動のフロア: approval-clarify.test.mjs（reqKey ルーティング／成功時削除／peek リプレイ／生成箇所の pin）+ lib-detail-thread.test.mjs（2 イベント → 2 カード → 各自が自分の reqKey に答える。変異検証済み）。

**入力履歴の呼び戻し（2026-09-21、ユーザー指示。ADR-0006）**: カード入力は**独自の** ↑/↓ 呼び戻しスコープ（`createInputHistory({storageKey:'subchatInputHistory'})`、モジュールレベルなので全カードが共有する — カード毎の空リストでは ↑ が無意味になる）を持ち、メインコンポーザとは**設計上**分離されている: カード内の ↑ は追问の質問だけを呼び戻し、メインチャットの送信は決して呼び戻さない。`send()` は `pushInputHistory(q)` を呼び、次に `resetHistoryNav(input)` を、**クリアする前**に呼ぶ — この順序が重要: reset は pre-nav ドラフトを値へ書き戻すので、逆にするとクリアした入力が再び埋まる。ドラフト永続化はなし（この呼び戻しリストがカード機能の唯一の chrome.storage 書き込みであり、会話内容は永続化されないまま）。

**画像サポート（2026-09-25）**: 貼り付けられた画像は共有の `lib/sidepanel/image-drop.js` パイプラインで取り込まれ、SUBCHAT の `images` フィールドに乗る。subchat-handler はプロバイダ毎に転送する — LLM 系は**同じ** message-builder コンストラクタを通し（方言毎のマルチモーダル形状。テキストのみの出力はバイト同一のまま）、opencode/bridge は `images` を直接受け取り、**squilla は意図的にそれらを落とす**（ゲートウェイ契約は貼り付け画像を browsa 側に留める。メインチャットの squilla 分岐と同じ）。

**CHAT とは意図的に統合しない**: `appendToHistory` なし、subId 毎の agent セッション、スコープ限定コンテキスト（全文履歴ではなく引用 + 質問）— この隔離は追问の製品上の約束であり、技術的負債ではない。再利用は builder/stream/chrome 層でのみ起きる。

**jsdom テストの落とし穴**: DONE／停止／クローズなしでターンを終えるテストは、ターンポートの 20 秒 `SW_PING` setInterval を漏らして `node --test` をハングさせる — すべての detail-thread テストはターンを終わらせなければならない（DONE を発火する、■ をクリックする、またはカードを閉じる）。

**引用数式の抽出とレンダリング（2026-09-26、ユーザー報告）**: 選択テキストの取得は `sel.toString()` から math-copy.js の `selectionTextWithMath(sel)` へ切り替わった — 数式（数式内部でドラッグされた部分選択を含む）は数式全体へスナップし、LaTeX としてシリアライズされる。数式に対して `sel.toString()` を呼ぶとトークン毎に改行が入った MathML 断片が返り、その壊れたテキストが引用ブロックの表示ソース**かつ** SUBCHAT のモデルコンテキストだった。数式に触れていない場合は `toString()` とバイト同一である。引用ブロックはマウント後に render.js の `renderMathInPlainText(quoteEl)` を実行する — 意図的に renderSafe では**ない**（完全な Markdown は引用されたプレーンテキストを再解釈してしまう）。デリミタは自身の抽出産物にのみマッチし、孤立した `$` はそのまま残る。カーネル `mathifiedSelectionFragment` はコピー経路と共有され、範囲の**クローン**を展開する — 以前のコピー経路はライブの選択範囲を展開していたので、数式の半分をコピーするとユーザーの可視選択が飛んだ。

## 抽出前クリーンアップ: パスを固めた 3 つのインシデント

`preExtractCleanup`（概念は firecrawl のページ内「actions」システムから監査したもの — その実装は完全にリモートの Playwright サービス内にあり、browsa はゼロから再実装した）は、メイン抽出の前に注入される async の MAIN ワールド関数で、3.5 秒のハードバジェットの下、4 つのステップを踏む: (1) Cookie／同意バナーの解散、(2) 折りたたまれた「続きを読む」セクションの展開、(3) スクロールすると現れるブロックをビューポートまで順に送り込み、遅延読み込みコンテンツのために最下部へスクロール、(4) 仮想化フィードアイテムの復元。あらゆる失敗モードは既存の抽出挙動への fail-open であり、新しいスタック状態を決して作らない。

**インシデント 1 — hfviewer.com（2026-09-16、「Frame with ID 0 was removed」）**: このサイトのブランドリンクは `<a id="brand" aria-expanded="false" href="/">` である — どの nav/header の外にあり（そのため `inChrome` の除外をすり抜けた）、危険語も持たないので、ステップ 2 がこれをクリックし、attach の途中でタブがホームへナビゲートした。実機で検証した（Playwright + 実際の拡張、候補を 1 つずつクリック）ところ、7 つの候補のうちナビゲートするのはこれだけで、ガードを入れると同じ attach が記事を返す。修正: **`safeClick` はナビゲートし得るアンカーをすべて拒否する** — 存在する `href` を持ち、それが `#`/`javascript:` でない `<a>` は決してクリックしない。`interactiveSnapshot` が自身のコントロールにすでに適用しているのと同じ述語である。`safeClick` は**両方の**ステップの唯一のチョークポイントなので、ステップ 1 の accept ボタンパスも同じ露出を失う。

**インシデント 2 — labuladong.online（2026-09-16、同日、3 つのゲートすべてを強化）**: ページには 78 個の `[aria-expanded=false]` 候補がある — 76 個は header/nav 内（スキップ）で、chrome 外で唯一テキストを持つものはサイドバーの「清除阅读历史」ボタンだった（`<aside>` が `inChrome` に含まれていなかった）。そのクリックが破壊的な確認ダイアログを開き、Readability がそれを記事としてスコアリングし（32 文字）、auto カスケードが 124K 文字の全文の壁に崩壊した。追加したガード: `inChrome` を `isChromeNoise` と揃えた（`aside`、`[role="complementary"]`、`[role="search"]`）。`DANGER_WORDS` に破壊動詞 清除/清空/重置/注销/退出登录/格式化 + 単語境界付き英語（`\bclear\b`、`\breset\b`、`\berase\b`、`\bwipe\b`、`\bformat\b`、log out/sign out — 境界を付けるのは「clear」を含むだけのラベルを拒否しないため）を追加。さらに各展開クリックの後に `dismissOpenDialogs()` が可視の `dialog[open]`/`[role=dialog]`/`[role=alertdialog]` を解散する — 明示的にキャンセルとラベル付けされたコントロール（アンカー付き安全語彙、素の confirm/ok は決して使わない）を優先し、なければプログラム的クローズ + 合成 Escape — そしてパスを**停止**し、`return actions` の前にスイープを 1 回繰り返す。`expandedCount` はダイアログを開いたクリックではロールバックされ、`dialogsDismissed` テレメトリキーは非ゼロのときだけ現れる（`feedItemsRestored` と同じ慣習）。ゼロ差分のベイルアウトだけではダイアログの開きを捕まえられない: React アプリはダイアログのテキストを DOM に隠して事前レンダリングするので、ダイアログが開いても `textContent` は変化しない。未解決の既知の制限: このサイトは記事セクションを内部の `overflow-y-auto h-screen` コンテナ内で遅延レンダリングし、`window.scrollTo` では決して動かない — reader は attach 時点でレンダリング済みのものだけを取得する（Feishu 高速パスと同種の問題。内側スクローラ用のパスは将来の課題で、黙って再試行されることは決してない）。

**インシデント 3 — antmicro.com/platforms/renode（2026-12-18、二段重なり; auto モードが音もなく DOM-tree 出力へ落下）**: このページは SvelteKit アプリで、`<body>` が全体を `<div style="display:contents">` で包んでいる。`display:contents` の要素はボックスを生成しないため、仕様上 `offsetWidth`/`offsetHeight` は 0 になる。`extractInPageWorld` の hidden-mark パスはこのラッパーを「寸法ゼロの隠れボックス」と判定し、クローンは一文字も残らず、Readability は何も返さず、auto モードは DOM-tree 出力へ落ちた。修正: ゼロ寸法の条項は `display:contents` をスキップする — スキップするのはその条項だけで、サブツリー全体ではない。テキストを持つ子孫は引き続き一つずつ判定されるので、こうしたラッパーの下の隠しテキストはこれまでどおり剥がされる（実際の関数を走らせるテストで固定。以前の CSS-hidden テストはループを書き写しているだけで、これを見られなかった）。ラッパーを残すと、reader モードは ~7.4K 文字のうち 797 文字しか返さなかった — 二段目: このサイトは IntersectionObserver がスクロールしてくるまでフォールドより下の約 30 ブロックを `opacity:0` のまま保ち、hidden-mark パスはまだ透明なテキストを正しく剥がす。そこでステップ 3 は、lazy-load ラウンドの前に **リビール掃引** を得た。門は最低 300 文字: 候補はテキストを持ち、computed `opacity:0` で、レイアウトボックスを持ち、ビューポートより完全に下にある（フォールドより上はユーザーがすでにスクロールして通過した場所; ビューポートと交差するブロックは、非アクティブなカルーセルのスライドのような恒久的に透明なオーバーレイ; サイズゼロのボックスは折りたたまれたアコーディオンやタブのパネルで、クリックで開くのであってスクロールして見えても開かない）、最も外側から。各ステップは次の候補をビューポート内に完全に収めて停める — 高いものは下端揃えにするので、100% の可視を待つ observer でも発火する; そのステップで既にカバーされる候補はスキップする — そして 3 アニメーションフレーム待つ（フレーム 1 でページの observer タスクを積み、タスクはフレーム 2 の前に走り、切り替わったクラスはフレーム 3 でスタイルが効く）。フレーム単位の待機は効いている: 固定 90 ms のスリープでは、そのページに必要な 20 ステップのうち 3.5 秒の予算に収まったのは 19 だけで、毎回最後のセクションを失っていた。**隠れたドキュメントでは掃引しない**: アニメーションフレームも IntersectionObserver コールバックもなければ何も現れない。バックグラウンドのタイマーが約 1 秒に 1 回に制限されるなか、掃引は予算の 3.1 秒を使って何も現さず、lazy-load ラウンドの分まで食いつぶした（実際の拡張機能で、ページタブを別タブの後ろにした状態; ガードを入れるとそのラウンドが先に走り、attach 開始 0.9 秒後に位置が復元される）。ページネーション walker とインタラクション用コピーは `active:false` でタブを開くので、掃引することはない。実際の拡張機能を unpacked で読み込み、ページタブを手前にして 4 通りの設定（そのまま、スタイルシートの `scroll-behavior:smooth`、同じものを inline で、横に 300 px ずらした状態から開始）で検証: どれも 7448 文字で、ページは見つけたときのままに残された。

**スクロール抑制は `visibility` ではなく必ず `opacity` を使う**（同じサイトから）: スクロールフェーズが走るとき（2026-09-14 以降シグナルゲート — ユーザー報告が「attach 中にページが勝手に動くのを見るのは落ち着かない」と感じたため、スクロールリビール／遅延読み込み／仮想化のシグナルがないページはまったくスクロールされない）、ドキュメントは一時的に描画抑制される。当初の抑制は `visibility` を使っていたが、これは**継承される** — すべての要素の computed style を反転させ、スクロールリビール系のサイトはまさにそのプロパティに合わせて振り付けている: 競合によりスクロール後も記事サブツリーが computed `visibility:hidden` のまま固まり、ユーザーのページを空白にし、**かつ** `extractInPageWorld` の hidden-mark パスを盲目にした（結果として記事を hidden と正しく判定し、reader モードを殺した）。`<html>` 上の `opacity:0` は子孫の computed style に一切触れずにサブツリー全体を何も描画しない。復元は `finally` + ページワールドの 8 秒 `setTimeout` フェイルセーフで行い、元の `scrollY`/`scrollX` は常に復元され、ページが成長し続ける間は `MAX_ROUNDS=3` まで繰り返す。

**フェーズ中のすべてのスクロールは `behavior: 'instant'` を要求し、フェーズはページのスタイルを決して編集しない（2026-12-18）**: CSS の `scroll-behavior: smooth` では毎回の `scrollTo` がアニメーションするため、掃引の 3 フレームステップはビューポートが到着する前に先へ進み、抽出が始めた時点で位置の復元がまだ飛行中だった — 上のページでの実測: 11 ブロックが透明のまま、7448 文字のうち 4978 文字、ページは 8374 px 下に置き去り。`scrollTo({ behavior: 'instant' })` はページの CSS が何と言おうとも即座にジャンプする。最初の修正は `<html>` に inline で `scroll-behavior` を上書きして後で削除するものだったが、実際のブラウザではそれがページ自身がそこに置いた宣言を消してしまった（ページ自身の inline の `smooth` が `auto` に落ちた）ため、同日に置き換えた。掃引は、ユーザーがページを横にスクロールしていても左端から走る — 300 px のオフセットではさらに 2 ブロックが永久に現れなかった（ずれたビューポートはそれらを切り詰め、完全な可視を待つ observer は発火しない） — そして復元は両軸を元に戻す; 以前の復元は常に横位置を 0 にしていた。

ハウスキーピングの裁定: パスは**無条件**でユーザー向け設定はない（一時期あった `autoCleanBeforeExtract` トグルはユーザーの明示的な要請で削除された — 誰も求めていないスイッチではなくデフォルトをハードコードする）。実行されるのは `runGenericExtraction` の**内部だけ**である（YouTube/Bilibili/XHS のサイト高速パス、PDF／スクリーンショット／選択テキストは `extractActiveTab` の早い段階で return して到達しない）。そして `loadSiblingFn` のヘルパー抽出正規表現は `async function` 宣言を受け入れなければならない — 元の `function NAME(…)` パターンはキーワードを欠いており、`preExtractCleanup` の await を使う本体をテスト実行時に SyntaxError にしてしまうところだった（`(?:async\s+)?function` — 後方互換で、将来の async な MAIN ワールド注入すべてに恩恵がある）。

## 2026-10-17 リポジトリ全体最適化 sweep

完全な監査パス（パネル UI、background／ストレージ、描画、content scripts、テスト／ビルド／依存）が一連の構造的修正を着地させた。将来のコントリビュータが黙って取り消してはならない決定:

**CHAT ハンドラにおけるターン毎の状態所有権。** 同じ `tabId` に対して 2 つ目のターンが `handleChat` に到達し得る（パネルの実行中ゲートは `await` の前にあり、二重送信がすり抜け得る。リプレイ／再割り当てされたターンがもう 1 つの経路）。両ターンは同じタブ毎スロット（`chatControllers`、`streamState`、`idleTimerResetters`、`activeRunIds`）に書き込む。以前の `finally` はそれらを無条件にすべて削除していたため、**最初の**ターンのクリーンアップが**新しい**ターンのキャンセルハンドル（Esc でも中断できなくなった）、アイドルリセッター（長いツール呼び出しが 5 分で殺された）、蓄積テキスト（再開すると空バブル）を破壊した。`initStreamState` は状態レコードを返すようになり、すべてのクリーンアップ箇所は `ownsStream()` / `ownsController()` でゲートされる。Hermes 実行は共有スロットを信用せず、このターン自身の `ownRunRecord` を保持する。本物の並行ターン 2 つを駆動する `test/chat-turn-ownership.test.mjs` で固定されている。

**共有 SSE 骨格におけるリーダーのライフサイクル。** `openSseStream` の読み取りループは `reader.cancel()` 付きの `try/finally` で包まれる。致命的なプロバイダイベント（`run.failed` / `response.failed` / `error`）は `parseEvent` の内部から throw される、つまりループが読み取り間で停止している間に — ラッパー以前は HTTP body が開いたままになり（サーバーは生成と課金を続けられた）、リーダーは service worker が回収されるまで居座った。

**1 つの line-SSE トランスポート。** bridge-client の `POST /turns` ストリームと opencode-client の `/event` ストリームは、それぞれ同じループ（`reader.read()` を呼び出し側の abort promise と競争させ、インクリメンタルにデコードし、`\n` で分割し、末尾の `\r` を剥ぎ、各行をディスパッチする）を手書きしていた。`lib/sse-reader.js` の `readSseLines` がそのトランスポートを所有し、クライアント毎に違うのはイベント語彙だけである。llm-client の `sseEventName()` も同様に、chat / responses / anthropic パーサにまたがる `event:` 行の唯一の抽出器である。

**MAIN ワールドの content scripts は 1 つのリレーを共有する。** 10 個のサイトインターセプタがバイト同一の `relayToHost` を持っていた — ワイヤ形状の変更を 10 回繰り返す必要があり、v0.19.1 の MAIN ワールド移行時にこのチャネルをすでに一度殺したドリフトのクラスである。`lib/content-scripts/site-common.js` が現在それを所有し、manifest はすべてのサイトエントリでこれを**最初に**注入する。順序は `site-content-scripts.test.mjs` が主張する（エントリの欠落／順序逆転は、すべてのインターセプタを最初の push で throw させる）。

**ストレージ: セッションストアスキャン用のインデックスと、より小さい検索ダイジェスト。** agent アイデンティティの起動は `chrome.storage.session.get(null)` を使っていたが、これは同じストアを共有するサイトキャッシュエントリと永続実行中ターン記録（タブ毎に ≤512KB の末尾）もデシリアライズしていた。`browsa.agentSessionKeys` インデックスがそのスキャンを有界にする。完全読み取りは 1 回限りのレガシー移行としてのみ生き残る。別途、保存セッション毎の `textDigest` キャップは 100K → 16K に下がった: 100K では 50 セッションの完全インデックスが約 5M 文字に達し、append/pin/rename のたびにインデックス全体を書き直して、分割キー設計の利得を食い潰していた。

**サイトキャッシュの選択はホストを意識する。** エントリは `tabId` だけでキー付けされ、各サイトの push は同じタブに着地するので、「レジストリの最初のヒットが勝つ」方式では、タブ内ナビゲーション後に古い YouTube エントリが生きた知乎エントリを影で覆った — するとシンセサイザのホストガードがそれを拒否し、attach は黙ってアクティブ fetch に劣化した。`getSiteCache(tabId, url)` は現在のホストに一致するソースを選び、そのタブの不一致エントリを古いものとして落とす。

**起点の会話が削除されたバックグラウンド化ターン。** ルーティング規則は「ターンが**開始した**会話に書き込む」である。その会話がもう存在しないとき、以前のフォールバックは LIVE 履歴に追記していた — ユーザーが**切り替えた先**の会話に返信を書き込む、まさにルーティングが防ぐために存在するクロスセッションリークである — 一方、単に捨てるのは「ターンを決して黙って捨てない」という恒久ルールに反する。`storage.rescueOrphanedTurn(originId, entry)` は元の id の下で起点を再作成する（ドロワーには「Recovered turn (…)」と表示される）。これによりテキストは生き残り、画面上に誤って現れることはない。

**`:has()` なしのバブル幅拡張。** 6 つのレンダラはアシスタントバブルが確定した幅を取ることを必要とする（フェンスだけの返信では、パーセントサイズのビューアが細片に潰れてしまう）。以前は 6 つの `.msg.assistant:has(.xxx)` ルールだった。ストリーミングは毎フレームバブルを変化させ、その変化のたびにブラウザが祖先でそれらのルールを再マッチしていた。レンダラは現在、フェンスをラッパーに差し替えたときにバブルへ `.has-live-diagram` を刻印する（`markBubbleWide`）。`render-contract-lockstep` が 6 つの呼び出し箇所すべてを主張し、`:has()` への回帰を禁じる。

**ビルド、パッケージ、露出。** すべてのベンダーソースは `devDependencies` に宣言され、ソース欠落はビルドを**失敗**させる（黙ってスキップすると、CSP パッチがそのバージョンに合わないかもしれない古いバンドルが残っていた）。`build/entries/marked-entry.mjs` は marked 16 の名前付きエクスポートを呼び出し可能な default に付け直し、レンダラとそのテストが依存する `import marked from …` 契約を保つ。`package.mjs` は**許可リスト**（manifest の参照 + 固定ランタイムルート）を列挙する。以前の拒否リストは開発素材を 3 つのストアパッケージへ黙って掃き込んでいた。独立した検証器が成果物を再チェックする。Pages デプロイは `*.md`（内部戦略メモが公開インデックス可能だった）と参照されないプロモマスターを除外する。`web_accessible_resources` はアイコンとロケール辞書に縮小された — Readability/Turndown は service worker がフェッチしてファイルとして注入し、ページが file URL から読み込むことは決してない。`connect-src` の `ws://` はループバック（OpenSquilla ゲートウェイのデフォルト）に狭められ、`wss://*` はリモートゲートウェイのために残る。

**Reader モードのライブラリ注入はもう eval しない。** `ensureReadabilityInjected` は注入関数の内部で `fetch` + 間接 `eval` を使っており、これは**ページの** `script-src` の支配下にあった。`unsafe-eval` のないサイト（GitHub など）では throw し、reader/auto モードは黙って DOM ツリーのダンプに劣化した。現在は `chrome.scripting.executeScript({ files })` でベンダーバンドルを注入する。これはページ CSP の支配を受けない（ソース pin が eval を締め出す）。

---

> 権威版: [Architecture（英語）](Architecture) / [Architecture-zh（中文）](Architecture-zh) — AI による初翻スナップショット、同期日 2026-10-17（2026-10-17 のリポジトリ全体最適化 sweep と、それ以前に欠けていた各節を反映）。2026-12-19 に再同期: 抽出前クリーンアップの節（3 番目のインシデント、スクロールリビール掃引）。
