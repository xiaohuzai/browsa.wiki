# 架构总览

[English](Architecture) | **中文** | [日本語](Architecture-ja) | [한국어](Architecture-ko) | [Español](Architecture-es) | [Português](Architecture-pt) | [Русский](Architecture-ru)

browsa 是 Chrome MV3 扩展，侧边栏对话 UI。**扩展源码零构建**——所有 JS 由 Chrome 直接加载，唯一的构建步骤（`build/build.mjs`）只负责用 esbuild 打包 vendor 库。

## 一条消息的旅程

```
页面 content scripts（MAIN world 拦截 / ISOLATED world 划词条）
        │  chrome.runtime.sendMessage / port
        ▼
background.js（service worker，单一消息路由器）
        │  handle() 大 switch —— case 体大都在 lib/handlers/* 模块
        ▼
侧边栏 sidepanel.js（UI 编排者）
        ▲
        ├── browsa-nav      长驻端口：NAVIGATED / XHS 推送 / SELECTION_ACTION
        ├── browsa-chat     每回合新开：主聊天流（chunk 推送协议）
        └── browsa-subchat  每次发送新开：追问卡流
```

- `background.js` 是**唯一**的 `chrome.runtime.onMessage` 路由器：一个 `handle()` switch 仍是测试导入的单一出口，最大的 case 体拆在 `lib/handlers/`（chat / subchat / session / attach 系列 / mermaid-repair / provider-resolver / approval-relay / agent-stream-session / prompt-assembly / site-cache-store 等）。
- 流式状态（`streamPorts` / `streamState` / `chatControllers` / 待审批 Map 等）单份住在 `lib/state.js`，background.js re-export——测试 `import { ... } from '../background.js'` 拿到的是同一批 Map 实例。

## 端口生命周期：长驻 vs 每回合（故意不同，勿混）

- **`browsa-nav` 长驻**：面板 init 时连一次，SW 重启后经 `connectNavPort()` 模式重连（1s 退避；新 port 对象必须**重新挂全部 onMessage 监听**）。它代表「面板当前在看哪个 tab」，切 tab 时经 `NAV_FOLLOW` 改注册即可，符合语义。
- **`browsa-chat` / `browsa-subchat` 每回合/每次发送新开**：一回合 = 一个端口。SW 睡死导致的断连不需要自愈——下一次发送自然开新的。这是故意设计：一回合一条生命周期，状态不会跨回合泄漏。

## 响应信封（历史 bug 家族，读层要分清）

- 多数 handler：成功 `{ ok: true, data }` / 抛错 `{ ok: false, error, code, hint }`。
- 少数 handler（`APPROVAL_RESPOND`/`CLARIFY_RESPOND` 等）**内部再包一层** `{ ok, ... }`，因为它们自己 catch 中继失败而不抛。
- 判断某个 case 属于哪种，读那个 case 的实现，别猜。错层读信封是 2026-08 全库排雷踩过的一族真 bug（如 `LOAD_SESSION` 未命中返回 -1、`res.data.ok` 才是内层成败）。

## 后台流跨会话切换（2026-09-24）

切走会话**不再取消**进行中的回合。核心路由规则一句话：**面板正看着这条流时回合写入 LIVE history（`bg === false`）；一旦后台化就写入 origin 会话快照**。`persistTurnEntry` 是唯一写入者；`REASSIGN_STREAM_SESSION`（切走自动保存时）与 `STREAM_PEEK`（切回重挂）是仅有的两个改 `bg` 的消息。中止带流文本的回合按 `{ interrupted: true }` 收尸进 origin（Esc/空闲超时/断网），显式清空历史才 `salvage:false`。

## SW 死亡收尸：durable 在途回合记录（2026-10-13）

保活闹钟只是尽力而为：SW 仍可能在回合中途退出，内存 Map 随之消失。`initStreamState` 在 `chrome.storage.session` 建立镜像（索引 `browsa.inflightTurns` 与每 tab 的 `browsa.inflightTurn.<tabId>`）；正文和工具步骤按 1 秒防抖落盘，正文只镜像末尾 512KB。共享索引与镜像的写入跨标签串行。下次 SW 醒来时，`salvageDurableTurns()` 与 `STREAM_PEEK` 继续按原会话/后台路由恢复，并让面板重渲一次。

镜像中有非空正文**或至少一条有效工具步骤**时可恢复。纯步骤记录的助手正文保持空串，中断元数据保存在 `steps[*].recovery` 中，面板显示中断提示和已知步骤；只有开始事件、未看到结果的步骤显示「结果未知」。LLM 注记和切换 agent 的上下文都保留这些步骤。真正空记录或只有 note 的镜像不生成消息。纯步骤记录的随机恢复编号只保存在存储侧的步骤里，并在既有 history/session 锁内去重，避免历史写入后、镜像删除前再次崩溃造成重复；带正文的恢复沿用旧格式，在这个崩溃窗口仍可能重复；旧镜像先持久化编号，写失败则保留供重试。显式弃置或无正文时主动停止，会抑制后续镜像写入并记录弃置标记；标记未写成或写失败时不能保证崩溃后不重现，收到写失败结果时面板会提示。

这里仅能恢复已经写入镜像的内容：1 秒防抖仍有短暂丢失窗口。`chrome.storage.session` 能跨 SW 重启保留，但浏览器重启或扩展重载、更新、禁用会清空；它不是可重放的 agent 任务或跨浏览器重启日志。已有带正文的普通取消和原会话路由保持原语义。Tests：`inflight-turn-salvage`、`lib-sidepanel-render-history`、`lib-sidepanel-streaming`、`lib-turn-steps`。

发送身份与预检（2026-11-17）：每个回合带 `turnId` 贯穿 CHAT / STREAM_ABORT / STREAM_RELEASE，旧回合迟到的取消或释放不能误杀新回合。盖新用户气泡前，面板先跑 `PREPARE_CHAT`（解析该 tab 的待恢复记录）并钉住 `expectedHistoryState` = {activeSessionId, historyGeneration, historyLen}；CHAT 落库时不匹配即以 `HistoryChangedError` 拒绝，而不是写进已变化的对话。`historyGeneration` 在预检里铸造（`storage.ensureHistoryGeneration`），保证首次发送比较相等。显式清空先确认后台已落盘弃置（`durableDiscarded`）才清历史；未确认则告警并保留对话。Tests：`lib-sidepanel-preflight`、`lib-sidepanel-streaming`、`inflight-turn-salvage`。

完成窗口竞态（2026-10-14 字段报告）是收尸的孪生问题：回合可能在面板重建窗口内**完成**——DONE 落库在 `renderHistory` 的 init 读历史之后、STREAM_PEEK 又在 `clearStreamState` 之后才应答——回复在库里却两头没接住。修复复用同一套 tombstone：PEEK 的 not-in-flight 分支现在**非消费地**检查 `terminalTombstones`（`peekTerminalTombstone`；其他路径的一次性 take 语义不变），回 `{ inFlight: false, justFinished: true }`，面板走与 `recovered` 相同的路径重渲一次。

## MV3 service worker 的坑（写 SW 侧代码前必读）

- SW 空闲 ~30s 睡眠。**模块级 Map 每次重启清零**——持久状态不许放 Map。
- SW 内 `setTimeout` 在消息处理返回后不可靠——用 `chrome.alarms` 或 `chrome.storage.session`。
- **监听器按需注册**是本库的常态化纪律：`chrome.webNavigation` 三监听只在有 navPort 时注册、`tabs.onRemoved` 按需注册、流 GC alarm 只在 `streamState` 非空时存在——否则每次导航/关 tab 都冷启动 SW（644KB 模块解析）去空跑。
- `chrome.storage.session` 跨 SW 重启存活（同浏览器会话内），用于站点缓存 restore、pending SELECTION_ACTION 等。

## Tab 切换

`chrome.tabs.onActivated` **不许碰 DOM**——Chrome 让侧边栏 document 跨 tab 存活。只更新 `currentTabId`、页眉文字，并向 navPort 发 `NAV_FOLLOW`。流中止（STREAM_ABORT）按流自己的 tab 寻址（`streamTabIdOf()`），不是面板当前 tab。

## 模块地图

| 路径 | 职责 |
|---|---|
| `background.js` | SW；`handle()` 分发 + 内联小 case（ATTACH_PAGE 等） |
| `lib/handlers/*` | 大 case 体：chat / subchat / session / attach-* / approval-relay / provider-resolver / stream-dispatch / agent-stream-session / site-cache-store / attach-store / attach-modes |
| `lib/state.js` | 流式状态 Maps + pushChunk 协议 + 终态墓碑 |
| `lib/llm-client.js` | wire protocol 层：四条流共用 `openSseStream()` 骨架 |
| `lib/message-builder.js` | 各 provider 形状的请求构造 + 回合步骤账本（历史逐字随行——2026-10-14 KV 缓存裁决已删 `ageStaleAttachments`） |
| `lib/agent-turn.js` / `lib/image-budget.js` | agent 回合公共层（文本/图片预算/回填） |
| `lib/prompt-assembly.js` | `CAPABILITY_HINTS_ENTRIES` 单一文本源（渲染契约不分叉） |
| `lib/storage.js` | chrome.storage.local 包装；全局 history + 会话拆键 |
| `lib/sidepanel/*` | UI 侧 32 个模块 + 3 个 worker（渲染管线、会话抽屉、追问卡、时间线……见渲染管线页） |
| `lib/content-scripts/*` | MAIN world 站点拦截器 + ISOLATED 划词条；站点知识库 `SITES.md` |
| `lib/page-extractor.js` 等 | 附加抽取层（reader/dom/full/auto 级联 + 站点 fast-path + PDF/Office/ASR 交接） |

## 2026-10-11 站点字节图事故（接线审计方法）

用户报告：「小红书图文笔记只有文字」。MAIN-world 抓取端自 v0.20 起就在收集笔记/推文/图集字节，但**发送端是死的**：`buildMessages` 的 v0.20 `pageContext`/`withImage` 视觉分支在 v0.21.0 把请求组装搬进历史重建后失去了全部调用方（所有调用点都传 `pageContext: null`），参数在本批修复中物理删除——从那以后抓到的字节在入库时就被静默丢弃。PR #223 重建的是**抽取**侧（XHR 快路径 + EdgeEver 场景排序），从没接过发送侧，而 README 已经宣称「小红书笔记连配图一起附加」。

修复搭在附加入口上：`ctx.imageBase64List` 在 ATTACH_PAGE 尾部经 `siteImageBytes` + `interleaveImageParts` 转成条目的多模态内容——`[text, ...image_url]` 无锚形状（合成文本只带计数行，无 `[图N]` 锚）。同日闭掉的另外三个洞：`synthesizeTwitterResult`/`synthesizeRedditResult` 数了配图行却没把字节带在返回值上（现 `extra.imageBase64List`）；XHS XHR 快路径不带 `meta`/`mode` 返回，`buildPageContextText` 在入库时撞 `meta.url` 硬错——每个命中拦截器的 XHS 附加都是硬错误，用户一直被更慢的 INITIAL_STATE 轮询路径悄悄兜底（快路径现从共享 result shell 盖 `fromXhr.meta`/`fromXhr.mode`）；以及后续真机实测（15 图笔记 → browsa 只描述 5 张）暴露了**抓取侧**的上限——上限全部改预算制（候选 ≤18 = XHS 单笔记平台上限；`SITE_IMAGES_BUDGET_CHARS` 4.5M；SW 侧纯函数 `capFetchedImages` 是权威），MAIN-world 抓取器在首个预算溢出处停手。Agent turn 同步上调（`AGENT_TURN_MAX_IMAGES` 8→18、预算 3M→4.5M），按 agent-bridge 0.8.0 的 16MB body 定尺寸——**顺序要紧：先松桥（npm 0.8.0），再松 browsa**；旧桥在运行时由 `bridgeStream` 的一次性 400 重试兜底（前 8 张 + 模型面短缺点名），不靠文档。下游 squilla 网关维持自己的合同（≤10 张/≤5MB、仅 data: URL；被砍张数出模型面点名，不静默）；文章配图（`lib/page-images.js`）与站点字节图共用同一组常量——同一个入口形状上两套上限没有道理。

同日全库同类事故审计（用户：「别的功能会不会也这样改坏」）：(1) 消息通道图——SW+面板+内容脚本的每个 `type:` 字面量对全部接收方：干净，无死通道（`NAV_HELLO_ACK` 是面板不读的 fire-and-forget ack，无害）；(2) ctx 字段图——一处实弹（选区 markdown 曾写零消费者的 `ctx.selectedFormat`；改 `ctx.format`，pin 在 `test/attach-selection-markdown.test.mjs`），另三个只写不读的元数据字段无害留任；(3) `GET_XHS_NOTE` 自 2026-10-01 起无生产发送者，但删除尝试后**回滚**——它是 background-handler.test.mjs 安全 pin 的测试缝（tabId 源自 `sender.tab.id`，绝不用客户端传的 `msg.tabId`），代码内注释已写明该角色。RESIDUAL（未真机验证）：xhscdn 的页内 `fetch(url, {mode:'cors'})` 假定 CDN 发 ACAO；若 CORS 收紧，下一杠杆是 SW 侧 fetch（host_permissions 绕 CORS）+ `media-headers.js` DNR 配方；诊断看 SW console 的 `N site images` 计数与页面 console 的 `browsa[xhs]: fetched N/M`。

## 2026-10-16 推文 syndication 兜底（给「提取失败」下定义）

用户报告：附加 `x.com/.../status/…` 拿到的是 Jina Reader 输出——一墙 Log in/Sign up 噪声、图片全丢。根因：页内 X 提取（`activeXFetch` 读 `window.__INITIAL_STATE__` / `data-testid` DOM，而 X 在主动破坏这两样）落空后，auto 模式的「<200 字符 = 提取失败」启发式静默跌到 r.jina.ai——匿名服务端抓取，X 对它只给登录墙。登录救不了：页内路径消费的是页面内部结构，不是带鉴权的 API。两个修复一起落：

- **推文 URL 接上免登录权威源**：`tryXActiveFallback` 的空路径改调 `cdn.syndication.twimg.com/tweet-result`——X 自家 embed 数据源（免登录免 Cookie 免 DOM：全文/作者/计数/`mediaDetails` 原图 URL；token 是 react-tweet 公开公式、测试用字面量钉死；`display_text_range` 截掉模型打不开的 t.co 短链；照片 SW 侧下载压缩随 `imageBase64List`）。显式 jina 模式对推文 URL 同样先走本站路径——r.jina.ai 绝不能伺候推文。端点不含可见回复；回复仍在页内路径。
- **「提取失败」有了真正的定义**：`autoJinaFallbackWarranted`（page-extractor 纯函数）以两层替换裸长度检查——绝对下限（<200 字符，原有救援全保留）+ 相对亏空（页面自身 `body.innerText` 量 >2000 且提取量不足两成——付费墙/重 JS 页被救得更多，天然短的页面不再误判），站点合成产物（`siteSynthesized`，`makeSynthResult` 单点标记）永不回退——短推文天然短。探针不可用 → 相对层失效，fail-open。

同日对齐：browsa 的 squilla 附件上限 10→16（upstream 0.5.6 网关合同；把本地检出快进到最新 main 实证）。行为地板变异验证五路（删兜底/删抢占/改坏 token 公式/拆站点门/拆相对亏空层，各红其位）：`attach-site-images`「X syndication 兜底」节 + `lib-page-extractor` 真值表 + `site-synthesizers` 映射用例。裁决卡在 AGENTS.md「X/Twitter syndication fallback」。


## 2026-12-19 X 抽取：两种载荷、X 长文、配图走 [图N] 管线

用户报告：X 长文推文附加后只有一句推文 + 统计。首版修复又带出两个自己的回退——配图推文没有图、长文链接全丢——是在同一组 URL 上用真实扩展量 v0.45.4 与新包的对照时量出来的。

- **X 同时下发两种载荷，解析两种都读。** 登出客户端调 `api.x.com/graphql/…`，返回 2026 新形状：文本在 `details.full_text` + `url_entities`、作者在 `user_result.core`、计数在 `tweet.counts`、媒体在 `media_entities2`，TweetDetail 指令用 `__typename` 代替 `type`/`itemType`；登录客户端仍返回旧的 `legacy.*` 字段。`extractTweetFromResult` 两路都探。有描述的链接展开后保留；推文带媒体时，残留的媒体 t.co 短链剥掉。
- **X 长文是第二条 GraphQL 响应。** `ArticleByTweetId` 的正文是 Draft.js 的 `content_state.blocks`：`entity_ranges`/`entity_map` 还原链接（`[文](url)`）、原位图片（`![图](pbs url)`，MEDIA → `media_entities.media_id`）与加粗，视频留 `[图片]` 占位，`plain_text` 兜底。推文响应里嵌入的只是预览（`article.partial`）。拦截器按 tweet id 分别存推文与文章，每次更新都发合并后的对象——站点缓存是后到者覆盖。缓存只有预览时先走页内兜底（`[data-article-part]` DOM 标记），经 `mergeCachedTweet` 用缓存补页内缺的字段。
- **URL-only 的配图现在到得了模型。** `synthesizeTwitterResult` 把它们写成 Markdown 图片，`ATTACH_MODE_CAPS` 的 `twitter` 行（`inlineImages`）交给 [图N] 管线。此前是模型打不开的「[图N] url」行——配图推文附加后没有图。`activeXFetch` 取到的字节仍走 `imageBase64List`。

真实扩展实测（Chrome 159，登出页）：文章页附加 19629 字符、13 张 page figures、32 个 Markdown 链接；配图推文 167 字符 + 1 张图。同一文章页 v0.45.4 的阅读路径是 20463 字符 + 12 张图；同一配图推文是 2272 字符的导航噪声 + 1 张图。未验证：登录态（无账号）；视频推文只有占位。测试：`site-content-scripts`、`site-synthesizers`、`attach-site-images`（X chain）、`attach-page-video-fallback`、`lib-attach-modes`。

方法教训（用户明令的接线测试地板，2026-10-11）：**任何跨层数据搬运的重构之后，重跑形状 lockstep 接线测试，别只跑单元套件**——存储半由 `test/attach-site-images.test.mjs` 过真 `handle()` 钉住，线上半由 `chat-rebuild-channels` 的「Channel 0」钉住（存储形状的条目必须在每条协议上露出像素），字节随行由 `site-synthesizers.test.mjs` 钉住；两半在文档化的入口形状会合，任何一侧漂移都会变红。

**姊妹回归，文本侧（2026-10-15，用户报告「知乎专栏图片 attach 不上去」）**：#223 的知乎全文 fallback 是相反的失败形状——提取成功，但 API 的 content HTML 走了纯 `textContent` 剥离，图片 URL 在 content script 里就死了，而合成模式 `zhihu` 又不在 `ATTACH_MODE_CAPS` 里、没有任何配图通道。修复让知乎汇入文章配图管线（而非字节表那条）：`zhihu-content-script.js` 的 `htmlToArticleText` 按文档序遍历 API HTML 输出 `![alt](url)`（`data-actualsrc`/`data-original` 优先于 80px `src` 变体、跳过每张图自带的 `<noscript>` 孪生、alt 里的 markdown 破坏字符消毒），`ATTACH_MODE_CAPS.zhihu = { inlineImages: true }` 接上 reader/auto 同一条 `inlinePageImages` 下载路径。新坑：**zhimg.com 按「不像浏览器 且 无站内 Referer」拒件**——2026-10-15 同 IP 真值表：curl UA 无/伪造 Referer 403、curl UA + 知乎 Referer 200、**浏览器 UA 无 Referer 也 200**——真扩展 SW 裸 fetch 现况靠浏览器特征启发式可过，但启发式一旦收紧就静默降级 fail-open，所以显式合同照钉： background 的 inlineImages 分支查 `lib/page-images.js` 的 `IMAGE_CDN_REFERER_GATES` 门表，命中即经 `registerPageImageReferer`（`lib/sidepanel/media-headers.js`，固定 ruleId 9000001，initiatorDomains 限定扩展自身）挂 session DNR 规则给下载注入站内 Referer，`finally` 移除。铁律：往门表加新图床前必须实测该 CDN 的 Referer 行为。同日姊妹审计把家族其余接通：**juejin** 只差 caps 行（`mark_content` 原生 Markdown；byteimg 签名 URL 鉴权在 URL 里——实测不挑 UA/Referer），**geektime** 与知乎完全同形（`textContent` 剥图）——同款自包含 `htmlToArticleText` 转换器 + 两处拦截绑定的源码 lockstep pin（课程配图是 `//static001.geekbang.org` 协议相对 URL，由 `collectMarkdownImages` 按页面 base 绝对化），**xueqiu** 帖子图两个来源接住（内联 `<img>` 原位转 markdown + `image_info_list[].filename`——RSSHub 同字段——追加为 `xqimg.imedao.com` URL；CDN 对真图未实测，fail-open 兜底，出现真实 403 再入门表）。**dedao 仍未接，已知缺口但不是回归**：`content` 字段原样透传（HTML 不剥不转），修复需要真实付费内容样本定形状——勿盲改。变异验证过的测试地板：`attach-site-images`（handle() 级：锚点+字节+门生命周期 / 非门域不碰 DNR / 全失败 fail-open 且规则不泄漏；另含用户 2026-10-15 令「写上测试用例把底兜住」后新增的**链路节**——jsdom 驱动真实 `activeZhihuFetch`/`extractZhihuArticle`、只 stub 网络，产出喂真实 ATTACH_PAGE，加被动路径 toText 绑定的源码 lockstep pin。钉住的教训：落库桩测试天然喂手工提取结果，提取侧能力丢失时照样绿——站点能力必须有一条只 stub 网络的链路测试）、`site-content-scripts`（转换器，jsdom）、`lib-page-images`（门表）、`lib-attach-modes`（caps 集合）。

## 延迟入库附加家族（2026-09-20 重构批）

五个延迟入库 case（`ATTACH_SCREENSHOT_CONFIRM` / `ATTACH_PDF_CONFIRM` / `ATTACH_OFFICE_CONFIRM` / `ATTACH_ASR_CONFIRM` / `ASR_FRESH_URLS`）原样搬进 `lib/handlers/attach-confirm-handler.js`（`handleAttachConfirm` + `ATTACH_CONFIRM_TYPES`；`handle()` 用一次 `has()` 路由）。它们是一个家族——各自收尾一个面板发起的延迟附加管线并落库——存储配方（attachId 盖章 / 条目组装 / 追加 / boundUnseenImageBytes / 摘要踢一脚）单点在 `lib/handlers/attach-store.js` 的 `storeAttachment()`。行为 pin（同一批 confirm 测试）：screenshot 传 `summarize:false`；ASR 传 `summarizeText`（预提示字幕稿，防 VIDEO_NOTE_HINT 顶翻阈值边界）；office ext 缺省时 header 不带格式注。五份内联模式能力表 + 延迟派发键合为一张表 `lib/attach-modes.js`（`ATTACH_MODE_CAPS` + `DEFERRED_HANDOFFS`），ATTACH_PAGE 与 attach-orchestrator 共读；asr-pending **刻意不是表行**（它的 handoff 是行为性的，需要 `all.asr` 设置）。`lib/constants.js` 持有共享的 `VIDEO_NOTE_HINT`/`PAGE_CONTEXT_PREFIX`。

`readTextPrefix` 按字节分块解码 UTF-8，到达上限时取消读取。站点指令先读至多 32 KiB，再去除首尾空白并保留前 8,000 个字符。小宇宙节目页只在前 3 MiB 内查找音频。Bridge 和 OpenCode 的错误摘要最多显示 300 个字符，旧桥图片上限判定检查前 32 KiB。

## PDF 图形抽取（视觉附加，2026-09）——两个调试故事

wasm markdown 转换器与 pdf.js `getTextContent()` 都是纯文本：栅格图与矢量图会被静默丢掉。opt-in 的 `opts.extractFigures` 路径（`extractPdfFigures`）检测含图页、**裁剪真实图区**（非整页渲染）、配对 caption，产出 `figureImages` `[{url, caption, page}]`。检测（`classifyPageOps` 纯函数，每页一次 `getOperatorList()`，检测期不渲染）：有任一栅格图像 op，或矢量 op ≥ 40 且文字 op < 40（图表签名），即含图页。唯一漏网——高文字矢量页（vec≥40 且 text≥40，matplotlib 图的轴标签把文字顶过阈值）——只对这类歧义页用 `getTextContent()` 查 `Figure N` caption 定夺（控制成本；无 caption 的高文字矢量页——表格、划线伪代码框——被正确排除，朴素的 vecOps-only 门会误收它们、让它们在预算内挤掉真图）。

**选图按文档序（页升序），不按密度**——早期 signal-desc 设计的真 bug：signal（图像 op ×3 + 矢量 op）让矢量图（50–200）压过栅格图（3–6），紧预算下栅格图全灭。阅读序选择对各类图更公平；砍谁由预算决定（可预期地砍后章的图）。预算：`FIGURE_MAX_IMAGES=30`（每张图是每轮重发的 ~1K token 图像）、扫描 ≤ `FIGURE_MAX_SCAN_PAGES=200` 页、每页 ≤ `FIGURE_MAX_PER_PAGE=2` 张；`Array.sort` 在 Chrome 114+ 稳定，选择序=输出序。

**故事一——飞出页外 25 倍的 bbox（一个根因，三个「独立」bug）**：`extractFigureBboxes` 沿算子清单维护图形态 CTM 栈；首版做了**前乘**（`args × CTM`，PDF 教科书约定）。canvas/pdf.js 算子语义是**后乘**（`CTM' = CTM × args`）：前乘把 scale 复合进了 translate，所有 bbox 飞出页外 ~25 倍，每张图都退化成整页兜底渲染。表象——重复的相同缩略图、「Figure 1.1」没被检出、图渲染成整页——看着像三个 bug，全是这一个根因。修法：`multiplyMatrix(stack[last], args)`（标准积、列向量约定），用真实算子清单端到端验证（book.pdf 第 13/15/22/51 页；bbox 落回页内 10–15% 处、走裁剪路径）。追踪的 bbox 在 default user space（左下原点、旋转前——pdf.js **不**把 MediaBox/CropBox/`/Rotate` 烘进算子清单；视口在渲染时另行应用）——与 `getTextContent()` 条目位置**同一空间**，所以 bbox 与 caption 可直接配对、无需视口换算。`dedupeBoxesByName`（在 merge 与页配额**之前**）按 XObject objId（`paintImageXObject` 的 `args[0]`）丢弃同图重复——两次绘制同一张图（重复的 logo/水印、被引用两次的图），保留面积最大的落位；mask/inline 变体无名字、不动；末尾再过一道按字节的 content 级去重（同像素不同 objId；`toDataURL` 确定性）。`mergeBoxes` 把子图 a/b/c 的分离落位合并成一次裁剪（不动点循环）。

**故事二——那行没配上对的 caption**：`findCaptions` 给每张图配最近的匹配 `^(figure|fig\.?|table|图|表)\s*\d+` 的文字 run。首版度量是点到**中心**的距离——但 caption 左对齐在页边/图左缘，不在图正下方；book.pdf 第 15 页的「Figure 1.1」在图左缘下方 19u 处，到中心测得 119u，被拒——整条 caption 锚定桥无声失效。修后度量是点到**矩形**（最近边）距离，`maxDist` = 15% 页高封顶。

渲染：每页只渲一次 `FIGURE_RENDER_WIDTH=1000px`（scale 上限 2×、白底填充——PDF 没有背景，透明页在 JPEG 里会黑底黑线）；bbox <2% 页面积跳过（装饰件），≥60% 或裁剪退化（<20px——错误的 bbox）转整页兜底；每张图长边压到 `FIGURE_MAX_LONG_EDGE=1568px`（视觉 token 成本随分辨率走，且图从历史每轮重发——上限跨会话复利）。每次调用换新字节缓冲——pdf.js 会 detach 传入的缓冲。

**存储形状与 ATTACH_SCREENSHOT_CONFIRM 完全同构**：`## Figures` 小节按序列 caption 进 `finalText`；条目 `content` 变 `[{type:'text'}, …{type:'image_url'}]`，图像块顺序=图节顺序（caption↔图配对保住）；空/缺图保持纯字符串形状、历史保持均匀。Hermes 经 `buildRunsConversationHistory` 转 `input_image` 拿到图；非视觉后端无视之。`maybeSummarizeAttachment` 的重写保留既有 `image_url` 块（`[{text: 压缩体}, …原块]`）——若摘要把 caption 压掉，条目退化为「压缩正文 + 按序无标签图」，仍不劣于纯文本 PDF。**2026-10-21 最终裁决：PDF 与博客同构**——PDF 图照常提取、附带，并用 `[图N]` 引用；自动裁剪出错是**检测质量问题，正向修**（bbox/caption 配准），不要靠删掉引用契约绕过。`parseFigureLabels` 额外兼容短暂过渡期的 `## Attached PDF figures` 无编号格式，窗口内产生的历史条目仍能压缩。

**已知边界（刻意的中道路线）**：caption 锚定在**没有页边界**的前提下给出图↔文对应——wasm `processPdf()` 返回**一整块**无页边界的 markdown（`\n\n` 与段落换行不可区分；用 2 页 fixture 探针实证），逐页抽取（`processPdf(bytes, {pages:[i]})`）每次重解析整个 PDF（实测 ~10× 单次——不可扩展）；pdf.js 逐页文本便宜、能给真标记+真穿插，但牺牲 wasm 的表格/标题质量。无编号 caption 的图退化为页码锚；多栏阅读序不重建（单栏 y 序，与 v1 一致）。

**PDF 治理批（2026-10-23，opendataloader 移植）**：扫描件兜底随附前 ≤12 页页图供视觉模型直读（`[PDF file` 前缀 note 保留）；页眉页脚行跨页两票去重；run 去重 + <1pt 微字过滤；U+FFFD 占比 ≥0.3 时在 SW console 打旗标。完整研究：`docs/opendataloader-pdf-borrow-study.md`。

测试：`test/lib-pdf-extractor-figures.test.mjs`（合成 fn/text 数组上的纯函数矩阵；save/restore 用例能区分前乘/后乘约定，回退即红）+ `attach-pdf-confirm`（存储形状、裸字符串归一、图过摘要存活）；真实渲染路径需要浏览器（注入 `opts._extractFigures` 测试缝）。⚠ `FIGURE_TIMEOUT_MS=90_000` 的定时器必须在 `finally` 里清——悬着的 90s 定时器会挂住 Node 测试跑者。

**2026-10-28 表格页整页附加。** 带 "Table N" 标题的矢量表格页本就走整页渲染进 `[图N]`，真正的缺口是无标题表格页：wasm markdown 对表格是 lossy 序列化，引擎 layout 明明标了 `pagesWithTables` 却只当元数据透传。OpenRouter 抽表教程（2026-10）实证「模型读页图对复杂表格碾压文本层解析（644/644 单元格，含斜扫与合并单元格）」后补上：`selectTablePages` 纯函数（页级去重 + 文档序 + 剩余 FIGURE_MAX_IMAGES 预算封顶——表格页绝不挤掉 figures）+ `renderTablePages`（figure pass 同款渲染尺度/JPEG 上限/逐页 fail-open，caption「Table on page N」），接线在 extractPdfContent 的 wasm 路径（扫描与 pdf.js 兜底路径无 layout 元数据，天然跳过）。地板：`test/lib-pdf-table-pages.test.mjs`。
## 追问卡（detail thread）：对齐面与边界

选区追问卡完全自包含（import 时自挂 `mouseup`/`scroll` 监听），但**刻意只在 builder/stream/chrome 层复用主聊天机制**。渲染走主聊天的 `makeStreamRenderer`（2026-09-11，替换私有累积循环）：推理模型的 thinking 本就随 delta 流到达（llm-client 对每种 apiStyle 都内联 `<thinking>…</thinking>`），此前缺的只是 UI——由此卡还白得 paced reveal 与中途干净拆除的 `.destroy()`。

**停止键**：流中 send 键换 ■（与主输入同款换形/脉冲）；点击发 `SUBCHAT_ABORT` 且**保留卡片**——有部分文本就地收尾（`subMessages` 保持 user/assistant 交替、线程可继续），零文本则删空气泡并弹回未答的用户轮（fail() 语义）。此前唯一的中止路径是关卡（整线程丢弃）。

**回复铭牌**：`SUBCHAT_DONE` 带 `providerLabel`/`providerKey`，用与 CHAT 完全相同的 `providerEntryLabel` + `resolveReplyModelOrEndpoint` 对（后缀映射单点在 provider-resolver.js）。`subchat-handler` **禁止按 `isHermes` 分支**——`test/subchat.test.mjs` 禁该 token，且正则锁死 `pushSubChatChunk(… SUBCHAT_DONE …)` 源码行（改行必同步改正则）。chip 前置为气泡第一个子元素，与主聊天同一惯例。

**滚动解耦**：`.detail-thread-messages` 设 `overscroll-behavior: contain`——卡是 `#messages` 里的嵌套滚动器，不加这条两边滚动器边界会互相链滚（用户报告的「滚动耦合」：读长卡把主会话拽走；卡也会吞掉本该滚主区的滚轮）。

**Agent 过程面（2026-09-11/12/13）**：subchat-handler 三个 agent 分支（Hermes runs / opencode / bridge）都推 `SUBCHAT_TOOL_PROGRESS` / `SUBCHAT_APPROVAL` / `SUBCHAT_CLARIFY`；卡内渲染与主面板同款的 pre-bubble 进度行与审批/澄清卡，按 `data-sub-id`（而非 tabId）pin（全部收敛进 `turn-chrome.js` + `tool-tier.js`，无卡内副本）。回复经 SUBCHAT 键孪生消息 `SUBCHAT_APPROVAL_RESPOND`/`SUBCHAT_CLARIFY_RESPOND` 中继；pending 条目存 subchat-handler 自己的 reqKey 键控 Map（`agentPendingKey(subId)`——2026-10-15 堆叠，见下）。finalize/stop/fail 跑 `clearTurnChrome(el)`。「思考中… Ns」等待指示器从发送跑到首个事件（agent 供应商每请求新建 agent，此前整个 prefill+推理窗口卡面全静默）。回合收尾对齐：TOOL_PROGRESS 文本累积、DONE 折成同一款 `<details class="tool-history">`（中止丢弃、仅 DONE 折叠）；`SUBCHAT_DONE.usage` 同时吃 OpenAI 与 Hermes runs 两套字段，渲染同款 token chip（t/s + 时长）。

**并发审批堆叠（2026-10-15，qoder 现场报告）**：审批/澄清 pending 条目曾按 surface 单槽键控（`pendingApprovals.set(tabId, …)`），且 `showApprovalCard` 开头就 `removeAgentCards()` 清场——同一 surface 的第二个并发审批事件会覆盖第一条（requestId 永久丢失、agent 干等），旧卡从 DOM 消失，还有窄竞态：应答在途时槽位被覆盖，给 A 的「允许」错配到 B 的 requestId 上。桥侧先把自家适配器的审批串行化（agent-bridge v0.9.0——消灭了现实触发点，但那是兼容层不是治本）；browsa 随后治本：每条 pending 按 `agentPendingKey(scope)`（`<tabId|subId>::<seq>`）键控，APPROVAL/CLARIFY chunk 带 `reqKey`，卡片**堆叠**（按 reqKey 去重、插到最后一张卡后保持请求顺序），`APPROVAL_RESPOND`/`CLARIFY_RESPOND` 按 reqKey 精确路由、答成即删（失败则条目与卡片都保留供重试），回合收尾/中止按 scope 清扫，STREAM_PEEK 的 in-flight 分支返回 `pendingAgentCards`——面板重开时流正停在等审批会把未决卡重新挂上，而不是留下一个只能等 idle-stop 收尸的无人可答回合。行为地板：approval-clarify.test.mjs（reqKey 路由/答成删/PEEK 补挂/创建点 pin）+ lib-detail-thread.test.mjs（两事件→两卡→各答各的，变异验证）。

主聊与追问共用 `createAgentPending`。每次收到事件都先核对当前回合的所有权，再生成请求键、保存回复路由和显示载荷，最后通知面板。两个入口分别管理自己的未决请求和推送通道。桥接审批复用发起回合时选定的端点和密钥。

**↑/↓ 召回自有 scope（2026-09-21 用户拍板；ADR-0006）**：卡输入有自己的召回清单（`createInputHistory({storageKey:'subchatInputHistory'})`，模块级、所有卡共享——每张卡各一份空清单会让 ↑ 毫无用处），与主 composer **刻意分离**：卡内 ↑ 只召回追问，绝不召回主聊天发送。`send()` 先 `pushInputHistory(q)` 再 `resetHistoryNav(input)` **然后才清空**——顺序有讲究：reset 会把 pre-nav 草稿写回输入框，反序会把已清空的输入又填上。草稿现在随卡片一起持久化（见下条）；召回表仍是独立的 storage key/scope。

**跨侧栏关闭的持久化（2026-10-20，用户报告「关掉 side panel 再打开追问就没了」）**：关闭侧栏会销毁整个面板文档，卡片此前因此消失。现在卡片状态（引用、显示消息、wire 转录、草稿、高度、宿主指纹、锚点）由 `lib/sidepanel/detail-thread-store.js` 快照进 **`chrome.storage.session`**（key `browsa.detailThreads.v1`，按 subId 一条、上限 12、写入串行化、失败 fail-open）。`restoreDetailThreads()` 在 `renderHistory()` 同步绘制之后按 `hidx` + 宿主 raw 的 FNV 指纹重找气泡（卡片打开时回复还在流式生长则用 `hostPrefix` 兜底），再按 `anchorPath`（子节点索引链）重找段落/`li` 锚点；宿主彻底找不到时卡片留在消息流末尾，不静默丢弃。`renderHistory` 的异步 `renderSafe` 升级会整体替换气泡 innerHTML，`runUpgrade` 因此先记下每张嵌套卡的锚点路径、升级后重新插入；同步渲染缺少锚点块而暂落在气泡后的卡，也会在全量渲染就绪后按 `card.dataset.anchorPath` 移回真正的 `li`/段落。面板卸载时 `pagehide`、`visibilitychange`（hidden）与 `unload` 都会 flush——**Chrome 关侧栏时不保证触发 pagehide**，这也是流式文本改为**首块立即落盘、其后 400ms 节流**的原因（旧的 1s 防抖在流式中途关面板会让整段已到文本丢失）；`pagehide` 另外负责停端口/SW_PING/pacer。恢复出的 `inFlight` 回合按 `stopTurn` 语义用已流式文本收尾并补发 `SUBCHAT_ABORT`（旧后台 run 已没有端口接收 DONE）。删除记录的入口：关闭卡片、宿主消息被删除/重新生成/编辑重发（`closeDetailThreadsIn`）、清空或切换会话（`clearDetailThreads`）。粘贴图的 data URL **刻意不落盘**——一张卡最多可带 8MB 图，而 session 桶只有 10MB，写爆会连累整个 key、连文字线程一起丢。它仍**不是**主历史或已保存会话：只活在当前浏览器会话，浏览器重启即消失。

**引文高亮与折叠（2026-10-21，用户要求「选中的部分保持高亮；卡片可折叠、也保留 X」）**：选区原文通过 **CSS Custom Highlight API** 在宿主回复里持续高亮——整个模块注册一个共享 `Highlight`（名字 `detail-thread-quote`），CSS 用 `--gold`（页边批注色）着色，并保留纯 `rgba` 回退——某些引擎不接受 highlight 伪元素里的 `color-mix()`/`var()`。卡片引用块也加同一金色底，原段落滚出视口或自定义伪元素没画出来时仍能看到高亮。DOM Range 会随节点重建而失效，所以记录里存的是数字文本偏移（`highlightRange`），每次 innerHTML 被替换后由 `refreshDetailHighlights(bubbleEl)` 重建 Range：历史 `renderSafe` 升级、主聊天 DONE、错误重渲、面板恢复四处都接。偏移因 provider 铭牌/时间戳等 chrome 文本差异漂移时，回退到按**渲染文本指纹** `highlightRange.text` 在渲染文本里查找。**校验必须用渲染文本、绝不能用引用文本（2026-10-21 真 bug）**：含行内公式的选区有两种文本——引用/模型侧是 LaTeX 源码（`$x=2$`），气泡里画的是 MathML+HTML 两份字形（`x=2x=2`）；拿引用文本校验会把正确 range 判成漂移并丢弃，主对话高亮静默消失。创建时把 `range.toString()` 存进记录（上限 600 字符），只有旧记录没有该字段才回退 `quotedText`。高亮底色提高到 38% 金色——刻意强于卡片引文的 20%，后者在浅色主题下容易被读成「没有高亮」；纯 `rgba` 回退同步保留。**任何替换气泡 innerHTML 的渲染路径都走 `swapBubbleContent` 事务（2026-11-03；内部 `captureDetailCardsIn` 捕获 → 替换 → `reinsertDetailCards` 重插 → 刷新高亮）**——旧的逐点 capture/reinsert 配方在八个调用点间已经漂移；`moveSiblingDetailCards` 负责把同步渲染缺块时暂落后气泡的卡移回锚点。**锚点定位以文本为主、子节点索引为辅（2026-10-21 用户报告「重开后卡片跑到整条回复下面」）**：`renderHistory` 先画快速渲染、后升级全量渲染，带 `<think>` 的回复在两者里块结构不同（快速渲染是多段正文，全量渲染是一个 `details`），按旧渲染记下的索引可能指错或越界；越界就退回整条气泡之后，而纠正它的 `moveSiblingDetailCards` 只在气泡被 IntersectionObserver 升级时执行（气泡在视口外时一直错着）。现在记录额外保存锚点块的规范化文本（`anchorText`），恢复/重插/升级回位统一走「文本匹配优先、索引路径回退」`resolveAnchorFor`；旧记录用 `highlightRange.text` / `quotedText` 当定位串。宿主气泡匹配同理：`hidx` + 指纹都对不上时，只要该 `hidx` 的气泡确实含保存的选中文字仍认领它（流式中途开的卡指纹会停在半截回复上）。卡片头部新增折叠按钮（chevron），折叠后只保留引用；折叠态与拖拽高度随卡片持久化，X 仍然关闭卡片并中止在途回合。真正的侧栏重开（新文档、没有活卡）时，恢复的卡一律自动折叠，让高亮的回复保持可读；同一文档内的 `renderHistory` 恢复则保持卡片当前的开合状态。**选区按钮回归（2026-10-21）**：按钮元素只创建一次，旧版 mousedown 闭包了**第一次**选区的 range/bubbleEl——之后每次选中都会高亮/锚定第一次那段文字（用户报告「高亮没了」）。现在每次 mouseup 刷新 `pendingSelection={bubbleEl, range, text}`，mousedown 只读它。jsdom 没有 `CSS.highlights`，测试用极简 Highlight 替身并断言恢复后的 Range 文本。

**回复里的图片就地拖拽缩放（2026-10-23，用户要求：点击图片已经能放大，还想拖拽改大小）**：这是两个不同的面，别混。点击图片打开的是 `sidepanel.js` 里的 `<dialog>` 查看器（滚轮/触控板以光标为中心缩放、放大后拖动平移、双击切换——物理在 `lightbox-zoom.js`，走 `transform`，关掉即还原）。`lib/sidepanel/image-resize.js` 改的是图片在**回复正文里的布局宽度**：悬停到可缩放的图上，右下角浮出一个小手柄，左右拖动定宽度，重开面板后仍是这个尺寸。承重约束：(1) **尺寸是数据不是 DOM 状态**——流式渲染、DONE、retry、历史重载都会 `innerHTML` 重建气泡，所以宽度按 `imageSizeKey(img)`（`src` 的 FNV 指纹 + 长度）存进 `chrome.storage.local['browsa.imageSizes.v1']`（内存 `Map` + 400ms 防抖落盘 + 240 条上限 + fail-open），新 DOM 上由 `applyStoredImageSizes(root)` 重放。**重放的唯一挂点是 `finishBubble`**（C3 四条完成路径共用的收尾）；首屏另行覆盖——`renderHistory` 的同步 `renderStreamingSafe` 不走 `finishBubble`，所以 `initImageResize` 会等 `loadImageSizes()` 后对整棵树重放一次。(2) **百分比不是像素**——侧栏宽度可变，像素值窄栏溢出、宽栏偏小；比例夹在 `[0.15, 1]`，应用时同时写 `max-width:none; max-height:none; height:auto`，否则 `.inline-fig` 写死的 260px 上限会把每一次「拉大」静默吃掉。(3) **点击仍归灯箱**——位移超过 `RESIZE_DEADZONE_PX` 才算 resize，松手置 `suppressClickUntil` 在捕获阶段吞掉尾随 click（真机验证：拖拽从不弹查看器，普通点击照常放大）。(4) 小图（`MIN_RESIZABLE_PX` 64，优先显示宽度、jsdom 退回 `naturalWidth`）不给手柄——把图标拖大只会毁排版。(5) **不能留孤儿手柄**：每次重放都 `hideHandle({immediate:true})`（它参照的 DOM 已经没了——真机复现过旧角落上的孤立圆点），另外 `root` 的 click 捕获、`scroll`、`visibilitychange`、`window blur` 都是兜底收起门（灯箱一打开，底下那张图就不再收到 `pointerout`，只靠指针路径会漏）。(6) 用户贴图（`.msg.user` → `.msg-images`）不在这个面里，只有 `.msg.assistant` 里的图会缩放。纯函数（`clampResizeRatio`/`ratioFromDrag`/`keyboardDelta`/`isResizableImage`/`imageSizeKey`）导出以便无布局单测；DOM 装配只断言接线，真实手感由 headless Chromium 扩展探针兜（拖拽变窄 / 内联百分比 / 松手不弹灯箱 / 落进 local storage / 普通点击仍放大 / innerHTML 重建后重放，六项全绿）。Tests: `test/lib-image-resize.test.mjs`（含 CSS lockstep：静止时 `pointer-events:none` 让点击穿透、`.visible` 才接收指针、热区靠 `::after{inset:-9px}` 外扩）。

**引用图片：选区里的图（2026-10-23 用户报告「追问在选择的时候，似乎没有把图片也选进去」）**：`sel.toString()` 与 `selectionTextWithMath` 都看不见 `<img>`，而回复里的 `[图N]` 内联缩略图（render.js `decorateFigureRefs` → `.inline-fig`）本身就是 `<img>`——旧实现下选区盖住图片时图会静默丢失，**只圈一张图、一个字都没选到时连「追问」按钮都不出现**（空 `sel.toString()` 直接 return）。`handleAssistantTextSelection` 现在额外跑 `imagesInRange(bubbleEl, range)`（按 `range.intersectsNode` 命中、文档序、去重、只收 `isAgentImageUrl` 形状——`blob:`/相对路径在捕获时就丢，它们永远发不出去）。结果经 `pendingSelection.images` → `openDetailThread(..., quotedImages)` → 记录字段 `quotedImages`；卡片在引用块下渲染 `.detail-thread-quote-imgs`（同款 `.imagepreview` 视觉但不带 × —— 选区是快照，不是待发附件），没有引用文字时整个 `.detail-thread-quote` 不渲染，改由 `card.classList.no-quote` 接手头部留白。**引用图每轮都随 SUBCHAT 发出，不只是首轮**：选区是整条追问线程的上下文，只发首轮会让无状态 LLM 腿在第二轮（「这张图还有什么问题？」）拿不到像素、静默退化成猜。张数/字节上限仍由 SW 侧既有 `pickTurnImages` 统一把关，面板不再自造第二套预算。模型面**刻意不写**「已随附 N 张图」：squilla 分支按网关契约丢弃图片，而面板无法判断 provider，写了就是假话——图片像普通附图一样随消息走，与主聊天粘贴图同语义。持久化对引用图封顶 `QUOTE_IMAGE_STORE_CHARS`（1.5M 字符），超预算的那张跳过而非截断（图片不能截），因为 `chrome.storage.session` 是全扩展共享的 10MB 桶。粘贴图仍不持久化。已在真实扩展里验证（headless Chromium + `--load-extension`、真 side panel、真 Selection/Range）：按钮出现、引用缩略条带上图片、发出的 SUBCHAT `images` 字段含该图。

**图片（2026-09-25）**：粘贴图走共享的 `lib/sidepanel/image-drop.js` 摄取管线，随 SUBCHAT 的 `images` 字段；subchat-handler 按供应商转发——LLM 走同一批 message-builder 构造器（各方言的多模态形状；纯文本输出逐字节不变）、opencode/bridge 直接收 `images`、**squilla 刻意丢弃**（网关合同把粘贴图留在 browsa 侧，与主聊天的 squilla 分支一致）。

**刻意不与 CHAT 合并的**：无 `appendToHistory`、per-subId agent 会话、上下文只限引用+问题（不带全量历史）——隔离是追问的产品承诺，不是技术债；复用只发生在 builder/stream/chrome 层。

**jsdom 测试坑**：结束一回合而不发 DONE/点停止/关卡，会泄漏回合端口的 20s `SW_PING` setInterval、挂死 `node --test`——每个 detail-thread 测试都必须拆掉回合（发 DONE、点 ■ 或关卡）。

**引用公式的提取与渲染（2026-09-26，用户报告）**：选区文本抓取从 `sel.toString()` 换成 math-copy.js 的 `selectionTextWithMath(sel)`——公式（含只盖到一部分、在公式内部起止的拖拽）吸附为整体并序列化成 LaTeX；`sel.toString()` 对公式拿到的是 MathML 逐记号换行的碎片，而这堆碎片**既是引用块的显示源、也是 SUBCHAT 的模型上下文**。没碰到公式时逐字等于 `toString()`。引用块挂载后跑 render.js 的 `renderMathInPlainText(quoteEl)`——刻意不走 renderSafe（全量 Markdown 会把引用里的普通文本再解释一遍）；delimiters 只认自家提取产物、落单 `$` 不动（成对字面 `$` 的假阳性理论存在，接受）。内核 `mathifiedSelectionFragment` 与复制路径共享，且对 range 的**克隆**做 expand——旧复制路径直接 expand 活动选区，复制半个公式会让用户的可见选区跳变。

## 2026-10-21 发布前审计（0.44.3 → main）

这轮把已发布 0.44.3 到 main 的全部差异逐块审了一遍，修掉了一批单元测试看不见的失败。承重不变量：**活着的聊天回合永远不会被 GC**（agent 工具调用与等待审批的回合超过 10 分钟是常态），且所有权在 `finally` 里、per-tab map 被清理**之前**取快照（`ownsAtEnd` + per-tab `streamEpoch`）——正常长回合照常发 DONE，被新回合取代的旧回合在 persist 窗口里也不会把 DONE 推进新端口。行式 SSE reader 的 `TextDecoder` 改为每次调用新建（模块级共享会在并发 bridge/opencode 流之间泄漏未完成的多字节字符）。DNR 媒体规则只在浏览器启动/安装、或最后一个侧栏断开时清扫——**不再每次 SW 唤醒都扫**，那会删掉正在下载的 ASR 规则；`xiaoyuzhou` 不映射 rule id，`finally` 也不会再误删 B 站规则。X syndication 兜底恢复 `x.com`/`twitter.com` 的 host 门：任意 `/status/<数字>` 页面此前可能附上一条真实推文。

追问卡持久化现在有 sticky `closed` 标记 + Web Locks 跨文档写锁；`hidx` 缺失时按文本/前缀找回流式中途开的卡；孤儿卡不会被塞进无关回复；异步重渲期间被关闭的卡不会被重新插回。会话抽屉把「点击当前 active 会话」变成 no-op；排队追问落 `storage.session`，切会话时清空；抽屉 ↑/↓ 幂等且绑可聚焦的 row body。渲染侧：Mermaid 12 固定**顶层** `layout:'dagre'`（写进 `flowchart` 会被静默忽略）；表格单元格里的显示公式保持内联（只数公式之外的管道符）；Anthropic usage 合并 `message_start` 与 `message_delta`。存储侧：全 pinned 驱逐不删除本次保存的会话；恢复出的孤儿回合不再借用当前会话的 Agent 身份。

## 抽取前清理：三次把流程加固的事故

`preExtractCleanup`（概念审自 firecrawl 的页内 actions 系统——其实现整个活在远端 Playwright 服务里，browsa 从零重写）是主抽取前注入的 async MAIN-world 函数，3.5 秒硬预算、四个步骤：(1) 关 cookie/同意横幅；(2) 展开折叠的「阅读全文」；(3) 把滚动显现的区块扫过视口，再滚到底等懒加载内容；(4) 还原虚拟化信息流条目。一切失败模式都 fail-open 回既有抽取行为——绝不制造新的卡死态。

**事故一——hfviewer.com（2026-09-16，「Frame with ID 0 was removed」）**：该站的品牌链接是 `<a id="brand" aria-expanded="false" href="/">`——站在任何 nav/header 之外（`inChrome` 排除漏掉它）、又不含危险词，于是步骤 2 点了它、附加进行到一半整个 tab 跳回首页。真机逐一验证（Playwright + 真实扩展、每次只点一个候选）：七个候选里只有它会导航，加了守卫后同一次附加正常拿回文章。修法：**`safeClick` 拒绝一切可导航的锚**——带非 `#`/`javascript:` 的 `href` 的 `<a>` 永不点击（与 `interactiveSnapshot` 对自家控件用的同一谓词）。`safeClick` 是两个步骤共用的唯一卡点，所以步骤 1 的接受按钮扫描同享这道防护。

**事故二——labuladong.online（2026-09-16 同日，把三门全部加固）**：页面带着 78 个 `[aria-expanded=false]` 候选——76 个在 header/nav 里（被跳过），chrome 区外唯一带字的那个是侧栏「清除阅读历史」按钮（当时 `<aside>` 不在 `inChrome` 里），点击弹出破坏性确认框，Readability 把确认框当正文打了分（32 字符），自动级联塌缩成 12.4 万字符的全文墙。加的守卫：`inChrome` 对齐 `isChromeNoise`（补 `aside`、`[role="complementary"]`、`[role="search"]`）；`DANGER_WORDS` 增破坏性动词 清除/清空/重置/注销/退出登录/格式化 + 带词边界的英文（`\bclear\b`、`\breset\b`、`\berase\b`、`\bwipe\b`、`\bformat\b`、log out/sign out——词边界保证仅含「clear」字样的标签不被误伤）；每次展开点击后 `dismissOpenDialogs()` 关掉可见的 `dialog[open]`/`[role=dialog]`/`[role=alertdialog]`——优先点显式标着取消的控件（锚定的安全词表，绝不裸 confirm/ok），否则编程关闭 + 合成 Escape——并且**弹过框立即停止**本轮、`return actions` 前再重复扫一次；弹框的那次点击回滚 `expandedCount`，`dialogsDismissed` 遥测键仅在非零时出现（与 `feedItemsRestored` 同惯例）。零增量兜底自身抓不到弹框：React 应用把 dialog 文本预渲染藏在 DOM 里，弹框时 `textContent` 根本不变。已知边界留档：该站在内层 `overflow-y-auto h-screen` 容器里懒渲染正文、`window.scrollTo` 永远够不着——reader 只能拿到附加时已渲染的部分（飞书快路径同类问题；内层滚动器扫描是 future work，绝不静默重试）。

**事故三——antmicro.com/platforms/renode（2026-12-18，两层问题叠加；自动模式静默落到 DOM-tree 输出）**：该页是 SvelteKit 应用，`<body>` 用 `<div style="display:contents">` 包住整个页面。`display:contents` 元素不生成盒，按规范 `offsetWidth`/`offsetHeight` 恒为 0；`extractInPageWorld` 的 hidden-mark 把这个包裹层判成零尺寸隐藏盒，克隆体一个字符不剩，Readability 什么都没返回，自动模式就落到 DOM-tree 输出。修法：零尺寸子句跳过 `display:contents`——只跳这一个子句、绝不跳整棵子树：带文字的后代仍逐个判定，所以这种包裹层下的隐藏文字照剥不误（由跑真实函数的测试钉住；早先那条 CSS 隐藏测试是自己重写了一遍循环，看不到这个缺陷）。包裹层保住后，阅读模式只拿到 797 / 约 7.4K 字符——第二层：该站把约 30 个区块放在首屏之下、维持 `opacity:0`，等 IntersectionObserver 滚进来才显现，而 hidden-mark 剥掉仍透明的文字是对的。于是步骤 3 在懒加载轮次之前加了一道**滚动显现扫描**，以至少 300 字符为门：候选是带文字、计算值 `opacity:0`、有布局盒、整体位于视口之下的最外层元素（首屏之内的用户已经滚过了；与视口相交的是永久透明的浮层，比如未激活的轮播页；零尺寸的盒子是折叠的手风琴/标签页面板，点开才显示，滚过去永远不会）。每一步把下一个候选完整停进视口——过高的底部对齐，连要求 100% 可见的观察器也能触发——已被本步覆盖的候选直接跳过——然后等三帧动画（第 1 帧排入页面观察器任务，任务在第 2 帧前执行，切换后的类在第 3 帧生效）。按帧等待是必要的：固定 90 ms 的等待当时只能把该页需要的 20 步塞进去 19 步，每次都丢掉最后一节。**文档隐藏时不扫描**：没有动画帧和 IntersectionObserver 回调，什么都显现不了；后台标签的定时器又被节流到约一秒一次，扫描白耗 3.1 秒预算、一无所获，还把懒加载轮次挤掉（真实扩展实测，页面标签排在另一个标签之后；加门禁后懒加载轮次先执行，附加开始 0.9 秒后位置已还原）。翻页抓取与后台副本交互都是 `active:false` 开标签，因此永远不扫描。用真实扩展（loadUnpacked，页面标签在前台）在四种设置下验证（原样、样式表 `scroll-behavior:smooth`、同样的内联写法、横向偏移 300 px 起点）：各 7448 字符，页面恢复得和附加前一模一样。

**滚动抑制必须用 `opacity`，绝不用 `visibility`**（同一站点）：滚动阶段自 2026-09-14 起信号门控（用户报告「附加时看页面自己动很瘆人」——没有滚动显现/懒加载/虚拟化信号的页面一像素不滚），需要滚时文档被短暂抑制绘制。最初的抑制用 `visibility`——它是**可继承**属性，会翻转全页每个元素的计算样式，而滚动显现类网站恰恰编排这个属性：竞态让文章子树在滚动后卡在计算值 `visibility:hidden`，用户页面白屏、`extractInPageWorld` 的 hidden-mark 也被弄瞎（它随后「正确地」把文章判为隐藏、杀掉 reader 模式）。`<html>` 上的 `opacity:0` 让整棵子树不绘制而不碰任何后代计算样式；`finally` 恢复 + 8 秒 page-world `setTimeout` 保险；`scrollX`/`scrollY` 必还原；页面持续增长时最多 `MAX_ROUNDS=3` 轮。

**滚动阶段的每次 `scrollTo` 都必须带 `behavior: 'instant'`，且该阶段绝不改页面样式（2026-12-18）**：CSS `scroll-behavior: smooth` 下每次 `scrollTo` 都是动画，扫描的三帧一步在视口到位前就往下走，位置还原在抽取开始时还在飞行中——同页实测：11 个区块没显现、7448 字符只剩 4978，页面停在 8374 px 处。`scrollTo({ behavior: 'instant' })` 不管页面 CSS 写什么都直接跳。第一版修法是在 `<html>` 上内联覆盖 `scroll-behavior`、事后移除；真实浏览器里实测，这会抹掉页面自己写在那里的声明（页面自带的内联 `smooth` 掉回 `auto`），当天即被替换。即使用户把页面横向滚过，扫描也从左边缘开始——横向偏移 300 px 时多出两个区块始终不显现（横移的视口把它们裁掉一角，要求完全可见的观察器不触发）——收尾时两轴都还原；旧还原总是把横向位置归零。

事务性裁决：该流程**无条件运行、无用户设置**（`autoCleanBeforeExtract` 开关曾短暂存在，用户明令删除——硬编码默认行为，不加没人要的开关）；只在 `runGenericExtraction` 内运行（YouTube/Bilibili/XHS 站点快路径与 PDF/截图/选区都在 `extractActiveTab` 提前返回、到不了这里）；`loadSiblingFn` 的函数提取正则必须容 `async function` 声明——原来的 `function NAME(…)` 模式漏了关键字，会把 `preExtractCleanup` 带 await 的函数体在测试运行时搞成 SyntaxError（`(?:async\s+)?function`——向后兼容，惠及未来一切 async MAIN-world 注入）。

## 2026-10-17 全库优化审计

一轮覆盖面板 UI、后台/存储、渲染、内容脚本、测试/构建/依赖的完整审计落了一大批结构性修复。以下裁决未来不得静默回退：

**CHAT handler 的按回合状态归属。** 同一个 `tabId` 可能出现第二个回合（面板的 in-flight 门在某个 `await` 之前，双击可以钻过去；重放/重分配是另一条路径），两轮会写同一组 per-tab 槽位（`chatControllers`、`streamState`、`idleTimerResetters`、`activeRunIds`）。旧 `finally` 无条件全删，于是**先结束**的那轮会销毁**较新**那轮的取消句柄（Esc 不再中止它）、idle 重置器（长工具调用被 5 分钟误杀）和累计文本（resume 显示空气泡）。现在 `initStreamState` 返回状态记录，所有清理点过 `ownsStream()` / `ownsController()` 门；Hermes run 另存本回合自己的 `ownRunRecord` 而不信任共享槽位。地板：`test/chat-turn-ownership.test.mjs`（驱动两个真实并发回合）。

**共享 SSE 骨架的 reader 生命周期。** `openSseStream` 的读循环包在 `try/finally` 里并 `reader.cancel()`。fatal provider 事件（`run.failed` / `response.failed` / `error`）是从 `parseEvent` 里抛出的——也就是读循环正挂在两次 read 之间——包之前 HTTP body 会一直开着（服务端可能继续生成/计费），reader 挂到 SW 回收。

**行式 SSE 传输单点。** bridge-client 的 `POST /turns` 与 opencode-client 的 `/event` 各自手写过同一个循环（read 与 abort promise 竞速、增量解码、按 `\n` 切、去尾随 `\r`、逐行分发）。`lib/sse-reader.js` 的 `readSseLines` 拥有这段传输，客户端只留各自的词汇表。llm-client 的 `sseEventName()` 同理是 chat/responses/anthropic 三个解析器取 `event:` 行的唯一实现。**2026-11-03 加深**：`createSseAggregator`（帧聚合 + 在事件边界丢弃坏帧，2026-11-03 审计批引入）与五件套消费侧编排（aborted 标志 + abortPend + 聚合器组装 + EOF flush + finally cancel）收进单一入口 `readSseEvents(body, {signal, onEvent, onHeartbeat})`——这套编排此前逐字复制在两个客户端里且已漂移（opencode 的 cancel 不在 finally 里）。`sseDataPayload` 从 llm-client 移进 sse-reader（108 行的叶子不该为 10 行纯函数反向 import 1107 行的协议模块；llm-client 改为 re-export）。**`onHeartbeat` 不再改变帧语义**：注释行先 dispatch 待决帧边界、再触发心跳——此前传了这个回调会让注释行静默变成非边界，在无空行分隔的流上于 bridge 模式复活坏帧毒化类。

**MAIN-world 站点脚本共享一个 relay。** 十个站点拦截器各带一份逐字相同的 `relayToHost`——线格式改一次要改十处，正是 v0.19.1 MAIN-world 迁移里已经杀死过这条通道的那类漂移。现在由 `lib/content-scripts/site-common.js` 拥有，manifest 在每个站点条目里把它**排第一**（顺序由 `site-content-scripts.test.mjs` 断言；漏插或错序会让每个拦截器在第一次推送时抛错）。

**存储：session store 扫描改索引，搜索摘要收小。** agent 身份启动时用 `chrome.storage.session.get(null)`，这会连带反序列化同 store 里的站点缓存条目和 durable 在途回合记录（每 tab ≤512KB 尾部）。新增 `browsa.agentSessionKeys` 索引把扫描限制在自有键上，全量读只保留为一次性 legacy 迁移。另外每个保存会话的 `textDigest` 上限从 100K 降到 16K：100K 时 50 个会话的索引可达 ~5M 字符，而每次 append/置顶/改名都会全量重写索引，把 split-key 布局的收益吃掉了。

**站点缓存按 host 选源。** 条目只按 `tabId` 键控，而每个站点的推送都落在同一个 tab 里，于是「registry 第一个命中」会让同一 tab 内导航后旧站的 YouTube 条目遮蔽新站的知乎条目——合成器的 host 守卫随后拒掉它，附加静默退化成主动抓取。现在 `getSiteCache(tabId, url)` 选与当前 host 匹配的源，并把该 tab 里不匹配的条目判为 stale 删除。

**后台回合的原会话被删除。** 路由规则是「写进这轮**开始**时所在的会话」。原会话不存在时，旧兜底会追加到 LIVE history——把回复写进用户切过去正在看的那段对话，正是该路由要防的跨会话泄漏——而直接丢弃又违反「never silently drop a turn」。`storage.rescueOrphanedTurn(originId, entry)` 用原 id 重建该会话（抽屉里显示「Recovered turn (…)」），文本得以保留且不会出现在屏幕上。

**气泡加宽不再用 `:has()`。** 六个渲染器需要让 assistant 气泡拿到确定宽度（只有围栏、没有引导文字的回复否则会把百分比尺寸的 viewer 压成细条）。这原本是六条 `.msg.assistant:has(.xxx)` 规则；流式每帧都在改气泡 DOM，每次变更都让浏览器在祖先上重算这些规则。现在渲染器换入 wrapper 时给气泡盖 `.has-live-diagram`（`markBubbleWide`）；`render-contract-lockstep` 断言六处调用齐全并禁止退回 `:has()`。

**构建、打包与暴露面。** 所有 vendor 源都声明在 `devDependencies`，缺源现在**直接构建失败**（静默跳过会留下旧 bundle，其 CSP 补丁未必匹配新版本）。`build/entries/marked-entry.mjs` 把 marked 16 的命名导出重新挂成可调用的 default，保住渲染器与测试依赖的 `import marked from …` 契约。`package.mjs` 改成**白名单**枚举（manifest 引用 + 固定运行根），取代曾三次把开发物料扫进商店包的 deny-list；生成后另有独立 verifier 复核。Pages 部署排除 `*.md`（内部策略文档曾被公开可索引）与未被引用的宣传母版。`web_accessible_resources` 收窄到图标与语言字典——Readability/Turndown 由 SW fetch 后以文件注入，页面从不按 file URL 读它们。`connect-src` 的 `ws://` 收窄到 loopback（OpenSquilla gateway 默认值），`wss://*` 保留以支持远程 gateway。

**reader 模式的库注入不再 eval。** `ensureReadabilityInjected` 原来在被注入函数里 `fetch` + 间接 `eval`，而这受**页面**的 `script-src` 约束；没有 `unsafe-eval` 的站点（GitHub 等）会抛错，reader/auto 于是静默退化成 DOM-tree 抓取。现在改用 `chrome.scripting.executeScript({ files })` 注入 vendor bundle——页面 CSP 管不到——并有源码 pin 防回退。

## 2026-11-03 全库架构体检（深模块批）

两个提交（`231ae82` 审计修复 + `b6e287c` 加深批），按 improve-codebase-architecture 方法跑（深模块词汇 + 删除测试）：27 条发现独立核实成立，25 条修复各配先红后绿回归测试，2 条只报告不修（响应信封双层读法是成文裁决——统一属 ADR 级变更；squilla 上传 signal 穿透列为后续独立项）。以下结构性裁决未来不得静默回退：

**取消判定只有一个 owner。** `lib/abort-error.js` 的 `isAbortError(signal, e)`：`signal?.aborted` 权威（裸字符串 reason 如 `abort('user-cancel')` 让 fetch 以字符串本身 reject——没有 `.name`），name 命中盖嵌套超时 controller，**故意不做文案兜底**——旧的 `/aborted/i` 正则会把含 "aborted" 字样的真实 provider 错误误判为用户取消（错误卡消失、partial 以 interrupted 落库）。生产侧 fetch catch 归一是 llm-client 的 `classifyFetchAbort(e, signal)` 单份（此前四份拷贝散在各 await 点）；bridge/opencode 的内层 `abort()` 刻意不带 reason，让外层字符串 reason 活过二跳分类。chat 与 subchat 消费同一个谓词（subchat 此前只查 `e?.name`，其正确性全靠每个 adapter 各留一份归一拷贝）。

**回合归属在每个出口都完整。** subchat 的 `SUBCHAT_CHUNK/DONE/ERROR` 推送带 per-send 归属门——此前只有 finally 有门，停止后立刻重发的竞态会让旧流（从 `takeTurnUsage` 的 await 恢复）用旧全文定稿新回合的气泡。`STREAM_RELEASE` 带回合身份（第二个面板消费者迟到的 release 可能清掉新回合的状态连同其 durable 收尸记录）。`gcStreamState` 经 `clearStreamState` 删除，被 GC 的僵尸不会把 durable 镜像留在索引里等下一次 salvage 灌进错误历史。`wireChatStreamPort` 的 DONE/ERROR 终态清理（keepalive/GOODBYE/disconnect/controller 置空/RELEASE/reconcile/drain）进 `finally`——追问卡 finalize 早已修过的同一事故类，主聊天侧现在对称。

**气泡替换是一个事务。** `swapBubbleContent`（detail-thread.js）拥有每次 innerHTML 替换的 capture→swap→reinsert→refresh；八处手写配方已经漂移（cancelStream 缺 `refreshDetailHighlights`，Esc 取消后引文高亮静默消失）。选区门现在拒绝 `.detail-thread-card` 内的宿主——卡中卡重开面板后永远无法回锚（findHostBubble/anchorCandidates 只认顶层气泡）。

即使替换或装饰气泡时抛错，也要在卡片回位后用新文本节点重建引用高亮。重试清空内容时保留 `refresh: false`，等最终渲染再恢复。

**durable 回合同批加固。** `pushChunk` 在 bg 门**之前**记终态 tombstone（后台化的流曾在切回时搁浅）；`readDurableTurns` 跳过活回合（SW 醒来竞态曾删掉新回合的镜像）；溢出续写从裁剪后的 `activeHistory` 重建而非原始 `sendHistory`（续写曾再次溢出被静默吞掉）。

## 2026-11-05 复审（四路审查，30 项修复）

第二轮全库体检（四路独立审查：SW 核心 / 协议+存储 / 面板 / 抽取+站点，每条发现先对代码核实再写先红后绿测试）。2026-11-03 批的缝都守住了；残留的是**半应用的不变量**——门在孪生的一侧修了、另一侧漏了。以下裁决未来不得静默回退：

**身份门覆盖推送与注册、两个 handler 对称。** 主聊五个审批/澄清闭包与 RETRY/TOOL_PROGRESS/TS_STATUS 推送此前缺 subchat 已有的 `ownsStream()` 门——被取代旧回合的审批卡进了新回合端口/PEEK，RETRY 经面板 `onRetry` 擦掉新气泡。abort 路径的 `stopHermesRun(ownRunRecord || activeRunIds.get(tabId))` 兜底与自家注释相抵：per-tab 槽可能属并发新回合，现在只认 `ownRunRecord`。subchat 五处会话 map `setBounded`（opencode/squilla create、bridge onSessionId、hermes create、onRunId）全部先查 `owned()`——create 调用无 signal，stop→resend 后迟到 resolve 曾覆盖新回合会话 id、续进已中止的服务端线程。Tests: `chat-turn-ownership`、`subchat`、`abort`。

**路由旗标即时进 durable 镜像。** `REASSIGN_STREAM_SESSION`/`STREAM_PEEK` 改 `bg`/`originSessionId` 后立即 `scheduleDurableTurnFlush`——flush 此前只随 delta/tool-step，静默窗（等审批/长工具）被后台化的回合在 storage.session 里仍是 `bg:false, origin:''`，SW 死亡收尸进 LIVE history，正是 REASSIGN 要防的泄漏。`salvageDurableTurns` 在 `persistTurnEntry` 抛错（quota/锁）时**保留** durable 记录——旧代码写失败仍删唯一副本。Tests: `inflight-turn-salvage`。

**协议真值：不看长度、按行认名、容忍 CR。** ① `run.completed` 分歧时无条件下发 daemon 汇总 output——`output.length > messageTextLen` 门曾整段丢弃更短的改写答案（27 字旁白压过 18 字真答案）；落库/DONE 文本 = 纯权威 output（`parserState.authoritativeOutput`），不带旁白。② `makeChatEventHooks` 只按 `sseEventName(event)` 精确匹配——全文 `includes('event: …')`/正则曾吞掉**引用** Hermes 事件名的正文（问协议本身的开发者丢了答案）。③ 两个 SSE 读 loop 都归一 lone CR（规范：CR/LF/CRLF 皆合法），保留 pendingCR 边界持留——CR 分隔的流此前静默 `full=''`。④ opencode 的 abort 监听挂在 prompt POST **之前**（服务端异步受理；POST 在途 abort 让 apiFetch 先 reject 抛出、监听从未注册——agent 无头续跑）。⑤ bridge 服务端 `aborted` 终局抛 AbortError（对齐 runs 的 `run.cancelled`），不再把残片当成功 DONE 返回。Tests: `runs-api`、`llm-client-chat-reasoning`、`sse-reader`、`opencode-client`、`bridge-client`。

**时间戳重写按值找转写稿。** `buildTimestampRewriteHistory` 只匹配 `role==='user'` 且 `videoSrc.url`+`platform` 相等的 attach 条目——对象 `===` 曾命中上一轮 assistant 的盖章（storage 往返后是不同对象），重写请求只带旧回复不带转写稿，模型只能编造时间戳。Test: `chat-handler-internals`。

**Shorts 放宽补齐每一层。** 2026-10-20 的路径形 videoId（`/shorts|live|embed|v/<id>`）到了提取门与 `youtubeVideoIdFromLocation`，却漏了 ASR 移交（两个注入 func）、ASR_FRESH_URLS 自愈与 `videoAssetId`（Shorts 上传缓存键为空）——四处现全认路径形。pot 流 ASR 分支此前硬编码 `videoDurationSec:0`，90% 截断/完整度守卫在最常走的路上被关；player 响应捕获现在把 `lengthSeconds` 随流缓存（`__browsaPlayerDurationCache`），pot 分支读它。Tests: `attach-asr-closure`、`lib-attach-asr`。

**权威站点否决标记覆盖旁路合成器。** XHS（xhr 快路/DOM 路/重定位路）与飞书结果现在都盖 `siteSynthesized`——auto 的 <200 字符 jina 回退曾用更长的登录墙垃圾顶掉图多字少笔记/短文档（2026-10-16 短推文 bug 的同型姊妹）。YouTube/Bilibili 主动兜底 URL 门补上 X 2026-10-21 同款 host 锚（`evil.com/youtube.com/watch?v=…` 不再注入）。小宇宙缓存新鲜度门覆盖 `eid`（SPA 换集不重发 API 时曾以 B 集缓存键附 A 集音频、污染 30 天 Ark 缓存）。四个站点脚本顶层 `const siteCommon`（及 youtube 的 `BROWSA_CACHE_MAX`）改 `var`——SITES.md 重注入不变量，现对每个 `*-content-script.js` 有 pin。Tests: `page-extractor`、`lib-feishu-extractor`、`attach-page-video-fallback`、`site-synthesizers`、`site-content-scripts`。

**面板：按身份找，不按相邻猜。** `closeDetailThreadsIn` 扫过 DONE chrome 兄弟（token-usage / msg-action-row / choice-request）——流中开的卡被 usage chip 隔开后曾躲过消息删除、以孤儿卡复活。`showToolProgress`/`clearToolProgress` 扫过 `live-think` 块（渲染器把它插在进度行与气泡之间；DONE 留孤儿进度行、二次推送叠行）。追问卡粘贴门经 `ingestImageFiles` 的 `alreadyCommitted` 计入 `quotedImages`（引用图每轮随发；过了门的粘贴曾被 SW `pickTurnImages` 静默裁掉）。卡 `unload` dispose 拖拽并封旧闭包（`closed=true` + 清 saveTimer）——拖拽中 renderHistory 卸载曾让旧 mouseup 复活已删记录；`dispose()` 不再触发 resize 回调。`stopTurn` 首个 await 前认领结局（`inFlight=false`），`fail()` 对已被认领的回合 no-op——迟到 ERROR 曾二次弹掉 user 轮破坏 wire 交替。字幕抽屉刷新后对行重跑搜索（`_moveSearch` 曾越界抛错）。msg-search 不进 `svg`/`.katex` 包 `<mark>`（SVG 里的 HTML mark 不渲染——图标签整段消失）。会话重命名 Esc stopPropagation（取消重命名曾连抽屉一起关）。Tests: `lib-detail-thread-persist`、`lib-turn-chrome`（新增）、`lib-image-budget`、`lib-transcript-drawer`、`lib-msg-search`、`lib-sessions-ui`。

**小硬化。** mermaid-repair 带 `AbortSignal.timeout(60s)`（挂起 provider 曾把按钮钉到 SW 死——approval-relay 的 RELAY_TIMEOUT_MS 先例）；jina fetch 30s / GitHub raw fetch 10s 超时；qwen 任务轮询 sleep resolve 时摘 abort 监听（长任务曾累积数百闭包）；options ASR 未知供应商兜底读注册表默认（storage 归一为 qwen，UI 却显示 ark 配 qwen 字段）；provider 行级写收进 `storage.mutateProviders`——pingStates 链锁 + Web Locks 模式（`detail-thread-store` 先例），两个设置页签/快速连存不再交错 get→merge→set。Tests: `mermaid-repair`、`lib-github-extraction`、`options-provider-concurrent`。

**只报告不修（刻意）。** X syndication token 进制：真机探测端点当前对 base-6/base-36 token 应答一致（id=20 两者皆 200，已删推文两者皆 404）——公式确系 react-tweet `toString(6**2)` 误写为 `toString(6)`，但改了今天无可观测收益，留注不动。从 chat 请求体剥存储元数据键（providerLabel/videoSrc/…）与 2026-10-14 历史逐字随行 KV 裁决正面冲突——须用户拍板，不是审计能自行修的。YouTube stage2b 对 WEB pot URL 的 `fmt=json3` 改写不动（「阶梯勿乱动」裁决；该路是死胡同兜底）。

套件：2274 → 2306 全绿；check-compat 过。

## 2026-10-20 UI/UX 视觉审计（截图驱动）

这一轮不是「换皮」，是**把真实面板渲染出来逐帧找问题**：Chrome 无头渲染 dev-preview 的侧栏，420px 窄栏取多滚动位截图，再用 DOM 几何断言核对每一条结论。发现的全是真缺陷，不是审美偏好。

**大纲侧栏压在正文上。** 对话大纲（outline rail）的刻度是一条**浮在内容列右侧**的绝对定位条，窄栏下最后一行文字的最后一个字正好落在刻度上——截图里能直接看见。修法不是「把刻度挪开一点」：消息列右侧留出 20px **装订线槽**（`padding-right`），rail 用负 margin 伸进槽里，于是刻度画在页边而不是字上。实测重叠数从若干降到 0（对每个刻度矩形与每段文字矩形做相交判定）。改右 padding 必须同步改 rail 的负 margin，否则刻度立刻回到字上。

**化学结构图上方的巨大空白。** RDKit 把结构**居中**放进你给它的画布里，从不缩放去填满。酯化反应式被要求画进 389×280 的画布，四个片段横排只占约 69px——上下各空 190px，气泡里就是一个高瘦的空盒子。现在 `render.js` 的 `tightenSvgViewBox(svgEl)` 在 SVG 入文档后按子元素 bbox 裁 viewBox（背景 `<rect>` 不是墨迹，必须跳过），**width/height 属性要同步改**：它们承载 `height:auto` 解析用的内在比例，不改就还是旧高度。实测 280px → 69px。失败开放：无 getBBox（jsdom）/退化框/本来就紧 → 原样不动。

**Mol\* 的嵌入 chrome 是块白板。** `molstar.css` 把浅色调色板写死了（`.msp-plugin`/`.msp-sequence` 都是 `#eeece7`，残基字母是深棕 `#332b1f`），在暗色面板里就是一块贴上来的白板，残基字母还几乎看不见。覆盖写法固定为 **`.pdb-viewer .msp-plugin X`（三级）**：vendor 规则是两级，同级时 molstar.css 赢——它是运行时追加进 `<head>` 的，排在 `sidepanel.css` 之后。3D 视口底色不再硬编码 black/white，改读 `--bg-2` 令牌。

**层级与焦点。** 快捷操作条原本撑满宽度、45% 是空的（比对话本身还抢眼）→ 改成抱住药丸的胶囊；顶栏的模型选择器原本是只带边框的填充盒子、比 wordmark 还重 → 改成幽灵控件；输入框聚焦时是满饱和橙色描边（全屏最扎眼的东西）→ 改成中性边框 + 柔和光晕。焦点此前有三套（全局光环、金色描边、金色 outline）→ 统一成 `--focus-ring` 令牌 + High Contrast 兜底（forced-colors 会剥掉 box-shadow，没有兜底等于键盘用户没有焦点指示），文本框单独一套并与设置页对齐。

**z-index 阶梯。** 层级此前是随手写的数字，藏着两处事故：截图裁剪弹窗（模态）与抽屉同层；确认弹窗在 toast 之下（toast 会盖住用户正在回答的对话框）。现在层级全部走 `theme.css` 的 `--z-*` 阶梯，CSS 里不再允许裸数字。

**设置页页眉的「缝线」。** 那条虚线规则的注释说它呼应侧栏的 Margin Rail——而那个 Rail 早在 2026-09-23 就被删了（读起来像一条莫名其妙的竖线），回声比它的原型活得久。已改成普通发丝线，与侧栏顶栏一致。

**单元测试看不见的那一层，以及一个我自己引入的回归。** 上面每一条都是靠截图发现的——而单元测试层对「某条 CSS 规则破坏了属性语义」这一整类缺陷有结构性盲区：jsdom 把 `hidden` 属性当作无条件隐藏，`hidden` + 作者 `display: flex` 在 jsdom 里仍报 `display: none`（与真实浏览器相反），所以这一类只能靠真引擎看。2026-10-20 的审计当场抓到一个自己引入的回归：给 `.scroll-to-bottom-btn` 加 `display: flex`（为了把箭头居中）顶掉了 UA 样式表的 `[hidden]{display:none}`，「跳到最新」按钮在**空状态**（根本没有内容可滚）也一直显示——而当时 1937 项测试全绿。

因此新增了 `dev-preview/visual-check.mjs`（`npm run visual-check`）：真 Chromium + dev-preview 预览页，断言**渲染结果**（几何、计算样式）而不是 CSS 文本。**正则 pin 证明不了一条规则是否真的生效**——`display: flex` 满足任何正则 pin 却能毁掉界面。门禁自身也踩了两个坑，都写进了 AGENTS.md：静态服务器不设 `Content-Type` 时 Chrome 会拒绝执行 ES module、预览渲染成空页，而所有几何断言会「0 处重叠」地空洞通过；断言前不等对话真正渲染出来同样是空洞通过。**「看起来绿了，其实没测」是门禁最坏的失败形态。**

**「留在底部」的意图必须和几何分开。** 内容变高**不是**用户滚走了，但几何判断分不出这两者：mermaid/KaTeX/RDKit/Mol\* 都在首次滚动**之后**才解析并撑高内容，视口于是突然「不在底部」，之后所有判断都读成「用户滚走了」——**打开一段带图的对话，会停在离最新一条约 900px 的地方**。现在意图单独跟踪（`stickIntent`，lib/sidepanel/scroll-follow.js）：向上滚=放弃、在底部=恢复、内容迟到且意图仍成立=重新贴底；用户主动上滚后绝不会被拽回。重新贴底用 **MutationObserver 而不是 ResizeObserver**——滚动容器自身的盒子不变（只有 `scrollHeight` 变），观察它根本不触发。


## UI/UX 全量审计第二批：设置页、条件面、页面级面（2026-10-20）

第一批扫的是面板主界面。第二批把**平时看不见的面**全部渲染出来审了一遍（工具：`dev-preview/ui-gallery.preview.html`——一个用真实模块渲染错误卡 / 审批卡 / 澄清卡 / 工具进度 / 选项请求 / 多选条 / 搜索条 / 排队 dock / 灯箱 / 裁剪弹窗 / prompt 检视器的"陈列架"，加上两个并行审计代理）。

**设置页此前是全产品最弱的面**，这一批修掉的主要问题：

- **桥接服务商卡片的激活逻辑被复制了一份**，那份拷贝引用的 `name` 不在函数参数里——浏览器解析成全局 `window.name`（空串），于是 `cachedCfg.providers['']` 为 undefined，激活静默失效。因为正确的那份（`wireProviderActivation(card, name)`）也被调用，正常路径下"恰好"能用；但只要日后有人只调前者，桥接卡片就变成"点了没反应"。**重复即地雷，已删**。
- **`#asrDocLink` 的 href 可能为空** → 空 href 解析成当前页，点击等于重载设置页却仍长得像链接。没有文档 URL 时整条隐藏。
- **服务商标签条 `overflow: hidden`** → 服务商一多，**"＋ 新建服务商"这个唯一入口被挤出可视区**。改为横向可滚动 + ＋ 号吸右。
- **设置页没有全局 `:focus-visible` 规则**：链接与可聚焦的卡片标题回落浏览器默认环，表单控件却是 accent 边框——一页两套焦点语言；也没有 forced-colors 兜底（High Contrast 剥掉 box-shadow，键盘用户彻底没有焦点指示）。现在与侧栏共用 `--focus-ring`。
- **控件高度 26/31/36px 混用**（同一张卡里四个高度）→ 统一 36px。
- **标题层级倒挂**：卡片 h2 是 11px 灰 mono，内部组标题却是 12.5px 全黑——子级在喊、父级在低语。
- **"✓ 已保存"状态行在页面最底部**（1897px 页面的 1798px 处）→ 改底部居中的浮层提示。
- **同一动作两种权重**（系统提示词卡的「保存」实心、服务商卡的描边）→ 每张需要显式保存的卡都用主按钮。

**条件面与页面级面**：

- **审批卡的两个橙色实心按钮并列**：「允许一次」与「本次会话始终允许」权重相同，容易把范围更大的授权点成。现在只有「允许一次」是实心主按钮，更宽的授权是描边次级。
- **多选模式的复选框被面板左缘切掉一半**（`left:-22px` 而消息列只留 14px 左边距 → 落在 x = -8）→ 多选模式给消息列开一列凹槽，复选框进槽、顶对齐。
- **选区工具条的 `.btn-ask` 根本没有 CSS 规则**：工具条上唯一的主动作（"Ask"，打开 browsa）跟旁边的次级按钮长得一模一样 → 改为主按钮。工具条的调色板在 Shadow DOM 里自成一套（必须如此：它浮在任意网页上），但色相与侧栏一致。


**宣传素材现状：需要重拍，不是「保留」。** 上面两批改动改了成片里看得见的面（面板顶栏的模型选择器现在是幽灵控件、快捷条抱住了药丸、设置页的「保存」是橙色实心、聊天偏好卡的顶条换了色、选区工具条的「Ask」是主按钮、审批卡只有「允许一次」是实心、RDKit 画布按墨迹裁剪、Mol\* 嵌入界面用面板主题）。在 demo GIF 的**原生 720px 交付分辨率**下逐帧核对过：**可辨**。但没有任何演示操作、结果或能力表述被改变——所以不是"素材作废"，而是"外观对不上"。**v8 重拍范围已写进 `.agents/skills/promo-video/references/maintenance.md`**：设置页段、所有露出面板顶栏的镜头、选区工具条镜头、审批卡镜头、化学/3D 镜头。**本轮未重拍**——v7 的冻结采集与 Remotion 公共资源不在当前机器上，重拍是整条生产线的活，不该在一次 UI 审计里顺手做掉。指南截图（6 张）**已按同尺寸重拍**，它们是文档的一部分，必须与产品一致。


**追问卡（detail thread）——最后一个没被亲眼看过的面。** 它复用侧栏的 turn-chrome 组件，但卡本身是独立表面，所以补看了：陈列架里用**真实的 `openDetailThread`** 起卡（`detail-thread.js` 在 IMPORT 时就往 `#messages` 绑 mouseup/scroll，没有这个节点 import 即抛错——所以陈列架这一节必须是真容器）。看下来发现一处层级问题：**引文块和卡内回复都用 accent 左边条**，读起来像兄弟。引文是页边批注性质的引用（`--gold` 在配色规则里专供页边批注/引用标记/时间戳），已改成金色；卡内回复保持 accent（"browsa 在说话"）。现在引文与回答一眼可分。

**追问卡也进了浏览器级视觉门**：走陈列架（真实模块起卡）而不是「选中文本 → 弹按钮 → 起卡」那条交互链——程序化设置选区会被浏览器清掉（`rangeCount=0`），自动化下不可靠。门禁断言：引文条与回复条**必须可区分**、输入行/发送/关闭/缩放手柄/工具 chrome/用量 chip 齐全、卡片不横向溢出消息列。


## 实现细节（2026-10-17 自 AGENTS.md 下沉）

> 这一节承接 AGENTS.md 里原本内联的机制与事故叙事；AGENTS.md 现只保留裁决卡与本节指针。源文列为节号以便追溯。


### GitHub /blob/ 原始文件快速路径

<!-- from AGENTS.md line 283 @ 79d7ad3 -->

- **GitHub `/blob/` raw fast-path** (`tryGithubExtraction` in `lib/page-extractor.js`, wired into `extractActiveTab` right before `runGenericExtraction`): a `github.com/{owner}/{repo}/blob/{ref}/{path}` URL is the GitHub file viewer - a JS-heavy UI, not an article. Its nav mega-menus (Platform/Solutions/Resources/Open Source/Enterprise), branch picker (×2), file-search combobox, and hamburger toggle are **all** `[aria-expanded="false"]` controls - 13 of them on a typical blob page. `preExtractCleanup`'s Step 2 clicks up to 8, which in a real browser **opens those mega-menus/pickers** (the visible "browsa自动去操作了很多东西" churn a user reported) AND adds their overlay DOM to the live page, so the clone `extractInPageWorld` then hands Readability is polluted and the extracted article is wrong. Verified empirically: the vendored Readability run on the **clean** GitHub HTML (no `preExtractCleanup`) correctly extracts the 18,671-char README - so Readability is fine on GitHub; `preExtractCleanup` corrupts it. (The codebase already half-knew - `extractDomTreeInPageWorld`'s line-710 comment lists "github" among sites that "return nothing useful".) The fix fetches the file's **raw source** from `raw.githubusercontent.com` directly and returns it, bypassing `preExtractCleanup` (no page mutation) **and** Readability (no corruption). `raw.githubusercontent.com` serves `access-control-allow-origin: *` + `text/plain; charset=utf-8` for text files (verified - .md/.py/.toml/.json/.js all come back as `text/plain`), so the service worker can `fetch` it directly with `credentials:'omit'` (raw sends no `Access-Control-Allow-Credentials`, so `'include'` is browser-blocked - same reasoning as the PDF path) - no MAIN-world/cookie dance, unlike XHS image fetches. The blob->raw rewrite (`^/([^/]+)/([^/]+)/blob/(.+)$` -> `raw.githubusercontent.com/{1}/{2}/{3}`) mirrors `_fetchPdfBytesInPageWorld`'s `toRawPdfUrl` exactly. Raw source is also **better content** than Readability's plain-text output: markdown for READMEs and source for code files preserve code fences / link URLs / tables that Readability flattens. Fail-open at every stage: 404 (private repo / missing file), non-`text/*` content-type (images/PDFs come back as `image/*`/`application/pdf`), a null byte in the first 4 KB (binary disguised as text), a network throw, or an empty body all return `null`, and the caller falls through to the generic cascade - which still works for private repos via the authenticated page (Readability on the user's logged-in DOM). PDFs never reach here: `tryPdfExtraction` (with its own raw rewrite) runs first in `extractActiveTab`. `gist.github.com` is a different URL shape and is NOT handled (falls through to generic). **The broader concern this surfaced** — `preExtractCleanup`'s Step 2 clicking every `[aria-expanded="false"]` on ANY site is risky for any page with disclosure widgets (nav dropdowns, accordions) — **was addressed in the quiet-attach pass (2026-09-14)**: Step 2 now skips chrome regions (the same `inChrome` exclusion the deep-extract probes use), so nav mega-menus can no longer be opened on any site; the GitHub fast-path remains necessary anyway because the extraction-quality half of the bug (opened menus polluting the cloned DOM that Readability parses) is independent of which controls get clicked. Tested in `test/lib-github-extraction.test.mjs` (URL rewrite incl. `www.github.com` and slash-bearing refs, non-github/non-blob -> null with no fetch, 404/image/pdf/null-byte/network/empty fail-open, textCap truncation, credentials:'omit').


### Office 文档附加（docling.rs-wasm）

<!-- from AGENTS.md line 273 @ 79d7ad3 -->

- **Office-document attach (docling.rs-wasm, 2026-09-20)**: direct URLs to `.docx`/`.pptx`/`.xlsx`/`.epub`/`.odt`/`.rtf`/… documents are converted to Markdown **fully on-device** — the same deferred-storage handoff as the PDF flow, so it slots in without touching any other pipeline. `lib/page-extractor.js`'s `tryOfficeExtraction(tab, meta)` (called in `extractActiveTab` right after `tryPdfExtraction`) gates on `isOfficeUrl` (extension set `OFFICE_EXTS`, pure + exported for tests; deliberately EXCLUDES legacy `.doc`/`.xls`/`.ppt` — the wasm build's supported list doesn't have them — and plain-text web formats `.md`/`.txt`/`.html`/`.xml`/`.json`, which are pages the generic pipeline already reads), then MAIN-world-fetches the bytes via `_fetchOfficeBytesInPageWorld` (a byte-for-byte sibling of `_fetchPdfBytesInPageWorld`: GitHub blob→raw rewrite, credentials 'include' same-site / 'omit' for raw, `text/html` rejection = viewer page → placeholder). Success → `{mode:'office-pending', officeBase64, filename}` (MAX_OFFICE_BYTES = 30 MiB, same as PDF); ANY failure → `{mode:'office-url'}` placeholder (`[Document — agent should fetch and read directly]`), also added to the attach-change-tracker skip list. `background.js` passes office-pending through untouched and stores on `ATTACH_OFFICE_CONFIRM` — a slimmed `ATTACH_PDF_CONFIRM` (no figures/arXiv/paper; same `willSummarize`/`attachId`/`contextText` contract, context header `Mode: office | <ext>-text`). Conversion runs in the sidepanel: `lib/sidepanel/office-extractor.js` (client: sticky `workerFailed`, FIFO, 60s timeout → null → fail-open placeholder) + `lib/sidepanel/office-inspector.worker.js` (type:'module' worker importing `../vendor/docling_wasm.js`, wasm URL passed in via message — chrome.* undefined in workers, same real bug the pdf worker hit). Vendor: `docling_wasm_bg.wasm` (13.4MB raw / 3.7MB gz) + glue (wasm-bindgen /web target — pure `globalThis`, zero document/window references, esbuild must NOT touch it) RAW_COPIED from the `docling.rs-wasm` npm dependency (v1.58.0, MIT, docling-project official Rust port). **Deliberately NOT pre-warmed at panel init**: compiling 13.4MB costs tens of MB RSS for the panel's lifetime — panel-open perf lesson — so the worker starts lazily behind the first office attach's spinner. (Since the same pass, `warmupPdfInspector` is now ALSO conditional, not a standing exception anymore: init warms it on idle only when `renderHistory`'s sniff reports `historyHasPdf` — `hasPdfTrace` in pdf-extractor.js matches the `[PDF file — …]` placeholder and `Mode: pdf` context headers — and a first-ever PDF attach compiles on demand behind the attach spinner.) Spike data (2026-09-20, Node 24): zh docx with headings/bold/lists/tables converts perfectly in 12ms; 648KB pptx 104ms; xlsx formulas → computed values; process peak RSS 109MB. Known v1 limits: pptx slide numbers leak as stray list items (`- 2`); no sheet-name labels between xlsx tables; images stay as docling's `<!-- image -->` placeholders (no figure extraction — the PDF figure pipeline is pdf.js-specific); scanned-PDF OCR and TableFormer need separate ONNX models — untouched, the firecrawl pdf-inspector remains the PDF path. Tests: `test/attach-office-confirm.test.mjs` (gate matrix + background wiring via the real `handle()`, executeScript mock keyed by `func.name` so the `isPdfDocument` probe answers false), `test/lib-office-worker-fallback.test.mjs` (worker-unavailable → null → throw contract; separate file because the worker singleton persists per process).


### 虚拟列表滚动与恢复

<!-- from AGENTS.md line 279 @ 79d7ad3 -->

- **Virtualized/windowed-feed scroll-and-restore** (`preExtractCleanup`'s Step 3 extension, `lib/page-extractor.js`, ported from auditing crawl4ai's `_handle_virtual_scroll`): distinct from ordinary lazy-load (which only ever *appends* content) — a virtualized feed (e.g. a react-window-style infinite list, common on the Twitter/小红书/知乎 sites in browsa's XHR-interception list) *replaces* off-screen items in the DOM as the user scrolls, so most items are never simultaneously present; the existing lazy-load loop alone would silently lose everything except whatever's rendered at the final scroll position. `findFeedCandidate()` (nested, nothing shared with `extractDomTreeInPageWorld`'s `findRepeatedGroup` despite the near-identical fingerprint concept — these are separate `executeScript` injections with no shared closure) scans for a container with ≥3 same-`tag+firstClassToken` children covering ≥60% of its visible children, with `scrollHeight` meaningfully taller than `clientHeight`. Before each of Step 3's existing scroll rounds, `snapshotFeedItems()` clones (`cloneNode(true)`) any not-yet-seen matching children into a `Map<contentHashKey, clone>` (capped at `MAX_RESTORED = 30`; hash key = first 150 trimmed chars of `textContent`, cheap dedup). After all scroll rounds finish (same point Step 3 already restores `scrollY`), any snapshotted item whose hash key is no longer present among the container's LIVE matching children gets its clone appended back as a real DOM child — `style.cssText = 'position:absolute;left:-9999px;top:-9999px;'` (not `display:none`/`hidden`, which `extractDomTreeInPageWorld`'s `isHidden()` would treat as noise and strip) plus `data-browsa-restored="1"`, so it's invisible/no-layout-shift for the user but still a legitimate child of the correct container for the later, separate extraction pass to pick up via `el.children` — correctly grouped under the same fingerprint/numbering scheme. **This is a real (if invisible) mutation of the live page** — accepted deliberately as a lower-risk variant of the same live-DOM-mutation category `preExtractCleanup` already performs unconditionally (cookie-banner dismissal and read-more expansion are both *permanent*, no-revert mutations; restored clones are strictly additive and invisible, never removing/clicking anything). Heuristic, not deterministic: may miss real virtualized feeds with an unrecognized layout pattern, or (rarely) restore an unrelated element whose children legitimately changed for other reasons (e.g. a rotating ad slot) — both failure modes degrade gracefully, matching this function's existing best-effort philosophy. `actions.feedItemsRestored` is only set on the returned result object when a feed candidate was actually found and at least one item was restored.


### 字幕抽屉 / 视频时间线

<!-- from AGENTS.md line 123 @ 79d7ad3 -->

- `transcript-drawer.js` — 视频时间线（video timeline）: browsa never renders PAGE_CONTEXT attach bubbles, so video artifacts previously existed only in model context — this drawer gives them a browsable surface. The topbar `#transcript-btn` (hidden unless the last `videoSrc`-stamped user history entry parses to ≥1 `[mm:ss]` line — `refreshTranscriptSource()` rescan after renderHistory/attach/delete/clear) opens a right-side drawer of clickable timestamp rows (`onSeek` reuses sidepanel's `seekVideo`: SEEK_VIDEO in-place, `?t=` URL fallback). 图文混排: keyframe anchor lines (`[mm:ss] [图N] caption`, produced by the video-analysis pipeline) render inline as screenshot cards resolved from the entry's interleaved `image_url` parts; plain transcripts degrade to text-only rows. While open it polls `GET_VIDEO_TIME` (background MAIN-world read, mirrors SEEK_VIDEO's element lookup) every 500ms and highlights the row the video is at, auto-scrolling to follow; a manual scroll pauses follow and floats a 回到播放位置 pill (1.2s programmatic-scroll grace). `记一笔` (pencil) prefills the composer with `[m:ss] 「current line」` using a −3s reaction offset (`pickNoteLine`). Search keeps all rows visible with `<mark>`s + `n/m` count + wraparound cycling (msg-search semantics). The tick has a seq guard so a stale slow response can never overwrite a newer position, and 4 consecutive failures (tab closed/navigated) stop the poll quietly. `initTranscriptDrawer({ sendMessage, onSeek, onNote, getSource })`; `__TRANSCRIPT_TESTING__` exports the pure helpers for tests. **Provenance & positioning boundary** (2026-09-05, explicit user decision): the drawer concept (timestamp rows / playback-follow / 记一笔) is ported from auditing zarazhangrui/youtube-digest — whose author positions it as a language-LEARNING tool; browsa is not, so its signature learning-tool features (bilingual aligned-subtitle views, timestamped note/vocab capture) are deliberately NOT ported. A bilingual aligned view was in fact built and then reverted while still unpushed (2026-09-05): translation needs belong to the chat path (the model reads the full-context transcript and answers in the user's language — strictly better than a per-line mechanical translation that re-burns the user's tokens on every toggle), and the timeline stays a faithful artifact of what was actually said. Standing porting rule from this: internal TECHNIQUES from watched repos are fair game (youtube-digest's late-threshold chapter-coverage prompt anchor became `coverageHintEn/Zh` in attach-asr.js); a peer product's visible SIGNATURE features are not.


### 模块抽取 #8（attach 族与 one-shot 分发）

<!-- from AGENTS.md line 92 @ 79d7ad3 -->

- **#8**: `initAttachOrchestrator` destructures its deps explicitly (self-documenting interface; the initX injection ownership model unchanged). Three more extracted modules: `lib/handlers/attach-asr-pending.js` holds `buildAsrPendingCtx` (the MAIN-world probes that build the ASR / 视听精读 "asr-pending" ctx — extracted from the ATTACH_PAGE branch; its only deps are three `attach-asr.js` helpers plus the `storage` namespace, so it moved with no background-owned state), and `lib/handlers/stream-dispatch.js` is the single apiStyle→stream-function dispatch (`dispatchStyleStream`) now shared by `chat-handler` / `subchat-handler` / `selection-explain` / `mermaid-repair` instead of each hand-rolling the responses/anthropic/chat branch. **Agent one-shot support (2026-09-13)**: passing `agent: {provider, all}` opts a call into SESSIONLESS one-shot agent turns (opencode: fresh throwaway session per call; bridge: /turns without a sessionId spawns a throwaway thread) — this is what float-bar explain/translate and mermaid-repair use for agent providers, which previously fell through to chatStream and 404'd on the agent servers (their /chat/completions route doesn't exist). The agent branch ignores temperature/maxTokens/model (agents run their own inference config), injectable via `agentStreams` for tests.**One-shot think-strip (2026-10-09)**: the agent protocols inline `<thinking>…</thinking>` runs in their delta streams (main chat folds them into the live collapsible), so the one-shot branch pipes deltas through `createThinkStripper` before the caller's onDelta — the same 'omit' contract openSseStream defaults to; flush() releases a held-back partial-tag tail, an unclosed think run stays dropped. Tag vocabulary is lockstep with render.js splitThink/stripThinkSegments AND selection-toolbar's own `stripThinkRuns` (content script can't import — the popover strips again at render, keeping it clean even for LLM providers whose model writes bare `<think>` into content; its copy button and empty-reply check read the stripped text too).  Conversation-form agent calls (chat-handler/subchat-handler) keep their own session-bearing branches and never pass `agent`, and `lib/image-budget.js` holds the shared per-turn image caps (`AGENT_TURN_MAX_IMAGES` / `AGENT_TURN_IMAGE_BUDGET_CHARS` / `pickTurnImages` / `isAgentImageUrl` / `imageRejectReason`), which `lib/agent-turn.js` re-exports for its existing consumers — see "Composer image gate" below.

---

> 源头：AGENTS.md「Message flow」「Port lifecycle」「MV3 service worker gotchas」「Background streams across session switches」「Durable in-flight turn record」「Optimization sweep rulings」等节；CONTEXT.md 词汇表。同步于 2026-11-03（全库架构体检：取消判定单点、SSE 边界语义 + readSseEvents、气泡替换事务、subchat 推送归属、durable 回合加固）。同步于 2026-10-21（追问卡引文高亮 + 可折叠卡片）。同步于 2026-10-20（追问卡跨侧栏关闭持久化：chrome.storage.session 快照/恢复、hidx+指纹重找宿主、锚点路径重放、中断回合收尾）。同步于 2026-10-20（UI/UX 视觉审计：大纲侧栏装订线槽、RDKit viewBox 裁剪、Mol* chrome 主题化、焦点/z-index 统一）。同步于 2026-10-17（全库优化审计：按回合状态归属、SSE reader 生命周期、行式 SSE 传输单点、site-common relay、存储 session 索引、站点缓存按 host、孤儿回合重建、CSP/WAR/打包加固、reader 注入去 eval）。

>
> 相关页：[存储模型](Storage-Model-zh) · [Provider 与 Agent](Providers-and-Agents-zh) · [设计决策](Design-Decisions-zh)

## 2026-10-24/25 学术站点表格管线（PMC 规范化 + HighWire 适配）

用户在 PMC 读论文（机器学习亲和力成熟那篇）发现表格解析烂，顺藤摸瓜出了两条裁决。

**PMC 表格规范化（`normalizeTablesForTurndown`）**。PMC（JATS/NCBI 模板）的表格写在页面里，但形态是 colgroup 列声明、跨列组头行（AT110/B7/RX002 分组）、按组拆分的多个 `<tbody>`、每个 cell 内容带缩进换行。turndown-gfm 对这种"网格化不了"的表整表透传原始 HTML——几百个 `rowspan="1" colspan="1"` 属性噪声直达模型。修复在 reader 管线的 Turndown 之前：剥 colgroup/单位 span、压 cell 空白、合并 tbody，单 cell 组头行提为表外加粗段落并按组切出规整子表（组头与子表交错保序）。**守卫不变量：切不干净（残余跨行跨列、数据行列数参差、cell 含块级子元素）必须原样 restore——透传是修复前的地板，规范化绝不许变成丢数据**。同页公式（MathML）被 Readability 丢弃属于 Firefox 阅读模式同款行为，不是回归；正文图与图注全保留。

**HighWire 表格适配（`fetchHighwireTablesInPageWorld`）**。biorxiv/medrxiv 是另一套机制：主 DOM 只有 caption 和 `data-table-url` 占位，表格本体是 HighWire 预渲染的 GIF，藏在 XHR expansion 端点后——实测两种参数（popup iframe / table-expand-inline）返回的都是 GIF 片段，表格图自身还是 1x1 data:gif 懒加载占位（真图在 data-src），站上也没有 XML 全文端点。适配三层：`extractInPageWorld` 计数占位返回 `highwireTableCount`（同步零成本，**必须过 `runGenericExtraction` 的白名单重组透传**，否则下游永远见 undefined）→ ATTACH_PAGE 在 deepExtract 之后、inlineImages 之前回页面跑 fetch（MAIN world 同源带 cookie）→ 以 `![Table N: caption](url)` 追加 `## Tables` 节——既有 inlineImages 分支把它转成 [图N] vision 附件，caption 留在锚点行。全程 fail-open，caption-only 是地板。测试教训：executeScript 的 `String(opts.func)` 是整个函数源码，mock 按函数名特判时必须用**函数定义前缀匹配**——宽松 regex 会撞上别的函数注释里引用的名字。

## 2026-10-25 arXiv /html/ 全文重定向（LaTeXML 适配）

arxiv.org/abs/<id> 只有摘要，而官方给 ~97% 的新 TeX 提交生成了 HTML5 全文（/html/<id>，LaTeXML）——真 HTML 表格、LaTeX 公式、图。实测 DeepSeek-R1：abs 76KB/1 表，/html/ 224KB/10 表。ATTACH 的 reader/auto 在 URL 门命中时先行 `fetchArxivHtmlInPageWorld`（页面内 fetch /html/<id>），404（老论文）/错误页/产出不足阈值落回 abs cascade，全程 fail-open。

LaTeXML 适配的三个坑（都是真机抓到的）：
1. **公式**：每处 `<math>` 都带 `<annotation encoding="application/x-tex">`（原始 LaTeX）。替换成 `<span data-browsa-math>` 后必须配 **turndown 自定义规则原样输出**——turndown 的 text escaping 会把 `\frac` 变 `\\frac`、`o_{i}` 变 `o\_{i}` 毁掉 LaTeX；标记必须用 **data 属性**（Readability keepClasses:false 剥 class，规则 filter 会失配）。
2. **公式展示表**：LaTeXML 把 display 公式排成 `<table class="ltx_eqn_…">` 布局网格（pad cell + 公式 + "(1)" 编号）——直接转换会出怪表。折叠成段落时 **math span 必须作为节点移入**（textContent 拼接会丢 data 标记，回落到被转义的文本）。
3. **数据表**：ltx_tabular 带大量 rowspan/colspan（样本论文 13 处）。展平（cell 复制成均匀网格）后重建**首行必须用 thead/th**——turndown-gfm 只转有 thead 的表，全 td 表会整表透传。图 src 是相对路径，按 /html/<id> 绝对化。

真机验证（headless Chrome + DeepSeek-R1）：62,649 字符 markdown、76 个表格行、公式 `$$\begin{split}…` 零转义残留、图 URL 全绝对化。表转 grid 的统计正则**记得带 g flag**——不带时 match() 返回单个匹配，会误判"表格全丢了"虚惊一场。

## 2026-10-28 ub-mode 全库体检与重构批

按 ub-mode 纪律（Crapper 复杂度 / Dryer 重复 / Mutator 死码 / 边界纪律 / 测试质量）做了一次多维体检，P1/P2 头部项分 8 个提交落地（4242246…3afbc5d）。以下裁决与边界不得静默回退：

**site-common 的收编边界。** 判据是「manifest 声明脚本」还是「executeScript func: 载荷」：前者由 manifest 顺序注入 site-common、全局先在——画布压缩（maxDim 1024 / JPEG 0.85 / 10s 超时 / per-attach 4 张，此前在 reddit/twitter/xhs-extractor 共四份逐字孪生）与 zhihu/geektime 的 htmlToArticleText 走查器（2026-10-15 姊妹批回归处）收编为 `__browsaFetchImagesAsJpegDataUrls` 与 `__browsaHtmlToArticleText`+`__browsaPageImgUrl`，site-common 同时挂 CommonJS 导出让 Node 套件打真实现；后者（xhs 的 pickXhsImageUrls / xhsSceneRank / 两份 blobToBase64）序列化只带函数本体、物理不可共享——保持自包含，由 `test/site-twin-lockstep.test.mjs` 钉住语义一致（剥注释比规范形、字符串逐字），另设 delegation pins 防孪生在站点脚本里重新长出。

**worker 客户端的状态机单点。** pdf/office 两个 wasm 客户端的 ensureWorker/粘性 workerFailed/超时队列/信封剥 id 是 60 行逐字孪生（「两个手写同一协议」最高危类）。`lib/sidepanel/worker-rpc.js` 的 `createWorkerRpc({workerUrl,timeoutMs,label,failHint})` 是唯一实现；`matchPending` 独立为 `match-pending.js` 纯规则，两客户端 re-export 保住身份钉。语义注记：worker 从未构造成功时 reset() 是 no-op——粘性即粘性，office 空闲释放只在真 worker 存在过时授予新机会（`lib-worker-rpc` 钉死）。

**ATTACH_PAGE 案体归位（架构评审 candidate #2 兑现）。** 372 行内联体迁入 `lib/handlers/attach-page.js`（#1 是 attach-store.js）；路由只留 tabId 解析门并注入 background 驻留件（siteCacheCtx/pushDeepProgress——SW 全局共享，不随迁）；`selectionCache` 独立为 `lib/handlers/selection-cache.js` 共享实例（16 处调用点文字不变）。withSiteInstructions/withVideoNote 随迁并经 background re-export 保住既有解构导入面；auto-jina 源码 pin 跟随代码改指新家。

**handleChat 只拆纯值缝。** 请求构造段（图片预算截断 / history 加载 / videoSrc 扫描 / 系统提示 / createTurnRequest 实例化）整体抽为 `buildChatTurnContext`——它完全位于 initStreamState/chatControllers 之前，零 P0 不变量；流循环与收尾持久化每个候选缝都闭合活跃回合状态，刻意不拆。两处调查后判定 leave it 并记录理由：preExtractCleanup 整体是 func: 注入件（内部嵌套是序列化约束，抽了注入即断）；attach-confirm 五 case 是真实不同管线，非字面量孪生。

## 2026-11-11 深化批（四候选全落地）

**面板模态收拢到 native `<dialog>`。** `openPanelDialog`（lib/sidepanel/ui-utils.js）成为唯一模态缝：确认框、上下文检视器、提示词检视器全走它，焦点陷阱、背景 inert、Esc（cancel→close）、top layer、焦点归还都由平台提供。手写的 role/aria-modal/焦点陷阱/inert/Esc 重造全部删除，两个检视器补上了它们从未有过的 a11y 契约。`.confirm-overlay` 不得回潮——toast 与模态的层级关系现在是结构性的（top layer 高于一切 z-index）。jsdom 无 showModal/close，沿用裁剪/灯箱的 open 属性兜底；scrim = 命中全视口 dialog 包装层本身的点击。Tests: `lib-ui-utils`、`render-contract-lockstep`、`lib-sessions-ui`。

**滚动条迁到标准属性。** `*` 上 `scrollbar-color` / `scrollbar-width: thin`——通配是刻意的：`scrollbar-width` 不继承（只写 `html` 会让内层滚动容器停在默认宽度），`scrollbar-color` 才继承。旧的 `::-webkit-scrollbar` 4px 规则只保留在 `@supports not (scrollbar-color: auto)` 内（minimum_chrome_version 116，标准支持始于 121）；`.outline-rail-strip` 之类的类规则仍可覆盖为 `none`。拇指用 `--fg-dim` 保证 ≥3:1 对比度（WCAG 1.4.11）。

**选区追问按钮：特性门后的锚定定位。** `CSS.supports('anchor-name')` / `position-anchor` 存在时（Chrome 125+），选区 rect 处的零尺寸标记成为锚，按钮用 `anchor()` inset + `position-try-fallbacks: flip-block, flip-inline`——贴近视口底部时翻到选区上方而不是被裁。旧构建保持内联 rect 路径。刻意不用 popover：light dismiss 会在 mousedown 读选区前清掉它。**标记必须先于按钮进入 DOM，且样式表的 `anchor-name` 与 `position-anchor` 必须是同一个锚名。** 元素只能锚定在 DOM 顺序上排在它之后的被定位元素。标记从一开始就加在按钮之后（`bf76abe`，2026-11-11），所以锚从未被采纳，`anchor()` 一律退化成 `auto`，按钮落在静态位置——左上角——从 v0.45.3 一直到 2026-12-19 修复。jsdom 没有布局、看不到这个结果，所以回归用例钉的是产生症状的两个契约，而不是症状本身。Chrome 159 上用发布版本的代码实测：v0.45.2 八个场景按钮都贴在选区下方，v0.45.3 八个场景都在 (0,0)，修复后贴在选区下方、贴底时翻到上方。已知局限（内联路径时代就如此，未改）：选区比视口高时按钮落在视口外。Tests: `lib-detail-thread`。

**聊天重试阶梯成为纯决策模块。** `lib/handlers/chat-failure-ladder.js` 拥有判决顺序（abort > strip-reasoning > stub-overflow > 瞬态重试 > fail）与一次性预算；handler 只执行副作用（push/reset/rebuild/成功后落库），所有 P0 所有权门原样不动。reasoning 判决仍先于 overflow（更具体）；stub 无改动时带着已花预算回到同一分类器——与旧内联阶梯的 fall-through 完全一致。subchat 有意留在阶梯之外（ADR-0007）。Tests: `chat-failure-ladder`（表驱动）、`chat-reasoning-rejection`、`chat-turn-ownership`。

**ASR 选流规则纯函数化。** buildAsrPendingCtx 的截断流拒绝（-10% 容差）/ codec 优先级（AAC-LC > 未知 > HE-AAC）/ 完整>未知>全部三层**互斥**回退（取胜出层整体——截断流是排除而非降级到队尾，测试曾在此校准语义误读）/ 视频候选降序 / durl 合流，抽为 `pickAsrStreams(got)`，`test/lib-attach-asr-pending.test.mjs` 直测。

**存储吞错的意图表达。** agent-session 区 14 处裸 `.catch` 收进 `sessionGet/Set/RemoveQuiet` 并注明故意性：session 区是每 boot 重建的缓存，真源是 storage.local 的 agentSessionState 镜像，失败下次 boot 自愈——在此抛错会把可恢复缓存未命中变成回合失败。Quiet, not silent：会真丢数据的 history 写入不走这些助手。

地板：新增 `test/site-common.test.mjs`、`site-twin-lockstep`、`lib-worker-rpc`、`lib-attach-asr-pending`；全量 2112→2139 全绿；`lib/content-scripts/AGENTS.md` 加行、`lib/handlers/AGENTS.md` 触顶（仅剩 14 字节，本节即叙事去处）。
