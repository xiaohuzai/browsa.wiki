# Provider 层与 Agent 接入

[English](Providers-and-Agents) | **中文** | [日本語](Providers-and-Agents-ja) | [한국어](Providers-and-Agents-ko) | [Español](Providers-and-Agents-es) | [Português](Providers-and-Agents-pt) | [Русский](Providers-and-Agents-ru)

## 四种 wire protocol（apiStyle）

`lib/llm-client.js` 是协议层。四条流共用一个 `openSSEStream()` 骨架（fetch / 错误分类 / 预算协商 / abort / SSE 切帧 / 收尾），每协议只留 `buildRequest` + 纯事件解析；SSE `data:` 载荷抽取单份（`sseDataPayload`，多行 data 合法拼接；2026-11-03 起住在 `lib/sse-reader.js`——叶子传输不该反向 import 协议模块，llm-client re-export）：

| apiStyle | 端点 | 备注 |
|---|---|---|
| `chat` | `/v1/chat/completions` | 另解析 DeepSeek 风格 `reasoning_content` |
| `responses` | `/v1/responses` | 原生 `input_*` 多模态拼写 |
| `anthropic` | `/v1/messages` | 显式 `cache_control` 两断点（系统提示 + 最后消息）——Anthropic 无隐式前缀缓存 |
| `runs` | Hermes `/v1/runs` | agent 协议：审批/澄清/工具/思考事件 |

`thinking: 'inline' | 'omit'`（默认 omit）控制推理文本是否包进一个 `<thinking>` 块内联在 delta 流里；**只有主聊天与追问卡用 inline**。runs 的 `reasoning.available` 是答案重放不是思考，echo guard 必须丢弃（ADR-0004）。

**取消判定只有一个 owner（2026-11-03）。** `lib/abort-error.js` 的 `isAbortError(signal, e)` 是 chat 与 subchat 共用的消费侧谓词：`signal?.aborted` 权威（裸字符串 reason 如 `abort('user-cancel')` 让 fetch 以字符串本身 reject——没有 `.name`），`AbortError` name 命中盖嵌套超时 controller，**故意不做文案兜底**（`/aborted/i` 正则曾把含 "aborted" 的真实 provider 错误误判为用户取消）。生产侧 llm-client 的 `classifyFetchAbort(e, signal)` 是 fetch catch 归一单份（此前四份手抄）；bridge/opencode 内层 `abort()` 刻意不带 reason，让外层字符串 reason 活过二跳分类。新协议 adapter 继承契约而不是重抄一遍。Tests：`abort`、`llm-client-fetch-abort`、`bridge-client`、`subchat`。

## 回合请求阶梯

主聊天的每-provider 请求形状四度重建（初始 / 溢出重建 / 续写 / 时间戳改写），收拢为 `createTurnRequest`（prepare / rebuildFrom / continueWith / rewriteWith）——chat-handler 留「何时」，阶梯管「如何」。**追问卡故意不并入**（独立会话语义，ADR-0007）。

## 输出预算与截断

- 默认 `max_tokens` 32768；服务器拒收超帽（400）时 `renegotiateOutputCap` 从错误文本提取真帽重试一次。
- `finish_reason === 'length'` → **一次**静默续写（防重复指令，silent 第二趟）；仍截断 → DONE 带 `outputTruncated`，面板 toast + 「继续生成」按钮。这里没有暴露 max_tokens 手填框——「需要逐模型知识的旋钮是设计 bug」（用户原话）。

## 四家 Agent

| Agent | 通道 | 会话 |
|---|---|---|
| Hermes | `/v1/runs` | 服务端会话（storage 持 sessionId）；当前轮部件用规范 `text`/`image_url`，`conversation_history` 一律字符串（严格层 422 实锤，2026-09-24） |
| OpenCode | `opencode serve` HTTP | 服务端会话；随机端口 → 推荐固定 `--port` |
| OpenSquilla | 本地网关 `ws://…/ws` | 每对话一个网关会话（`webchat` 种类——app 侧边栏隐藏 cli 类会话，webchat 才可见、可接力）；超 6 万字符附件变 `page-context.md` 文档上传；origin 白名单见安全模型页 |
| Agent Bridge | `@xiaohuzai/agent-bridge` 本地守护 | codex/claude/pi/gemini/dsh 适配统一 HTTP 协议（外加 **zcode**——桥的 headless CLI 适配器，见下文「Headless agent」）；订阅登录即可当模型源（gemini 为 Google 登录，dsh 为 DeepSeek API key——端到端已验证；仅桌面账号登录跑不通 CLI 侧回合）。**workbuddy 已于 2026-10-15 整体移除**（WorkBuddy AI 桌面 5.7.6 删除了适配器依赖的常驻 ACP 网关，用户裁定：闭源无开放 API 的 agent 不稳定，不再追内部面） |

公共层 `lib/agent-turn.js`：agent 回合只发**用户当前轮 + 尾部页上下文连续段**（transcript 在服务端，不重发历史）；图片走 `pickTurnImages`（≤18 张 / 4.5M 字符 URL 预算——2026-10-11 随 agent-bridge 0.8.0 的 16MB body 上调，发送侧与附加侧同一规则族）；切换到 agent provider 时的「带上当前对话继续」= 一次性 `backfill`（纯文本转录，尾部 200K 封顶）。

**Squilla 流文本路由（2026-10-07）**：`session.event.text_delta` 带 `presentation` 标记——`intermediate`（工具调用后的步骤叙述）折进 `<thinking>` 通道；工具前导句（上游为流式不卡顿故意标 `answer` 先播，issue #358）在首个工具边界被追溯折叠；`answer_generation_reset`（多模型融合/回退）丢弃陈旧回答、静默拼入权威快照。纠正后的 `full` 随 DONE 下发——`SUBCHAT_DONE` 也携带，追问卡终渲与续轮转录都改用之。

## 跨入口接力：agent 侧会话命名与 ID（2026-10-01）

对 agent provider，transcript 本来就在 agent 侧（agent 回合只发当前轮）——「让 agent 自己的 UI 接手会话」缺的只是**可发现性**。两件事：

- **自动命名**：hermes 回合成功后一次性 `PATCH /api/sessions/{id}`（上游原版 API，服务端净化标题、精确重名拒收），标题 = `browsa：` + 当前轮首条用户文字（48 字封顶）。盖戳语义（`hermesSessionTitled_<provider>`，与会话 ID 同生命周期）：**成功与 4xx 都盖戳**（重名不许变成逐轮重试），仅传输失败（status 0）留给下个成功回合；PATCH 自身 10s 超时、await 与 2.5s 上限竞速，绝不拖慢 DONE。五家 bridge agent 的接续能力（codex/claude/pi/gemini 2026-10-01 全量查证、dsh 2026-10-09 补充，均源码级）：

| agent | picker 可见 | 命名通道 | 接续方式 |
|---|---|---|---|
| codex | ✓（picker 条件 `has_user_event=1 AND title<>''`，真实回合即满足；DB 全局无 cwd 隔离） | 桥 `POST /threads/{id}/title` → app-server `thread/name/set`（已接） | 按名或按 ID `codex resume` |
| claude | ✓（桥侧 transcriptFix 落盘把 `entrypoint: sdk-*` 翻成 `cli`，#56；Mac 实机确认） | 无 client 改名通道（claude-agent-acp 自带 AI 标题） | `claude --resume`（picker 或按 ID） |
| pi | ✓（ACP 会话落 pi 自己的 cwd 范围存储，picker 同店可读；默认 Current Folder 范围，tab 切 All、ctrl+n 按名过滤） | pi 原生 `set_session_name` RPC（`session_info` 名条写入 jsonl）——pi-acp 只在回合内 `/name` 命令暴露，桥未接 | `pi --resume`（picker）/ `--session-id <ID>` |
| gemini | ✓（列表只剔除 `kind:"subagent"`，bridge 会话 `kind:"main"` 在列；`~/.gemini/tmp/<cwd>/chats/` 同店） | 无命名通道（标题取首条用户消息） | `gemini --resume`（index/ID，cwd 范围） |
| dsh | ✓（桥侧把新会话 id 幂等登记进 `~/.dsh/storages/workspace.json` 工作区成员表——agent-bridge #86——且自 agent-bridge #89 起，无工作区拥有条目 cwd 时桥会自行补建工作区记录（dsh-workspace domain v2 落盘形状读自 dsh 0.2.0-rc.2 源码；realpath 规范路径；带版本门），零手动配置即可见于桌面端/Web 会话列表；会话与桌面同店——凭据 standalone 侧仅 key（`~/.dsh/.credentials.yaml` 的 `refs.DEEPSEEK_API_KEY`；`deepseek-account` 路由经桥未验证），每回合补登自愈） | 无命名通道（ACP 无 rename；标题取首条用户消息） | 桌面端/Web 工作区列表点开续聊（browsa 侧重连走 ACP `session/resume`） |

squilla ✓（2026-10-07：v4 WS `sessions.rename {key, displayName}`，gateway ≥0.5.5——源起 gateway 实测改名入列 `sessions.list`）。会话本身也已侧边栏可见：browsa 新会话用 `sessions.create kind:'webchat'` 建（key `agent:main:webchat:*`，app 侧边栏**有意隐藏** cli 类会话；webchat 键归类普通聊天、直接出现在列表里，实测 `surface=webchat, sessionKind=chat`）；大文本的准入改写按**发送时** `_source` hint 判定而非会话键（cli hint 照发，3 万字符实测 `message_len=30086, attachments_count=0` 原样直达——0.5.4 的预览降级坑不会复发）。存量 cli 会话仍可从 browsa 续聊（app 里浏览不到）。opencode 仍待验证。追问卡的专用会话故意不命名、保持 cli 种类不进侧边栏。
- **会话 ID 可见**：`storage.getAgentSessionInfo` 单点持有四种 agent 的会话键形状（bridge 按端点，`activeModel || baseUrl`）；会话抽屉列表上方渲染「Agent 会话」行（短 ID + 复制），LLM provider / 无会话时隐藏。
- **回合步骤账本随交接（2026-10-23）**：助手条目可带 `steps` 数组（该回合工具实际做了什么——名称/目标/成败）。`buildAgentBackfill` 把它渲染进一次性交接（带 `providerLabel`），下一个 agent 继承到的是「跑了 `npm run deploy`，失败」而不是「我改好了」；LLM 腿则由 `prepareHistoryForModel` 确定性注记存储条目。完整契约见存储模型页「回合步骤账本」。

## 审批 / 澄清中继

agent 的危险操作审批与反问澄清经 `lib/handlers/approval-relay.js` 单点中继（两路 pending 条目都按 `agentPendingKey(scope)`——`<tabId|subId>::<seq>`——键控，并发请求堆叠，卡片各按自己的 reqKey 中继，2026-10-15）。pending 条目的形状就是分派接口。UI 侧 `turn-chrome.js` 是主聊天与追问卡共享的回合外壳（思考中指示、工具进度、审批卡、用量 chip）。

## Provider 选择 UI 的既定规则

- 下拉**只列已配置**的 provider，可达者优先（稳定排序）；零配置时显示禁用占位项。
- 存储的 activeProvider 不在已配置集 → 自动改选第一个配置项并持久化（修状态不是改偏好）；首次 ping 可达也自动切换（只一次）。
- 多模型 provider：模型 ID 逗号分隔；下拉逐模型展开；`resolveChatModel` 只认仍属该 provider 的 activeModel。
- LLM/Agent 两组都是 tab 式卡片（agent 组默认折叠；tab 顺序 [bridge, opencode, hermes] 被测试钉住）。

## CAPABILITY_HINTS 经济学（ADR-0010，勿再提压缩）

每 CHAT 回合系统提示 = 用户 systemPrompt + 回复语言行 + `CAPABILITY_HINTS` + `CHOICE_REQUEST_HINT`；必须保持**字节稳定前缀**（逐轮关键词门控会破坏 KV prompt-cache 从 0 开始的前缀）。每个残留条目都是用真渲染 bug 换来的——没有查过 AGENTS.md 历史不许「精简」它的 why 句。渲染器漏格式的修法是**更好的提示**，不是运行时检测。

## Hermes 推理管线实情（2026-09-11/12 真机验证）

`/v1/chat/completions` 兼容层不在任何字段里吐 agent 的推理——gateway 从不订阅 agent 的 `reasoning_callback`（数据在 agent 内部存在，但没有接进兼容流）。因此 SUBCHAT 走 `runsApiStream`、用**专用 per-subId 会话**（`subchatHermesSessions`；绝不用主聊天的存储会话）而非兼容路径——两通道每轮成本实测相当（~9.7K input tokens；两边都是每请求新建 agent）。中止经 `subChatRunIds` 打服务端 `/v1/runs/{id}/stop`。

`/v1/runs` 唯一的 reasoning 载体 `reasoning.available` 来自 `_relay_thinking(assistant_message.content)`——把该步**答案**内容剥掉标签后 ≤500 字的 replay，在 step 末尾（message.delta 流之后）发出。单步轮里它与已流式文本逐字节相同，llm-client 的 echo guard 丢弃它是**正确**的——显示它就是复读答案，勿「修」guard（ADR-0004）。agent 的实时推理 delta（`_fire_reasoning_delta`）不达任何 API 面，因为 gateway `_create_agent` 不传 `reasoning_callback`；真要暴露实时思考需要 Hermes 侧补丁（订阅 reasoning_callback → tool_progress_callback("reasoning.available", …)）+ browsa 侧把连续 reasoning.available 合并成一个 `<thinking>` run。

`thinking` 选项（2026-09-11）：三条无状态流都接受 `thinking: 'inline'|'omit'`（默认 `'omit'`）——'inline' 把推理 run 包成 delta 流里**一个**内联 `<thinking>…</thinking>` 块。**只有** chat-handler 和 subchat-handler 传 `thinking:'inline'`（主聊天 + 追问卡要活折叠块）；其余消费者（attach-summarizer / mermaid-repair / selection-explain / agentic-extract）保持 omit 默认——输出必须是干净文本，勿翻默认。

## 按模型思考档位：就近拟合、拒绝恢复、目录导入（2026-11-09）

机制移植自 magpie（yetone/magpie：models.dev 档位 + 就近拟合 + 拒绝学习），按 ADR-0003 只取**技术**、不搬注册表。

`lib/reasoning-levels.js` 只凭模型 id 回答两件事：它说哪套档位词表、每个档位按 API 方言（`chat` / `responses` / `anthropic`）变成什么 wire 字段。两张有序规则表，**最后命中者胜**且刻意没有 catch-all——未知模型保持惰性（picker 无档位、请求不发任何字段）。词表优先级：用户 `modelLevels[model]` > 内置规则 > 导入的 models.dev 目录 > 无。字段映射独立解析：命中规则用规则 maps；词表来自用户/目录（无规则）时用 `DEFAULT_MAPS`（chat 默认是 thinking + enable_thinking + reasoning_effort + reasoning 四形状霰弹——严格网关拒绝时由下面的恢复路径兜底）。生效档位：`reasoningByModel[model]` > 卡级 `reasoningDefault` > `auto`；档位不在该模型词表内时**吸附到唯一规范阶梯**（`none,minimal,low,medium,high,xhigh,max`）的最近一档，平局**向上**，off 档只在用户显式选关闭时才出现——过期的档位**绝不**被静默变成「什么都不发」。`auto` 语义不变（不发）；`provider.reasoningRaw`（JSON）仍最后合并，作为未知厂商的逃生口。

**拒绝恢复（2026-11-09）**：供应商不接受 reasoning/thinking 请求体字段时以 400/422 点名（`Unsupported parameter: reasoning`）。`isReasoningRejection` 要求**锚定**的状态前缀（`HTTP 400:` / `/v1/messages HTTP 422:`）+ 字段词 + 拒绝词——500/502 响应体里引用上游 400 的文本**不**匹配；`ProviderAPIError` 门把 bridge/opencode 的裸 Error 排除在外。命中后 CHAT 一次性剥掉**整个** reasoning 对象（绝不删单个键——anthropic 方言的 `thinking` 就是这个对象本身），不消耗瞬态重试阶梯地重发一次，并且**只在剥字段重试真的成功之后**才把 provider+model 写进 `chrome.storage.session`（`browsa.reasoningRejected`，上限 64，按插入序驱逐）——一次网关抖动不得让一个模型整个会话都发不了档位。SUBCHAT 只读同一记忆做**预抑制**（ADR-0007 保持其单发路径）。`isStatelessProvider`（provider-resolver）是「该 provider 是否携带 reasoning 字段」的唯一门：剥字段重试、记忆读取、约 200KB 的目录读取全部走它，任何 agent kind 都不为这些买单；bridge 图片上限 400 门原样未动。

**models.dev 目录导入（2026-11-09）**：设置页可**点击**导入 `https://models.dev/api.json`——绝不后台拉取、绝不每轮拉取；没导入 = 行为逐字节不变。`lib/model-catalog.js` 把它蒸馏成 `{version, fetchedAt, models: {id → 档位表}}`（约 4k 键、约 200KB），存放在一个**定向读键**里且**不进 `GET_ALL_KEYS`**（目录读取绝不能搭每轮 `getAll` 的车）。投票按 **canonical 身份**合并（`canonical_model_id` = 同一模型，raw id 与 canonical id 永不打架），同族无词表的模型借用族内最新词表，纯 toggle 模型回落 `disabled/enabled`。目录只喂 picker，绝不改写 provider 配置。卡片 UI 有逐模型覆盖行（`reasoningByModel` / `modelLevels`，Save 时从行 DOM 派生；agent 卡永不写它们）；已存档位若掉出当前词表，作为额外选项保留而不是被改写。

## 设置页供应商 UI：tab、key、图片、回复铭牌（2026-09）

**Agent 卡合并 tab（2026-09-14，用户两次反馈：设置页 AI 卡片太多 / 未配置的 Hermes 永远常驻）**：agent 组渲染分段类型控件，四个 tab——Agent Bridge / OpenCode / OpenSquilla / Hermes——只显示当前 tab 的卡。**tab 是视图偏好，不是开关**：三张卡仍然完整构建（存储形状与解析层零改动），同时配置 bridge 和 opencode 两个都活着，每个桥端点照旧在侧栏下拉里展开成独立条目。agent 组默认收起（`agentGroupOpened` 为本次会话记住手动展开——点 tab 会重跑 renderProviders，不记就又被折回去）；tab 药丸带金色「已配置」圆点。**DOM/卡片顺序锁死 [bridge, opencode, hermes]**——不按 DEFAULTS 键序、不按组序；options-provider-ping.test.mjs 的顺序 lockstep pin 钉住（改序必改测试）。`localAgentTab` 解析链：显式偏好 → 恰好只配置了一个 → activeProvider **仅当它本身已配置**（全新安装的 activeProvider 是未配置的 hermes——默认落那里正是「Hermes 永远常驻」抱怨的根源）→ bridge 兜底。LLM 组同样 tab 化（2026-09-25）：每个 provider 别名一个 tab + 常驻 `＋` 新增 tab（唯一创建入口——旧的底部添加条没了）；可见 LLM 卡跟随页内存 `llmEditorTab`，**刻意不持久化**。桥 tab 文案 `Agent Bridge`——tab 是**类型**选择器、其余三个是产品名，旧版在 tab 上列 agent 名会被读成「还有三个可切换的 agent」；agent 枚举留在卡片体与侧栏下拉里。

**bridgeApiKeys 铁律**：`bridgeApiKeys` 映射里只要有**任意**条目即为权威——映射里缺席的端点解析为 `''`，**绝不**回落卡级 key（回落会把 A 桥的 token 发给 B 桥）；只有完全没有该映射的配置（单 key 时代）才回落 `provider.apiKey`。渲染（映射缺失时行预填旧卡级 key）与 pingCard（逐端点鉴权）镜像同一规则。

**Agent 图片（2026-10-11 上限）**：图片走 `/turns` 的 `images` 数组；共享的 `withTurnImages`/`pickTurnImages` 截选（现值 `AGENT_TURN_MAX_IMAGES=18` / 4.5M chars，first-fit——预算紧张时新粘贴的图优先于陈旧附加图存活）+ 被砍时出模型面短缺点名；留用图另挂 `[图1]…[图N]` 锚（`imageAnchorNote`，2026-09-25：新贴的图被看到了、但「结合这个图片」被解析成「第一张图」——桥/opencode 的服务端 transcript 把旧图按像素留着，指代词需要与穿插图管线同一套 [图N] 约定；**hermes/LLM 路径不加锚**——它们的历史图在请求前已退化为 `[image]`/标签）。客户端过滤器（`bridgeStream` 的 `safeImages`、opencode 的 `opencodeFileAttachments`）形状严格：一个坏 URI 就会 400 整个桥回合 / 在服务端毒死整个 opencode 回合。

**回复铭牌 + 换供应商接力（2026-09-08）**：每条助手回复带 `providerLabel`/`providerKey`，由共享命名模块 `lib/provider-display.js` 的 `providerEntryLabel` 计算——「Alias · 后缀」标签的唯一来源；下拉与回复 chip **不得漂移**。铭牌盖在 `initStreamState`（跨 tab 切换经 STREAM_PEEK 存活）、DONE chunk、入库条目三处；面板渲染 `.msg-provider` chip **前置**到气泡首位（左上发件人标签惯例——最初在右下角、被读成元数据；firstElementChild 断言锁定）。会话中途切到 agent 供应商触发 `agentSwitchNeedsPrompt` 的接力卡：「带上当前对话继续」设一次性 `pendingAgentBackfill`，随下一条 CHAT 以 `msg.backfill` 传递 → `buildAgentTurn(…, {backfill:true})` 把 `buildAgentBackfill` 的纯 用户/助手 文本转写垫在前面（尾部 page-context run 之前的全部——那些条目原生随行、不重发；图变标记；尾部保留 200K 字符上限；续写/改写腿**永不** backfill）；「新建会话」走 newSession()；不选直接发送则卡片消失、按原行为继续。**Render hints（2026-09-13）**：桥分支（chat+subchat）在每会话/线程的**首**回合附加 `withAgentRenderHints` 的围栏词汇表（首回合信号 = 空 session id），让 codex/claude-code 不动桥协议就学会活渲染围栏。

## agent-bridge 集成：动机、边界、历史

**为什么存在**：ChatGPT Plus / Claude Pro 订阅户没有 API key——从 browsa 侧栏驱动他们本机已登录的 CLI agent，等于把订阅变成页面聊天的后端。桥是独立项目（github.com/xiaohuzai/agent-bridge，npm `@xiaohuzai/agent-bridge`，Node 18+），自身零运行时依赖；只随包以 bundled optionalDependencies 形式发两个无状态 ACP shim。agent CLI **刻意用用户自己的安装、绝不 pin**（2026-10-06 拍板）：pin 住的 CLI 会 fork 用户终端写入的 `~/.codex`/`~/.claude` 状态，把同一个工具的登录与历史劈成两份。

**产品边界**：绝不把 daemon vendor 进 browsa。桥刻意保持 UI/产品无关——它自己的 AGENTS.md 禁止产品耦合——并服务所有客户端；browsa 只是它的第一个用户。browsa 只发客户端（`lib/bridge-client.js`），说中立 wire 协议 v1（权威合同：桥 `server.mjs` 的头注释）。

**narration-leak 修复（2026-10-06）**：codex 在工具调用前会解说，transcript 里那些条目标 `phase:"commentary"`；桥以 SSE `note` 事件露出，`bridgeStream` 把它们路由到工具进度面（💬 行 → steps 折叠）。陷阱在于：朴素的客户端直接拼接 delta，直播的解说就混进了回复正文。`done.full` 只携带 agent 的**最终**消息、**权威高于**客户端 delta 拼接——bridge-client.test.mjs 钉住。

**历史**：本方案取代 2026-09-05 删除的 NM-shim 路线（workbuddy/codex 的 Native-Messaging host manifest）——终端命令（`npm i -g` + `agent-bridge serve`）比 NM manifest 好分发，Chrome/Edge 表现一致，且能在浏览器重启后存活。browsa 侧全部 agent 管线克隆自 opencode 集成（chat-handler 分支 + 静默续写/改写二段、per-thread subchat 表、attach-summarizer 早退、`kind:'bridge'` 审批中继、清历史时抹会话）。

## Headless agent：ZCode（2026-10-21/22，agent-bridge ≥0.12.0）

ZCode 是闭源桌面 agent，**没有 ACP**。它的机器面只有 headless `-p`、app-server 与 TUI 三条（`app-server`/`agent-server` 两个取值 dispatch 到同一个 stdin/stdout 传输——bundle 里不存在任何 TCP listener）。桥为此加了第三种适配器种类 `headless`：`adapters/headless-cli.mjs` 加 registry 里的一条 per-agent profile（`kind: 'headless'`，argv 模板 + 事件解析器）。这**刻意不是** browsa 侧的集成——browsa 仍然只对本地桥说中立的 v1 wire 协议，和 codex/claude/pi/gemini/dsh 完全一样，扩展里没有任何 zcode 专属代码路径。更早的原生适配器（`adapters/zcode-server.mjs`，骑桌面端的 stdio server）保持搁置：桥 spawn 的 server 会先注册 provider、然后在回合开始丢弃客户端（"ZCode Protocol client is disposed"），2026-10-21 重新实测过。

**机制。** 每回合一个进程：`zcode -p … --output-format stream-json`（全新 prompt 会带上 CLI 自己约 28K token 的系统提示），其 JSONL 流映射成 v1 的 `start` / `delta` / `tool` / `usage` / `done`；会话靠 `sessionId` + `--resume` 续（`--resume` 同时跳过模型解析，沿用该会话原本的模型）。`note {kind:'model'}` 事件报告 CLI 实际解析出的模型（取自 `turn.started.intent.modelSelection`，唯一可信来源）；桥不传模型、也传不了。**跑哪个模型完全由 ZCode 自己的供应商排序决定**（`providerOrder` 第一家 provider → 它的 `modelOrder` 首项）；`defaultModelSelection` 在 `-p` 路径上被忽略，账号订阅类 provider 永远不会被自动选中——没有可见的自定义供应商时 `zcode -p` 报 `Select a model before sending a message`。

**`mode` 是唯一的权限闸。** CLI 自己 `-p` 的默认是 yolo，所以由桥的 entry 字段决定：`edit`（默认——自动应用改动）、`plan`（只读）、`guarded`（yolo 但在危险 shell 命令前暂停——headless 下是**拒绝**而不是卡住）、`yolo`；`build` 是 headless 下唯一别用的，因为它等一个没人能点的审批。图片降级为文本说明——CLI 只接受本地文件的 `--attach`，桥从不往磁盘写用户图片。

**CLI 定位**：entry 的 `command`（非默认值时）> `ZCODE_CLI` > PATH 上的 `zcode` > 桌面版自带 CLI 自动发现（Linux `~/.zcode/server/bin/zcode`；macOS/Windows 用 app 自己的 node 运行时执行 `resources/glm/zcode.cjs`）。零配置是受支持的路径。这条路线暴露并在桥里修掉的两个真机 bug（PR #105/#110）：builtin/personal 两条 provider 配置路径必须**成对**提供，否则 CLI 降级打印 "ZCode Built-in missing"；以及 macOS 上每条命令都弹 Terminal 窗口，直到桥改用自己验过的 node 运行 CLI。2026-10-22 审计最终选它而不是 Orca 式 TUI 屏幕解析——实机抓到的协议事实是耐久的，屏幕像素不是。

**文档覆盖**：browsa README（zh/en 权威，五语 best-effort）、落地页（七语）、guide 的 provider 页（zh/en），以及桥自己的 README/docs/agents/site。

## 实现细节（2026-10-17 自 AGENTS.md 下沉）

> 这一节承接 AGENTS.md 里原本内联的机制与事故叙事；AGENTS.md 现只保留裁决卡与本节指针。源文列为节号以便追溯。


### provider 下拉只列已配置项

<!-- from AGENTS.md line 434 @ 79d7ad3 -->

`populateProviderSelect` (`sidepanel.js`) **lists only CONFIGURED providers** (2026-09-09 user requirement — Hermes/opencode/bridge ship with an empty `baseUrl`, and an unconfigured entry only ever fails with 「Base URL is not set」; bridge's `baseUrl` = first endpoint, same predicate) and sorts them reachable-first (stable sort — ties keep `DEFAULTS.providers`' original order). Zero configured providers → one disabled placeholder option whose text is just 「未设置 / Not set」 (an empty `<select>` reads as broken; 2026-09-09 user call: the earlier 「未配置任何 provider — 打开 ⚙ 设置」 was too wordy). When the stored `activeProvider` is NOT among the configured ones (fresh-install default `hermes`, or its baseUrl just cleared), the first configured option is selected AND `SET_ACTIVE_PROVIDER` is sent to persist it (with a toast) — otherwise the dropdown would show A while every request went to B and failed; a `_activeProviderRepairSent` flag makes this once-per-transition (reset whenever the active provider is valid again) and the repair is an invalid-state fix, not a preference change (pingCard does the same auto-switch on first reachable ping). `pingCard` (`options.js`) auto-switches `activeProvider` the first time a provider transitions from not-reachable to reachable (a real successful ping) — this is what actually prevents the "configured an LLM provider but the dropdown silently stayed on Hermes" trap, since ping state (not baseUrl presence) is the signal. Re-pinging an already-reachable provider does **not** re-trigger the switch, so it won't clobber a deliberate switch between multiple already-verified providers. `saveCard` unconditionally clears `_pingState[name]` on every save — capture `wasReachable` *before* calling `saveCard`, not after, or the check is always false. Each **LLM** provider card also carries a compact **API style** dropdown (`data-k="apiStyle"`, values `chat`/`responses`/`anthropic` labeled `apiStyleLabel()`) — the agent (Hermes Agent) card does **not**: it speaks its own fixed `/v1/runs` protocol, so it exposes only Base URL + API key. See "Provider API styles" below. Each LLM card's **Model ID also accepts a comma-separated list** (2026-08-30, the user-driven replacement for the reverted /models auto-detection — gateway lists like Ark Coding's omit plan-entitled models, so the source of truth is what the user types): `saveCard` normalizes it into `provider.models` (trimmed/deduped/order-kept) + `provider.model` (first entry, so Ping and every legacy consumer keep their semantics; the card re-renders the joined list), and `populateProviderSelect` expands a multi-model provider into one dropdown option per model labeled `Alias · model — status` (`dataset.model` carries the id; single-model providers and agent cards keep the bare `Alias — status` shape). Picking one persists **top-level `activeModel`** via `SET_ACTIVE_PROVIDER {name, model}` (background → `setActiveProvider(name, model)`; `pingCard`'s first-reachable auto-switch and active-provider deletion both clear it to `''`), and `resolveChatModel(provider, all)` (`provider-resolver.js`, wired into all four chatStream/responsesStream/anthropicStream call sites in chat+subchat handlers) picks the effective chat model: `activeModel` **only when it still belongs to that provider** (`providerModelList().includes` guard — a stale id can never leak to another gateway), else `provider.model`. Old configs without `models`/`activeModel` degrade to today's behavior.


### 桥卡多 agent 与图片

<!-- from AGENTS.md line 343 @ 79d7ad3 -->

**Multi-agent on one card + images (2026-09-08; per-row editor 2026-09-09)**: the bridge daemon's `serve --config` mode runs ONE bridge per agent, each on its own port with the agent's name in `/health.agent` — the options card models this as a PER-ROW endpoint editor (one row = one bridge URL + an optional alias field; ＋ Add agent appends, ✕ removes with a fresh empty row always taking the last row's place so the card never renders rowless; the v1 comma-separated Base URL input was user-rejected as unusable). Row inputs carry `data-bridge-*` on purpose — `readCard` only harvests `[data-k]`, and `saveCard`'s bridge branch reads the rows itself, normalizing each via `normalizeBridgeUrl` (must skip EMPTY raw inputs first: `normalizeBridgeUrl('')` returns the DEFAULT address, not '' — an unfiltered empty row would silently become a real endpoint) into the SAME `models` slot LLM multi-model cards use (URLs, not model ids; `provider.model`/`baseUrl` stay = first endpoint so legacy consumers don't move), with `activeModel` holding the dropdown-selected endpoint URL. Rendering falls back to splitting a legacy comma-joined `baseUrl` (configs saved before the row editor) via `bridgeEndpointRows`. `resolveBridgeEndpoint(provider, all)` (provider-resolver.js, = `resolveChatModel` semantics under a bridge-honest name) picks the per-turn endpoint in chat-handler + subchat-handler; session ids are keyed PER ENDPOINT (`bridgeSessionId_<provider>__<sanitized-url>`; `clearBridgeSessionId(provider)` wipes the legacy key + every endpoint key). Aliases are WYSIWYG — the alias field is the truth: whatever is in the box is used, and Ping's `/health.agent` discovery fills ONLY empty rows (typed aliases are never overwritten; to re-discover a renamed agent, clear the alias and Ping again — discovered values are deliberately NOT preserved by `saveCard` for empty fields, and discovery additionally writes back into the visible empty inputs so what you see is what the next Save persists). They persist as `provider.bridgeAgents = {url: alias}` — `populateProviderSelect` expands the bridge card into one dropdown entry per endpoint labeled with the alias (fallback `host:port` when never pinged). Ping with zero endpoints fails fast with an instructional error (the pre-guard exists because a zero-row ping used to surface as the leaked string `no agent-bridge at undefined`). **API keys are PER ENDPOINT** (2026-09-09, user-reported flaw of the first row-editor pass: one card-level key silently assumed every bridge shares a token): each row carries its own key input (password + per-row eye toggle, two-line row layout because the options page is 660px wide), persisted as `provider.bridgeApiKeys = {url: key}` with `provider.apiKey` still written = the FIRST endpoint's key so legacy consumers/old configs keep working. `resolveBridgeApiKey(provider, endpoint)` (provider-resolver.js) is the ONLY runtime reader — bridgeStream + the approval-relay `pendingApprovals` entry in chat-handler and the subchat bridge call all resolve per endpoint.

## 开发分支：适配器能力与工具编号（2026-11-16）

本节记录 dev 分支上的实现，尚待用户批准合入 main；不是已发布版本的新接口。AG-UI 的能力/事件设计用于整理内部边界，本批不引入 AG-UI SDK，也不改变任何服务端协议或增加本地中转服务。

`lib/provider-capabilities.js` 的纯函数 `providerContractFor` 集中声明五个已有判定：主聊天协议种类、能否发送思考参数、能否自动摘要附件、能否裁剪附件后重试超限，以及是否使用主聊天会话。它描述 browsa 适配器行为，不承诺底层模型能识图。主聊天的 Hermes > Squilla > OpenCode > Bridge 优先级、追问与单次调用各自的顺序、未知 apiStyle 和旧配置的多 flag 行为都保留；没有新增存储键或网络能力探测。

Bridge 的 `tool.id` 以 `toolCallId` 进入活跃回合。每次 doStream 捕获回合局部 `toolCallScope`，按 `(toolCallScope, toolCallId)` 配对；同一浏览器回合的视频时间戳重写等独立请求即使复用原生编号，也保留不同工具记录。ID 仅接受非空字符串，逐字保留，不压缩空白或截断；run、task、审批编号不能冒充工具编号。编号、scope 和占位判断标记只保留在活跃回合；新写入的 session 恢复快照和助手历史保留可见步骤，但剥除这三个实时字段，避免过长的原生编号挤占共享 session 配额。旧历史不改写。

编号关联使同名并行调用可以跨 note、逆序完成，target/summary 不充当身份。ACP 后续补来的工具名称或标题可以更新稀疏记录，纯 ID 占位不能覆盖真实标题；占位判断在显示文本归一化或截断之前比较原值。两个真实标题不同则在步骤字数上限内保留首尾，合并超限时从中间缩短（单个原始标题在入口截断时也不拆开 Unicode 代理对）；后一个以前一个为前缀时，`→[+"后缀"]` 表示追加部分，引号内即使截断也是有效字符串。调用仍在索引内时，无实质变化的终局重放保持幂等，后报失败会更新结果，旧成功终局重放不能擦掉已记录的失败；已完成后显式新 start 可开启同 ID 的下一次调用。协议没有序号时，无法区分内容改变的旧终局重放和合法的后续标题更新；完整 started+done 重放与真实 ID 复用同样不可区分。没有编号时仍只使用原相邻名称规则，不把带编号与不带编号的条目猜配。

`pushTurnStep` 的返回值是账本是否变动，新增和原地更新都触发防抖的 durable flush。带编号调用的实质更新会移动到较后位置；若末尾是无编号事件或备注，则保留末尾作为旧相邻匹配候选。这是有界索引而非完整时间线：每轮最多 50 步，模型注记最多 1200 字。被挤出的未完成带编号调用可以通过额外的活态缓存继续匹配；缓存最多 50 个调用、编号总长 64K UTF-16 单元。单个超预算编号跳过缓存，不会挤掉已缓存的短编号；编号不会截断后参与配对。新请求开始前清空缓存，回合结束后随活态释放。调用被缓存或可见索引淘汰后，后续事件可能无法找回较早标题或结果。真实 handler 测试以逐次 structuredClone 的 storage 桩覆盖静默工具更新、超长编号、不完整 ACP 元数据及恢复；Chrome 联调还用假桥接服务走通真实侧栏、service worker、回环 SSE 和存储，但没有声称运行真实 agent 或强杀 worker。SW 中断恢复也会保留已写入镜像、至少含一条有效工具步骤的纯步骤回合；未观察到的结果仍是未知。去重、弃置及存储边界见 Architecture。步骤编号不进入模型面的注记，旧历史逐字与真实三轮前缀契约不变。原始协议的取消、审批等待、专用追问会话和正文/思考渲染保持原语义。

### 历史验证记录（从 handlers/AGENTS.md 搬迁）

以下是 2026-10-23 的历史证据，不代表本次重新进行了真机验证。

- Tests：`lib-turn-steps`(37)、`bridge-client`(+4)、`inflight-turn-salvage`(+3，含真实 `handle()` 验 flush 调用点)。**变异红数**：不剥字段 5、不注入注记 3、挂回 user 消息 1、backfill 丢账本 1、按 target 去重 2、全折叠 1。⚠ 两次假阳性教训：① 重写测试时「字段不进请求」整组被删空只剩注释，删掉 strip 仍全绿；② 「两轮传同一 history 只改 userText」的前缀测试永远会过。**改这个文件后必须重跑变异，不能只看绿**。

- **真机验证（2026-10-23，Playwright + 真实 unpacked 扩展 + mock bridge/LLM 双服务，11/11）**：bridge 发 `started→failed` 的事件对，账本落成**一条** `ok:false`（此前按 target 比较会把一次调用拆成「进行中」+「失败」两行——mock bridge 忠实复刻 agent-bridge 的 `… (failed)` detail 后缀，真机当场抓到）；切到 LLM 后请求里出现 `command: npm run deploy (failed) ✗`，`"steps":` 从不出现；连续两轮 user/assistant 序列严格前缀（比较须按 `[role, content]` 规范化——JSON 键序不是 wire 契约，用 `JSON.stringify` 直接比会假红）。


---

> 源头：AGENTS.md「Provider API styles」、chat/subchat-handler、provider-resolver、agent 各节；ADR-0004 / 0007 / 0010。同步于 2026-11-03（取消判定单点；sseDataPayload 移居 sse-reader）。同步于 2026-10-15（审批卡并发堆叠）。

>
> 相关页：[架构](Architecture-zh) · [ASR 与视频分析](ASR-and-Video-Analysis-zh) · [设计决策](Design-Decisions-zh)
