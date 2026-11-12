# ASR 与视听精读

[English](ASR-and-Video-Analysis) | **中文** | [日本語](ASR-and-Video-Analysis-ja) | [한국어](ASR-and-Video-Analysis-ko) | [Español](ASR-and-Video-Analysis-es) | [Português](ASR-and-Video-Analysis-pt) | [Русский](ASR-and-Video-Analysis-ru)

给无字幕的 B 站 / YouTube 视频点 📎，browsa 在页面里拿音频、跑云端 ASR，产出带 `[mm:ss]` 的转写（或对视频本身做「视听精读」：语音+画面的图文文档）。供应商可插拔：**阿里云百炼（默认，2026-10-07）**与火山方舟，在设置下拉里切换（由元数据注册表驱动）。

## 为什么是「下载 → 上传文件」，不是 URL 直传

**URL 直传对两家平台都是死路**：B 站 CDN 签名 URL 绑定用户会话 IP（火山服务器 fetch 不到）；YouTube 是 PO token + 会话 + cookie 绑定（服务端 fetch 403）。所以必须由浏览器（IP 匹配签名的那个客户端）自己 fetch 字节，再把字节上传到 Files API——这是根因级结论，不是可选路线之一。

## 管线（八步）

1. `ATTACH_PAGE` 返回 `{mode:'asr-pending'}`（延时落库交接）。
2. `buildAsrPendingCtx` 平台分派：B 站重注入 content script 读流；YouTube 调 MAIN world `__browsaFetchFreshYouTubeStreams`（现签 PO token 的新 `/player` 请求）。
3. 选流：最低码率纯音频（反正要转码），但**时长 < 真实时长 90% 的流拒绝**（截断流真事故）；优先 AAC-LC（`decodeAudioData` 可能拒 HE-AAC）。
4. DNR 注入下载头（`lib/sidepanel/media-headers.js`）：B 站 `Referer`；YouTube 还要 `Origin` 改写 + cookie（googlevideo 403 无头扩展 fetch，实测教训）。
5. **解码成 16kHz 单声道 WAV（方舟路径）**：B 站 m4s 是纯音频 fMP4 容器，Ark 按内容误判成「视频」→ `Invalid video_url` → 状态 failed；WAV 是实测唯一稳的。Web Audio 解码 + 手写线性插值重采样（纯函数，Node 可测）。解码在所有供应商身上都兼任截断校验（解码时长 ≥ 视频时长 90%）；百炼路径校验完就把 WAV 丢掉、**直传原始字节**（m4s/m4a，约 1/4 体积）——DashScope 的 OSS 是纯存储，没有按内容分类这回事。
6. 上传——按适配器分派。**方舟**：Files API ≤512MB multipart，`expire_at` = 30 天；`browsaArkFileCache` 缓存 file_id（键 = base|key指纹|assetId），30 天内同一视频免重传（复用前 GET 探活）。**百炼**：getPolicy → OSS multipart → `oss://` key（≤1GB、48 小时、绑定上传时的模型——缓存键追加 `|provider:model`、TTL 降到 48h；没有探活 API 可用）。
7. 转写，流式。**方舟**：轮询文件预处理 → `/responses`（`input_audio.file_id`）。**百炼**：无轮询；omni 系走 `/chat/completions`（`input_audio.data = oss://` + `X-DashScope-OssResourceResolve` 头）；录音转写系（`*-filetrans`/fun-asr/paraformer）提交异步任务（`X-DashScope-Async`）→ 轮询 `/api/v1/tasks/{id}` → 把结果 JSON 的句级毫秒时间戳 + speaker_id **确定性映射**成同样的 `[mm:ss] [说话人N]` 行——原生时间戳与原生说话人分离取代 prompt 纪律，12h 上限，支持即时热词（`parameters.vocabulary`）。
8. `ATTACH_ASR_CONFIRM` 落库 + `videoSrc` 盖章（时间戳胶囊/时间线抽屉的前提；追问卡继承宿主盖章，卡内生成的时间戳同样可跳转——2026-10-07）。

## 截断防御——绝不静默存半截转写（真事故驱动的四层）

1. `/responses` 显式 `max_output_tokens: 65536`（模型默认输出帽会从中间安静截断）。
2. 解析 SSE 的 `incomplete` / `finish_reason:'length'` 信号 → `truncated:true`。
3. 完整性门：末时间戳 < 视频时长 90% → 抛错 fail-open 到纯文本 + toast（**不落库**）。
4. 洞门：`largestTranscriptGapSec` 区间并查时间线，最大空洞 > 300s → 拒（实测 81 分钟视频中间丢过 1 小时）。

## 视听精读（视频本身进模型）

`input_video`（durl 合一时音频随视频）+ 可选独立 `input_audio`，`max_output_tokens 65536` 流式产出图文文档。提示词纪律（真机校准多轮）：任何第二个声音出现就标说话人、可识别身份附名、广告压一行、关键帧**只截论证依赖的图**（软密度提示 + 显式不拍清单；唯一硬顶是客户端 `SAFETY_KEYFRAME_CAP` 24——防病态输出，不是质量旋钮）。`[图N]` 标记与页面图片/时间线抽屉共用一套锚定协议。

## 平台差异速记

- **B 站**：`/x/player/wbi/v2` 字幕轨 + CDN 字幕 JSON 主动拉，与 CC 开关无关。 分P（`?p=`）视频的字幕/总结/章节全部按当前页的 cid 取（2026-10-07 修复：旧 `pages[0]` 取法让 P2+ 附加拿到 P1 的字幕）；UP主章节（`view_points`）同乘这条播放器响应。
- **YouTube**：WEB 客户端的字幕 URL 受 POT 门槛（直拉 `captionTracks.baseUrl` 得空体），拦截器只有 CC 开过一次才捕得到。stage 2b2（2026-10-06）：以移动客户端身份问 InnerTube `/player`（ANDROID → ANDROID_VR → IOS，过滤 exp=xpe 门槛轨）——移动客户端返回的字幕 URL 可直接拉到真内容，且「可播放但零字幕轨」即权威无字幕判定。移动路线被拒时兜底 stage 2c 仍驱动播放器字幕模块（屏幕闪一下字幕是预期），轨道为空的判定按 videoId 负缓存。
- **小宇宙（播客，2026-10-06）**：音频取节目 `enclosure` 直链（SPA 拦截缓存）或页面 `og:audio` 兜底，均过域名白名单；转写结果**不盖** `videoSrc`（纯音频无可 seek 目标），时间戳保持纯文本。- 无字幕判定看结构化 `noTranscript` 标志，**不是** `## 字幕` 文本标记（auto 模式的 Jina 兜底会吞文本标记——真 bug）。

## 多供应商适配器架构（2026-10-07）

`lib/asr-providers.js`（元数据注册表——下拉、默认值、文档链接，接一家 UI 零改动）+ `attach-asr.js` 的 `ASR_ADAPTERS`：`{transcribeAudio, analyzeVideo, upload, poll, alive, fileCacheTtlSec, ping}`——一家供应商拥有自己的完整文件生命周期，未知 id 回退方舟（回退 ≠ 默认；provider 字段引入前的老配置按残余字段推断回 ark）。协议适配器分文件：`attach-asr-qwen.js`（百炼：omni chat + filetrans 任务 API）、方舟适配器在 `attach-asr.js`；两家共用的 SSE 流式底层与提示词契约在 `asr-shared.js`。默认值（2026-10-07）：供应商百炼，转写 `qwen-audio-3.1-asr-flash-filetrans`（专用 ASR：原生时间戳、原生说话人分离、12h/2GB、即时热词），精读 `qwen3.8-omni-flash`；设置里的「测试连接」按钮验证 key/端点/模型（百炼的探针连上传策略一起测）。纯音频的 filetrans 模型占住精读模型位时，模式卡直接不出视频选项，而不是跑到一半报错。历史在档：第一个千问适配器（2026-08-31，第三方代理）因浏览器→OSS 不稳一天即撤——2026-10-07 对着**官方**百炼端点复活并真机验证通过（fMP4 被接受、147 行字幕）；tabCapture 边播边录维持被否（暂停/跳段=静音，没播过的视频没法转写）。

## YouTube 字幕获取对 POT（2026-09-29 / 2026-10-06）

timedtext 只对播放器自己带的 POT 请求吐真内容：直接抓 `captionTracks.baseUrl` 拿到空 body，XHR/fetch 拦截器也只有在该页加载以来播放器至少开过一次 CC 时才截得到料——曾把「没开 CC 但有字幕轨」的视频误判成无字幕（用户报告 + 2026-09-29 修复）。`activeYouTubeFetch` 的获取阶梯，按序：

1. **Stage 2b2 —— InnerTube mobile 客户端（2026-10-06，「自己会拉」的出口）**：WEB 客户端的字幕 URL 被 pot 卡死，但 MOBILE 客户端的 `/player` 响应携带的字幕轨 URL 纯 fetch 就能拉到真内容——youtube-transcript-api/yt-dlp 同款路数。客户端依序：`ANDROID` 20.10.38 → `ANDROID_VR` 1.60.19 → `IOS` 20.10.3，每次都带 `contentCheckOk:true`/`racyCheckOk:true`、全新 `{context:{client}}`（**不得**从 `INNERTUBE_CONTEXT` 展开）、`prettyPrint=false`。`innertubeCaptionTracks`+`fetchInnertubeTranscript`（youtube-content-script.js）跑在 CC 触发之前——隐形 POST，无闪动。
2. **过滤规则**：`exp=xpe` token-gated 轨**处处过滤**（含 `fetchTranscript`——无论谁家的 cookie 都是 200+空）；`&fmt=json3` 只在 mobile URL 上剥了再接（「fmt 破坏签名」说的是 WEB pot URL）。
3. **Stage 2c —— 播放器自己的字幕模块**（`triggerCaptionTranscript`）：缓存 + perf-buffer + 2b2 全 miss 时才走——驱动 `loadModule('captions')` + `setOption('captions','track', …)`（与 `fetchTranscript` 同一条 en-manual→en→non-asr→first 偏好），让授权请求流过拦截器，然后恢复用户的 CC 状态。屏幕上短暂的字幕闪动不可避免——它就是授权抓取本体（用户已接受）。
4. **负缓存**：对**当前视频**初始化的播放器（`getVideoData().video_id` 匹配）做出 tracklist-empty 判定后，按 videoId 写 `window.__browsaCaptionTriggerEmpty`，无字幕视频就此跳过 ~5s 轮询；未初始化的播放器不毒缓存。mobile `/player` 正常返回但零字幕轨**就是**权威无字幕判定，直接写同一缓存、跳过 2c。

Bilibili 全不需要这套——`/x/player/wbi/v2` 轨道列表 + CDN 字幕 JSON 都是主动拉取，与 CC 开关无关。

**活动页形态（2026-10-19 用户报告）**：`/festival/…?bvid=BV…` 这类活动页把 bvid 放在查询参数里，且页面 `__INITIAL_STATE__` 没有 `videoData`（实测顶层 `bvid` 字段为 null）——主动抓取的 bvid 提取只认 `/video/` 路径时，整个链路第一步就抛 `'no bvid on page'`，attach 拿不到任何字幕/视频上下文。修复：`bilibiliBvidFromUrl` 按「`/video/` 路径 → `?bvid=` 查询参数」顺序提取（查询参数需过 `/^BV[A-Za-z0-9]+$/` 校验）；之后的 view API → cid → wbi/v2 → 字幕 JSON 链路对活动页原样可用。被动 interceptor 在活动页上也可能整体失效（播放器 API 调用发生在 iframe 里、内容脚本 `all_frames:false`），主动抓取是活动页的实际主路径。

修完提取后用户实测**仍然失败**——真正的第一道门在 `lib/site-fallbacks.js`：`tryBilibiliActiveFallback` 的 URL 门（`bilibili\.com\/video\/`）把活动页整个拒掉，主动抓取根本没被尝试，attach 落回通用页面提取（用户拿到的就是 llms.txt + DOM 文本 dump）。门不放行，后面的提取修复就是死代码。已放宽：bilibili 门认 `/video/`、`/festival/`、`/blackboard/` 与任何带 `?bvid=`/`?aid=` 的页面；YouTube 门由 `watch?` 放宽到 `shorts/live/embed/v`（否则同日补的 Shorts videoId 提取同样是死代码）。回归测试走真实 `handle()`（ATTACH_PAGE → 门 → 注入 → 字幕进 `ctx.text`，并断言不是通用页面 dump）。同日补齐同族缺口：YouTube videoId 提取认 `/shorts/`、`/live/`、`/embed/`、`/v/` 路径（此前只认 `?v=`，Shorts 页第一步就 return null），bilibili 认 `?aid=`（view API 按 aid 查询）与 player.html 的 `?page=` 分 P 参数。

## 小宇宙播客 ASR（2026-10-06）

`ctx.mode === 'xiaoyuzhou'`（来自 `synthesizeXiaoyuzhouResult`，恒置 `noTranscript:true`——节目从来没有文字稿）加入后台的 ASR 交接（`isVideoPlatform`；变量名早于播客）→ `buildAsrPendingCtx` 第三分支：**无 executeScript 探针**。音频取拦截器缓存的节目 `mediaUrl`（enclosure），回退到 SW 抓节目页的 `og:audio` meta；两条路都必须过 `isXiaoyuzhouMediaUrl` 白名单（https + `xiaoyuzhoufm.com`/`*.aliyuncs.com`——enclosure/og:audio 是页面可控字段，所以必须白名单）。双向都失败 → 返回 null → 纯附加 + `noTranscriptHint`（ASR 开着但 ctx 构造返回 null 时也提示——此前是静默降级）。面板侧各平台怪癖：无 DNR 规则、无 fetch 级 Referer（OSS 公共读）、无 403 自愈（静态 URL 不重签名）；`videoAssetId` = `xy-<eid>`（**绝不能空串**——它是方舟文件缓存键，空串=所有节目共用一个缓存槽）；无模式选择卡（纯音频）；ATTACH_ASR_CONFIRM **不盖 `videoSrc`**（纯音频没有 seek 目标；时间戳胶囊/抽屉会点进死 `?t=`）。

## qwen 适配器全貌（2026-10-06/07 —— wire 事实、裁决、否决清单）

百炼是**官方**的第二家 ASR 供应商（08-31/09-30 的非官方代理 qianwenai.com 死心——用户拿官方文档重启，这次落地）。长音频唯一可行输入路：`GET /api/v1/uploads?action=getPolicy&model=M` → OSS multipart（字段序固定、`file` 最后、成功 = 空 200）→ 携 `oss://<key>` + 头 `X-DashScope-OssResourceResolve: enable` 调用。base64 内联上限 <10MB（≈5 分钟 16kHz WAV）；公网 URL 在签名 CDN 媒体上 403——与方舟 URL 直传之死同根。chat 形状是 `input_audio:{data:<url>, format:'wav'}` 与 `video_url:{url}`（不是 Responses API 的 `audio_url`）；音频/视频 part 只进 user message（提示词纪律留在 system message）。`oss://` 文件**绑定上传时报的 model** 且 48 小时死——所以 `arkFileCacheKey` 对非 ark 供应商追加 `|provider:model`（ark 键逐字节不变，存量 30 天缓存安然），且两条管线按**调用 model** 作用域化缓存的查与存（精读用 `videoModel || model`——videoModel 不同则各自缓存的音频对方用不了）。omni chat 路径的时间戳仍是提示词产出；共享提示词 builder 从 ark `transcribeAudio` 逐字节抽出，两家共用一份转写契约。

常备探测项：getPolicy 对 omni 模型的接受度；compatible-mode 是否钳 `max_tokens: 65536`（qwen 的 ping **故意发生产值**，让钳制/400 在设置测试按钮现形而非转写中途）；以及 08-31 的实测数据——OSS 桶 host 曾在 API host 可达时对用户网络 connection-reset；复发则 qwen 全路径被它劫持，兜底是 ark。控制台发的 WORKSPACE 级端点（`https://{WorkspaceId}.cn-beijing.maas.aliyuncs.com/...`）由 ping 第一跳自答（`上传策略 HTTP …` 前缀的失败 = 该 host 不支持上传 API）。

**已采纳的质量杠杆**（官方提示词/参数页）：精读提示词加 docs 自带的「画面：」反幻觉规则（SCREEN TEXT INTEGRITY——只转写可辨识的文字，猜不可辨识内容不如少一条可确认性低的细节）；转写指示加「绝不翻译、绝不修改说话人措辞」；omni chat 转写路径发 `reasoning_effort: 'none'`——qwen3.8/3.5-omni **默认 xhigh**，纯感知任务纯烧思考 token——**只发** `/^qwen3\.[85]-omni/`，**不发精读路径**（验证过的精读质量可能正骑在默认推理上）。评估后**否决**：`use_multichannel`（源是单声道）、fps 拉到 15（token 爆炸；2fps 已验证）、`vl_high_resolution_images`（仅图像）、长媒体分段（架构级；覆盖守卫已能抓）。⚠ **lockstep 教训在此复证**：prompt-builder 字符串链漏一个 `+` 被 ASI 截断（其后内容静默消失），提示词纪律测试一轮即抓——**改 prompt-builder 必跑 lib-attach-asr + lib-asr-qwen**。

**filetrans 异步任务族（2026-10-07）**：百炼专用 ASR 模型（`*-filetrans`、`fun-asr*`、`paraformer*`；推荐 `qwen-audio-3.1-asr-flash-filetrans`）走录音文件转写异步任务 API 而非 chat：提交（`X-DashScope-Async: enable` + oss resolve 头；RESTful 直接收 `oss://` 临时 URL）→ 轮询任务至 SUCCEEDED → 拉 24 小时免鉴权的签名 `transcription_url` → `filetransResultToLines` 把句子树**确定性**映射成 `[mm:ss] [说话人N] text`——原生毫秒时间戳 + 原生说话人分离，对这些模型取代提示词时间戳；90%/空洞守卫原样消费转换后的文本。提交体**按族分形状**（Qwen-Audio-3.x/fun-asr/paraformer 走 `input.file_urls[]`；`qwen3-asr-flash-filetrans` 走 `input.file_url`、结果嵌在 `output_result.output.result`——提取三种形状都试）。参数保持文档最小集（`diarization_enabled: true`、非 auto 才发 `language_hints`）；失败**响亮**（提交失败 = 模型 id/文件引用配错——无静默兜底）。纯音频模型做不了视频精读：模式卡扣下视频选项、`qwenAnalyzeVideo` 掷指路错误兜底、ping 跳过 chat 跳。**内联热词**（同日，improve-asr-accuracy 文档页）：可选热词字段 → `parseAsrHotwords`（去重 + 剔除违反文档约束的词——非 ASCII ≤15 字、纯 ASCII ≤7 个空格片段——不让一个超长词把整单 400）→ filetrans `parameters.vocabulary` `{term: 4}`；仅 filetrans 路径发送。该页评估后**不采纳**：预编译 vocabulary_id 清单、上下文增强 `input.messages`（仅同步多模态生成端点）、采样率变更。

**默认值翻转为百炼（2026-10-07，用户拍板）+ 必须永存的遗留兼容守卫**：默认 provider `qwen`，且 qwen 拆 `defaultModel`（转写：filetrans）/ `defaultVideoModel`（精读：`qwen3.8-omni-flash`）——新用户开箱即得预期配置。守卫：`provider` 字段出现之前的配置只有 ark 的 baseUrl/model 残迹、无 provider——`attach-asr-pending.js` 在 ASR_DEFAULTS 合并**取胜之前**按残迹字段推断 provider（baseUrl 含 `volces.com` 或 model 含 `doubao` → 'ark'），`asrAdapterFor(未知|缺失)` 也仍回退 ark（**回退 ≠ 默认**）——默认翻转绝不悄悄把 ark 时代用户指向 dashscope。

**原始字节音频上传（2026-10-07，真机报告「上传太慢」）**：16kHz 单声道 WAV 是源流字节的 ~4×（802 秒音频：6.58MB m4s → 25.65MB WAV）——慢的是上传不是本地转码。WAV 的真实职责有二：(a) ark 兼容（按内容分类的预处理把 fMP4 纯音频误判成视频——对 ark 仍是强制）、(b) 上传前截断核对（解码时长 ≥ 视频的 90%）。**规则：「跳过转码」被否——解码就是核对本身；可跳的只有编码+上传。** 所以 `transcodeAudioBlob` 照跑，上传改为适配器声明式（qwen `audioUploadFormat: 'original'` 发原始 fMP4；ark 无此字段 = 'wav'），`audioUploadArtifact` 按供应商选 blob+文件名。上传日志带 `| Ns (X.XMB/s)`，让「上传慢」的抱怨可自诊断。

## 方舟文件缓存与关键帧校准（2026-08-29/30）

上传带 `expire_at` = now+30d（方舟上限；默认原本 7d）与语义化文件名；成功的 file id 缓存在 `browsaArkFileCache`（键 `baseUrl|apiKey指纹|assetId`），30 天内重附加同一视频直接跳过上传（逐文件存活探针；404/时长不符/过期一律 fail-open 走全路径）。音频模式命中连下载+转码+上传一起跳；视频模式仍要下 blob——关键帧截图需要它。缓存写入按文件合并——只存视频时保住音频字段与它们**原始的** `expireAt`：绝不刷新复用 id 的过期时间，文件死于上传+30 天，刷新没有意义。

**关键帧提示词校准了两轮**（2026-08-30）：固定 6 张显得机械；不设上限产出了 37 张——包括片头卡、表情包、致谢卡、同一张便签两次。落定的契约：提示词只说「截取论证所依赖的画面」，配软密度提示（15–20 分钟 ≈ 6–10 张）与显式不截清单（片头/转场/片尾卡、装饰性卡通、重复画面）；唯一硬上限是客户端 `SAFETY_KEYFRAME_CAP=24`——病态输出保险丝，**不是**质量旋钮。`parseKeyframeMarkers` 返回幸存者的原始 `line`，面板只重编号幸存者（曾因全量重编号产出 `[图25]`+ 这种背后没有真图的锚）。`manifest.json` 因此加 `unlimitedStorage`：未封顶的 keyframe/页面图 dataURL 在首轮压缩前活在历史条目里，默认 10MB 配额曾经真的会被摸到。

**格式回归（同一视频第二跑）**：模型丢了 `[mm:ss]` 纪律、吐出原生 ASR 的裸秒时间戳（`[0.0]`、`[624.0]`），每行 2–3 秒碎句——而说话人/广告/图形规则全都正常。分层修复：`normalizeAsrTimestamps` 转换行首裸秒（截位小数、>12h 拒收），抽屉和时间戳链化照常工作；`transcriptEndSec` **独立**识别行首裸秒、且要小数精度——**别喂它归一化后的行**，mm:ss 截位把 4.6 秒的末戳变成了 4 秒、误触发 90% 覆盖守卫；两份提示词都禁裸秒、强制行粒度 = 一个完整句（5–20 秒语料），而不是 ASR 每换一口气一行。

## 实现细节（2026-10-17 自 AGENTS.md 下沉）

> 这一节承接 AGENTS.md 里原本内联的机制与事故叙事；AGENTS.md 现只保留裁决卡与本节指针。源文列为节号以便追溯。


### playurl 过期自愈

<!-- from AGENTS.md line 678 @ 79d7ad3 -->

- **Expired-playurl self-healing (`ASR_FRESH_URLS`, v0.31.7)**: Bilibili m4s URLs are deadline-signed — a page left open for hours mints URLs at play-time, so by the time the user clicks 📎 they can already be expired, and the CDN 403s **unconditionally** (no referer/cookie helps), which black-holes the whole ASR download (real user report 2026-08-24). `buildAsrPendingCtx` already runs one fresh-playurl pass (`__browsaFetchFreshBilibiliStreams`) at attach, and 0.31.6 added an early `asrExpiredError` fail-loud toast when everything is dead — but the gap was: if that ONE freshen attempt transiently failed (rate limit / WBI key blip), the user was stuck with "refresh the page". v0.31.7 closes it: `sidepanel.js`'s download loop, on any 403 at download time, sends the new `ASR_FRESH_URLS` message (background case re-injects the platform content script and re-runs the platform fresh-stream fetcher — bilibili `__browsaFetchFreshBilibiliStreams(bvid, cid)` with **bvid parsed from `window.location.pathname`** (`/video/(BV…)`), `__INITIAL_STATE__.videoData` fallback — `__playinfo__` (the playurl response) has NO bvid field, so the original `pi?.bvid` read was always empty and this whole self-heal was dead-on-arrival until 2026-08-29; cid from playinfo + INITIAL_STATE fallback; **youtube `__browsaFetchFreshYouTubeStreams(videoId)` with videoId from `window.location` INSIDE the injected func (closure capture is undefined in the page — the countImages lesson)** — returns flat `{ok:true, streams}`) — the panel rebuilds the candidate list from the fresh streams and retries from the top, **once** (`urlsRefreshed` guard); only if the re-sign also fails does it fall through to the existing loud error. No UI/TTL change anywhere: `chrome.scripting.executeScript` with `world:'MAIN'` runs against the live page (service workers can't touch page JS), and re-injecting the content script is idempotent. **Two real bugs found in this flow via live testing 2026-08-25**: (1) the handler used to return `{ok:true, data:{ok:true, streams}}` — but background's `onMessage` wraps `handle()`'s result as `{ok:true, data:result}`, so the sidepanel got a DOUBLE-nested `data` and could never read `r.data.streams`, meaning the 403 self-heal silently never fired for bilibili OR youtube (fixed: handler returns flat `{ok:true, streams}`, sidepanel reads `r.data.streams`); (2) googlevideo 403'd the plain extension-context download even with fresh pot URLs — needs the DNR Referer+Origin+Cookie injection described in the downloadAudioBytes bullet.


### 字幕文本的标记归一化

<!-- from AGENTS.md line 635 @ 79d7ad3 -->

- **Subtitle text is markup-bearing, and must be normalized before it leaves the parser** (2026-09-10 user report: 「原生视频字幕带 `<b>`，我们显示的也带」). Verified against real timedtext fetched live (2026-09-10): a track's text is served **verbatim** — creator-uploaded/edited captions carry inline markup (`<b>`/`<i>`/`<u>`/`<font color=…>`; the caption editor's bold/italic/underline buttons write those tags), an ASR track wraps every word in `<s ac="0">` timing runs (`<p t="18800" d="7160" w="1"><s ac="0">We're</s><s t="239" ac="0"> no</s>…</p>`), and the **same markup also arrives entity-escaped** (`&lt;b&gt;`) — which the old parser passed through its `([^<]*)` capture and then decoded into a literal `<b>` for the UI. `normalizeSubtitleText` is applied by both parsers, so json3 and XML paths are covered by one rule. Its design is **two-stage on purpose, because mistaking prose for a tag is the only way cleanup could lose real subtitle text**: (1) strip tag-shaped text from the raw source — XML cannot carry a bare `<` in text and json3 writes formatting as literal tags, so anything tag-shaped there is genuinely markup; (2) *after* decoding entities, remove only **matched pairs** (`<tag …>…</tag>`) — decoding is what turns entity-encoded prose (`x&lt;b and c&gt;y` → `x<b and c>y`) into something tag-shaped, and a pair requirement separates real/escaped markup from accidental prose. Out-of-range or lone-surrogate numeric entities are dropped instead of throwing (one bad entity must not null the whole transcript). **Non-regression evidence, not just tests** (differential run of old vs new parsers over the live-captured bodies): the manual track's caption text is byte-identical (2089 → 2089 chars, only embedded newlines now join into one line, matching what the json3 path already did); the ASR track's XML text goes 31 → 1446 chars and is **byte-identical to the independently-parsed json3 result**, with all 4 previously-extracted lines retained. **Two real bugs fixed in the same pass**: `parseTimedtextXml`'s inner capture was `[^<]*`, so every word-timed ASR line matched nothing and was silently dropped (4 lines before, 52 after); and the srv1/srv2 `<text start dur>` + TTML `<p begin>` shapes were unreachable. The rewrite is a superset of the old timestamp handling — both `<p>` and `<text>` now accept `t`/`tStartMs`/`start`/`begin` via one `parseSubtitleStart`, so it can never extract fewer lines than before. Stage 2b's inline duplicate of the json3 loop now just calls `parseTimedtextJson`.


### YouTube pot-URL 复验

<!-- from AGENTS.md line 681 @ 79d7ad3 -->

  - **RE-VERIFICATION 2026-09-10 — the 403 did not reproduce, but this does NOT overturn the verdict above, and the sample is n=1.** From a plain Node client (datacenter IP, no logged-in account), a pot-less `c=ANDROID` audio URL returned `206` + data for a 1KB range, 256KB, 2MB and a **full un-ranged GET of the whole 3,449,447-byte file (`http=200`)** — and every suspected trigger was varied with no 403: `Origin: chrome-extension://<id>` (the exact value the DNR rule exists to rewrite), `Origin: null`, `Origin: https://www.youtube.com`, `Referer: https://www.youtube.com/`, and the real YouTube cookie set (`__Secure-YNID`/`VISITOR_INFO1_LIVE`/`YSC`…) read from a live watch page. Its caption URL's `fmt=srv3` shape confirms these were the same `c=ANDROID` pot-less streams the 08-25 logs showed 403ing. **Critical caveat on the sample**: every one of those measurements came from a single video (`dQw4w9WgXcQ`) — the most-served video on the platform, and plausibly special-cased by YouTube. Seven other videos tried in the same session (varied languages/ages/types, incl. the first-ever YouTube upload and a CC-licensed film) all came back `playabilityStatus: UNPLAYABLE` / `This content isn't available, try again later` with **zero** caption tracks, while `dQw4w9WgXcQ` returned its full 6-track list on back-to-back requests (so this is per-video, not rate limiting). Consequence: **caption coverage cannot be sampled from such an environment at all, and a single atypical video proves nothing about normal ones.** **What this does and does not change**: it shows the 403 is not an unconditional property of pot-less URLs, so the original "do NOT invest further" should be read as *"needs a fresh in-browser retest before investing"* rather than *"proven impossible"* — but the 08-25 verdict must still be treated as **unrefuted and unverified**, not as overturned. A retest is cheap and is the only thing that settles it: attach a caption-less YouTube video with the extension loaded and watch whether `downloadAudioBytes` 403s. **Related structural point** (why this feature matters despite YouTube auto-captions): caption-less YouTube videos are common — auto-captions exist only for a limited set of ASR languages and only when speech is detected (music/ambient/no-dialogue → nothing), uploaders can switch them off, and Shorts/long-tail content often has none — so for those videos our own ASR is the only route, not a nice-to-have fallback.

## Offscreen ASR 后台任务（2026-11-11）——关侧栏不中断

长音频转写改在扩展的隐藏文档（`offscreen.html` + `lib/asr-runner.js`）里跑，不再挂在侧栏：关闭面板不再取消「下载 → 转码 → 上传 → 轮询 → 转写」链路。`manifest.json` 增加 `offscreen` 权限；`build/package.mjs` 把两个文件纳入打包。

管线本体单点在 `lib/asr-audio-pipeline.js`，通过 `env` 缝（`progress` / `refreshStreams` / `onTaskSubmitted` / `onStatus` / `onUploaded` / `signal`）注入执行环境——面板路径与 offscreen runner 跑同一份代码，禁止在 `offscreen.js` 里另起一份。

`lib/asr-job-store.js` 用 `chrome.storage.session`（内存态，随浏览器退出消失）保存任务相位、供应商、`taskId`/`fileId` 检查点与进度；**绝不**存 API Key、Cookie 或签名媒体 URL——这些只存在于单次运行的 payload 里。

恢复路径：SW 唤醒/更新与 30 秒看门狗 alarm 都会调用 `resumeActiveAsrJobs()`；扩展更新会销毁 offscreen 文档，因此安装时同样恢复在途任务。有副作用失败只标记 `paused`（绝不自动重试），面板提示重新附加，任务从检查点继续而不是重跑上传。

DNR 头规则是下载生命线：最后一个 navPort 断开时的清扫在 `hasActiveAsrJobs()` 为真时保留 ASR 规则；storage 读取失败时同样**保留**（删掉正在下载的请求头，比留一条陈旧规则给下次启动清扫更糟）。

降级：`chrome.offscreen` 不可用时，面板原地跑同一管线，并明确提示「关闭侧栏会中断」。

---

> 源头：AGENTS.md「Video ASR subtitles (multi-provider)」节；attach-asr.js / attach-asr-qwen.js / asr-shared.js 头注释。同步于 2026-10-07（百炼适配器落地：omni chat + filetrans 任务 API、热词、原始字节直传、默认供应商翻转）。

>
> 相关页：[Provider 与 Agent](Providers-and-Agents-zh) · [安全模型](Security-Model-zh) · [架构](Architecture-zh)
