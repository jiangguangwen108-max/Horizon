---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 38 items, 5 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 Adds FP8/NVFP4 KV Cache and New Models](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports root-level backdoor in Debian anacron versions 2.3-46 to 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 released amid anonymity and install concerns](#item-tech-news-3) ⭐️ 7.0/10
4. [2022&\#x27;s The Grug Brained Developer Resurfaces on Hacker News](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约30万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 Adds FP8/NVFP4 KV Cache and New Models](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 is available with 1,055 commits from 427 contributors, including 107 new contributors, adding model, multimodal, attention, and backend support across NVIDIA CUDA, AMD ROCm 10.1, and Intel XPU. The release adds native FP8-KV attention on Hopper SM90 via FlashAttention 4, NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, and the \`--attention-backend CAKE\` option, alongside new models such as Qwen4 MoE and Molmo3. It also expands the Rust frontend with Anthropic \`/v1/messages\` and \`/v1/messages/render\`, \`/v1/responses/render\`, and beam search. CUDA 13.2 wheels and container images are provided, with the default image on Python 3.14, while ROCm builds use ROCm 10.1 and XPU requires a separate wheel index.

github · khluu · Dec 25, 10:21

**「About vLLM support」** vLLM is an open-source large-language-model inference and serving framework whose releases track support by hardware target—NVIDIA CUDA, AMD ROCm, Intel XPU, and CPU. Engine features such as attention backends, KV-cache precisions, and speculative-decoding paths are delivered per backend and model, so a single release can include many architecture-specific changes.

**「Impact」** Teams deploying vLLM should verify backend-specific artifacts before upgrading: CUDA builds default to CUDA 13.2 and Python 3.14, ROCm builds use the ROCm 10.1 image or wheel index, and XPU users need the separate vLLM and PyTorch XPU indices. The release also drops the \`oss-harmony\` package in favor of a native gpt-oss Harmony renderer and unified parser, so deployments using that parser may need configuration updates.

**Tags**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#speculative decoding`

---

<a id="item-tech-news-2"></a>
### [Google reports root-level backdoor in Debian anacron versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53, allowing an attacker to execute a 4 KB payload as root. The team says the backdoor has reportedly been present since December 2025, hidden within a bug-fix code change; the payload&\#x27;s contents are unknown and are presumed to load further code. Google says it verified the backdoor locally and notified Debian on December 23.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a Linux utility that runs scheduled tasks missed while a computer was switched off, which is why tampering with the package can matter for systems that rely on it for periodic jobs. Reports say the malicious change was introduced in December 2025 and shipped in versions 2.3-46 through 2.3-53; Google&\#x27;s disclosure says the hidden code can execute a specific 4 KB payload as root.

**「Patch and audit affected hosts」** Administrators running affected anacron builds should patch and audit their hosts: the backdoor executes only a specific 4 KB payload matching a SHA-256 hash, but a successful trigger runs it as root and keeps the backdoor&\#x27;s job out of anacron&\#x27;s logs. Ubuntu says CVE-2026-159651 is fixed in anacron 2.3-50ubuntu1.1 for 26.10 \(Stonking\), so users of that release should update to the corrected build; Debian users need to apply the corresponding Debian fix.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss- security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#Debian`, `#backdoor`, `#root-privilege`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 released amid anonymity and install concerns](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been published as a new release of the long-running decentralized, privacy-oriented peer-to-peer project. Commenters say the current codebase is not the original Java Freenet but a Rust rewrite descended from it, with the older project renamed Hyphanet and a project called Locutus having adopted the Freenet name. The supplied announcement carries no technical specifics, so the discussion centered instead on whether the platform delivers strong anonymity and on its WebAssembly-based application model, which one commenter said relies on host-specific ABIs.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The Freenet name now belongs to the project formerly called Locutus, a Rust rewrite begun in 2019; the original Freenet, started in 1999, was renamed Hyphanet in 2023 so that Ian Clarke’s nonprofit could focus resources on the newer architecture. That architecture centers on WebAssembly contracts that define an application’s public state and merge semantics, enabling peer-to-peer applications to synchronize replicas without global consensus.

**「Impact」** One commenter reported difficulty halting node participation: \`freenet service uninstall\` left the service running, closing the macOS app did not stop it, and full cleanup required manually removing root-owned symlinks. That account is a single user experience, but it points to a concrete concern for people deciding whether to install a node on a personal machine.

**「Community Discussion」** A commenter argued that without strong anonymity Freenet has little advantage over the existing internet, which they described as already largely decentralized with some caveats, adding that anonymity enables both harmful content and free speech. Others praised the WebAssembly foundation but criticized platforms that each define their own Wasm ABI—citing Shopify&\#x27;s NaN boxing, Extism, and Cloudflare&\#x27;s JavaScript ties—as an obstacle to toolchains supporting hosts automatically; another asked for a plain-language explanation of the white paper.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://www.hyphanet.org/freenet-renamed-to-hyphanet.html">Freenet renamed to Hyphanet</a></li>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**Tags**: `#Freenet`, `#decentralized networks`, `#peer-to-peer`, `#privacy`, `#open source`

---

<a id="item-tech-news-4"></a>
### [2022&\#x27;s The Grug Brained Developer Resurfaces on Hacker News](https://grugbrain.dev/) ⭐️ 7.0/10

The 2022 essay The Grug Brained Developer resurfaced on Hacker News on December 25, drawing 585 points and 192 comments. It is not a new release: the piece offers blunt heuristics for keeping software simple, including the maxim that complexity is &quot;very, very bad&quot; and the &quot;expression complexity&quot; principle. The renewed discussion focused on applying those rules to maintainable code and on whether the essay&\#x27;s anti-complexity framing overlooks the need for abstraction.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The Grug Brained Developer is a 2022 essay that presents itself as “a layman’s guide to thinking like the self-aware smol brained” developer, using a caveman-like “grug” persona to discuss programming judgment. Its central heuristic is that complexity is “very, very bad,” and the piece is organized around practical warnings about where complexity enters software and how to avoid it.

**「Community Discussion」** Commenters endorsed the essay&\#x27;s core rules: one said they live by &quot;complexity very, very bad&quot; and the expression-complexity principle, while another called it essential reading for junior programmers. A dissenting commenter argued that many spaghetti codebases come from too little abstraction and architecture, not too much.

<details><summary>References</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>

</ul>
</details>

**Tags**: `#software complexity`, `#software engineering`, `#code maintainability`, `#programming culture`, `#Hacker News discussion`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约30万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅12月25日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约30万人的姓名、住址等信息可能外泄，其中涉及约9000人的个人编号和约1.1万人的账户号码。该厅于12月19日检测到异常并当天停用了相关服务，目前尚未确认出现二次损害。数字厅的目标是争取在2027年1月尽早恢复服务，并称上述数字可能随调查进展而变化。

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Mynaportal is Japan&\#x27;s official online portal for personal administrative services, authenticated with My Number personal identification cards and used to file taxes and other official paperwork. The Digital Agency operates the portal and its related corporate registration services.

**「影响」** 相关服务自12月19日起已暂停，使用 Mynaportal 提交电子申请或办理法人设立一站式服务的用户，在恢复前无法使用这些功能；数字厅表示争取在2027年1月尽早恢复，且外泄人数为初步估算，可能随调查调整。

<details><summary>References</summary>
<ul>
<li><a href="https://www.japantimes.co.jp/news/2026/12/25/japan/society/mynumber-cyberattack-personal-info/">My Number data from 300 , 000 accounts possibly... - The Japan Times</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/25/japan-says-data-of-300-000-people-exposed-after-cyberattack">Japan says data of 300 , 000 people exposed after cyberattack | FMT</a></li>

</ul>
</details>

**Tags**: `#security breach`, `#Japan`, `#digital government`, `#personal data privacy`, `#incident response`

---