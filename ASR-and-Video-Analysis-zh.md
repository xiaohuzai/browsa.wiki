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

---

> 源头：AGENTS.md「Video ASR subtitles (multi-provider)」节；attach-asr.js / attach-asr-qwen.js / asr-shared.js 头注释。同步于 2026-10-07（百炼适配器落地：omni chat + filetrans 任务 API、热词、原始字节直传、默认供应商翻转）。
