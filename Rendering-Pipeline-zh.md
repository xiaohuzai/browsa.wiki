# 渲染管线

[English](Rendering-Pipeline) | **中文** | [日本語](Rendering-Pipeline-ja) | [한국어](Rendering-Pipeline-ko) | [Español](Rendering-Pipeline-es) | [Português](Rendering-Pipeline-pt) | [Русский](Rendering-Pipeline-ru)

助手气泡的 Markdown → 可信 HTML 全链路在 `lib/sidepanel/render.js`。**顺序不可换**：

1. `fixCjkEmphasisSpacing`（CJK 邻接 `**` 补丁——字符类刻意镜像 marked 的断句规则：标点 = `\p{P}∪\p{S}`，邻接 = 任意字母数字）
2. 抽取 `<think>` 块 → 占位符（推理过程里的公式也进**同一批**数学渲染——2026-10-21 审计；此前保持字面文本）
3. 抽取块级公式 `$$…$$` / `\[…\]`
4. 抽取行内公式 `$…$` / `\(…\)`——**两道守卫**：
   - `\\` 和 `\$` 这两个 Markdown 转义先被原样消费（`\$8K` 是字面美元，2026-09-30 MRR 表格报告）；
   - 行内 `$` 采纳 **Pandoc 定界规则**：开合必须贴紧内容、闭合 `$` 后跟数字则否决（`从**$8K**、**$20K**` 的裸 `$` 曾配对进 KaTeX，`*` 渲染成 `∗`——2026-10-01 报告）。被否决的配对原样留给 marked。
5. `marked.parse` → 6. DOMPurify 消毒 → 7. KaTeX worker 批量渲染公式并回填（消毒**之后**，MathML 属性不经过 DOMPurify）→ 8. 回填 think 折叠块。

## 流式渲染：块级提交（ADR-0011）

- `renderStreamingSafe`（同步）只负责每帧的尾部；**已完成的 Markdown 块只提交一次**（`findStreamingBlockBoundary` 找安全切点：空行边界、不在围栏内、下一行不是列表项），每帧只重解析开口尾巴——把 O(n²) 压成 O(n)。开围栏走快速路径（直接 `<pre><code>` + textContent，零 marked 调用）。
- 显影节奏由 vendored `markstream-core` 的 reveal pacer 负责（`makeStreamRenderer` 返回闭包，**重赋值前必须 `.destroy()`**）。DONE 后整体重渲一遍 `renderSafe`（KaTeX + 完整 think），修正流式近似。**终态对齐（2026-11-03）**：非 ABORTED 的 ERROR 与用户取消都经同一条 `finishBubble` 定稿（live-think 残留、装饰缺失、图片尺寸不重放曾是漂移）；定稿气泡的每次 innerHTML 替换都走 detail-thread 的 `swapBubbleContent` 事务，嵌套追问卡与引文高亮得以存活（见架构页 2026-11-03 体检节）。
- 历史渲染懒升级：IntersectionObserver 接近视口才升 KaTeX/mermaid；`content-visibility:auto` 在 `.cv-settled`（双 rAF 后）才生效——首屏与定位期间绝不启用。
- KaTeX 卸载：`katex-threshold.js` 决定是否进 worker（`katex.worker.js`，批量、带缓存、失败自动回落同步）。

## 六个围栏渲染器（` ```lang ` → 实时渲染替换，无按钮）

| 围栏 | 渲染器 | vendor | 要点 |
|---|---|---|---|
| ```mermaid | `renderMermaid` | mermaid | `securityLevel:'loose'`（foreignObject 里跑 KaTeX）+ `sanitizeMermaidSvg` 消毒（load-bearing 安全件）；渲染失败有 AI 修复卡（REPAIR_MERMAID）；timeline 围栏的不可断 CJK 长串渲染前预插 `<br>`（上游盒宽硬编码） |
| ```echarts | `renderEcharts` | echarts | 默认 `'dark'` 主题 + 透明底，除非模型自指 backgroundColor |
| ```markmap | `renderMarkmap` | markmap lib+view | 必须 `pre.replaceWith(wrapper)` **先于** `Markmap.create()`（布局要量文本）；`mm.rescale()` 是相对倍率，缩放走 `_markmapZoomBy` 绝对换算 |
| ```smiles | `renderSmiles` | RDKit MinimalLib WASM | `get_mol`/`get_rxn`；**RDKit 兼任校验器**（化学不可能 → 显式错误条 + 保留原文）；描述符行（MW/logP/TPSA…）；暗色重描墨色但**保 CPK 杂原子色**（化学语义，禁 CSS 反色） |
| ```pdb | `renderPdb` | Mol*（RAW 拷贝 IIFE） | `parsePdbBlock` 分类：RCSB ID / AlphaFold `AF-…-F1`（经 API 解析当前版本）/ 内联坐标；`applyPreset` 的 representation id 必须走 `representationPreset` 参数；WebGL 上下文有全局 Set 跟踪并 dispose（浏览器 ~16 个上限） |
| ```dot | `renderDot` | @viz-js/viz（WASM 内联 base64） | 默认黑墨重映射 + 对比度救援；无效 DOT → 错误条 + 保留原文（无 AI 修复）；模型契约：`ID [label="…"]` 才合法；标签公式（`_x`/`^{…}`、成对 `$…$`）→ SVG tspan |

**DOT 标签公式（2026-10-21，用户报告）**：Graphviz 没有数学模式——`n×d_k` 会把下划线原样画出来，`QK^{T}` 会露出花括号。`dotMathParts`/`applyDotMathText`（纯函数，导出供测试）改写 `g.node text, g.edge text`：`_x`/`_{…}`/`^x`/`^{…}` 变成 `<tspan baseline-shift="sub|super" font-size="70%">`，成对 `$…$` 被剥掉，常见 LaTeX 算术/希腊字母映射成 Unicode（`\times`、`\cdot`、`\sqrt{…}`、`\frac{a}{b}` → `(a)/(b)`、`\alpha`、`\infty`、`\leq`、`\to`…）。Graphviz 是按字面（更宽的）文本量的节点框，所以转换只会让标签变窄——盒子永不裁字，不含脚标的标签逐字节不动。prompt 的 DOT 规则同步教这种写法（`label="QK^{T}\nn×d_k"`），新回复不必依赖后处理兜底。

**所有富文本面的公式渲染（2026-10-21 审计，用户问「其他富文本渲染还有可能公式不能正常渲染吗」）**：每个面的数学通道不同，审计时有三处是静默坏的。

| 面 | 数学通道 | 状态 |
|---|---|---|
| 正文 / 标题 / 列表 / 表格单元格 / 引用 | `renderSafe` 的 KaTeX → MathML（代码围栏与 inline code 刻意逐字） | 正常 |
| 思考块（`<think>`） | 同一套扫描 + 同一批渲染，消毒后 `restoreMath` 回填 | 2026-10-21 修（此前 `$…$` 是字面文本） |
| markmap | markmap-lib 自带 KaTeX，只保留 MathML 分支 | 已修：`stripMarkmapKatexHtml(root)` 在 `Markmap.create` **之前**删掉 `.katex-html` 与 `<annotation>`（扩展不装 katex.css，HTML 分支是未排版副本，annotation 的 LaTeX 会泄漏成可见文字） |
| mermaid | 纯文本：渲染前把 `$$…$$` 转 Unicode | **边界不是缺陷**：`sanitizeMermaidSvg` 为安全把所有 foreignObject 压平成文本，KaTeX 不可能存活；`mermaidMathToText` 转成 dₖ/QKᵀ/√/×，prompt 改教 Unicode、不再教 `$$` |
| ECharts | 纯文本：`sanitizeEchartsText` 把 math-ish `$…$` 转 Unicode | 已修/兜底；canvas 没有数学渲染器，`$5 到 $10` 这类货币对原样保留 |
| DOT | `_x`/`^{…}` → SVG `<tspan>`（`applyDotMathText`） | 2026-10-21 修 |
| 用户气泡 | 无——`renderUserContent` 刻意逐字 | 既有裁决（用户的 `$` 可能是价格） |

审计得出的规则：**绝不为了公式渲染去削弱消毒器**。mermaid 保留「压平成文本」的安全边界，代价是公式只做 Unicode 而不是真排版。

**挂载后文本贴合（2026-10-07）**：每张 mermaid/dot SVG 挂载后跑 `fitSvgShapesToText`——布局期度量系统性低估 CJK（viz-js WASM 字体表约 0.86em/字 vs 真实 1.0em/字；mermaid timeline 盒宽硬编码），叶子节点形状按浏览器真实度量撑到包住文本（getBBox/getCTM，仅接受平移+等比缩放矩阵）。规则性 fail-open：集群/边（多形状组）跳过、只放大不缩小、增幅 2× 封顶、旋转矩阵放弃、无 getBBox（jsdom）整段跳过。

渲染契约（教模型发什么围栏）只有一个文本源：`lib/prompt-assembly.js` 的 `CAPABILITY_HINTS_ENTRIES`——LLM/Hermes 系统通道的 `CAPABILITY_HINTS` 与 agent 首轮的 `AGENT_RENDER_HINT` 都是它的拼装，**不许再出现手抄镜像**（历史上 ```nn 就因镜像漏更新断供一天）。

**全量契约每回合下发（2026-10-20）**：同日上线的两段式（`CAPABILITY_HINTS_ALWAYS` + 按家族 `buildRenderHints`）已被撤销——用户报告模型只有被要求画图才画、偶尔整段纯文本；普通问答的契约从 8K 掉到 1.6K，丢掉了「什么内容该用哪种围栏」的指路。现在 `CAPABILITY_HINTS_ENTRIES` 在每次 CHAT/SUBCHAT 回合全量下发（约 9.4K 字符；worker 传 `CAPABILITY_HINTS`），/prompt 检视器原样列出这一整块。负向的「Err on the side of NOT drawing」已删除，换成两条正向契约：`RICH_MARKDOWN_RULE`（默认富 Markdown——标题、加粗、inline code、列表、表格、引用、带语言标签的代码块；短回答可保持纯文本）与 `FIGURE_PROACTIVITY_RULE`（内容本身有结构时主动配围栏图——一张合适的图胜过几张冗余图，真正简单的问题不必硬配）。2026-10-21 用户报告「文档里的图片引用不上了」后补了第三条：`SOURCE_FIGURE_RULE`——源材料已经带编号图（`[图1]`、`[图2]`…）时，用同一套 `[图N]` 标记引用原图，不要重画同一内容；只有源里没有可用图、或新图能补充源图没有的信息时才生成围栏图。**PDF 与博客同构**：PDF 图也带同样的 `[图N]` 锚点、按同样方式引用；自动裁剪出错是检测质量问题，正向修（bbox/caption 配准），不是删掉引用契约的理由。真机 A/B（同一篇文章 + 两张图）：没有这条时回答自己画 Mermaid、`[图N]` 命中 0；加上后同一问题产出 4–6 个 `[图N]` 引用、0 个自绘图，而无附件的问题仍产出 2 个围栏图。agent 通道仍在首轮给完整 `AGENT_RENDER_HINT`（只发一次，由 agent 自己的服务端 transcript 记住）。**没有新的用户决定，不得再引入关键词/家族门控**——省下的 token 不值行为回退。

## vendor 加载与 CSP（细节见 ADR-0008 / 安全模型页）

- 图表 vendor 懒加载 + 按需预热：`preloadChartVendors()` 只在真的见到围栏时触发（`wantsChartVendors` 嗅探，一次性门控）——无图会话不付 ~7MB 解析。
- **Mol* 的 dist 永不过 esbuild**（RAW 拷贝的预构建 IIFE）；RDKit/Mol* 的 embind glue 在 build.mjs 拷贝时打 CSP 补丁（`new Function` → 手写 invoker；eager h264 改 lazy）——补丁正则锚在稳定字符串上，molstar 升级后不匹配会**让构建失败**而不是静默带病。
- 任何 vendor 更换后的验证关卡 = 真扩展加载（`launchPersistentContext --load-extension`，xvfb）：dev-preview 是普通 http 页、默认允许 eval，**验证不出 CSP 问题**（2026-09-30 教训）。

## 资源回收

- `_chartObservers`（ResizeObserver 登记）/ `_renderDisposers`（元素级释放）/ `disposeMolstarViewers()`——删除气泡、重渲历史、清空会话前都要跑；漏掉的典型症状是脱离的 WebGL 上下文永远渲染（浏览器 ~16 上限）。

## 契约与事故注记（自 AGENTS.md 分流，2026-10-13）

**Markmap 专有坑**（` ```markmap ` 渲染器，审 BiliNote 思维导图笔记移植）：`pre.replaceWith(wrapper)` 必须发生在 `Markmap.create()` **之前**——markmap-view 需要 DOM 已挂载的 `<svg>` 在布局期量文字宽度，所以失败回退换的是 `wrapper`，不是那时已脱离文档的 `pre`。`Markmap.create()` 的返回值必须接住：工具条要拿 `mm` 调 `.fit()`/`.rescale()`。**`mm.rescale(t)` 是相对当前变换的倍率，不是绝对目标**——真机实测出过的 bug：曾传 `rescale(currentScale * factor)`，rescale 内部又乘了一次当前缩放（等于平方）；图初始 auto-fit 在 1× 以下，平方让数变小，+/− 两个按钮肉眼可见地都在缩小。修法是 `_markmapZoomBy(mm, svgEl, factor)`：算出绝对目标（clamp 到 `[0.2, 4]`）再传 `target / current`。当前缩放读 `svgEl.__zoom?.k`（d3-zoom 自己挂在 DOM 节点上的字段），不为一次查询单独 import d3。导出复用 `_mermaidExportSvg` 不改一行（它只依赖 `wrapper.querySelector('svg')` + `XMLSerializer`）；wrapper 的 ResizeObserver 走 `_observeResize`/`_chartObservers`，`renderHistory` 统一 `disposeChartObservers()`——ResizeObserver 对 target 持强引用，不摘即把整张脱离文档的图泄漏过每次重渲。`getMarkmapLib()`/`getMarkmapView()` 用 `Promise.all` 并行（1.7MB + 80KB，互相独立），小包不必排在巨包后面。

**活 think 折叠策略（2026-10-07，用户报告）**：`splitThink` 曾对已闭合标签的**每次**重扫都写 `thinkEl.open=false`——第一个 `</think>` 之后的每个 delta 帧都写——流式中用户手动展开一帧内就被弹回去；`thoughtAutoCollapse:false` 也照样中途折叠（写入是无条件的）。现在：自动折叠**边沿触发**（splitThink 返回 closes 计数，计数增长时每完成一块折一次，且仅在未 pin 且设置开时）；点 summary 即 **pin** 用户的选择（`thinkPinned`——点击 handler `preventDefault()` 后自己持有开合；`e.target.closest('button')` 防止误伤复制思考按钮）；DONE 把 pin 带进静态 `details.think-block`，live→static 相位边界不再弹回。不变量：**`thinkEl.open` 没有其他写入者**——未来任何自动开合改动必须过 pin 检查。

**think 体内部滚动（同日，用户要求 + 溢出报告）**：`.think-body` 高度帽（`max-height: min(60vh, 480px)`）+ `overflow-y: auto` + `overscroll-behavior: contain`（静态/活块共用 CSS）；活块流式期间内部滚动贴底（`thinkStick`——滚动监听在用户上滚 >24px 时放手，接近底部恢复；jsdom 无布局，贴底逻辑自然空转）；展开时跳到底部。`.think-body pre` 强制 `pre-wrap`——4 空格缩进的行会解析成代码块，`white-space: pre` 会横穿块边框（同一份真机报告的后半）。CSS 被 render-contract-lockstep.test.mjs 钉住；滚动监听必须**局部**捕获 body 元素（thinkBodyEl 在 DONE/destroy 时置 null）。

**图形文字贴合（2026-10-07，用户报告 mermaid/dot 的 CJK 溢出）**：两条图形管线布局期用的量度与浏览器真实渲染宽度不一致——viz-js 的 WASM 字体表把 CJK 估成 ~0.86em/字（实测 fontsize 14 → 估 12.1px/字，实际 1.0em），mermaid TIMELINE 把盒子宽硬编码 150px+padding（bundle 字面量，配置够不到）且 wrap 函数只在 `\s+|<br>` 上断行——无空格的 CJK 长串永远断不开、直接溢出。两个 fail-open 修复：(1) `fitSvgShapesToText(svgEl)` 用真实 getBBox/getCTM 量测把 rect/ellipse/polygon 长到包住标签文字——保守规则承重：仅「直接 shape 子恰好 1 个、嵌套组内无 shape」的父组（排除 mermaid cluster、timeline 分节容器、graphviz 边）；只放不缩；增幅 ≤2×；path 跳过；带旋转/斜切的矩阵拒绝（只接受平移+等比缩放——mermaid 用嵌套平移组定位标签，所以要对着 `svg.getScreenCTM` 做矩阵运算）。jsdom 无 getBBox → 该步静默跳过（Node 测试用普通 `{a,b,c,d,e,f}` 矩阵 stub；矩阵运算手写，不依赖 DOMMatrix）。(2) `timelineBreakLongRuns(source)` 只对 `timeline` fence 生效——在长度 >13 的不可断 run（无空白/`<br>`）里每 ~10 个全角当量字符插入**精确的** `<br>`（wrap 函数的字面 token；`<br/>` 不匹配）；幂等；非 timeline 原样返回（flowchart 的 htmlLabels 由浏览器换行）。mermaid 错误卡与修复按钮永远展示/发送**原始**源码，不是预处理后的。提示词侧：dot hint 另要求模型超过 ~12 个 CJK 字符的标签必须 `\n` 断行。已知取舍：固定坐标布局（timeline 分节）里长盒可能压到邻居——被 2× 帽封顶、通常被预处理抢先化解；接受此换溢出。

**净化三坑（勿回退）**：(1) `renderMermaid()` 在 `innerHTML` 前把 mermaid SVG 过一遍 `sanitizeMermaidSvg()`——`securityLevel:'loose'`（节点标签里 KaTeX 公式所需）否则会放行 foreignObject HTML 和点击绑定。(2) DOMPurify 的 `ALLOWED_URI_REGEXP` **不管** `<img>`/`video`/`audio` 的 `data:` URI（它们在 DOMPurify 自家 `DATA_URI_TAGS` 清单里，由一条绕开自定义正则的内部校验管——实证确认）；拦 `data:image/svg+xml`（可自带 `<script>`）用模块加载时注册一次的 `DOMPurify.addHook('uponSanitizeAttribute', …)`。(3) **绝不把 `ALLOWED_URI_REGEXP` 直接当 `sanitize()` 选项传**——真机用户报告（编号列表第二块显示「1.」而不是接着「2.」）：DOMPurify 会把该正则应用到所有不在内部安全清单（`id`/`class`/`style`/…）上的属性**值**，不止 `href`/`src`；严格白名单随即静默剥掉 `<ol start="N">`、`<td colspan="N">`、`<input type="checkbox">`。修法是把校验收进 hook、只对 `URI_ATTRS` 集合（`href`/`src`/`action`/`formaction`/`poster`/`cite`/`background`/`xlink:href`）生效——其余全归 DOMPurify 默认。

**用户气泡受限代码渲染（2026-09-26）**：`renderUserContent(container, text)` 由 appendUser 在文本含反引号时调用（否则走 textContent 快路径）：行首 ``` 围栏（未闭合 → 代码到末尾，与流式部分围栏语义一致）与行内 `code` 渲染，其余一律 verbatim 文本节点——**刻意不做全量 Markdown**（用户输入的 `#` 注释、裸 URL 常无 Markdown 意图，全量渲染会篡改原意）。`dataset.raw` 不动——重试/编辑重发/复制保持逐字原文。含 `pre` 的气泡追加后调 `addCodeCopyButtons(el, {autoDetect:true})`：用户经常不写语言标签，裸围栏走 `hljs.highlightAuto`（relevance>5 采纳；20 语言子集 `_HLJS_AUTO_SUBSET` 单份，与声明失败兜底共用，勿复制）。顺带修掉的两个预存 hljs bug：(1) `highlightAuto(text, {subset})` 的传参一直是错的——第二参就是语言数组本体，旧调用内部抛 `m.filter is not a function` 被静默吞掉，「声明语言失败→自动检测」兜底从未生效过一次；(2) `pre.querySelector('code[class*="language-"]')` 在裸 code 下返回 null，整个高亮块无声跳过——现回落 `|| pre.querySelector('code')`（默认路径不变，autoDetect 默认关）。

**附加进行中的可见反馈（2026-09；2026-12-20 为给「按标题折叠」裁决腾字节预算，从 `lib/sidepanel/AGENTS.md` 原样搬来）**：此前的 `onAttachPage` 在抽取进行中几乎没有任何可见反馈——只有 `attachBtn.disabled`/`opacity:0.5` 和一个 `title` 悬停提示（不悬停并等过原生提示延迟就看不见），而最坏情况下的延迟是真实存在的：仅 `preExtractCleanup` 一项就预算 3.5 秒，PDF 抽取还要与 45 秒超时赛跑。`chrome.runtime.sendMessage`（`ATTACH_PAGE` 用的就是它）是严格的一问一答——真正的后端分阶段进度（像 `browsa-chat` 流式端口那样）需要把 `ATTACH_PAGE` 重构成 port，当时明确不在这一轮范围内。取而代之：(1) `attachBtn` 把图标换成 `ICONS.retry`（圆箭头 SVG）并加上 `.is-attaching` 类，驱动新的 `attach-spin` CSS keyframe（`transform: rotate(360deg)`）——与发送/停止按钮 `is-stopping` 已在用的「换 innerHTML + 切一个脉动/旋转类」是同一套写法；(2) 新增 `showAttachProgress(text)`/`clearAttachProgress()` 一对函数，渲染一个可见的状态胶囊，**原样复用 `.tool-progress` CSS**（胶囊外形、`tp-icon`/`tp-text`、层级配色），作为固定兄弟节点插在 `<footer class="composer">` 里 `.composer-box` 的前面——刻意不去泛化 `showToolProgress`（那个靠 `previousElementSibling` 锚在气泡上），因为这里只有一个固定锚点。只展示两个真实、不造假的阶段：整个 `ATTACH_PAGE` 往返期间显示「正在读取页面…」，进入 `pdf-pending` 分支、单独的本地 `extractPdfContent` 调用开始后显示「解析 PDF 中…」（这个客户端状态转换 `onAttachPage` 知道得很准确，不是猜的）。按钮状态与进度胶囊都在既有的 `finally` 块里恢复/移除，成功、出错、抛异常三条路径一律覆盖。

**按标题折叠（2026-12-20；用户要求：Markdown 回复里的各个标题都能点击，把其下的内容收起来/展开，类似飞书云文档）**：`lib/sidepanel/heading-fold.js`。`applyHeadingFolds(el)` 是 `finishBubble` 的**最后一步**，所以主聊天 DONE、历史恢复的 IntersectionObserver 升级、追问卡里的回复、取消这四条完成路径都会装上；回复还在流式时一律不可折叠（流式渲染器每帧重建 DOM，状态留不住）。一次折叠 = 给标题后面的每个兄弟节点加 `hidden` 属性，直到下一个同级或更高级的标题为止；下面没有可收起内容的标题（末尾标题，或后面只跟着面板附件）不给箭头也不给手型光标。决策与理由：(1) **不包 wrapper 元素**——追问卡把锚点存成气泡内的子元素下标路径（`anchorPath`），气泡的子元素表必须保持 marked 产出的原样；(2) **面板附件永不被藏**（`HEADING_FOLD_KEEP`：操作栏、时间戳、provider 铭牌、追问卡、中断恢复提示、工具历史、错误块……），折叠会越过它们继续——`test/lib-heading-fold.test.mjs` 钉住它与另外几张附件清单的同步（sidepanel.js `addMsgActions` 的复制克隆清单、math-copy 的 `CHROME_SELECTORS`、detail-thread 的 `CHROME`）；(3) **归属标记** `data-fold-hidden`：只还原折叠自己藏起来的块，本来就因别的原因 `hidden` 的内容保持隐藏；(4) **嵌套折叠保留**：展开外层标题时重新套用它吞掉的内层折叠；(5) **状态只在 DOM 里**（按钮上的 `aria-expanded`）——innerHTML 重建（续写、重试、历史重建）后一律是展开的，与整条消息的 `.collapsed` 折叠是同一个契约；(6) **搜索自动展开**：`msg-search.js` 在 `scrollIntoView` 前调用 `revealFolded(node)`，被藏起来的文字照样参与搜索；(7) **在标题上拖选文字不算点击**——守卫读 range 的起止容器（jsdom 下 `Selection.containsNode()` 对落在标题内的 range 返回 false）；普通点击在 mousedown 时就已经把选区收成光标了，所以 click 时还有非折叠选区，只可能是拖选；(8) 箭头是放在标题**内部**的 `<button aria-expanded>`（标题语义保留；Enter/Space 可切换），悬停时出现，收起状态下与触屏设备上常显——与整条消息折叠同一条「收起来的东西绝不能变成死胡同」规则。折叠节里的图表在重新显示时自行适配（ECharts/Markmap/Mol* 都观察自己的容器）——这里顺带暴露并修掉一个问题：wrapper 处于 `hidden` 时观察器报 0×0，markmap-view 的 `fit()` 会往每个 `<g>` 写 `translate(NaN,NaN)`（一次「折叠 → 拉宽 → 展开」探针刷出 240 条控制台报错；最终状态会被展开后的那次 fit 修正，但噪声是新出现的——整条消息的 `.collapsed` 折叠从不产生 0×0 容器）。现在 markmap 的观察器回调包在 `fitWhenLaidOut(el, fit)` 里，元素没有布局尺寸时跳过 fit；同一探针归零。DOT（323×131）、Markmap（414×380）、SMILES（414×298）、Mol*（画布 410×239）在 460px 下折叠前、700px 下展开后（Markmap 654、Mol* 650）与回到 460px 后、以及再折展 3 轮后尺寸逐一相同。ECharts 与 Mol* 在 0×0 下本身安静。验证（真实扩展，Chrome 159，mock SSE provider，真实 CDP 鼠标/键盘事件，面板宽 460px）：流式中的采样有 1 个标题、0 个箭头；真实点击 `## 一、背景` 藏起 8 个块（段落、列表、`### 1.1` 标题、ECharts、Mermaid、表格），气泡从 1154px 降到 347px，操作栏仍可见，箭头由 ▾ 转成 ▸；再点一次恢复 1154px；嵌套的 `### 1.1` 在外层展开后仍然收着；在 `## 三、结论` 上拖选出「结论」没有触发折叠；焦点在箭头上按 Enter、Space 各切换一次；在收起状态下把面板从 460 拉宽到 700px，展开后 ECharts 画布量得 646px、容器 654px（460px 时为 406/414）；同样的回复在追问卡里从 1135px 折到 342px；reload 之后（历史恢复路径）5 个标题都重新可折叠；控制台零报错。浅色主题下箭头色 rgb(91,98,112)，底色 rgb(245,246,243)（对比度约 5.6:1）。

**面板搜索只标出第一个文本节点的命中（既有 bug，2026-12-20 发现并修复）**：`doMsgSearch` 边遍历边把命中的文本节点替换成 `<mark>` 片段，而 TreeWalker 当时正停在这个节点上；当前节点被摘掉后 `nextNode()` 返回 null，于是分布在四个节点里的四处命中被数成「1 / 1」。既有测试的命中恰好都在同一个文本节点里，所以一直没被发现。现在先把命中收集完、遍历结束后再替换；`test/lib-msg-search.test.mjs` 里的回归用例在旧代码上会失败。同一驱动、同一回复，两段里各有一个「needle」：旧树 `1 / 1`（1 个 mark），新树 `1 / 2`（2 个 mark）。

## Mol* 换型（```pdb，2026-09-29）——理由与静默 no-op 排查

Mol* 换掉 3Dmol.js 是用户拍板「业内都用 Mol*」：RCSB PDB、PDBe、AlphaFold DB 自己嵌的都是它，且原生带齐 3Dmol 缺的信息层——悬停残基提示、点击高亮、序列条。vendor 是 RAW 拷贝的预编译 IIFE（绝不重打包——见下方 Vendor loading & CSP）。真机抓到两个集成陷阱：

1. **molstar-ui 门控怪癖**：`layoutShowControls:false` 连 TOP 区一起关——序列条随控制面板陪葬。保持 controls 开、逐个隐藏别的区（`layoutShowLeftPanel:false`、`collapseRightPanel:true`、`layoutShowLog:false`）。
2. **预设静默 no-op**：构建链是 `data.rawData → structure.parseTrajectory(data,'pdb') → hierarchy.applyPreset(traj,'default',{representationPreset})`。`hierarchy.applyPreset` 自己的字符串查找**只认识 hierarchy 预设**——把 representation 预设 id 传给它就静默 no-op（真机发现：状态树停在 trajectory-from-pdb、**没有任何报错**；结构取回了、解析了、只是从没被表达出来）。representation id 必须走 `representationPreset`。AlphaFold 模型用 molstar 内置的 `preset-structure-representation-ma-quality-assessment-plddt`——ma-quality-assessment 扩展默认开，其 `plddt-confidence` 调色板与 AF DB 四带（≥90 #0053D6 / 70–90 #65CBF3 / 50–70 #FFDB13 / <50 #FF7D45）逐字节一致——browsa 原来手写编码这四带的 `plddtColor` helper 已删、molstar 持有调色板；紧凑的 `.pdb-legend` 图例条保留为可见关键（molstar 自带图例在被我们隐藏的 controls 面板里）。普通结构用 `preset-structure-representation-auto`。

一切 fetch/preset 失败 fail-open：还原原始代码块、`dispose()` 掉已创建的 viewer（WebGL 上下文）。所有活 viewer 进模块级 Set；`disposeMolstarViewers()` 在每次 DOM 擦除前运行（renderHistory 重渲整个会话；浏览器 ~16 个 WebGL 上下文上限）。容器 ResizeObserver 驱动 `plugin.canvas3d.requestResize()`——molstar 只跟窗口 resize、不跟自己的容器。PNG 导出直接读 canvas `toDataURL()`——molstar 连续渲染，实测能截到帧。**纯围栏回复拿全宽气泡**：`.msg.assistant:has(…)` 加宽规则——fit-content 气泡曾把百分比尺寸的 viewer 压成 185px 细条（2026-09-30 真机报告），同一类问题覆盖所有活渲染器，六个 wrapper 类共用一条规则组——render-contract-lockstep.test.mjs 钉住（静态 CSS/提示 lockstep——单元测试看不见的那层）。

**验证环境教训（与 CSP 补丁同记，见 Vendor loading & CSP）**：molstar bundle 的第一次「真机运行」发生在 dev-preview——一个默认 CSP 允许 eval 的普通 http 页面——于是报了零 CSP 违规。那个结论是**错的**：扩展页 CSP（仅 `'wasm-unsafe-eval'`）会触发 embind 的 `new Function` 工厂、杀死整个 IIFE。只有在**真实扩展内**的运行（`launchPersistentContext --load-extension`）才真正锻炼扩展 CSP；任何 vendor 换型过ship前必须过这道闸。

## 实现细节（2026-10-17 自 AGENTS.md 下沉）

> 这一节承接 AGENTS.md 里原本内联的机制与事故叙事；AGENTS.md 现只保留裁决卡与本节指针。源文列为节号以便追溯。


### SMILES → RDKit 渲染

<!-- from AGENTS.md line 147 @ 79d7ad3 -->

- **` ```smiles `** → `renderSmiles` (render.js): RDKit (MinimalLib WASM, `get_mol`/`get_rxn`) draws molecules AND reactions as inline SVG with a viewBox — since 2026-09-29, replacing smiles-drawer (user call: adopt the industry heavyweight; RDKit is the pharma-standard cheminformatics toolkit). Blocks containing `>` route to `get_rxn` — a plain molecule SMILES can never contain `>`, so the discrimination is lossless. **RDKit is also the validator**: `get_mol`/`get_rxn` return NULL for chemically impossible input (pentavalent carbon, broken ring closures, garbage) → an explicit `.smiles-error` note is inserted BEFORE the raw block, which stays readable (renderDot's invalid-DOT pattern) — never a silently-wrong drawing; the note is guarded against double renders (DONE + history upgrade) via a `dataset.smilesInvalid` flag. The wrapper is drag-resizable (CSS `resize: horizontal`, initial `min(100%, 460px)`; the SVG carries `width:100%` so it scales with the wrapper's viewBox). Molecules get a descriptor property line (`.smiles-caption`, `_smilesCaption`: MW=`amw` the AVERAGE weight (textbook value; exactmw is the monoisotopic number), logP=`CrippenClogP`, TPSA=`tpsa`, HBD/HBA=`NumHBD`/`NumHBA` — the small-molecule analog of the pLDDT legend; chip visual shared with `.pdb-legend` via grouped CSS). `rethemeRdkitSvg` (pure, exported for tests) drops RDKit's white background rect (bubble bg shows through, both themes) and, in dark mode, rewrites the black ink to light gray — **CPK heteroatom colors (O red, N blue, S yellow…) are chemistry semantics and are deliberately kept; never CSS-invert the SVG** (an invert would turn oxygen cyan). `parsed.delete()` frees the WASM-heap Mol/Reaction in a finally block — renderHistory re-renders would otherwise leak WASM memory. The toolbar's PNG export bakes the current theme's backdrop (`_rasterizeSvg` `opts.bg`) because the rethemed SVG is background-transparent; SVG export is always available (no canvas path exists anymore). Parse/draw failure at any point swaps the original `<pre>` back — the raw SMILES never disappears. **RDKit's glue is also CSP-patched on copy in build.mjs** (same 2026-09-30 field report as the Mol* bullet): emscripten's `createJsInvoker` builds every embind method invoker through `new Function` — replaced with a hand-written rest-args closure that reproduces the wired-arg order (fn, [thisWired,] argWired…), arity check, both destructor strategies and the return conversion; equivalence is execution-tested in Node against the real wasm chemistry API (test/lib-rdkit-render.test.mjs runs through the patched glue). One KNOWN RESIDUAL: `__emval_get_method_caller`'s eval site is left unpatched — emval method-caller code paths are unreachable from MinimalLib (pure embind), and if a future RDKit ever hits it the failure is fail-open (raw block kept). Both smiles variants (and the pdb viewer) get a hover toolbar reusing `.mermaid-toolbar` styling — copy source + export PNG/SVG.


### 块级公式必须视觉居中（2026-10-23 用户报告）

用户报告：`$$\text{新状态} = \text{保留下来的旧内容} + \text{决定写入的新内容}$$`「好像没在 browsa 里渲染出来，还是按照普通的文字显示」，而 Obsidian 里是居中的。**公式其实一直渲染正常**（KaTeX/MathML 无误、无 `.katex-error`）——它只是看起来像左对齐的正文，而这个观感由两个独立的布局缺陷叠加造成。

其一，`math[display="block"]` 只带了 `display:block; text-align:center`。块级 MathML 元素在内部自行排版内容，`text-align` 不起作用；而 `display:block` 把 math 盒子撑满父宽、内容仍贴左缘（实测 leftGap 0 / rightGap 583）。真居中靠 `width:fit-content` 加 `margin-left/right:auto`——先把盒子收回到内容宽，再把盒子居中（实测 292/292）。`max-width:100%` 配 `overflow-x:auto` 让超宽公式（长矩阵、多列推导）在窄侧栏里横滚而不是撑破气泡。`text-align:center` 保留，但绝不能作为唯一手段。

其二，助手气泡是 flex 子项、按内容收缩（`align-self:flex-start`），所以即使公式本身居中正确，也没有横向空间可占。render.js 的 `markBubbleForDisplayMath(el)` 给含 `math[display="block"]` 或 KaTeX 失败兜底的 `.math-block` 的气泡盖上 `.has-display-math`（整宽），调用点在 `finishBubble`——四条完成路径共用的唯一收尾。它沿用 `.has-live-diagram` 的盖章做法而不是祖先 `:has()` 规则，因为流式渲染每帧都在改气泡的子节点、会让祖先被反复重匹配。行内公式刻意不盖章——为 `$a=b$` 给整宽气泡只是白占版面。两半缺一不可：只去掉加宽会让 leftGap=rightGap=0。

真机验证：用户那条原公式左右各测得 204px 留白，气泡带上 `has-display-math`。

### KaTeX Worker 与数学提取守卫

<!-- from AGENTS.md line 120 @ 79d7ad3 -->

- `katex-threshold.js` / `katex-worker-client.js` / `katex.worker.js` — KaTeX Web Worker offload for `renderSafe`'s final render pass. **Math extraction's markdown-escape guard (2026-09-30, do not remove)**: `renderSafe`'s block+inline `$…$`/`$$…$$` extraction regexes consume `\\` and `\$` verbatim BEFORE any math alternative, so a table price like `\$8K` reaches marked as an escaped dollar (→ literal `$`). A naive regex that pairs bare `$` re-breaks the field-reported case: `\$8K | \$20K` on one row paired into the invalid formula `8K | \` → KaTeX (`throwOnError:false`) echoed a red `.katex-error` and the leftover `\`+`20K` rendered as `\8K | \20K`. Pinned in lib-render.test.mjs (verbatim MRR table + `\\`-before-math + `\\`-inside-formula matrix). **Day-2 report (2026-09-30/10-01, bare `$` inside bold — do not weaken)**: the model also writes BARE dollars in bold (`从**$8K**、**$20K**`); the two `$` paired ACROSS the `**`/`、` into the formula `8K**、**` and KaTeX rendered the `*`s as `∗` (U+2217) — the bubble showed `∗∗、∗∗` wreckage. Two guards fix the class: (1) the inline-`$` alternative enforces **Pandoc's inline-math delimiter rules** in the replace callback — tight opening/closing (no space right after the opener / right before the closer) and the closer must not be followed by a digit; a rejected candidate returns the match verbatim, so `$5 and $10` money prose and spaced `$ x^2 $` now stay literal (deliberate contract change, pinned); (2) `fixBoldSpans`' char classes were widened to mirror marked's flanking rules — punctuation is `\\p{P}∪\\p{S}` (plain `\\p{P}` misses `$`/`×`), and the padding neighbor test accepts any `\\p{L}∪\\p{N}` letter/digit, not just CJK (`MRR**$8K**` broke too). Found via an 810-case neighbor×inner fuzz (102 broken → 0). Do not re-narrow either class. `katex-threshold.js` ports a small heuristic (`recommendNForSamples`) deciding whether a message's formula count is worth offloading; small/typical messages (1-3 short formulas) stay fully synchronous with zero added latency. `katex-worker-client.js`'s `renderMathBatch(mathParts)` batches ALL of one message's formulas into a single `type: 'module'` Worker call (`katex.worker.js`, which `import`s the same vendored `katex.bundle.js`), with an in-memory cache and automatic fallback to sync rendering on worker construction failure/timeout — never a partial worker/sync mix within one message. Also applies `normalizeKaTeXRenderInput` (replaces `·`→`⋅`, `℃`→`°C` — glyphs KaTeX can't render correctly) before rendering, caching, or dispatch.


### 渲染器 vendor 审计结论

<!-- from AGENTS.md line 165 @ 79d7ad3 -->

The same principle as the ```nn→dot and 3Dmol→Mol* swaps, applied as an explicit sweep over EVERY render path. Swapped in the sweep: **`highlightDiffBlocks`** was a hand-rolled per-line +/-/@@ classifier while highlight.js's own `diff` grammar sat UNUSED inside the already-bundled `highlight.bundle.js` (`lib/common.js` preset includes it; `patch` is its alias) — render.js now calls `hljs.highlight(src, {language:'diff'})`; `.diff-add/.diff-del/.diff-hunk` CSS classes deleted, `.hljs-addition` gets a diff-scoped green override (the `--code-addition` token) because the theme groups addition with `.hljs-type` blue; deletion/meta ride the theme colors. **smiles-drawer → RDKit** (same day, user call after seeing what the heavyweight offers: "我觉得应该用它"): the audit's original keep-entry ("2-4MB wasm, compute-oriented, no ReactionDrawer") was WRONG on reactions — current MinimalLib has `get_rxn` → `Reaction.get_svg`; the real decision driver was the info layer (validation-as-anti-hallucination + descriptor property line + canonical SMILES/InChIKey), the same logic as the Mol* swap. See the ```smiles bullet above for the full contract. Audited and KEPT, each with a standing reason — do not re-litigate without new facts: **markmap lib+view** (de-facto standard for markdown→mindmap; mermaid `mindmap` exists but takes mermaid syntax while our fence is a plain markdown outline; user ratified keeping after reviewing the popularity data — 13.1k stars markmap/markmap, ~350K monthly npm downloads per package — against the mermaid-consolidation option, 2026-09-29); **markstream-core** reveal pacer (no mainstream equivalent for paced markdown reveal exists); **stream-markdown-parser's `sanitizeMermaidSvg`** (single vendored function, but it is sanitization PLUS degenerate-render rejection — NaN viewBox, no renderable node — which DOMPurify has no equivalent of; mermaid needs `securityLevel:'loose'` for KaTeX-in-foreignObject, so the sanitizer is load-bearing security, not a nicety); **`renderMathInPlainText`'s hand delimiter scan** (20 lines; exists BECAUSE formulas ride the KaTeX worker batch — KaTeX contrib auto-render has no async rendering and would regress the offload; deliberately not renderSafe, user decision 2026-09-26 stays). `renderUserContent` is locked by its own 2026-09-26 decision (deliberately not full Markdown). Everything else in the pipeline is already industry-standard: marked, DOMPurify, hljs, KaTeX, mermaid, echarts, turndown(+gfm), Mozilla Readability, pdf.js, viz-js, RDKit, Mol*.


### 围栏清单的两处镜像

<!-- from AGENTS.md line 317 @ 79d7ad3 -->

**The fence list has TWO homes, and they drifted (fixed 2026-09-15).** ` ```nn ` shipped 2026-09-14 (PR #126) but was never added to `lib/agent-turn.js`'s `AGENT_RENDER_HINT` — the hand-kept mirror that agent providers (opencode / bridge) get instead of `CAPABILITY_HINTS`, since they never receive this array at all. For a day the agent providers confidently told users "there is no NN render format" and drew neural nets as Mermaid flowcharts, while the renderer (`renderNn`) was wired and working at all three render sites the whole time — the only thing missing was the sentence teaching the model the fence exists. `background.js:72`'s "to draw a diagram, output mermaid/echarts/markmap" line was a third, stale copy of the same list (it had also missed smiles/pdb); it now says "one of the fenced blocks listed above" so the list cannot be duplicated-and-drifted again. The then-standing rule — **a new renderer goes into `CAPABILITY_HINTS`' fence sentence AND `AGENT_RENDER_HINT`**, with the fence-list assertion as the guard — held until 2026-09-28, when the mirror itself was eliminated. Since 2026-09-28 the **render contract is no longer mirrored at all — it is one shared text source**: `CAPABILITY_HINTS_ENTRIES` in `lib/prompt-assembly.js`. `CAPABILITY_HINTS` (LLM/Hermes system channel) is its join; `AGENT_RENDER_HINT` (opencode/bridge/squilla first-turn tail) embeds `SHARED_RENDER_RULES` = the same entries minus `CHAT_FENCE_SENTENCE`, plus its own framing — every channel-neutral entry rides byte-identically in both homes, and `FENCE_INDEX` is shared by both fence sentences. Only the framing + file clause are channel-specific: chat's "never create HTML files or write files to disk" is an anti-instruction for tool-bearing agents (file I/O is their job), so the agent side says "do not write diagram files to disk". Guards: shared-entry assertion in test/lib-agent-turn.test.mjs + the single-definition pin in test/subchat.test.mjs (targets the entries array). Trigger: an Agent Bridge · claude field report showed formulas arriving as `q_si^h` code pills because the old hand-mirror had never carried a math rule (the panel renders such pills as code — correct rendering of wrong output format); `MATH_RULE` gained the "never wrap them in backticks" clause the same day. Agent first-turn cost grew ~3x (≈5.1K chars) carrying the full contract — paid once per session, wire-only (user bubbles stay clean); `CAPABILITY_HINTS` output is byte-identical to before the refactor (verified against a saved baseline).


### 渲染模块重构 #5

<!-- from AGENTS.md line 90 @ 79d7ad3 -->

- **#5, render.js + lib/sidepanel/tool-tier.js**: `FENCED_RENDERERS` is the single renderer list (the hljs skip set derives from it; CAPABILITY_HINTS/AGENT_RENDER_HINT remain hand-mirrored PROMPT TEXT — byte-stable, deliberate); `finishBubble(el)`（2026-09-23 C3）是「收尾一个气泡」的唯一实现：decorateLinks → linkifyTimestamps → addThinkCopyButtons → `addRichRenderFeatures`（code copy → six renderers → math copy），四条完成路径（renderStream isDone / 主聊天 DONE 分支 / renderHistory runUpgrade / detail-thread stopTurn）统一调它——此前各持一张步骤表，stopTurn 已漂移缺 linkifyTimestamps（■ 中止回复时间戳不可点）。renderHistory 的 SYNC pre-upgrade pass 仍保留其有意的 document-scope `addCodeCopyButtons()`。 **时间戳 vs 序列切片（2026-09-26 用户报告，用户拍板「误报越少越好」）**：模型的 `[0:23]` 可能是 Python 切片区间不是时间戳，`linkifyTimestamps` 的判定链是四层剪枝、剩余按时间戳：(1) TreeWalker 跳过 `PRE`/`CODE`（fence/行内代码内是逐字数据不是跳转入口）；(2) 正则 lookbehind `(?<![A-Za-z0-9_$\]\)])`（贴着标识符的 `[` 不链）；(3) 秒位收紧 `[0-5]\d`（真实时间戳秒位 ≤59，秒位>59 必是切片，零误杀；分钟位不收——`[105:30]` 是合法总分钟数）；(4) 函数开头 videoSrc 门控：`closest('.msg').dataset.videoSrc` 无盖章一律不链（胶囊唯一动作是 seek，无视频时点击弹「视频源已失效」toast；追问卡 2026-09-26 起曾被整体排除，2026-10-07 用户报告卡内时间戳要点不了 → 改为**继承宿主盖章**：`openDetailThread` 捕获宿主气泡的 `dataset.videoSrc`，卡内 AI 气泡创建时盖上同一章——卡内胶囊由此走主聊天同一条 seek 链；宿主无盖章（非视频会话）仍不链，误报原则不变）。lookbehind+秒位必须与 chat-handler.js 的 `_TS_PRESENT_RE`（视频页补时间戳改写门的预检）lockstep，改一处必改另一处，测试锁在 lib-render.test.mjs 与 chat-handler-internals.test.mjs。 **盖章时序不变量**：门控意味着 videoSrc 盖章必须先于 finishBubble（renderStream isDone 内跑）——主聊天 DONE 分支（onSend/resume 共享）的落戳已挪到 `await r(finalText)` 之前，renderHistory 本就先戳（3526 附近）后升（runUpgrade）——顺序勿倒，倒置=视频笔记时间戳静默失效；linkifyTimestamps 还带 `.browsa-ts` 祖先跳过使其真正幂等（finishBubble 各步「多调无害」的承诺由此才成立）。 `classifyToolTier` moved to the leaf module tool-tier.js, deleting the verbatim in-card copy. **Update (2026-09-23 C8, completed 2026-09-30 批D)**: the remaining in-card copies (wait indicator, tool-progress line, approval/clarify cards, usage chip, renderToolHistory fold) were ALL converged into `lib/sidepanel/turn-chrome.js` (`createTurnChrome({key, relay, scope})` — the single owner; the only per-surface differences are the relay message names, the map key and the card-lookup scope). ~282 lines of leftover dead private copies in sidepanel.js were physically deleted 2026-09-30 — they were provably unreachable (the dead `showTokenUsage` read a `streamStartAt` that was never declared; the dead `showToolProgress`/`renderToolHistory` read a never-imported `classifyToolTier` — any call would have thrown ReferenceError in the strict module).

## 代码高亮调色板收进令牌（2026-10-20）

代码块曾是**唯一一处颜色来自外部**的地方：GitHub 的高亮配色，以 ~15 个裸 hex 写在 `sidepanel.css` 里，再加一份重复的 `@media (prefers-color-scheme: light)` 覆盖块（整套再写一遍，换成 GitHub Light 的色值）。面板自己的配色（墨石板 + 校对红 + 荧光金）住�� `theme.css` 的令牌体系里，代码块却住在外面。

现在这套配色是 `lib/theme.css` 的 `--code-*` 令牌（暗色定义 + 亮色重映射，与其他令牌同一套规矩），`sidepanel.css` 只引用 `var(--code-*)`，那份重复的亮色块删掉。

**色相一个字都没动。** 这套配色是用户眼睛从别的代码阅读器里学来的肌肉记忆（红=关键字、蓝=字符串），换成 browsa 自己的颜色可能反而更难读——GitHub 那套之所以是事实标准，正因为大家认它。所以这次是**纯结构迁移**：迁移的"零视觉变化"在浏览器里逐字节验证过（字面量 vs `var()` 的计算样式完全相同，两种主题各 8 个令牌），并由 lockstep 钉死每个色相——**以后想改配色必须是有意的**。

slot 按 highlight.js 类名实际扮演的角色划分，不按类名：`--code-symbol` 同时承载 class 标题（今日同色）；`--code-addition` 单独成槽（diff 的 "+" 行今日与 `--code-attr` 同值，将来可分开调）。`.hljs-addition` 在 diff 围栏里需要盖掉主题把它归到 `.hljs-type` 蓝的规则（否则 "+" 行读起来像普通代码）——那条 diff-scoped 覆盖现在指向 `--code-addition`。

## Mermaid 宿主责任（2026-10-19，pele 评估后的借鉴批）

Obsidian 的 [pele](https://github.com/obsidianmd/pele) 是一个独立重实现的 Mermaid 渲染器（自己的 parser/布局/视觉，目标 Mermaid 12.1 语法，MIT，零运行时依赖）。评估结论是**不换**：pele 的安全模型写死「图源永远不变成 HTML 标签」，而 browsa 的 `MERMAID_LABEL_MATH_RULE` 主动教模型在节点标签里写 `$$…$$` 并靠 `window.katex` 渲染——换引擎等于砍掉这个产品能力。重评条件：pele 提供受信 math/label 通道、我们主动放弃标签内公式、或它稳定数月并经 Obsidian 大版本验证。另两个不换的理由是错误恢复链与本地 AI 修复校验都锚在 mermaid 的 parser 上，且它的视觉风格是独立的。

借鉴落地的是它的「宿主责任」模型，四条不变量：

1. **上限显式化**：`mermaid.initialize` pin `maxTextSize`(50k) / `maxEdges`(2000，mermaid 默认 500) / `secure` 列表（图源里的 `%%{init}%%` 不能覆盖；mermaid 的 secure 是整表替换默认值，默认五项 + `themeCSS/themeVariables/fontFamily/altFontFamily/fontSize` 全部列全）；SVG 输出 >4M 在落 DOM 前拒绝。**mermaid 12 的 front matter `config:` 绕过 directive 消毒器**（`cleanAndMerge` 直连 merge）：模型可借 `themeCSS` 注入页面级 CSS、抬 `maxTextSize/maxEdges`，所以 `stripFrontMatterConfig` 在进 mermaid 前把整块 `config:` 剥掉（`title`/`displayMode` 保留；被剥行用空行占位保持行数，mermaid 的 parse error 行号仍指向原始 source；per-diagram config 不在 prompt 契约里）。mermaid 的 limit 错误与深嵌套 `RangeError` 经 `mermaidErrorKind` 归为「图过于复杂」的人话提示（不套语法错误格式、不显示原始堆栈；修复按钮仍保留，由用户主动发起）；其余非 parse 错误按 pele 的 `summary()` 只显示首行（在哪）+ 末行（什么错）。
2. **最后一道链接白名单**：`securityLevel:'loose'` 只为标签内 KaTeX；`sanitizeMermaidSvg` 之后 `enforceSafeDiagramLinks` 再按 scheme 过滤（链接 http/https/mailto/tel，图片 http/https；相对/协议相对一律剥，外链统一 `rel`），且永不调用 mermaid 的 `bindFunctions`（loose 会允许模型绑 click 回调）。
3. **方向切换**（pele `autoDirection` 的用户可控版）：只识别显式 `flowchart/flowchart-elk/graph + LR|RL|TD|TB|BT`，跳过 front matter 与 `%%` 行，只改首行 token；横向 → TD，纵向 → 原横向走向（RL 可还原）。没有显式方向的图不出现按钮。
4. **宽度重排**（pele `mount().refresh()`）：观察 `#messages` 而不是每个 wrapper（气泡宽度随内容变化会自激），宽度变化 ≥40px、300ms 防抖、只重排视口内的图；重渲事务化——渲染+消毒成功才提交，失败保留旧图，SVG 逐字节相同则不碰 DOM。

同批把 CJK 断行升级为标点感知：收尾标点不落到行首、开头标点不吊在行尾（最多多带 3 字，保证第二轮幂等）；有 `OffscreenCanvas` 时按真实字体 `measureText` 取宽，jsdom 回退 1/0.5 全宽近似以保持测试确定性。

**第二批（同日，pele zoom/mount 借鉴）**：缩放改成光标锚定（`computeAnchoredZoom` 纯函数：缩放前后光标下的图坐标不动），范围 0.2–4（上线当天用户拍板恢复可缩小——pele 的 fit 下限不采纳，`_MM_FIT=1` 只作平移/方向键/拖拽的门）；键盘 `+ / − / 0 / Esc / 方向键`（`tabIndex=0` + i18n aria-label）、双击放大/复位、Pointer Events 单指平移 + 双指捏合（元素级 pointer capture，旧的模块级 window mousemove 监听已删除），拖动结束落在链接上会吞掉随后的 click；缩放按钮在边界禁用。纵向图改用宽松间距（nodeSpacing 50 / rankSpacing 60，`initMermaidTheme` 的 key 含方向档位）——横向省宽的 30/40 用在 TD 上会把 edge label 挤进节点，这是「横转纵后排版差」的定向修复。**字体/字号设置变更后重排已渲染的图**（`refreshMermaidDiagrams`，由 `applyFontSize`/`applyFontFamily` 调用；重渲前必须重新 `initMermaidTheme`，否则 mermaid 布局仍按旧字体；先同步重排视口内的图，屏幕外的排进 `requestIdleCallback`，generation 取消旧批次）。重排前做输入短路——`source`/宽度/主题键都没变就不付一次完整渲染（fit-content 气泡在面板变宽时宽度可能不变；重复点同一字号档位 themeKey 不变）。模块级监听 `prefers-color-scheme` 变化并触发同一刷新——旧 SVG 不会自己换色，主题热切换必须重排。布局宽度改为扣掉 padding 的 `clientWidth`（pele `room()`）。时序图启用 `sequence: { wrap: true }`，长消息在窄侧栏折行。`getMermaidDiagramKind`/`estimateMermaidPreviewHeight` 跳过 front matter（不再是图内容）。**图标包（`fa:fa-*`）评估后未接**：mermaid 需要 `registerIconPacks` 的 Iconify 形状，jsdom 缺 getBBox 无法端到端验证。

**平移门禁的可发现性与适配档单点（2026-12-03）**：门禁本身（放大过 fit 才能平移/方向键/拖拽）不变，补的是门禁档的反馈——光标由 `_mermaidCursor` 单点给出（拖动中 grabbing、可平移 grab、否则 zoom-in），门禁档鼠标拖动松手时弹一次 i18n 提示（`mermaidPanHint`；被取消的按住与触摸拖动不弹）。门禁档的拖动不吞尾随 click：指针捕获下它落在外层容器上，正好关掉上一条提示，连拖不会堆一摞。**「是否在适配档」收成单点 `_mermaidAtFit`（scale 距 1 ≤1e-3、位移 ≤0.5px）**，光标/touch-action/重置按钮/双击/门禁全部问它：此前 `=== 1` 与 `1e-3` 两种容差并存，Ctrl+滚轮一档往返（scale 0.9999999999999999）后 touch-action 变 none、亚像素捏合（scale 1.00014）让拖动绕过门禁（真 Chrome 158 复现）。换锚点往返留下的可见偏移仍算离开适配档（重置可用、双击归位）。手势收尾只记 travel + viewMoved，提示按松手那一刻的门禁算（混用指针、拖动中重置不误弹）。Tests: `lib-dot-render.test.mjs`（门禁反馈/键盘/吞 click/捏合/适配档单点）。

**类型菜单扩展（2026-10-20）**：prompt 侧的 mermaid 类型菜单从 3 种（flowchart/sequence/timeline）扩至 11 种（+state/class/er/journey/gantt/gitGraph/quadrant/requirement/sankey-beta/kanban），每种带一句内容匹配线索；分流不变（数据图表→echarts、思维导图→markmap、方块箭头/NN→dot），并加窄侧栏条款（flowchart 优先 TD；gantt/gitGraph/journey/sankey 是宽图会缩放）与「禁 %%{init}%%/front-matter config」。刻意不教：pie/xychart、mindmap、C4/packet/radar/treemap/block-beta（归属其他围栏或实验性/窄面板收益差）。裁决记录见 AGENTS.md DOT 节。

Tests: `lib-render.test.mjs`（方向/白名单/错误分型/标点断行/锚定缩放/front matter）+ `render-contract-lockstep.test.mjs` 第 5–6 节（limits/secure/no-bindFunctions/白名单/重排阈值/事务化/缩放 a11y/字体重排/sequence wrap source pins）+ `locales-parity`（五个新 key 七语同步）。

---

> 源头：AGENTS.md「sidepanel.js module split」render.js/mermaid-utils/chem/dot 节、「Renderer-vendor audit」、批B/批C 不变量；ADR-0008 / 0010 / 0011。同步于 2026-11-03（ERROR/取消的 finishBubble 终态对齐；swapBubbleContent 事务）。同步于 2026-10-21（源文档图片引用规则）。同步于 2026-10-19（mermaid 宿主责任借鉴批）。

>
> 相关页：[安全模型](Security-Model-zh) · [架构](Architecture-zh) · [设计决策](Design-Decisions-zh)
