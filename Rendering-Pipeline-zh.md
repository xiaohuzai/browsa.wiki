# 渲染管线

[English](Rendering-Pipeline) | **中文** | [日本語](Rendering-Pipeline-ja) | [한국어](Rendering-Pipeline-ko) | [Español](Rendering-Pipeline-es) | [Português](Rendering-Pipeline-pt) | [Русский](Rendering-Pipeline-ru)

助手气泡的 Markdown → 可信 HTML 全链路在 `lib/sidepanel/render.js`。**顺序不可换**：

1. `fixCjkEmphasisSpacing`（CJK 邻接 `**` 补丁——字符类刻意镜像 marked 的断句规则：标点 = `\p{P}∪\p{S}`，邻接 = 任意字母数字）
2. 抽取 `<think>` 块 → 占位符
3. 抽取块级公式 `$$…$$` / `\[…\]`
4. 抽取行内公式 `$…$` / `\(…\)`——**两道守卫**：
   - `\\` 和 `\$` 这两个 Markdown 转义先被原样消费（`\$8K` 是字面美元，2026-09-30 MRR 表格报告）；
   - 行内 `$` 采纳 **Pandoc 定界规则**：开合必须贴紧内容、闭合 `$` 后跟数字则否决（`从**$8K**、**$20K**` 的裸 `$` 曾配对进 KaTeX，`*` 渲染成 `∗`——2026-10-01 报告）。被否决的配对原样留给 marked。
5. `marked.parse` → 6. DOMPurify 消毒 → 7. KaTeX worker 批量渲染公式并回填（消毒**之后**，MathML 属性不经过 DOMPurify）→ 8. 回填 think 折叠块。

## 流式渲染：块级提交（ADR-0011）

- `renderStreamingSafe`（同步）只负责每帧的尾部；**已完成的 Markdown 块只提交一次**（`findStreamingBlockBoundary` 找安全切点：空行边界、不在围栏内、下一行不是列表项），每帧只重解析开口尾巴——把 O(n²) 压成 O(n)。开围栏走快速路径（直接 `<pre><code>` + textContent，零 marked 调用）。
- 显影节奏由 vendored `markstream-core` 的 reveal pacer 负责（`makeStreamRenderer` 返回闭包，**重赋值前必须 `.destroy()`**）。DONE 后整体重渲一遍 `renderSafe`（KaTeX + 完整 think），修正流式近似。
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
| ```dot | `renderDot` | @viz-js/viz（WASM 内联 base64） | 默认黑墨重映射 + 对比度救援；无效 DOT → 错误条 + 保留原文（无 AI 修复）；模型契约：`ID [label="…"]` 才合法 |

**挂载后文本贴合（2026-10-07）**：每张 mermaid/dot SVG 挂载后跑 `fitSvgShapesToText`——布局期度量系统性低估 CJK（viz-js WASM 字体表约 0.86em/字 vs 真实 1.0em/字；mermaid timeline 盒宽硬编码），叶子节点形状按浏览器真实度量撑到包住文本（getBBox/getCTM，仅接受平移+等比缩放矩阵）。规则性 fail-open：集群/边（多形状组）跳过、只放大不缩小、增幅 2× 封顶、旋转矩阵放弃、无 getBBox（jsdom）整段跳过。

渲染契约（教模型发什么围栏）只有一个文本源：`lib/prompt-assembly.js` 的 `CAPABILITY_HINTS_ENTRIES`——LLM/Hermes 系统通道的 `CAPABILITY_HINTS` 与 agent 首轮的 `AGENT_RENDER_HINT` 都是它的拼装，**不许再出现手抄镜像**（历史上 ```nn 就因镜像漏更新断供一天）。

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

## Mol* 换型（```pdb，2026-09-29）——理由与静默 no-op 排查

Mol* 换掉 3Dmol.js 是用户拍板「业内都用 Mol*」：RCSB PDB、PDBe、AlphaFold DB 自己嵌的都是它，且原生带齐 3Dmol 缺的信息层——悬停残基提示、点击高亮、序列条。vendor 是 RAW 拷贝的预编译 IIFE（绝不重打包——见下方 Vendor loading & CSP）。真机抓到两个集成陷阱：

1. **molstar-ui 门控怪癖**：`layoutShowControls:false` 连 TOP 区一起关——序列条随控制面板陪葬。保持 controls 开、逐个隐藏别的区（`layoutShowLeftPanel:false`、`collapseRightPanel:true`、`layoutShowLog:false`）。
2. **预设静默 no-op**：构建链是 `data.rawData → structure.parseTrajectory(data,'pdb') → hierarchy.applyPreset(traj,'default',{representationPreset})`。`hierarchy.applyPreset` 自己的字符串查找**只认识 hierarchy 预设**——把 representation 预设 id 传给它就静默 no-op（真机发现：状态树停在 trajectory-from-pdb、**没有任何报错**；结构取回了、解析了、只是从没被表达出来）。representation id 必须走 `representationPreset`。AlphaFold 模型用 molstar 内置的 `preset-structure-representation-ma-quality-assessment-plddt`——ma-quality-assessment 扩展默认开，其 `plddt-confidence` 调色板与 AF DB 四带（≥90 #0053D6 / 70–90 #65CBF3 / 50–70 #FFDB13 / <50 #FF7D45）逐字节一致——browsa 原来手写编码这四带的 `plddtColor` helper 已删、molstar 持有调色板；紧凑的 `.pdb-legend` 图例条保留为可见关键（molstar 自带图例在被我们隐藏的 controls 面板里）。普通结构用 `preset-structure-representation-auto`。

一切 fetch/preset 失败 fail-open：还原原始代码块、`dispose()` 掉已创建的 viewer（WebGL 上下文）。所有活 viewer 进模块级 Set；`disposeMolstarViewers()` 在每次 DOM 擦除前运行（renderHistory 重渲整个会话；浏览器 ~16 个 WebGL 上下文上限）。容器 ResizeObserver 驱动 `plugin.canvas3d.requestResize()`——molstar 只跟窗口 resize、不跟自己的容器。PNG 导出直接读 canvas `toDataURL()`——molstar 连续渲染，实测能截到帧。**纯围栏回复拿全宽气泡**：`.msg.assistant:has(…)` 加宽规则——fit-content 气泡曾把百分比尺寸的 viewer 压成 185px 细条（2026-09-30 真机报告），同一类问题覆盖所有活渲染器，六个 wrapper 类共用一条规则组——render-contract-lockstep.test.mjs 钉住（静态 CSS/提示 lockstep——单元测试看不见的那层）。

**验证环境教训（与 CSP 补丁同记，见 Vendor loading & CSP）**：molstar bundle 的第一次「真机运行」发生在 dev-preview——一个默认 CSP 允许 eval 的普通 http 页面——于是报了零 CSP 违规。那个结论是**错的**：扩展页 CSP（仅 `'wasm-unsafe-eval'`）会触发 embind 的 `new Function` 工厂、杀死整个 IIFE。只有在**真实扩展内**的运行（`launchPersistentContext --load-extension`）才真正锻炼扩展 CSP；任何 vendor 换型过ship前必须过这道闸。

---

> 源头：AGENTS.md「sidepanel.js module split」render.js/mermaid-utils/chem/dot 节、「Renderer-vendor audit」、批B/批C 不变量；ADR-0008 / 0010 / 0011。同步于 2026-10-07（挂载后文本贴合 + timeline CJK 断行）。

>
> 相关页：[安全模型](Security-Model-zh) · [架构](Architecture-zh) · [设计决策](Design-Decisions-zh)
