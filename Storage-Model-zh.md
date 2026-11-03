# 存储模型

[English](Storage-Model) | **中文** | [日本語](Storage-Model-ja) | [한국어](Storage-Model-ko) | [Español](Storage-Model-es) | [Português](Storage-Model-pt) | [Русский](Storage-Model-ru)

全部用户数据都在 `chrome.storage.local`，由 `lib/storage.js` 包装。没有账号、没有服务端。

## 全局扁平 history

- `history` 是**全局单会话**的扁平消息数组（不是 per-tab）——这是有意的产品默认：新话题 = 用户显式开新会话（会话抽屉按钮）。per-tab 自动切换会话已被用户否决（ADR-0002），勿再提。
- 条目形状：`{role, content}`；`content` 是字符串或（多模态时）`[{type:'text'}, {type:'image_url'}]` 数组；附件条目带 `PAGE_CONTEXT_PREFIX` 头；视频条目带 `videoSrc` 盖章（时间戳胶囊的前提）。
- **一次发送只有一条 user 气泡**是不变量（edit&resend/regenerate 先移旧气泡再重建）。

## 会话快照：轻索引 + 内容键（2026-09-30 批E）

- `savedSessions` 本体是**轻索引** `[{id,name,createdAt,pinned,textDigest}]`；快照字节在每会话的 `session_<id>` 键里。所有会话函数经 `readSessionIndex()` 走，现场迁移旧版单键快照（先写内容体再改索引，幂等、崩溃安全）。
- 抽屉搜索匹配名字 + `textDigest`（纯文本摘要，每会话封顶 10 万字符——封顶外不可内容搜索，是记录在案的取舍）。
- `session_<id>` 是定点读键，**故意不进** `GET_ALL_KEYS`。
- **加载会话在同一把锁内落归属指针（2026-11-03）**：`loadSession` 把 `history`、`activeSessionId`、agent 身份作为一批落锁。此前面板在 LOAD_SESSION 响应**之后**才补写指针——窗口内 history 已属会话 B、指针还指着 A，在途的 `SAVE_SESSION(A)`（切走自动存档、响应丢失、快速连点）会把 B 的 history 和 agent 身份灌进 A 的快照。

## GET_ALL_KEYS 契约

`getAll()` 读一份**固定的轻键清单**（DEFAULTS − history + 三选项设置），绝不 `get(null)`——后者会把 8MB 级图片和全部快照在每回合聊天/附件/划词时反序列化一遍。**新的、getAll 消费者要看见的键必须进表；定点读的键不进。** 契约现在有测试挂点（2026-11-03）：`approvalChime` 曾是 options 写、cfg 读、却不在清单里的断线键——提示音关掉后重开设置页恒报「开」。现在 lockstep 测试钉「options 消费的键 ⊆ getAll 键面」，不再靠作者自觉。

## 图片生命周期：像素永不销毁（ADR-0013，硬约束）

**气泡该有啥就有啥**——存储里的图片像素永不删除、永不降质（会话快照同样含字节，ADR-0005）。且自 2026-10-14（KV 缓存裁定，ADR-0013 修正案）起它们**逐字直发模型**：供应商前缀缓存只认逐字节一致的前缀，旧请求侧压缩已移除——历史中部任何改写都会打爆其后整个后缀（含后续正文）：

- `imagesSeen` 盖章仅作遗留簿记：条目回合后仍盖章（旧快照带标记），但 `prepareHistoryForModel` 只在请求体里剥标记——图片每轮以像素原样直发，后续轮继续看得见图（旧「只见图注」取舍反转；缓存命中计价——DeepSeek ~1/10、Anthropic 0.1x、OpenAI 0.5x——比改写引发的重算便宜）。
- `boundUnseenImageBytes`：面板打开卫生——驻留未看像素封顶 8MB，超了把最老的**降成缩略图**（不是标签；丢像素 = 气泡丢图，违反显示保真）。最新一条含图条目永远豁免。
- agent 管线零改动：`buildAgentTurn` 只收未答的页上下文（天然未盖章）。

## 回合步骤账本（2026-10-23）

助手历史条目可带 `steps` 数组——该回合的工具账本：调了哪些工具、动了什么目标、成败（`{ k:'tool', name, target, summary, ok, ts }`，另有 `{ k:'note' }` 承载 agent 过程叙述）。此前切 provider 时交接里只有「我改好了」而没有文件名——正是 Orca 用 `worker_done --files-modified` 堵的多 agent 交接洞（研究：`docs/orca-multi-agent-context-study.md`）。

- 单一真值源 `lib/message-builder.js`（`makeTurnStep`/`pushTurnStep`/`formatStepsForTurn`/`stepsNoteForEntry`）；上限 50 步/轮、200 字/步、条目注记 1200 字（按整行从头裁，逐条目确定性）。
- **绝不进请求体**：`prepareHistoryForModel` 剥 `TURN_STEPS_FIELD`，与遗留 `IMAGE_SEEN_FLAG` 同列——LLM 腿不为它白付 token，严格 schema 的 provider 也不会因未知键 400。
- 两条可见性路径，缺一即白做：agent→LLM 由 `prepareHistoryForModel` 确定性注记**存储的助手条目**（`stepsNoteForEntry` → 尾注 `[browsa: 该回合执行过]`）；→agent 由 `buildAgentBackfill` 在一次性交接里带账本（含 `providerLabel`）。
- **KV 缓存不变量**：注记挂存储条目、确定性重算——挂在当轮 user 消息上会让第 N 轮与第 N+1 轮的请求体从该下标起不同，前缀缓存全爆（2026-10-14 裁决的正中失败模式）。
- 步骤身份 = (kind, name)；`target` 只合并不参与匹配（桥会把失败调用的 detail 改标 " (failed)"）；只有 start→done 成对可折叠——第二次 completed 是真实的第二次调用，其失败必须留档。
- 三条落库路径都带账本（成功 / abort 收尸 / SW 死亡 durable 收尸）；工具事件还会触发 durable 回合 flush。

## 请求侧上下文瘦身

- **上下文老化——已移除（2026-10-14）**：`ageStaleAttachments` 已删，handleChat 里 `sendHistory = history` 逐字直发。仅存的改写都是一次性、确定性的：`stubOversizedAttachments`（上下文溢出自救）和下面的 `boundUnseenImageBytes`。
- **附件自动摘要**：超阈值（`summarizeThresholdChars`）的附件在落库后跑一次 LLM 压缩；多模态条目的 `image_url` 块在重写中保留。
- **上下文溢出自救**：回合因超窗失败时，裁剪大附件重建请求自动重试一次，**成功后才**原子改写存储——救不回来原始附件仍在，可换大窗模型重试。**stub 也保像素（2026-11-03，ADR-0013）**：落库的 stub 在 stub 文本旁保留原始 `image_url` 部分（气泡必须继续显示发送过的东西）；**请求侧**靠共享哨兵（`OVERFLOW_STUB_SENTINEL`，生成与识别同源）认出已 stub 条目再剥图。保像素 stub 的第一版恰在这里回归：识别靠 `text.length < minChars`，~300 字的 stub 永远不满足——图片每轮重发、`changed=0`、会话对该 provider 永久溢出。溢出后的续写从裁剪后的 `activeHistory` 重建而非原始 `sendHistory`（同批）。

## 设置页 provider 表：行级合并有单一 owner（2026-11-03）

provider 表的 read-merge-write 策略住在 `lib/provider-merge.js`（`mergeProviderRow`，纯函数），不在设置页的 DOM wiring 里——此前测一个合并要装载 options.html + jsdom + 模拟点击。基底 = **最新** storage 表 + storage 未持有的内置默认行：storage 持有的行一律 storage 赢（并发编辑/新增）；别的设置页**删掉**的行绝不从页面快照复活（前三轮 lost-update 修复漏掉的 lost-delete 洞）；内置 agent 行从 import 的 `DEFAULT_PROVIDERS` 名单补齐——绝不按 type 猜。调用方在 storage 读失败时必须放弃写入（把 null 当空表传进来会一次抹掉全部用户行）。Ping 真值是同形状的两段修：`lib/provider-ping.js` 以纯函数拥有聚合规则（任一端点可达即可达；已测端点全不通才 unreachable；从未测过 = null——此前 rowPingBridge 与 pingCard 各手写一份、面板下拉再拼第三份），`pingStates` 的读改写走 `storage.mutatePingStates`（链锁、返回落库后的权威表）——两条 fire-and-forget 的 get→then→set 正是 provider 表刚修过三轮的同一 lost-update 类。

## SW 唤醒卫生

站点缓存放 `chrome.storage.session`；restore 是懒的（首个 `siteCacheCtx` 调用才付 `get(null)`）并校验 tab 存活（顺手杀了 restore-vs-close 竞态）；清理监听按需注册。别把会冷启动 SW 的东西变成常驻。

---

> 源头：AGENTS.md storage.js / 批E / 「History image lifecycle」/「Turn step ledger」/「Large-context latency」节；ADR-0005 / 0012 / 0013。同步于 2026-11-03（GET_ALL_KEYS lockstep；loadSession 归属指针落锁；溢出 stub 保像素 + 哨兵重识别；provider 行合并与 ping 聚合单点）。同步于 2026-10-24（回合步骤账本）。

>
> 相关页：[架构](Architecture-zh) · [安全模型](Security-Model-zh)
