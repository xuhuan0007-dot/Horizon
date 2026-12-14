# Horizon Daily - 2026-12-14

> From 34 items, 3 important content pieces were selected

---

**Technology News**
1. [OpenAI&\#x27;s GPT-6.3 Astra Demonstrates Advanced Code-Driven Video and 3D Modeling](#item-tech-news-1) ⭐️ 8.0/10
2. [Gravity Linux Releases Support for M4 Macs With Vulkan 1.4](#item-tech-news-2) ⭐️ 7.0/10
3. [Doubao Mobile Assistant Shuts Down System-Level Agent Services](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI&\#x27;s GPT-6.3 Astra Demonstrates Advanced Code-Driven Video and 3D Modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

OpenAI&\#x27;s newly released GPT-6.3 Astra model achieves 2D and 3D animation and modeling capabilities by combining static image generation with custom-written code rather than dedicated native video diffusion models. In testing, the model used an image generation tool to create reference panels and then independently wrote, built, and executed over 1,600 lines of C++, Python, and JavaScript code—including fluid simulation and rendering engines—to produce a complete 30-second animated video with audio synthesis and a musical score. The model is generally available as of December 2026, with the demonstrated tests run on GPT-6.3 Astra Ultra via the ChatGPT iOS app.

rss · Simon Willison · Dec 13, 22:16

**「Context on OpenAI Media Generation Tools」** OpenAI previously offered a dedicated video generation model named Sora before retiring it earlier in 2026. Meanwhile, the company continues to update its static image generation capabilities, such as ChatGPT Images 2.6 released in late 2025.

**Tags**: `#artificial intelligence`, `#video generation`, `#3d modeling`, `#openai`

---

<a id="item-tech-news-2"></a>
### [Gravity Linux Releases Support for M4 Macs With Vulkan 1.4](https://gravitylinux.org/blog/m4-release/) ⭐️ 7.0/10

Gravity Linux has released support for M4 Macs, featuring Vulkan 1.4 implementation and an alternative audio processing architecture. The distribution provides an option for users seeking to run Linux hardware configurations on Apple Silicon.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Context」** Running alternative operating systems on Apple Silicon has historically required reverse-engineering proprietary hardware interfaces, notably through community efforts like Asahi Linux that build upstreamed drivers and kernel support.

**「Community Discussion」** Commenters debated Gravity&\#x27;s audio processing approach compared to Asahi Linux, with one user praising Gravity&\#x27;s inline Digital Signal Processing design over out-of-band monitors. Other participants discussed the desire for broader upstream support and the ability to run arbitrary Linux distributions on Apple hardware, while a commenter noted that these projects often rely on upstream patches from Asahi.

<details><summary>References</summary>
<ul>
<li>Gravity Linux — Linux for modern Apple Silicon Macs</li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#Vulkan`, `#Hardware`

---

<a id="item-tech-news-3"></a>
### [Doubao Mobile Assistant Shuts Down System-Level Agent Services](https://o.doubao.com/NaviX-Ultra) ⭐️ 7.0/10

The Doubao mobile assistant is shutting down its system-level agent services at 22:00 tonight for devices including the Nubia M153 and NaviX Ultra, disabling core screen-reading and simulated clicking features. The shutdown follows access restrictions from major applications such as WeChat, Taobao, and Alipay, which refused to allow the assistant to operate on behalf of users. Moving forward, the service will pivot to standard Android system interfaces where application developers selectively open features, keeping user accounts, data, and transactions within the original apps.

telegram · zaihuapd · Dec 14, 06:22

**「Background」** System-level AI assistants often rely on accessibility APIs and simulated user inputs to automate tasks across different applications on mobile operating systems. However, this approach frequently faces security, privacy, and policy barriers from individual app providers that prefer to control their own user interfaces and data flows.

**「Impact」** Affected users of the Nubia M153 and NaviX Ultra will lose deep system-level automation features and must instead rely on the standard Doubao app and voice assistant.

**Tags**: `#artificial intelligence`, `#mobile systems`, `#ai agents`, `#industry news`

---

