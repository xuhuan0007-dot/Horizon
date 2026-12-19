# Horizon Daily - 2026-12-19

> From 44 items, 11 important content pieces were selected

---

**Technology News**
1. [Chonk.cpp Achieves 107.9 Tokens/Second on RTX 3090 with Mistral 5 Nano](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI Introduces GPT-Live-1.2 with Full-Duplex Video Capabilities](#item-tech-news-2) ⭐️ 8.0/10
3. [Maintainer Burnout and Sustainability Concerns Raised for Libjpeg-Turbo](#item-tech-news-3) ⭐️ 8.0/10
4. [Meta Releases Muse Glimmer 1.5 30B Open-Weights Model](#item-tech-news-4) ⭐️ 8.0/10
5. [Redis Confirms GitHub Breach Compromising Package Signing Key](#item-tech-news-5) ⭐️ 8.0/10
6. [Three Bugs Discovered in Anthropic&\#x27;s Rattle Parser](#item-tech-news-6) ⭐️ 7.0/10
7. [Run Gemma 4 faster on desktop with new LiteRT accelerators](#item-tech-news-7) ⭐️ 7.0/10
8. [Cockroach Labs Shifts Future Database Versions to Closed Source](#item-tech-news-8) ⭐️ 7.0/10
9. [British Tax Agency Suffers Hack Compromising Data of 8.5 Million People Without Notification](#item-tech-news-9) ⭐️ 7.0/10
10. [Government Investigation Traces Stelato V800 Brake Failure to Design Flaw, Prompting JAC Recall](#item-tech-news-10) ⭐️ 7.0/10

**AI Creator Radar**
1. [DeepSeek Open Security Model API](#item-ai-creator-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chonk.cpp Achieves 107.9 Tokens/Second on RTX 3090 with Mistral 5 Nano](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

A developer has released chonk.cpp, an open-source project achieving 107.9 tokens per second for a 95B parameter model on a single NVIDIA RTX 3090 GPU. The implementation utilizes quantization options like Q8\_0 and Q6\_K alongside multi-token prediction \(MTP-2\) to accelerate both prompt prefill and token generation phases.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Running large language models with tens of billions of parameters typically requires multi-GPU setups or high-end enterprise hardware due to severe VRAM and memory bandwidth bottlenecks on consumer cards.

**「Impact」** Developers and enthusiasts with consumer-grade 24GB VRAM hardware can now run much larger 95B models locally at high generation speeds, lowering the barrier for local experimentation with massive open-weights architectures.

**「Community Discussion」** Commenters verified running the project on alternative hardware, such as an RTX 4090 achieving around 70 tokens per second, while discussing the viability of fitting 95B models within limited VRAM budgets using system RAM offloading and quantization.

**Tags**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#open source`, `#computer systems`

---

<a id="item-tech-news-2"></a>
### [OpenAI Introduces GPT-Live-1.2 with Full-Duplex Video Capabilities](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI has introduced GPT-Live-1.2, featuring full-duplex video capabilities designed to support real-time multimodal interaction. The release has drawn attention from developers exploring live video stream integrations for interactive applications and gaming companions.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** Earlier real-time voice architectures handled conversational audio streams concurrently, allowing models to listen, speak, and interrupt natively without waiting for a user to finish speaking.

**「Community Discussion」** Commenters discussed practical applications like connecting the model to gaming setups via video streams, while others debated product strategy clarity, perceived performance regressions in conversational models, and how safety guardrails handle intimate visual content.

<details><summary>References</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661">Introducing GPT‑Live‑1.2 with full-duplex video</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#multimodal models`, `#machine learning`, `#real-time systems`

---

<a id="item-tech-news-3"></a>
### [Maintainer Burnout and Sustainability Concerns Raised for Libjpeg-Turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

A GitHub discussion regarding the future of libjpeg-turbo highlights mounting maintainer burnout and the difficulties of securing financial support or corporate backing for the foundational image compression library. The maintainer emphasizes that after 17 years of work, beneficiary companies have not adequately valued or funded the project&\#x27;s maintenance. Commenters discuss potential shifts in open-source sustainability models, including restrictive contribution policies, paid testing suites, and the viability of letting projects fork.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** Libjpeg-turbo is a widely used JPEG image codec library that accelerates baseline JPEG compression and decompression using SIMD instructions, serving as a critical dependency across operating systems, web browsers, and graphics software.

**「Community Discussion」** Commenters observed that traditional open-source maintenance models are failing critical infrastructure projects because multi-billion dollar companies rely on unpaid labor without proportional support. Participants debated alternative sustainability strategies, such as closing public pull requests, gating test suites behind paid models, or allowing overburdened maintainers to let projects fork.

**Tags**: `#open source`, `#software maintenance`, `#infrastructure`, `#community`

---

<a id="item-tech-news-4"></a>
### [Meta Releases Muse Glimmer 1.5 30B Open-Weights Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta has released Muse Glimmer 1.5 in a 30B dense open-weights configuration, featuring upgraded coding, reasoning, and vision capabilities compared to the previous version. The model is available on Hugging Face for developers and researchers. Early evaluations note improved performance on complex coding and screen-to-code tasks, though users observe that generation speeds remain slow on consumer hardware.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** The release builds upon the original Muse Glimmer architecture, which established Meta&\#x27;s presence in specialized open-weights multimodal models. Subsequent iterations focus on refining dense parameter scaling to enhance cross-modal understanding and programming logic.

**「Community Discussion」** Commenters reported that Muse Glimmer 1.5 30B excels at handling tricky edge cases in programming prompts compared to competing models, though some noted it runs relatively slowly on hardware like the Apple M1 Max. Others tested its image-to-HTML capabilities, describing them as a substantial improvement over version 1.0 while still exhibiting minor structural limitations.

**Tags**: `#artificial intelligence`, `#machine learning`, `#open source`, `#large language models`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Redis Confirms GitHub Breach Compromising Package Signing Key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed a security breach on GitHub involving hijacked accounts that compromised a package signing key and impacted build scripts. The incident underscores ongoing supply chain vulnerabilities tied to CI/CD pipelines and repository access controls.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Redis confirmed that an attacker compromised two engineers&\#x27; GitHub accounts to target secrets and a Linux package signing key across nine repositories.

**「Impact」** Users experienced unexpected build script failures and had to update public keys to accommodate the changes stemming from the compromised signing infrastructure.

**「Community Discussion」** Commenters noted that CI/CD secrets remain a frequent attack vector, with one user reporting unexpected build script failures tied to public key URL changes. Participants debated whether corporate accounts need stricter multi-factor security practices for sensitive write and deployment actions.

<details><summary>References</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#github`, `#redis`, `#ci-cd`

---

<a id="item-tech-news-6"></a>
### [Three Bugs Discovered in Anthropic&\#x27;s Rattle Parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

An analysis of Anthropic&\#x27;s Rattle parser identified three bugs, illustrating the practical complexities of software verification. Commenters noted that the project&\#x27;s documentation explicitly acknowledges that the frontend and parser are unverified and trusted rather than formally proven.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Formal software verification involves using mathematical proofs to demonstrate that a program satisfies a formal specification. While this approach can guarantee that code adheres to its specification, it remains vulnerable to errors if the specification itself is incomplete or flawed.

**「Community Discussion」** Commenters discussed how specifying correctness for software is vastly more complex than for mathematics, often requiring thousands of lines with subjective edge cases. Several participants pointed out that generating specifications from prompts or code resembles redundancy checking rather than absolute verification, since the underlying intent may not be accurately formalized.

**Tags**: `#formal verification`, `#parsers`, `#software engineering`, `#security`, `#compilers`

---

<a id="item-tech-news-7"></a>
### [Run Gemma 4 faster on desktop with new LiteRT accelerators](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google&\#x27;s new LiteRT accelerators enable faster and more energy-efficient execution of Gemma models on desktop hardware. The update specifically targets local execution capabilities on consumer devices, improving performance metrics like execution speed and power efficiency.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** LiteRT is Google&\#x27;s framework for on-device machine learning inference, designed to optimize and run AI models efficiently across mobile, desktop, and edge hardware.

**「Impact」** Developers and desktop users can run local Gemma models with significantly lower energy consumption and faster processing times on supported local hardware.

**「Community Discussion」** Commenters noted impressive energy savings and prefill performance when running portable Gemma models on the Apple Neural Engine compared to GPU execution, while others expressed eagerness for future model iterations.

**Tags**: `#artificial intelligence`, `#machine learning`, `#hardware`, `#edge computing`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [Cockroach Labs Shifts Future Database Versions to Closed Source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs has announced a change to its licensing model, moving future versions of CockroachDB away from a source-available approach to a closed-source model. The database previously operated under source-available licenses starting in 2019, culminating in version 23.1.28 as its final Business Source release before transitioning to a completely closed-source distribution strategy.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB was originally released as an open-source project inspired by Google Spanner and later shifted its licensing model in 2019 to adopt a restrictive Business Source License to limit cloud providers.

**「Impact」** Organizations relying on source-available access, self-hosting flexibility, or maintaining independent forks of CockroachDB will lose access to source code for newer releases, forcing them to either pin older versions or negotiate enterprise terms.

**「Community Discussion」** Commenters noted that major engineering organizations like Cloudflare already maintain internal or public forks of the database to support core infrastructure. Others debated whether closing source code provides meaningful security benefits in an era where AI tools can assist with reverse engineering compiled binaries.

<details><summary>References</summary>
<ul>
<li><a href="https://medium.com/accel-insights/open-adoption-software-interviews-cockroach-labs-b2945fe3887a">Open Adoption Software Interviews: Cockroach Labs | Medium</a></li>
<li><a href="https://www.opensourceforu.com/2019/06/cockroach-labs-changes-its-licensing-strategy-adopts-permissive-version-of-business-source-license/">Cockroach Labs Adopts Permissive Version of Business Source ...</a></li>

</ul>
</details>

**Tags**: `#databases`, `#open source`, `#licensing`, `#cockroachdb`

---

<a id="item-tech-news-9"></a>
### [British Tax Agency Suffers Hack Compromising Data of 8.5 Million People Without Notification](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A report revealed that the British tax agency was hacked, compromising the data of 8.5 million people without notifying the affected victims. The breach involved sensitive details such as callers&\#x27; names, addresses, and the dates and times they contacted the agency.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** His Majesty’s Revenue and Customs \(HMRC\) is the United Kingdom&\#x27;s tax, payments, and customs authority responsible for collecting taxes that fund public services.

**「Community Discussion」** Commenters argued that the leaked metadata poses significant security risks by enabling targeted scams and impersonation attacks. Users also criticized the decision to withhold disclosure to avoid victim distress, viewing the rationale as patronizing and naive.

<details><summary>References</summary>
<ul>
<li><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">British tax agency was hacked and never told 8 . 5 million people ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#privacy`, `#government technology`, `#infosec`

---

<a id="item-tech-news-10"></a>
### [Government Investigation Traces Stelato V800 Brake Failure to Design Flaw, Prompting JAC Recall](https://mp.weixin.qq.com/s/L7lIVlNex5k5okmwGEs-8A) ⭐️ 7.0/10

A joint investigation by the Ministry of Industry and Information Technology, the Office of the Central Cyberspace Affairs Commission, and the State Administration for Market Regulation revealed that the &\#x27;Stelato V800 incident&\#x27; was caused by structural strength design flaws in the vehicle&\#x27;s brake pedal. In response to the findings, JAC Motors announced it has redesigned and tested the brake pedal assembly bracket, formulated a recall plan for affected models including the Stelato V800, and stated it will execute the recall according to legal requirements.

telegram · zaihuapd · Dec 19, 01:10

**「Background」** Vehicle recalls coordinated or mandated by regulatory agencies follow investigations into safety incidents to ensure defective automotive hardware is repaired or replaced by manufacturers.

**「Impact」** Owners of the affected Stelato V800 models will be subject to a manufacturer recall and should coordinate with JAC Motors to have their brake pedal assemblies serviced or replaced.

**Tags**: `#Automotive`, `#Hardware Safety`, `#Regulatory`, `#Recall`

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [DeepSeek Open Security Model API](https://telegram.me/zaihuapd/45870) ⭐️ 8.0/10

DeepSeek has opened API applications for its deepseek-flash-security model with strict entry barriers. Enterprises are required to have a paid-in registered capital of no less than 10 million RMB and pay a 10,000 RMB security deposit upon approval. The pricing matches deepseek-flash, with a total concurrency limit of 5,000 per account, and the model&\#x27;s chain of thought is encrypted.

telegram · zaihuapd · Dec 18, 17:24

**「Why Now」** This development details the specific compliance and financial prerequisites set by DeepSeek for accessing its security model API, clarifying the current barrier to entry for enterprise users.

**「Content Angle」** Angle: Analyze the threshold requirements set by DeepSeek for its security model API and what stricter compliance and financial conditions mean for enterprise-level AI deployment.

**Tags**: `#DeepSeek`, `#API`, `#大模型安全`, `#企业应用`

---

