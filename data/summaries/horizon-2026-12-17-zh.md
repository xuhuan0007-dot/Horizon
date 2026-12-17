# Horizon 每日速递 - 2026-12-17

> 从 37 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [加拿大通过具争议的 C-22 号隐私法案，引发科技公司撤离与业界强烈反对](#item-tech-news-1) ⭐️ 8.0/10
2. [Own Your Phone 倡议聚焦移动设备用户控制权与软件自由](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 API](#item-tech-news-3) ⭐️ 8.0/10
4. [iOS 漏洞允许应用在用户点击拒绝后绕过相机权限](#item-tech-news-4) ⭐️ 8.0/10
5. [Google 推出前沿网络安全模型 Gemini Titanium](#item-tech-news-5) ⭐️ 8.0/10
6. [美国四州总检察长起诉中美 AI 公司要求独立安全监管](#item-tech-news-6) ⭐️ 8.0/10
7. [Oracle 修复潜伏 24 年的数据库高危漏洞 Oracle24Shell](#item-tech-news-7) ⭐️ 8.0/10
8. [Redis 确认发生安全事件：26 个客户数据库的 8.4MB 备份被窃取](#item-tech-news-8) ⭐️ 7.0/10
9. [小米射频团队论文入选 IEDM 2026，突破 6G 低压氮化镓功放技术](#item-tech-news-9) ⭐️ 7.0/10
10. [苹果与美光达成 85 亿美元协议，将在美生产未来调制解调器内存](#item-tech-news-10) ⭐️ 7.0/10
11. [全球知名影子图书馆 Anna’s Archive 宣布关停](#item-tech-news-11) ⭐️ 7.0/10

**AI 创作者雷达**
1. [字节跳动公布豆包工作及飞书业务数据](#item-ai-creator-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [加拿大通过具争议的 C-22 号隐私法案，引发科技公司撤离与业界强烈反对](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

加拿大通过了 C-22 号法案，允许政府在无需司法授权且可秘密进行的情况下，强制数字服务商在即时通讯、智能家居和个人设备中内置隐藏监控工具。该法案颁布后引发了强烈反对，加拿大本土 VPN 服务商 Windscribe 随即宣布不予配合并撤出加拿大市场。根据加拿大公民自由协会指出，该法案还可能迫使企业长达六个月追踪并保留用户的地理位置、社交互动及应用使用记录。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 近年来，多国在立法层面持续推动针对数字通信和基础设施的安全与监控法规，以应对不断演变的网络安全威胁。然而，此类强制要求企业预留访问或监控后门的立法，长期以来在司法授权、公民隐私及网络攻击面扩大等问题上备受争议。

**「影响」** 受此法案影响，在加拿大运营的数字服务提供商和 VPN 厂商面临合规与技术架构调整的压力，部分企业选择直接退出该国市场。同时，用户对端到端加密服务（如 Signal 等应用）未来在加拿大的可用性产生了担忧。

**「社区讨论」** HN 社区评论指出，强制预留监控后门往往会引入新的安全攻击面，历史上类似的监听系统曾被黑客利用。自称为 Windscribe 团队成员的评论者表示，该法案在推进过程中缺乏公众和媒体的关注，直到法案通过才引发广泛反弹。

**标签**: `#privacy`, `#cybersecurity`, `#policy`, `#surveillance`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Own Your Phone 倡议聚焦移动设备用户控制权与软件自由](https://www.ownyourphone.org/) ⭐️ 8.0/10

名为“Own Your Phone”的新倡议引发了对移动设备上用户控制权、硬件所有权以及软件自由的讨论。该倡议强调功率对称性原则，即终端用户对售后代码执行的控制权应大于或等于制造商，且这种选择权力应受保护免受应用和服务歧视。

hackernews · todsacerdoti · 12月16日 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**「背景」** 移动设备的硬件所有权与软件控制权长期受限，制造商和运营商通过锁定引导加载程序（bootloader）或私有服务来限制消费者在购买设备后对代码执行的完全控制。

**「社区讨论」** 评论者普遍支持该倡议所倡导的终端用户控制权，但也有人指出实际挑战：大多数用户通过运营商分期付款并未真正完全拥有硬件，且许多现代必需应用（如网约车和智能钥匙）的私有厂商缺乏对第三方操作系统（如 LineageOS 或 GrapheneOS）的支持意愿。此外，有用户注意到该网站公开了基于 Rybbit 的用户统计仪表板。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ownyourphone.org/">They take your phone. We fight back. | Own Your Phone</a></li>

</ul>
</details>

**标签**: `#mobile computing`, `#open source`, `#hardware ownership`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [Google 发布 Gemini Live 1 与 Gemini Live Duplex 1 API](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google 推出了 Gemini Live 1 与 Gemini Live Duplex 1，并面向开发者提供 API。新模型支持 WebRTC 和 WebSocket 连接的实时互动、异步工具调用以及 Google 搜索接地（Grounding），开发者现可在 Google AI Studio 及 Gemini API 中进行构建与升级。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** 实时语音智能体和对话式 AI 系统需要具备极低延迟的双向音频交互能力，此前开发者在构建此类应用时较难直接调用具备多模态实时交互特性的底层模型接口。

**「影响」** 开发者可以利用这些 API 构建支持实时语音、屏幕共享反馈以及异步工具调用的生产级语音智能体。

**「社区讨论」** 评论者在使用 AI Studio 进行测试时报告了音频延迟问题，即屏幕文本转写超前于实际播放的音频；另有用户指出在不使用耳机、将麦克风与外放开到最大时，模型会出现自己与自己对话的现象。

**标签**: `#artificial intelligence`, `#machine learning`, `#apis`, `#voice agents`, `#google`

---

<a id="item-tech-news-4"></a>
### [iOS 漏洞允许应用在用户点击拒绝后绕过相机权限](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

安全分析详细披露了 iOS 系统中存在的一个编号为 CVE-2026-86990 的相机权限绕过漏洞，在该漏洞中，用户点击“不允许”未能阻止应用程序访问相机。苹果已于 2026 年 10 月 26 日在 iOS 和 iPadOS 27.2、26.7.2 及 18.7.11、macOS 27.2 和 26.7.2 以及 visionOS 27.2 中修复了此漏洞。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景」** 移动操作系统通常依赖细粒度的权限提示框和系统级服务来管理硬件访问，确保用户能够明确控制应用对敏感硬件（如麦克风和摄像头）的调用。

**「影响」** 受漏洞影响的用户面临隐私泄露的风险，建议尽快将设备更新至苹果发布的修复版本。

**「社区讨论」** 评论者指出，早期系统中的绿点指示灯并非完全由硬件强制驱动，并讨论了其他应用绕过权限提示或推断用户位置的类似现象。

**标签**: `#iOS`, `#Security`, `#Vulnerability`, `#Privacy`

---

<a id="item-tech-news-5"></a>
### [Google 推出前沿网络安全模型 Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google 推出了专注于网络防御的前沿模型 Gemini Titanium，并宣称其在网络防御领域具备领先性能。该模型通过 Fairwind Program 新增的 Fairwind Beacon 层级向经过额外审查的获批合作伙伴开放，目前已在部分内部团队及 Wiz、Mandiant 和 Google 安全运营团队中开展测试。Google 表示，在早期测试中，有五组安全研究人员在 48 小时内利用该模型发现并报告了 100 多个零日漏洞。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**「背景」** 随着人工智能在软件漏洞挖掘和代码审计方面的能力快速提升，各大厂商在发布具备强大攻防潜力的前沿模型时，通常会引入严格的访问控制与审查机制，以防止模型被滥用于恶意攻击。

**「社区讨论」** 评论区对该模型的严格安全审查和门槛限制表示了担忧，有用户指出逆向工程等防御性功能对小型团队同样重要，并质疑这种高度 gated 的模型是否会将中小开发者和初创企业排除在外。

**标签**: `#artificial intelligence`, `#cybersecurity`, `#machine learning`, `#industry news`, `#google`

---

<a id="item-tech-news-6"></a>
### [美国四州总检察长起诉中美 AI 公司要求独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

美国罗德岛、肯塔基、新墨西哥和新罕布什尔四州总检察长在罗德岛联邦地区法院联合起诉多家中美人工智能公司，被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet 以及阿里巴巴、DeepSeek、月之暗面和智谱。起诉书要求法院强制实施独立安全监管、明确企业须为模型造成的损害承担责任并保护举报人，同时申请初步禁令，要求美国公司在证明其系统足够安全之前，暂停训练或发布前沿模型。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 长期以来，人工智能行业主要依靠企业自主进行安全评估，缺乏具有法律约束力的外部独立监管机制。随着前沿大模型能力不断提升，其潜在的安全风险以及激进的商业竞争促使地方执法机构开始寻求通过司法途径介入行业监管。

**「影响」** 若法院批准初步禁令，涉诉美国人工智能公司在前沿模型的训练和发布进度上可能面临法律层面的延迟与合规压力。

**标签**: `#artificial intelligence`, `#regulation`, `#legal`, `#safety`

---

<a id="item-tech-news-7"></a>
### [Oracle 修复潜伏 24 年的数据库高危漏洞 Oracle24Shell](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了一个潜伏约 24 年的高危漏洞 CVE-2026-127507（代号 Oracle24Shell），CVSS 评分达 9.8 分。该漏洞存在于 Oracle XML DB 组件中，由于解析 HTTP 认证头时出现整数下溢并引发越界写，攻击者无需登录即可经由网络或默认 1521 端口的数据库监听器在服务器上执行系统命令。受影响版本涵盖 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版），且已停止支持的老旧版本也存在同源缺陷但不会获得官方补丁。目前虽然暂未发现明确的在野利用，但已有技术分析与第三方利用代码流出。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是集成在 Oracle 数据库中的组件，用于存储、查询和管理 XML 数据，并通常内置对 HTTP 和 FTP 等协议的支持。长期以来，该组件负责处理数据库的网络及协议交互，其底层的解析逻辑若存在安全缺陷，往往会导致严重的远程攻击风险。

**「影响与建议」** 管理员需尽快将 19c 与 23ai 版本分别升级至 19.33 和 23.26.4 及以上版本，并为 21c 安装 12 月补丁。对于已停止支持的老旧版本，建议尽快升级至受支持版本或严格收紧 1521 端口的网络访问范围。

**标签**: `#security`, `#database`, `#oracle`, `#vulnerability`, `#cve`

---

<a id="item-tech-news-8"></a>
### [Redis 确认发生安全事件：26 个客户数据库的 8.4MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 官方确认了一起安全事件，导致 26 个客户数据库中总计 8.4MB 的备份数据遭到非法外泄。此次事件直接暴露了开发系统中的备份文件访问风险，影响了特定数量的客户数据库。官方已对此安全漏洞及数据外泄情况公开披露并展开后续应对。

hackernews · wondersky · 12月16日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**「背景」** 云数据库服务和开发系统通常会定期生成用于恢复或测试的数据库备份。这些备份文件若未能严格限制访问权限，极易成为攻击者窃取敏感数据的目标。

**「社区讨论」** 评论者 koolba 指出，外泄数据量仅为 8.4 MiB 令人思考访问密钥是否需要引入数据量或规模维度的权限限制。同时，Lucasoato 赞扬了 Redis 在处理安全事件时表现出的清晰度和透明度。

**标签**: `#redis`, `#security`, `#data-breach`, `#databases`, `#incident-response`

---

<a id="item-tech-news-9"></a>
### [小米射频团队论文入选 IEDM 2026，突破 6G 低压氮化镓功放技术](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

小米手机部联合苏州能讯高能半导体与香港科技大学的研究论文成功入选第 72 届国际电子器件大会（IEDM 2026），这是该团队连续第二年获得该会议认可。该论文率先报道了覆盖 U6G 候选频段（6.425–7.125 GHz）的高效率宽带低压氮化镓（GaN）射频功放芯片，在 10V 供电与连续波测试下实现了 57% 的功率附加效率与 39 dBm 饱和输出功率，优化了传统氮化镓电压过高、难以适配手机供电的技术痛点。

telegram · zaihuapd · 12月16日 13:37

**「背景」** 国际电子器件大会（IEDM）是微电子器件领域的顶级学术会议之一，常年展示半导体和电子器件技术的最新前沿进展。传统氮化镓射频功率放大器通常存在工作电压过高的问题，难以直接适配移动终端的供电环境，限制了其在手机等消费级设备中的广泛应用。

**「影响」** 该项前瞻性技术突破有望为未来 5G-A 及 6G 移动通信终端的射频架构提供更高效的功放芯片解决方案，推动低压氮化镓技术在手机等移动设备中的实际适配与应用。

**标签**: `#Hardware`, `#Telecommunications`, `#Semiconductors`, `#Research`, `#6G`

---

<a id="item-tech-news-10"></a>
### [苹果与美光达成 85 亿美元协议，将在美生产未来调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

苹果与美光宣布达成一项 85 亿美元的协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果未来的 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。美光将额外投入至少 10 亿美元扩建该工厂，使其成为美国首家以 1-alpha 工艺生产 LPDDR5X 的设施，项目预计支持逾 3100 个岗位。

telegram · zaihuapd · 12月16日 15:15

**「背景」** 随着对本土半导体制造供应链的重视加剧，科技公司正积极推动关键硬件的美国本土化生产与定制化设计。

**「影响」** 该协议将帮助苹果为其未来的自研 5G 调制解调器锁定本土内存供应，并带动美国本土的半导体制造就业与产能扩张。

**标签**: `#Apple`, `#Micron`, `#Hardware`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-11"></a>
### [全球知名影子图书馆 Anna’s Archive 宣布关停](https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/) ⭐️ 7.0/10

数字图书资源平台 Anna’s Archive（安娜的档案）于 2026 年 12 月 16 日发布告别公告，宣布正式关停。运营团队表示，因疑似执法行动导致他们失去了对服务器的访问权限，该项目面临永久终止的可能。尽管大部分馆藏数据已获得备份，但原平台未来能否恢复运营目前尚不确定。

telegram · zaihuapd · 12月17日 02:02

**「背景」** Anna’s Archive 是近年来在全球范围内广泛使用的影子图书馆，通过聚合多方数字图书资源为用户提供文献检索与下载服务。此前，该平台长期因版权问题面临出版商的多起诉讼和法律压力。

**「影响」** 该平台的关停切断了学术界与普通用户获取部分开源文献及电子书的重要聚合渠道，对依赖该平台进行研究和资料检索的用户造成了直接影响。

**标签**: `#copyright`, `#open access`, `#digital libraries`, `#torrentfreak`, `#industry news`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [字节跳动公布豆包工作及飞书业务数据](https://36kr.com/newsflashes/4114327120054018) ⭐️ 7.0/10

字节跳动 CEO 梁汝波在 2026 火山引擎 FORCE 原动力大会上宣布，上线四个月的豆包工作日活跃用户数已突破 1200 万。同时，豆包工作与飞书的企业客户年度经常性收入（ARR）超过 65 亿元。相关数据反映了字节跳动在 AI 与企业服务领域的最新业务进展。

telegram · zaihuapd · 12月16日 10:47

**「为什么值得关注」** 该数据披露了国产大模型在企业端和工作场景中的具体落地规模与商业化进展，为观察当前 AI 生产力工具的实际渗透率提供了官方基准。

**「内容切入」** 可做角度：从豆包工作上线四个月突破 1200 万日活及企业 ARR 超 65 亿元的数据出发，探讨当前 AI 办公助手与企业级市场的融合节奏与商业化现状。

**标签**: `#字节跳动`, `#豆包`, `#飞书`, `#AI商业化`, `#大模型`

---

