# Horizon Daily - 2026-12-17

> From 37 items, 12 important content pieces were selected

---

**Technology News**
1. [Canada Passes Bill C-22 Granting Mandated Surveillance Powers](#item-tech-news-1) ⭐️ 8.0/10
2. [Own Your Phone Initiative Sparks Discussion on Mobile Freedom](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Launches Gemini Live 1 and Gemini Live Duplex 1 With Developer APIs](#item-tech-news-3) ⭐️ 8.0/10
4. [CVE-2026-86990: iOS Camera Permission Bypass Allowed Access Despite Denial](#item-tech-news-4) ⭐️ 8.0/10
5. [Google Introduces Gemini Titanium Frontier Model for Cyber Defense](#item-tech-news-5) ⭐️ 8.0/10
6. [Four US States Sue Major AI Companies Over Frontier Model Safety](#item-tech-news-6) ⭐️ 8.0/10
7. [Oracle Patches 24-Year-Old Critical XML DB Vulnerability CVE-2026-127507](#item-tech-news-7) ⭐️ 8.0/10
8. [Redis Confirms Security Incident Exfiltrating Backups from 26 Customer Databases](#item-tech-news-8) ⭐️ 7.0/10
9. [Xiaomi RF Team Accepted into IEDM 2026 for 6G Low-Voltage GaN PA Technology](#item-tech-news-9) ⭐️ 7.0/10
10. [Apple and Micron Reach $8.5 Billion Deal for US LPDDR5X Memory Production](#item-tech-news-10) ⭐️ 7.0/10
11. [Global Shadow Library Anna&\#x27;s Archive Shuts Down Following Enforcement Action](#item-tech-news-11) ⭐️ 7.0/10

**AI Creator Radar**
1. [Liang Rubo: Doubao Work DAU Exceeds 12 Million, Combined ARR Exceeds 6.5 Billion RMB](#item-ai-creator-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Canada Passes Bill C-22 Granting Mandated Surveillance Powers](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

Canada has passed Bill C-22, granting the government power to order digital services to build secret surveillance tools without judicial authorization and retain user data for up to six months. In response, Canadian VPN provider Windscribe announced it is pulling out of Canada rather than complying, while critics warn the legislation undermines privacy rights established under the Canadian Charter of Rights and Freedoms.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Legislative proposals concerning lawful access and mandatory surveillance compliance often face tension with constitutional privacy guarantees, such as Section 8 of the Canadian Charter of Rights and Freedoms protecting against unreasonable search and seizure.

**「Impact」** Digital service providers operating in Canada face potential secret government mandates to construct surveillance backdoors and retain user telemetry data for six months, leading some infrastructure providers to withdraw from the jurisdiction.

**「Community Discussion」** Commenters expressed frustration over the lack of public media attention while the bill moved through parliament, with a representative from Windscribe noting the difficulty of raising awareness early. Other participants pointed out that mandated wiretap and access systems create dangerous cyberattack surfaces, citing historical compromises of telecommunications infrastructure.

**Tags**: `#privacy`, `#cybersecurity`, `#policy`, `#surveillance`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [Own Your Phone Initiative Sparks Discussion on Mobile Freedom](https://www.ownyourphone.org/) ⭐️ 8.0/10

The &quot;Own Your Phone&quot; initiative has launched, centering on principles of power symmetry—giving end users equal or greater control over post-sale code execution compared to manufacturers—and non-discrimination against user-controlled software. The project has drawn attention for highlighting hardware ownership and software autonomy on mobile devices.

hackernews · todsacerdoti · Dec 16, 19:58 · [Discussion](https://news.ycombinator.com/item?id=50925154)

**「Background」** Consumer advocacy and legal pushes for device ownership generally target manufacturer-imposed restrictions like locked bootloaders and proprietary software that limit what users can install or modify on hardware they have purchased.

**「Community Discussion」** Commenters expressed strong support for user control and power symmetry, while raising practical challenges. Critics noted that carrier financing means many users do not fully own their hardware, and that private app vendors lack incentives to support third-party operating systems required for essential daily services like ridesharing and smart keys. Additionally, some users pointed out a public analytics dashboard linked on the site.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ownyourphone.org/">They take your phone. We fight back. | Own Your Phone</a></li>
<li><a href="https://codeberg.org/own-your-phone/web">own-your-phone/web: Work in progress website for the Own your ...</a></li>

</ul>
</details>

**Tags**: `#mobile computing`, `#open source`, `#hardware ownership`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [Google Launches Gemini Live 1 and Gemini Live Duplex 1 With Developer APIs](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google has launched Gemini Live 1 and Gemini Live Duplex 1, introducing developer APIs, WebRTC and WebSocket support through the Live Interactions API, async tool calling, and Google Search grounding. Developers can now upgrade production voice agents and test live multimodal interactions in Google AI Studio and via the Gemini API globally. The models support real-time voice conversations and live screen-sharing feedback loops.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Real-time voice agents previously required stitching together separate transcription, language model reasoning, and text-to-speech services, which introduced noticeable latency. Modern multimodal voice models process audio natively to enable more natural, low-latency conversational pacing.

**「Impact」** Developers building real-time voice applications can now integrate native streaming audio, async tools, and search grounding directly into their products using WebRTC or WebSocket connections.

**「Community Discussion」** Early testers reported mixed experiences, noting that while the models are easy to test in Google AI Studio, some users encountered audio lag where transcripts outpaced the played-out speech. Others observed that using open speakers and microphones without headphones can cause the model to pick up its own audio and talk to itself.

**Tags**: `#artificial intelligence`, `#machine learning`, `#apis`, `#voice agents`, `#google`

---

<a id="item-tech-news-4"></a>
### [CVE-2026-86990: iOS Camera Permission Bypass Allowed Access Despite Denial](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

An analysis detailed a camera permission bypass vulnerability, tracked as CVE-2026-86990, where selecting &\#x27;Don&\#x27;t Allow&\#x27; failed to prevent applications from accessing the camera on iOS. Apple patched this vulnerability on October 26, 2026, across iOS and iPadOS versions 27.2, 26.7.2, and 18.7.11, as well as macOS 27.2 and 26.7.2, and visionOS 27.2.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** Operating systems use permission prompts to ask users for explicit consent before allowing third-party applications to access sensitive hardware resources like cameras and microphones. When these prompt boundaries fail, applications can capture media without the user&\#x27;s knowledge or explicit authorization.

**「Impact」** Users running vulnerable operating system versions prior to the October 2026 patches remain exposed to unauthorized camera access by applications even after explicitly denying permission prompts.

**「Community Discussion」** Commenters discussed historical and architectural quirks regarding Apple&\#x27;s camera indicator lights and permissions, with one former engineer noting that camera indicators were historically controlled by the utilizing process itself rather than hard-wired guarantees. Other users shared anecdotes about unexpected application behaviors related to location and permission prompts.

**Tags**: `#iOS`, `#Security`, `#Vulnerability`, `#Privacy`

---

<a id="item-tech-news-5"></a>
### [Google Introduces Gemini Titanium Frontier Model for Cyber Defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google announced Gemini Titanium, a frontier AI model optimized for cyber defense applications. The model is currently deployed within select internal teams and is undergoing testing with partners such as Wiz, Mandiant, and Google&\#x27;s security operations team through the new Fairwind Beacon tier of the Fairwind Program. Google reported that five groups of security researchers used the model to discover and report over 100 zero-day vulnerabilities within a 48-hour period.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Frontier AI models are increasingly being adapted for cybersecurity workflows, raising complex challenges around how providers manage dual-use capabilities that could potentially assist with both defense and exploitation.

**「Impact」** Organizations and developers without access to the heavily gated Fairwind Beacon tier may struggle to utilize these specialized defense capabilities for their own in-house applications.

**「Community Discussion」** Commenters questioned the strict vetting processes and gated access models, arguing that security-focused AI tools should be more widely available to smaller teams and independent developers rather than restricted to large enterprises and select partners.

**Tags**: `#artificial intelligence`, `#cybersecurity`, `#machine learning`, `#industry news`, `#google`

---

<a id="item-tech-news-6"></a>
### [Four US States Sue Major AI Companies Over Frontier Model Safety](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire filed a lawsuit in the US District Court for the District of Rhode Island against major US and Chinese artificial intelligence companies. The defendants include Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu. The plaintiffs are seeking mandatory independent safety oversight, liability for model-induced harms, whistleblower protections, and a preliminary injunction that would halt American companies from training or releasing frontier models until they prove their systems are safe.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** State attorneys general have increasingly turned to consumer protection and public nuisance statutes to address emerging technology risks. This lawsuit represents an escalation from voluntary industry safety commitments to legally binding judicial oversight.

**「Impact」** If the preliminary injunction is granted, affected US companies could face a temporary halt on the training and deployment of new frontier AI models until court-mandated safety standards are satisfied.

**Tags**: `#artificial intelligence`, `#regulation`, `#legal`, `#safety`

---

<a id="item-tech-news-7"></a>
### [Oracle Patches 24-Year-Old Critical XML DB Vulnerability CVE-2026-127507](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle patched a critical 24-year-old vulnerability, designated CVE-2026-127507 and dubbed Oracle24Shell, with a CVSS score of 9.8. The integer underflow flaw in the Oracle XML DB component allows unauthenticated remote attackers to execute system commands over the network without leaving standard login audit records. It affects versions 19.3 through 19.32, 21.3 through 21.24, and 23.4.0 through 23.26.3, including Free editions, requiring administrators to upgrade to versions 19.33, 23.26.4, or apply the December patch for 21c.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is a built-in feature of Oracle Database that provides storage and querying capabilities for XML data, which historically included integrated HTTP protocol server functionality for database access.

**「Impact」** Organizations running unsupported older Oracle Database versions face permanent exposure to remote command execution because official patches will not be released for those releases. Administrators using supported versions should immediately apply the December 2026 critical patches and restrict network access to the default 1521 database listener port.

**Tags**: `#security`, `#database`, `#oracle`, `#vulnerability`, `#cve`

---

<a id="item-tech-news-8"></a>
### [Redis Confirms Security Incident Exfiltrating Backups from 26 Customer Databases](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis officially confirmed a security incident affecting its development systems that resulted in the exfiltration of 8.4 MB of backups taken from 26 customer databases. The incident disclosure details the scope of the breach without affecting the core open-source project or broader infrastructure directly beyond the identified development systems.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis provides in-memory data store software and managed database services widely used across the software industry for caching, messaging, and primary data storage.

**「Community Discussion」** Commenters praised Redis for the transparency of their incident disclosure. Discussion also centered on whether access tokens should enforce stricter volume limits rather than just read and write permissions to mitigate the impact of data exfiltration.

**Tags**: `#redis`, `#security`, `#data-breach`, `#databases`, `#incident-response`

---

<a id="item-tech-news-9"></a>
### [Xiaomi RF Team Accepted into IEDM 2026 for 6G Low-Voltage GaN PA Technology](https://card.weibo.com/article/m/show/id/2309405376796341698849) ⭐️ 7.0/10

Xiaomi&\#x27;s mobile phone RF team, in partnership with Suzhou Xunano and the Hong Kong University of Science and Technology, has had its research accepted into the 72nd IEEE International Electron Devices Meeting \(IEDM 2026\). The accepted paper details a broadband low-voltage gallium nitride \(GaN\) RF power amplifier chip covering the U6G candidate frequency band of 6.425 to 7.125 GHz. Operating at a 10V power supply under continuous-wave testing, the chip achieves a 57% power-added efficiency and 39 dBm of saturated output power, addressing the high-voltage compatibility hurdles of traditional GaN in mobile devices.

telegram · zaihuapd · Dec 16, 13:37

**「Background」** Gallium nitride \(GaN\) is widely used in radio frequency power amplifiers for its high power density and efficiency, but traditionally requires high operating voltages that make it difficult to integrate directly into standard smartphone power architectures. IEDM is a premier annual forum for reporting technological breakthroughs in semiconductor and electronic devices.

**「Impact」** This research provides a concrete pathway toward adapting high-efficiency GaN technology for future 5G-A and 6G mobile terminals by lowering operating voltage requirements to levels compatible with smartphone power delivery.

**Tags**: `#Hardware`, `#Telecommunications`, `#Semiconductors`, `#Research`, `#6G`

---

<a id="item-tech-news-10"></a>
### [Apple and Micron Reach $8.5 Billion Deal for US LPDDR5X Memory Production](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

Apple and Micron have announced an $8.5 billion agreement for Micron to manufacture LPDDR5X memory in the United States starting in 2028. The components will be produced at Micron&\#x27;s Manassas facility in Virginia using its 1-alpha process to support Apple&\#x27;s future custom 5G cellular modems. Micron will invest an additional $1 billion to expand the plant, bringing its total investment in the facility to over $3.5 billion and supporting more than 3,100 jobs through the next decade.

telegram · zaihuapd · Dec 16, 15:15

**「Background」** Tech companies have increasingly sought domestic semiconductor manufacturing partnerships and supply chain localization to comply with regional incentives and secure components for custom hardware designs. LPDDR5X memory provides high-speed, low-power data transfer suited for mobile and wireless communication processors.

**「Impact」** Apple&\#x27;s reliance on custom 5G modems will be backed by a dedicated domestic supply of specialized LPDDR5X memory once production begins in 2028.

**Tags**: `#Apple`, `#Micron`, `#Hardware`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-11"></a>
### [Global Shadow Library Anna&\#x27;s Archive Shuts Down Following Enforcement Action](https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/) ⭐️ 7.0/10

On December 16, 2026, global shadow library Anna&\#x27;s Archive announced its shutdown after an apparent enforcement action caused the operations team to lose access to their servers, with the project facing a potential permanent termination. Although the platform had previously faced multiple lawsuits regarding copyright infringement, it remains uncertain whether the original platform will ever resume operations despite most of its collection data being backed up.

telegram · zaihuapd · Dec 17, 02:02

**「Background」** Anna&\#x27;s Archive launched as a prominent open-access meta-search engine and digital repository that aggregated data from various shadow libraries and bibliographic databases, drawing intense copyright scrutiny and legal challenges from publishers worldwide.

**「Impact」** Researchers, students, and readers who relied on the platform for accessing academic papers and out-of-print books will lose access to a major centralized repository, while mirror networks and decentralized archival projects may see increased reliance or scrutiny.

**Tags**: `#copyright`, `#open access`, `#digital libraries`, `#torrentfreak`, `#industry news`

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Liang Rubo: Doubao Work DAU Exceeds 12 Million, Combined ARR Exceeds 6.5 Billion RMB](https://36kr.com/newsflashes/4114327120054018) ⭐️ 7.0/10

At the 2026 Volcengine FORCE Engine Conference, ByteDance CEO Liang Rubo announced that four months after launch, Doubao Work&\#x27;s daily active users \(DAU\) have surpassed 12 million. Additionally, the annual recurring revenue \(ARR\) for corporate customers of Doubao Work and Feishu has exceeded 6.5 billion RMB.

telegram · zaihuapd · Dec 16, 10:47

**「Why Now」** This disclosure provides concrete quantitative milestones regarding the commercialization and user scale of Doubao Work and Feishu within a specific timeframe, offering clear data points for tracking domestic enterprise AI adoption.

**「Content Angle」** Content angle: Analyze the reported user scale and annual recurring revenue figures to examine the current commercialization pace and enterprise adoption of AI workplace tools in the domestic market.

**Tags**: `#字节跳动`, `#豆包`, `#飞书`, `#AI商业化`, `#大模型`

---

