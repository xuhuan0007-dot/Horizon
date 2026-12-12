# Horizon Daily - 2026-12-12

> From 35 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI Launches GPT-6.3 Astra with Native Multimodality and Persistent Reasoning](#item-tech-news-1) ⭐️ 9.0/10
2. [Jank programming language renamed to ClojureNative with official backing](#item-tech-news-2) ⭐️ 8.0/10
3. [Notes on the TRACE Act and Open-Weight AI Regulation](#item-tech-news-3) ⭐️ 8.0/10
4. [Cryptography Researchers Urge Anthropic and OpenAI to Allow Model Access for Security Research](#item-tech-news-4) ⭐️ 8.0/10
5. [Scaling Evolution Strategies for Fine-Tuning Large Language Models](#item-tech-news-5) ⭐️ 8.0/10
6. [Exploring Dafny for Formal Verification and Practical Usability](#item-tech-news-6) ⭐️ 7.0/10
7. [Huawei Projects 2026 Revenue Over 1 Trillion RMB with Ascend Shipments Exceeding One Million](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Launches GPT-6.3 Astra with Native Multimodality and Persistent Reasoning](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI introduced GPT-6.3 Astra, featuring direct audio token processing, tool-based video understanding, and an experimental persistent reasoning mode that allows tasks to run for up to 24 hours. For ChatGPT Plus, Pro, and Business subscribers, usage limits are increased by 3x compared to GPT-6.2 Astra. In the API, standard and fast mode serving speeds are boosted by 25%. On Terminal-Bench 4.1, GPT-6.3 Astra outscores Gemini 4 Neon and Claude Fable 5.2 at a fraction of Fable&\#x27;s output token cost.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** OpenAI&\#x27;s previous major iterations included GPT-6.2 Astra, which served as the baseline for the company&\#x27;s recent frontier model capabilities before this expanded multimodal release.

**「Impact」** Developers utilizing the Responses API can now transmit raw audio directly and configure client-side video inspection tools, while API users benefit from a 25% increase in execution speed across standard and fast modes.

**「Community Discussion」** Users highlighted substantial improvements in writing clarity, intent understanding, and reduced model laziness, while noting that the new direct audio token processing captures vocal tone and background sounds missed by text transcripts.

**Tags**: `#artificial intelligence`, `#machine learning`, `#language models`, `#software engineering`, `#multimodal AI`

---

<a id="item-tech-news-2"></a>
### [Jank programming language renamed to ClojureNative with official backing](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 8.0/10

The jank programming language is officially being renamed to ClojureNative following an endorsement and offer from Clojure creator Rich Hickey at Clojure Conj 2026. The project transitions into an officially recognized native dialect of Clojure under its new name.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** Jank was developed as an experimental native dialect of Clojure designed to interoperate with C++ and provide native compilation capabilities.

**「Community Discussion」** Commenters expressed bittersweet feelings about losing the original jank name, but generally celebrated the project&\#x27;s official recognition under the Clojure umbrella. Some participants also debated technical aspects of its C++ ABI integration and memory model.

**Tags**: `#Clojure`, `#ClojureNative`, `#Programming Languages`, `#Compilers`, `#Open Source`

---

<a id="item-tech-news-3"></a>
### [Notes on the TRACE Act and Open-Weight AI Regulation](https://neilmacintyre.com/posts/trace-act/) ⭐️ 8.0/10

An analysis of the TRACE Act examines its regulatory implications and industry concerns regarding open-weight artificial intelligence models. Commenters debate whether the legislation creates legal moats for model hosts or effectively restricts access for budget-constrained developers and users.

hackernews · neil\_macintyre · Dec 12, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50862859)

**「Legislative Background」** Introduced in December 2026 by U.S. Representatives Josh Gottheimer and John Moolenaar, the bipartisan TRACE Act targets open-weight artificial intelligence models and dual-use hacking tools by proposing mandatory know-your-customer identity checks for users downloading them.

**「Community Discussion」** Commenters discussed whether the bill establishes legal moats that benefit established model hosts or effectively suppresses open-source AI development. Participants also noted that the record retention and reporting requirements could complicate compliance for platforms and restrict affordable access for developers.

<details><summary>References</summary>
<ul>
<li><a href="https://news.codegotech.com/trace-act-kyc-open-weight-ai-hacking-tools/">The TRACE Act Wants KYC Rules for Open-Weight AI and Hacking ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html?fr=sycsrp_catchall">TRACE Act Would Put KYC on Open-Weight AI Downloads - Yahoo</a></li>
<li><a href="https://www.mindstudio.ai/blog/trace-act-open-weight-model-kyc">The TRACE Act Explained: Would It Require ID to Download AI ...</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#open source`, `#regulation`, `#policy`, `#machine learning`

---

<a id="item-tech-news-4"></a>
### [Cryptography Researchers Urge Anthropic and OpenAI to Allow Model Access for Security Research](https://cryptography-letter.ai/) ⭐️ 8.0/10

On December 11, 2026, a group of cryptography researchers published a joint statement urging Anthropic and OpenAI to modify their policies and grant researchers access to frontier AI models for cryptographic vulnerability analysis. The companies previously restricted model access for such research, citing concerns that AI exposes weaknesses in standard cryptographic algorithms. The researchers argue that restricting defensive access disadvantages defenders, as attackers can leverage alternative models to discover the same vulnerabilities.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** Frontier AI lab safety and deployment policies often restrict or prohibit the use of powerful models for cyberattack automation and vulnerability discovery to prevent malicious exploitation. This cautious approach has created friction with security and cryptography researchers who require access to these same capabilities to audit and strengthen defensive systems.

**「Impact」** If Anthropic and OpenAI alter their policies in response to the petition, accredited cryptography researchers could gain controlled avenues to evaluate frontier models for cryptographic weaknesses, potentially improving the security posture of standard algorithms against emerging AI-driven threats.

**「Community Discussion」** Commenters drew historical parallels to the 1990s Crypto Wars regarding government and institutional efforts to restrict academic access to cryptographic techniques. Some participants debated whether the signatories&\#x27; arguments justified special access, while others noted that broader geopolitical and regulatory pressures, such as potential oversight by intelligence agencies, heavily influence how AI labs govern cryptography-related research.

**Tags**: `#cryptography`, `#artificial intelligence`, `#security`, `#policy`, `#research`

---

<a id="item-tech-news-5"></a>
### [Scaling Evolution Strategies for Fine-Tuning Large Language Models](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

A recent research paper investigates scaling evolution strategies as an alternative to reinforcement learning and standard backpropagation for fine-tuning large language models. The approach aims to address traditional gradient computation bottlenecks by leveraging parallelized perturbation and hill-climbing techniques. Published under arXiv:2509.24372, the work explores how derivative-free optimization can be applied effectively at the scale of modern language models.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Standard fine-tuning of large language models relies heavily on backpropagation and gradient-based reinforcement learning, which require significant memory overhead to store optimizer states and strict interconnect bandwidth for distributed gradient synchronization.

**「Impact」** If proven practical at scale, evolution strategies could reduce VRAM requirements during fine-tuning to levels needed for inference and lower data center interconnect demands by eliminating non-local gradient transfers.

**「Community Discussion」** Commenters noted that while evolution strategies avoid heavy optimizer states and heavy interconnect requirements, the paper omits specific hardware training requirements and the minimum number of parallel perturbations needed for effective scaling.

**Tags**: `#artificial intelligence`, `#machine learning`, `#llm`, `#reinforcement learning`, `#optimization`

---

<a id="item-tech-news-6"></a>
### [Exploring Dafny for Formal Verification and Practical Usability](https://gavinray97.github.io/blog/lean-is-cool-but-have-you-heard-of-dafny) ⭐️ 7.0/10

An exploration of the Dafny programming language highlights its focus on formal verification and compares its usability to alternative tools like Lean and Verus. Community discussion notes that Dafny offers an approachable syntax and interactive VS Code tooling with counterexample generation, but also points out challenges such as validation timeouts during patch upgrades and unpredictable SMT solver behavior compared to proof assistants like Rocq.

hackernews · gavinray · Dec 11, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50856392)

**「Background」** Dafny is a verification-aware programming language designed to write correct code through built-in specification features like preconditions and postconditions, automatically discharging proofs using underlying SMT solvers.

**「Community Discussion」** Commenters praise Dafny for its familiar syntax, counterexample generation, and practical utility in areas like driver code, while noting alternatives like Verus for Rust and new pre- and post-condition features in Lean. However, users also caution that verification tasks can become tedious and suffer from brittleness where minor updates cause SMT solvers to time out.

**Tags**: `#formal methods`, `#dafny`, `#software engineering`, `#programming languages`, `#verification`

---

<a id="item-tech-news-7"></a>
### [Huawei Projects 2026 Revenue Over 1 Trillion RMB with Ascend Shipments Exceeding One Million](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun announced at the 2026 global core supplier conference that the company&\#x27;s 2026 revenue is expected to surpass 1 trillion RMB for the first time. Xu stated that Ascend AI chip shipments have already exceeded one million units, outperforming initial annual projections. He further projected that Ascend shipments could grow tenfold over the next five years, with chip generations updating nearly annually and doubling computing performance with each iteration.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Huawei&\#x27;s Ascend series represents its domestic line of artificial intelligence processors and hardware designed to support large-scale model training and inference workloads amid ongoing international export restrictions.

**「Impact」** Surpassing one million shipped Ascend units and signaling a rapid annual upgrade cadence indicates that Huawei&\#x27;s domestic AI hardware ecosystem is scaling up production capacity to meet growing enterprise demand.

**Tags**: `#huawei`, `#hardware`, `#artificial intelligence`, `#industry news`

---

