# Horizon 每日速递 - 2026-12-13

> 从 23 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布包含 abc 猜想形式化证明的预印本](#item-tech-news-1) ⭐️ 10.0/10
2. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-2) ⭐️ 8.0/10
3. [日本 CA 机构 SECOM 签发 101 万张具缺陷的证书](#item-tech-news-3) ⭐️ 8.0/10
4. [Microsoft Edge 宣布简化 PWA 发现与安装流程](#item-tech-news-4) ⭐️ 7.0/10

**AI 创作者雷达**
1. [OpenAI 确认首款硬件推迟至 2027 年](#item-ai-creator-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布包含 abc 猜想形式化证明的预印本](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 发布了针对数论重要里程碑（包括 abc 猜想与广义黎曼猜想）的预印本及使用 Lean 编写的形式化机器检验证明。该批次完整 Lean 证明代码约有 10 万行，其中 abc 猜想约占 2.7 万行，超越性数论约占 7 万行，展现了数论与张量欧几里得几何之间的联系。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中的一个核心未解问题，涉及丢番图方程中整系数多项式及其根之间的深层结构。Lean 是一种常用于数学定理机器形式化证明的交互式定理证明器。

**「影响」** 数学界和开发者现在可以通过 OpenAI 仓库访问包含约 10 万行代码的 Lean 证明及预印本，从而对包括广义黎曼猜想在内的核心数论结果进行独立验证。

**「社区讨论」** 评论者指出，这批发布的内容在三周内带来了广义黎曼猜想的又一个独立证明。同时，社区也对类似“AI 辅助数学”的发展路径及其对未来数学研究结构的影响展开了讨论。

**标签**: `#artificial intelligence`, `#mathematics`, `#formal verification`, `#lean`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 发布了 2026.12.2 版本，以修复一个重要的安全漏洞。该版本针对底层安全隐患进行了紧急修补，用户需要尽快升级以确保系统安全。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 是一个开源的智能家居自动化平台，广泛用于本地及远程管理各种智能设备。该平台定期通过版本迭代来发布新功能和修复安全漏洞。

**「影响」** 使用受影响版本的 Home Assistant 用户应尽快升级至 2026.12.2 或更新版本，以防止潜在的安全风险。

**「社区讨论」** 社区用户对升级过程的便捷性给予了正面评价，但也有用户提醒在跨版本升级时需注意配置和设备名称迁移的潜在风险。

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [日本 CA 机构 SECOM 签发 101 万张具缺陷的证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

日本证书颁发机构 SECOM Trust Systems 的部分签发环境使用系统启动时间作为随机数生成器的种子，导致其签发的 101 万张证书序列号可被复现。该问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日通报，SECOM 随后在 11 月 5 日更换了生成器并移除了时间依赖种子。截至 11 月 30 日，仍有 143,179 张受影响的缺陷证书保持有效。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 证书序列号本应具备高度的随机性与不可预测性，若随机数生成器受到可预测的时间等因素影响，将削弱密码学的安全性并可能引发信任风险。

**「影响」** 使用受影响证书的组织和用户需要关注后续的证书撤销与替换安排，以避免潜在的信任链安全隐患。

**标签**: `#security`, `#cryptography`, `#certificates`, `#vulnerability`, `#mozilla`

---

<a id="item-tech-news-4"></a>
### [Microsoft Edge 宣布简化 PWA 发现与安装流程](https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/) ⭐️ 7.0/10

微软 Edge 团队宣布推出新功能，旨在显著简化网络上渐进式网络应用（PWA）的发现与安装体验。此次更新主要针对微软 Edge 浏览器，旨在优化网页端应用的安装流程。

hackernews · sandromaglione · 12月13日 00:21 · [社区讨论](https://news.ycombinator.com/item?id=50871407)

**「背景」** 在此之前，渐进式网页应用（PWA）的安装主要依赖浏览器自身的菜单栏和地址栏选项，无法由网站开发者直接在网页界面内提供原生的安装触发按钮。

**「社区讨论」** 评论指出苹果公司关闭了相关标准立场问题，可能出于应用商店收入的考量而不愿实现该 PWA 功能。此外，有用户发现微软博客引用的开源示例项目并未实际实现相关功能，其网页代码显示相关测试已过期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blogs.windows.com/msedgedev/2026/12/10/making-the-web-a-better-place-to-discover-and-install-apps/">Making the web a better place to discover and install apps</a></li>
<li><a href="https://www.windowscentral.com/microsoft/windows-11/microsoft-edge-and-other-chromium-browsers-now-let-sites-offer-app-installs-instead-of-hiding-them-in-menus">Microsoft Edge and other Chromium browsers now let sites offer app ...</a></li>

</ul>
</details>

**标签**: `#web development`, `#pwa`, `#browser`, `#microsoft edge`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [OpenAI 确认首款硬件推迟至 2027 年](https://fortune.com/2026/12/11/openai-will-not-reveal-hardware-device-in-2026-as-planned-ceo-sam-altman-says-leaks-could-start-to-happen/) ⭐️ 7.0/10

OpenAI 向《财富》确认，其与 Jony Ive 合作开发的首款消费硬件设备将不会按原计划在 2026 年公布，而是推迟到 2027 年揭晓并开售。OpenAI 未说明此次推迟的具体原因。CEO 奥尔特曼在 12 月 11 日表示，希望媒体不要报道可能出现的泄露信息。

telegram · zaihuapd · 12月13日 06:21

**「为什么值得关注」** 这是 OpenAI 首次向媒体官方明确其传闻中的硬件产品规划发生变动，直接影响了市场对其首款终端设备落地节奏的预期。

**「内容切入」** 可做角度：梳理 OpenAI 官方确认硬件延期至 2027 年的信息，探讨这一调整对 AI 硬件整体落地节奏的潜在影响。

**标签**: `#OpenAI`, `#硬件设备`, `#Jony Ive`, `#消费电子`, `#产品规划`

---

