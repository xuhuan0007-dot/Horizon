# Horizon 每日速递 - 2026-12-19

> 从 44 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [chonk.cpp 在单块 RTX 3090 上实现 107.9 tok/s 的大模型推理速度](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 推出支持全双工视频的 GPT-Live-1.2](#item-tech-news-2) ⭐️ 8.0/10
3. [Libjpeg-Turbo 维护者面临可持续性危机与企业资助挑战](#item-tech-news-3) ⭐️ 8.0/10
4. [Meta 发布 Muse Glimmer 1.5 30B 开源权重模型](#item-tech-news-4) ⭐️ 8.0/10
5. [Redis 确认 GitHub 遭入侵并导致软件包签名密钥泄露](#item-tech-news-5) ⭐️ 8.0/10
6. [Anthropic 的 Rattle 解析器中发现的漏洞](#item-tech-news-6) ⭐️ 7.0/10
7. [使用全新 LiteRT 加速器在桌面端更高效运行 Gemma 4](#item-tech-news-7) ⭐️ 7.0/10
8. [CockroachDB 未来新版本将转为闭源](#item-tech-news-8) ⭐️ 7.0/10
9. [英国税务局遭遇黑客攻击并隐瞒 850 万人数据泄露](#item-tech-news-9) ⭐️ 7.0/10
10. [三部门发布尊界 V800 事件调查结果：制动踏板结构强度设计存在问题并召回](#item-tech-news-10) ⭐️ 7.0/10

**AI 创作者雷达**
1. [DeepSeek 开放 Security 模型 API 申请并设高门槛](#item-ai-creator-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [chonk.cpp 在单块 RTX 3090 上实现 107.9 tok/s 的大模型推理速度](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

开发者 V3sr 推出了开源项目 chonk.cpp，实现单块消费级显卡 RTX 3090 运行 95B 参数模型时达到每秒 107.9 个 Token 的生成速度。在最近更新的 v1.1 版本中，项目作者报告在 Q8\_0 量化与 MTP-2 设置下，32K 上下文的预填充速度达到了 1,625.37 tok/s，解码速度提升至 79.33 tok/s。

hackernews · V3sr · 12月18日 19:57 · [社区讨论](https://news.ycombinator.com/item?id=50956530)

**「背景」** 在单块消费级 GPU（如拥有 24GB VRAM 的 RTX 3090）上运行拥有 95B 参数的大型语言模型，通常会受到显存容量和带宽的严重限制，导致推理速度极低。该项目通过底层的工程优化，展示了在消费级硬件上高效部署超大参数量本地模型的可能性。

**「影响」** 拥有消费级显卡的开发者和研究人员现在可以借助该项目，在本地以极高的吞吐量运行超大模型，从而显著降低本地大模型开发的硬件门槛。

**「社区讨论」** 评论区用户对在单卡上运行 95B 模型的性能表示惊叹，部分用户在 RTX 4090 上实际测试并确认能够运行，取得了每秒 70 个 Token 的成绩。不过，也有用户对多卡显存配置以及该方案在实际编码等真实场景中的综合表现提出了疑问。

**标签**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#open source`, `#computer systems`

---

<a id="item-tech-news-2"></a>
### [OpenAI 推出支持全双工视频的 GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI 推出了名为 GPT-Live-1.2 的新模型，正式引入了全双工视频功能。该能力允许模型实时处理视频流，引发了开发者社区对其多模态交互和实际应用场景的广泛讨论与测试。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「背景」** 在此之前，OpenAI 推出的实时语音交互模式主要聚焦于双向音频通信，允许用户与模型进行实时语音对话。而 GPT-Live-1.2 则将全双工架构进一步扩展到了视频领域，使其能够在倾听和回应语音的同时接收并处理实时的视频流。

**「影响」** 开发者已经开始将 GPT-Live-1.2 与自定义的 MCP（模型上下文协议）及硬件设备连接，实现诸如实时游戏伴侣等低延迟的视频流交互应用。

**「社区讨论」** 社区用户对这一更新表现出极高的兴趣，部分开发者报告称已成功将其接入视频流和控制设备中；不过也有用户指出 OpenAI 的产品策略不够清晰，并对最新模型的整体表现和合规边界存有疑问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661">Introducing GPT‑Live‑1.2 with full-duplex video</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#multimodal models`, `#machine learning`, `#real-time systems`

---

<a id="item-tech-news-3"></a>
### [Libjpeg-Turbo 维护者面临可持续性危机与企业资助挑战](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

GitHub 上的讨论聚焦于 libjpeg-turbo 项目的未来与可持续性，突显了核心维护者日益严重的职业倦怠以及为关键开源基础设施争取企业资助的困难。维护者指出，依赖该软件的大型企业尚未对长达 17 年的代码库经验给予实质性价值认可或财务支持。这一讨论引发了关于开源维护模式、贡献门槛及商业回报机制的反思。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**「背景」** libjpeg-turbo 是一个广泛用于加速 JPEG 图像压缩和解压的高性能图形库，多年来一直是众多主流操作系统、浏览器和图像处理软件的核心依赖项。由于其地位极其基础且长期由少数核心人员维护，它面临着开源基础设施普遍存在的资金短缺和维护压力问题。

**「社区讨论」** 评论者普遍对维护者的困境表示同情，并认为传统的开源自愿贡献模式正在失效。部分讨论建议转向更严格的商业化或“单向开源”模式，例如通过付费获取测试套件、收取赞助费或限制外部直接拉取请求，以此迫使受益企业承担相应的维护成本。

**标签**: `#open source`, `#software maintenance`, `#infrastructure`, `#community`

---

<a id="item-tech-news-4"></a>
### [Meta 发布 Muse Glimmer 1.5 30B 开源权重模型](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta 推出了 Muse Glimmer 1.5 30B 开源权重模型，在编码、推理和视觉处理能力上较 1.0 版本有所提升。该模型已上线 Hugging Face（由 meta-models 提供），并因其针对复杂编码任务的上下文处理及文档、屏幕阅读能力而受到关注。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** 该模型延续了 Meta 先前的 Muse Glimmer 系列开源模型路线，前代版本因其在特定实际应用中的实用性而受到开发者的关注。

**「影响」** 使用开源大语言模型的开发者现在可以评估 Muse Glimmer 1.5 30B 在本地或私有环境中的编码与视觉理解表现，不过其作为 dense 30B 模型在硬件资源和推理速度上可能面临一定挑战。

**「社区讨论」** 社区用户反馈表明，该模型在低推理级别下即可展现出色的 Swift 编程和自定义上下文菜单处理能力，其图像转 HTML 的视觉能力也比 1.0 版本有显著提升，尽管在运行速度上相对部分竞争模型可能较慢。

**标签**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Redis 确认 GitHub 遭入侵并导致软件包签名密钥泄露](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis 确认遭遇 GitHub 账户劫持事件，攻击者通过被盗账户获取并影响了软件包签名密钥及构建脚本，暴露了持续集成与持续部署（CI/CD）流程中的安全风险。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**「背景」** 在此次事件发生前，Redis 的开发系统与打包流程主要依赖 GitHub 平台进行协作和持续集成，这也使其成为供应链攻击的目标。

**「影响」** 受此事件影响，部分用户的服务器构建脚本在尝试获取公钥时发生失败，使用者需要核对并更新相关的公钥配置。

**「社区讨论」** 评论者指出 CI/CD 中的机密信息管理是长期存在的安全痛点，并讨论了为敏感操作（如发布软件包或部署基础设施）引入二次验证作为行业标准的必要性。

<details><summary>参考链接</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#github`, `#redis`, `#ci-cd`

---

<a id="item-tech-news-6"></a>
### [Anthropic 的 Rattle 解析器中发现的漏洞](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

安全分析显示，Anthropic 的 Rattle 项目中存在三个与解析器相关的漏洞，引发了对软件形式化验证在实际应用中面临的挑战的讨论。社区评论指出，Rattle 的官方自述文件已明确承认其前端（包括解析器）并未经过形式化验证，且前端代码到 MIR 的编译过程是受信任的。

hackernews · modulovalue · 12月18日 23:17 · [社区讨论](https://news.ycombinator.com/item?id=50958822)

**「背景」** 形式化验证旨在通过数学方法证明软件或系统符合特定的规范。然而，在实际软件工程中，为复杂的程序编写完整且准确的正确性规范往往极其困难且主观。

**「社区讨论」** 评论者指出，形式化验证软件的难度远高于数学定理，因为软件的正确性规范通常极其庞大且包含大量边缘情况。还有观点认为，基于代码或提示词生成的规范进行验证本质上属于冗余验证，无法完全保证形式化意图的正确性。

**标签**: `#formal verification`, `#parsers`, `#software engineering`, `#security`, `#compilers`

---

<a id="item-tech-news-7"></a>
### [使用全新 LiteRT 加速器在桌面端更高效运行 Gemma 4](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google 推出了全新的 LiteRT 加速器，旨在实现 Gemma 模型在桌面端硬件上的更快速、更高能效运行。根据官方公告，这项更新通过硬件加速显著提升了本地设备的推理性能与能效表现。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「背景」** LiteRT（前身为 TensorFlow Lite）是 Google 用于在移动和边缘设备上高效部署机器学习模型的运行时框架。此前，在个人电脑和桌面端本地运行大语言模型往往面临较高的算力和能耗开销。

**「影响」** 开发者和本地大模型用户现在可以在支持的桌面及边缘硬件上获得更好的性能与更低的能耗，从而在日常设备上更实用、更快速地运行本地 AI 任务。

**「社区讨论」** 评论者指出，在 MacBook Pro（搭载 M4 Pro 芯片）上运行可移植的 Gemma 4 E2B 模型进行文档摘要时，Apple Neural Engine 相比 LiteRT 的 GPU 实现了 1.5 倍的速度提升以及 13.2 倍的能耗降低。多位用户还讨论了 NPU 在预填充（prefill）阶段的能效优势，并对更小巧实用的本地模型表达了认可。

**标签**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#edge computing`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [CockroachDB 未来新版本将转为闭源](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs 宣布将改变其源代码授权模式，未来版本的 CockroachDB 将不再采用源码可用（source-available）许可证，转为闭源。此前该数据库自 2019 年起一直采用源码可用模式。此次调整标志着该项目在开源与商业化路线上发生了重大转变。

hackernews · aghuang · 12月18日 20:50 · [社区讨论](https://news.ycombinator.com/item?id=50957123)

**「背景」** CockroachDB 自 2019 年起采用商务源码许可证（BSL），旨在防止云服务商直接免费转售该数据库，并曾多次调整其许可策略以收紧对自托管部署的商业限制。

**「社区讨论」** 评论者指出，v23.1.28 是最后一个采用 Business Source 许可证的版本，之后曾短暂转为 Apache-2.0 许可证，行业内已有 Oxide 和 Cloudflare 等机构维护自己的分支版本。部分观点认为此举纯粹出于商业考量，也有人讨论了在人工智能时代下闭源及安全通过模糊性（security through obscurity）的有效性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2024/08/15/cockroach-labs-shakes-up-its-licensing-to-force-bigger-companies-to-pay/">Cockroach Labs shakes up its licensing to force bigger... | TechCrunch</a></li>
<li><a href="https://www.opensourceforu.com/2019/06/cockroach-labs-changes-its-licensing-strategy-adopts-permissive-version-of-business-source-license/">Cockroach Labs Adopts Permissive Version of Business Source ...</a></li>

</ul>
</details>

**标签**: `#databases`, `#open source`, `#licensing`, `#cockroachdb`

---

<a id="item-tech-news-9"></a>
### [英国税务局遭遇黑客攻击并隐瞒 850 万人数据泄露](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

一份报告披露，英国税务局遭到黑客攻击，导致 850 万人的数据被盗，但该机构并未将此事通知受害者。此次安全事件引发了公众对政府机构数据保护标准以及未及时披露信息的质疑。

hackernews · dp-hackernews · 12月18日 18:20 · [社区讨论](https://news.ycombinator.com/item?id=50955223)

**「背景」** 英国税务海关总署（HMRC）此前曾知晓其某个服务器存在近六年之久的漏洞，但选择不予修复，也未将数据泄露的情况告知受影响的 850 万民众。

**「社区讨论」** 评论者指出，泄露的呼叫者姓名、地址及联系时间等元数据对诈骗分子极具价值，可用于冒充税务局实施诈骗或精准广告投放。另有观点认为，官方以避免引起受害者“痛苦”为由决定不进行披露的做法十分傲慢且幼稚。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8 . 5 million people ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#privacy`, `#government technology`, `#infosec`

---

<a id="item-tech-news-10"></a>
### [三部门发布尊界 V800 事件调查结果：制动踏板结构强度设计存在问题并召回](https://mp.weixin.qq.com/s/L7lIVlNex5k5okmwGEs-8A) ⭐️ 7.0/10

工业和信息化部、中央网信办、市场监管总局联合成立的调查组公布了“尊界 V800 事件”的调查结果，确认制动踏板“结构强度设计”存在问题导致断裂。江淮汽车已完成对相关制动踏板总成支架的设计改进和试验验证，并制定了尊界 V800 等车型的召回方案以履行法定义务，同时表示诚恳接受调查结论并立即启动召回工作。

telegram · zaihuapd · 12月19日 01:10

**「背景介绍」** 尊界 V800 是一款受到市场关注的车型，近期因相关安全事件引发公众和监管部门的高度关注，促成了工业和信息化部、中央网信办、市场监管总局三部门联合调查组的成立。

**「影响与建议」** 江淮汽车将对受影响的尊界 V800 等车型实施召回，相关车主应关注官方发布的召回公告并配合进行车辆检修和制动踏板支架更换。

**标签**: `#Automotive`, `#Hardware Safety`, `#Regulatory`, `#Recall`

---

## AI 创作者雷达

<a id="item-ai-creator-1"></a>
### [DeepSeek 开放 Security 模型 API 申请并设高门槛](https://telegram.me/zaihuapd/45870) ⭐️ 8.0/10

DeepSeek 正式开放了 deepseek-flash-security 模型的 API 申请。该模型调用价格与 deepseek-flash 相同，单账号总并发上限为 5000，且思维链已加密。申请要求企业实缴注册资本原则上不低于 1000 万元，审核通过后需缴纳 10 万元保证金。同时，申请方必须说明如何落实实名制，若出现账号外借或转售等违规行为，DeepSeek 有权扣除保证金或撤销许可。

telegram · zaihuapd · 12月18日 17:24

**「为什么值得关注」** 高额的注册资本和保证金门槛在 AI 模型 API 开放中较为罕见，这反映出平台对特定安全模型的合规管控与风险防范收紧。

**「内容切入点」** 可做角度：梳理 DeepSeek 此次安全模型 API 申请的硬性门槛与合规要求，分析高保证金对企业级开发者的实际影响。

**标签**: `#DeepSeek`, `#API`, `#大模型安全`, `#企业应用`

---

