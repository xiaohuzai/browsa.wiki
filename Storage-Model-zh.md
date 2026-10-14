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

## GET_ALL_KEYS 契约

`getAll()` 读一份**固定的轻键清单**（DEFAULTS − history + 三选项设置），绝不 `get(null)`——后者会把 8MB 级图片和全部快照在每回合聊天/附件/划词时反序列化一遍。**新的、getAll 消费者要看见的键必须进表；定点读的键不进。**

## 图片生命周期：像素永不销毁（ADR-0013，硬约束）

**气泡该有啥就有啥**——存储里的图片像素永不删除、永不降质（会话快照同样含字节，ADR-0005）。一切「压」都发生在请求侧：

- `imagesSeen` 盖章：回合成功后给含图条目盖章；请求构造时 `prepareHistoryForModel` 把**已看过**的图片换成标签占位（`[图N]`/`[Figure 3: …]`），未看过的原样带像素。后手轮次重发便宜文本，不再每轮 ~1K token/图。
- `boundUnseenImageBytes`：面板打开卫生——驻留未看像素封顶 8MB，超了把最老的**降成缩略图**（不是标签；丢像素 = 气泡丢图，违反显示保真）。最新一条含图条目永远豁免。
- agent 管线零改动：`buildAgentTurn` 只收未答的页上下文（天然未盖章）。

## 请求侧上下文瘦身

- **上下文老化**（`ageStaleAttachments`）：发送时把「冷」附件（非最近、≥3 个 user 回合之前、≥8000 字符）换成一行确定性 stub——存储不动，stub 可复现所以不破缓存前缀。
- **附件自动摘要**：超阈值（`summarizeThresholdChars`）的附件在落库后跑一次 LLM 压缩；多模态条目的 `image_url` 块在重写中保留。
- **上下文溢出自救**：回合因超窗失败时，裁剪大附件重建请求自动重试一次，**成功后才**原子改写存储——救不回来原始附件仍在，可换大窗模型重试。

## SW 唤醒卫生

站点缓存放 `chrome.storage.session`；restore 是懒的（首个 `siteCacheCtx` 调用才付 `get(null)`）并校验 tab 存活（顺手杀了 restore-vs-close 竞态）；清理监听按需注册。别把会冷启动 SW 的东西变成常驻。

---

> 源头：AGENTS.md storage.js / 批E / 「History image lifecycle」/「Large-context latency」节；ADR-0005 / 0012 / 0013。同步于 2026-10-01。

>
> 相关页：[架构](Architecture-zh) · [安全模型](Security-Model-zh)
