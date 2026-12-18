# 安全模型

[English](Security-Model) | **中文** | [日本語](Security-Model-ja) | [한국어](Security-Model-ko) | [Español](Security-Model-es) | [Português](Security-Model-pt) | [Русский](Security-Model-ru)

browsa 把任意网页内容喂给模型、在扩展页面里渲染模型输出、还替用户向 CDN 发带 cookie 的请求——安全边界都在这几条链上。原则：**fail-open 到「保留原文」，绝不静默出错数据**。

## MV3 CSP 与 vendor 补丁

- 扩展页 CSP：`script-src 'self' 'wasm-unsafe-eval'`——禁 `new Function`/eval，允许 WASM 实例化。
- Mol*/RDKit 的 embind glue 依赖 eval 构建类工厂 → build.mjs 在拷贝 vendor 时打补丁（手写 invoker 替代 eval 体、eager 初始化改 lazy），补丁正则锚定稳定字符串、失配即构建失败。
- **验证环境教训**：dev-preview 是普通 http 页，默认允许 eval，**验证不出 CSP 违规**。任何 vendor 更换后必须在真扩展里跑（`launchPersistentContext --load-extension` + xvfb），断言 canvas/svg 存在 + 控制台零 CSP/EvalError。

## DOMPurify（模型输出是敌意输入）

- **不要**把 `ALLOWED_URI_REGEXP` 当 `sanitize()` 选项传——它会被套到所有「非内部安全名单」属性值上，`<ol start="N">` 的裸数字都会被剥（真 bug：列表序号断档）。URI 校验要走 `uponSanitizeAttribute` hook，且只圈 `URI_ATTRS`（href/src/poster/cite/…）。
- DOMPurify 的 data: 白名单不覆盖 `data:image/svg+xml`（可带 script）——module load 时注册 once-hook 单独拦。
- mermaid 要 `securityLevel:'loose'`（节点里跑 KaTeX），所以 SVG 必须过 vendored `sanitizeMermaidSvg`（消毒 + 退化渲染拒收）——它是承重安全件。

## 权限的最小充分集

- `<all_urls>` host_permissions：扩展上下文 fetch 免 CORS（Ark/AlphaFold/RCSB/raw.githubusercontent 都靠它）、DNR 注入 CDN 请求头、任意 tab 注入脚本。没有后台代理服务器，所以这是必要的。
- `activeTab` 已移除（侧边栏场景它本来就不工作；注入全部显式 tabId）。
- `unlimitedStorage`：关键帧/页图 dataURL 驻留 history（首次请求侧压缩前），默认 10MB 配额真实可达过。
- 备份的扩展私钥在仓库外（`/root/workspace/browsa-keys/`，永不入库）。

## DNR 头注入配方（`lib/sidepanel/media-headers.js`）

ASR 下载需要 CDN 认的 `Referer`/`Origin`/cookie。会话级 DNR 规则，`urlFilter` 圈 CDN 域（bilivideo / googlevideo）+ `initiatorDomains: [本扩展 ID]`——把扩展的 chrome-extension Origin 改写成站点自身的。B 站与 YouTube 双平台都要（YouTube 的「PO token 在 URL 里就不用头」是错结论，实测每条新流都 403）。


## 页面配图下载的 SSRF 门禁与 storage 锁（2026-10-23）

- **配图 URL 是页面内容**：文章 Markdown 里的 `![alt](url)` 可以指向任何地址，扩展 SW 裸 fetch 会替页面发请求——恶意页可借此探测/打内网（云 metadata 169.254.169.254、内网管理面）。`lib/page-images.js` 的 `isBlockedPageImageUrl` 在下载前拦截：私网 IPv4 全段（含 CGNAT 100.64/10、link-local 169.254/16）、IPv6 内部段整类（fc00::/7、fe80::/10、`::ffff:` mapped 的点分与十六进制两种写法）、`localhost`/`*.localhost`/`metadata.google.internal`/`*.internal` 等私网后缀、单标签主机、URL 内嵌凭据。**2026-11-03 加固**：后缀检查前先剥尾点 FQDN（`metadata.google.internal.` / `localhost.` 曾绕过），`::`/16 整类拦截（`[::127.0.0.1]` 解析为 `::7f00:1`，是旧分类漏掉的 IPv4-translated loopback——均实证复现）。同一包络现在也服务 X syndication 配图下载（`site-fallbacks.js` 复用带门的 `fetchImageAsDataURL`，替代裸 fetch + 无量上限 `blob()`）。配套 `redirect:'error'`（manual redirect 读不到 Location，逐跳校验不可行）、`credentials:'omit'` + `no-referrer`、content-type 前置检查、流式量尺寸超限立即 cancel。被拦按下载失败 fail-open：正文保留 `![alt](url)`。DNS rebinding 不在门内（SW 拿不到解析结果）。借鉴 usememos/web-clipper 的附件下载防护。
- **storage.local 只对扩展页面开放**：MV3 里 content script 默认可读 storage.local（内含各家 provider API key 与全部历史）。background 启动即 `setAccessLevel({accessLevel:'TRUSTED_CONTEXTS'})`；content script 的设置需求一律走消息（selection-toolbar 经 `CONTENT_SETTINGS_GET` 获取 + background 广播 `CONTENT_SETTINGS`），`lib/content-scripts/` 任何文件不得引 `chrome.storage`（security-contracts 源码 pin）。
- **页面→SW 的 relay 有类型白名单（2026-11-03）**：site-relay 与页面共享 ISOLATED world 的 postMessage 通道，而 `handle()` 没有 sender 类型门——敌意页面曾可经不设防的 relay 伪造 `CLEAR_HISTORY` / `APPROVAL_RESPOND`。site-relay.js 的 `RELAY_TYPES` 只转发站点数据词汇。白名单是 `SITE_MESSAGE_MAP` 键的手抄副本（ISOLATED world 不能 import SW 注册表），所以 `site-relay-lockstep` 钉**双向集合相等**——只钉子集会让白名单悄悄扩进一个特权 type 而测试全绿（变异验证过）。更深的信封重设计（单一 `SITE_DATA` 类型、只查注册表分派）体检时已提出、刻意暂缓：白名单刚落地，三份清单的同步负担现在有测试钉住。

---

## MAIN world 抽取的注入防御

页面可以埋「给 LLM 看的指令」。三层防御：
1. `<template>` 与 HTML 注释在 Readability 解析前剥除；
2. CSS 隐藏元素（display/visibility/opacity/font-size:0/零尺寸盒——`display:contents` 不受零尺寸子句管辖，它根本不生成盒；曾把整页包在其中的它判为隐藏、整页被剥，2026-12-18）在**活**文档上打标、克隆后剥除、随后即刻去标（页面不留变异）；只剩含非空 textContent 的元素参与检查（控成本）；
3. 输出文本剥零宽字符、控制字符、**未配对 UTF-16 代理项**（pair-aware 正则——一刀切会杀掉合法 emoji）。

`executeScript` 只序列化单个注入函数——helper 必须内嵌（ADR-0009；`countImages` 曾因是模块级兄弟而在真 Chrome ReferenceError，测试拼接了函数体所以看不出来）。

## 附加前的页面自动化（preExtractCleanup）安全门

- 点 cookie 同意按钮：容器门 + 危险词否决（购买/删除/支付/清除/重置…中英）。
- 展开 read-more：**不点任何可导航的 `<a href>`**（真事故：品牌链接导致 mid-attach 跳页）；chrome 区排除（nav/aside/[role=…]，GitHub 巨型菜单与 labuladong 事故各加固一轮）；点开后弹出的对话框按取消文案关闭并终止本轮。
- **点击安全策略是有单一 owner 的数据（2026-11-03）**：危险词表与 chrome 排除选择器此前手抄在四个注入函数里（漂移真实发生过一次——clickIndexed 停在旧短表），靠源码文本 lockstep 守一致。现在是 page-extractor.js 的模块级常量，经 `executeScript` 的 `args` 注入——ADR-0009 禁的是共享兄弟**函数**（只序列化一个函数体），不禁可序列化的**数据**，且 `inject(args)` 通道本就存在。**否决谓词读与枚举器相同的标签面**：`interactiveSnapshot` 按 aria-label 给控件编号，所以 `clickIndexed`/`safeClick` 按 textContent + aria-label 双重否决——空文字的 `<button aria-label="删除账户">` 曾被编号、喂给模型并点击，否决全程失明（已复现；点击带用户 Cookie 执行）。
- 滚动**信号门控**（有滚动显现/懒加载/虚拟列表信号才滚——首屏之下有 ≥300 字符停在 `opacity:0` 的页面，先做一遍滚动显现扫描——文档隐藏时不做，那里什么都显现不了）；滚动用 `opacity:0` 抑制绘制（不用 visibility——会被页面自己的 reveal 编排卡死）；每次滚动都带 `behavior: 'instant'`，该阶段不改页面样式；scrollX、scrollY 恒恢复。
- GitHub `/blob/` 直接走 raw fast-path，跳过页面自动化（菜单污染克隆 DOM 的真案例）。

## 扩展 origin 三形态（OpenSquilla/网关类 origin 白名单必读）

| 安装形态 | 扩展 ID |
|---|---|
| Chrome 商店 | `kghjmmajnpbkljankbbjbmnhfdocaeho`（CWS 固定） |
| 仓库目录加载（manifest 带 key） | `apoodheofdhglelbnmggeokbhampbmgn`（key 推导） |
| release zip 解包 | 路径推导，**每台机器不同**（打包会剥 key） |

`chrome://extensions` 里显示的 ID 是唯一事实源。本地网关用 `ws://`（wss 被拒）；配置只在网关启动时读一次。

---

> 源头：AGENTS.md 渲染 sanitizer 三坑、preExtractCleanup、DNR、扩展 ID 细则等节；ADR-0008 / 0009。同步于 2026-12-19（hidden-mark 豁免 display:contents；滚动显现扫描、instant 滚动、两轴还原）。同步于 2026-11-03（SSRF 尾点/`::` 加固 + syndication 包络复用；site-relay 类型白名单 + 相等 lockstep；点击安全策略作为注入数据 + aria-label 否决面）。同步于 2026-10-23。

>
> 相关页：[渲染管线](Rendering-Pipeline-zh) · [架构](Architecture-zh)
