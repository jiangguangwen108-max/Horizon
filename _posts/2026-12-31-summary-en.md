---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 37 items, 11 important content pieces were selected

---

**Technology News**
1. [NIST Cryptographic Algorithm Transitions sets 2027 ECC cutoff](#item-tech-news-1) ⭐️ 7.0/10
2. [Ladybird ships alpha Windows build of its non-Chromium browser engine](#item-tech-news-2) ⭐️ 7.0/10
3. [Terminal Graphics Kit renders full-motion web and UI content in terminals](#item-tech-news-3) ⭐️ 7.0/10
4. [Fingerprinting Terminal Emulators With Crafted Escape Sequences](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen Releases Qwen-Image-3.5 With Multi-Turn Editing and Transparent Output](#item-tech-news-5) ⭐️ 7.0/10
6. [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Run](#item-tech-news-6) ⭐️ 7.0/10
7. [China&\#x27;s First Mandatory L2 Assistance Standard to Take Effect in 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX Allegedly Used Anthropic Models to Train Grok, Access Cut](#item-tech-news-8) ⭐️ 7.0/10
9. [Open-source nv-uefi-unlocker temporarily unlocks disabled RTX 40-series cores](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [China Regulator Issues Rules on Food-Delivery Platform Subsidies](#item-finance-news-1) ⭐️ 8.0/10
2. [China Ministries Review Automaker Payment Terms at BYD, Seres](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Cryptographic Algorithm Transitions sets 2027 ECC cutoff](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST updated its Cryptographic Algorithm Transitions guidance on Dec. 30, 2026, marking elliptic-curve algorithms below 384 bits as deprecated and setting a cutoff after Dec. 31, 2027, alongside a five-agency call to accelerate migration to post-quantum cryptography. The page is a planning roadmap for organizations making long-lived cryptographic choices, not a newly shipped algorithm or a deployed post-quantum system.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** NIST&\#x27;s October 2026 report, Transition to Post-Quantum Cryptography Standards \(NIST IR 8547\), set out its official approach and timelines for moving off quantum-vulnerable algorithms, with a companion report describing migration activities for federal agencies and a resource for organizations building quantum-readiness road maps. A December 30 joint U.S. Government statement, accompanied by updated NIST guidance, accelerates those timelines, so the transition page now reflects a faster schedule than the October framework.

**「Migration planning impact」** Organizations using elliptic-curve cryptography below 384 bits should inventory affected keys, certificates, and protocols and plan replacement before NIST&\#x27;s December 31, 2027 prohibition deadline. Systems still relying on those algorithms after that date would fall outside the updated NIST transition guidance, so compatibility work needs to be scheduled ahead of the cutoff.

**「Community discussion」** Commenters debated the timelines and what prompted them: one called deprecating RSA and P-384-or-larger elliptic-curve cryptography after Dec. 31, 2028 “a very very long timeline,” while another argued the update’s only notable change is aggressive schedules for moving fully post-quantum rather than merely to larger curves. Others speculated without evidence about a classical attack on 256-bit elliptic-curve cryptography or a concrete announcement in mid-January, and a non-specialist asked which algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547">Transition to PQC Standards | NIST IR 8547 | CSRC</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird ships alpha Windows build of its non-Chromium browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, an independent browser engine built from scratch without Chromium, has shipped an alpha build for Windows. The build is an early testing release rather than a finished Windows version, and the supplied item provides no details on supported Windows versions, CPU architectures, or feature parity.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent browser engine built from scratch by the nonprofit Ladybird Browser Initiative rather than derived from Chromium. Before this announcement, its alpha builds were available for macOS and Linux; the Windows alpha, announced on December 30, 2026, brings that same early-access channel to a third desktop platform.

**「Impact」** Windows developers interested in a non-Chromium engine to embed or test now have an alpha build to evaluate, but the alpha designation makes it an experimental option rather than a production dependency.

**「Community discussion」** Commenters highlighted Ladybird&\#x27;s potential for embedding, citing its small runtime, APIs and license, with one saying they already use it as a render backend in a terminal graphics framework. Testers reported practical trade-offs: one saw some canvas-heavy and WebAssembly workloads run slower than in Chrome on macOS and pointed to a Firefox-signed uBlock Origin XPI, while another measured 112 MB at first launch, about 1.5 GB with five or six heavy sites, and 180 MB after closing them; a third noted that a fresh launch made no immediate outbound requests.

<details><summary>References</summary>
<ul>
<li>Ladybird is now available for Windows - Ladybird</li>
<li>Ladybird brings its from-scratch browser engine to Windows in first alpha - SiliconANGLE</li>

</ul>
</details>

**Tags**: `#browser-engines`, `#ladybird`, `#open-source`, `#windows`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [Terminal Graphics Kit renders full-motion web and UI content in terminals](https://www.tgk.dev/) ⭐️ 7.0/10

Terminal Graphics Kit \(TGK\) is a framework for rendering full-motion graphics inline in terminals and terminal coding agents, according to its author. It has two implemented render pipelines: Ladybird, for out-of-process rendering of web content including WebGL/WebGPU, images and video, and wgpu, for hybrid terminal/UI apps that blend graphical widgets with terminal text, including content rendered beneath that text. The project is presented as an early exploration, and no version, platform or availability details are provided.

hackernews · Rezo · Dec 30, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51123381)

**「Background」** Terminal Graphics Kit exposes two rendering backends, as described on its project page and in the author&\#x27;s Hacker News post: Ladybird, used for out-of-process rendering of web content including WebGL and video, and wgpu, a cross-platform GPU graphics API that runs on Vulkan, Metal, D3D and OpenGL. Developers can also push their own RGBA pixels directly. The stated design goal is to draw this output inline in the terminal, including underneath normal terminal text, rather than in a separate GUI window.

**「Developer impact」** Developers considering TGK for terminal agents or TUI tools must weigh the wgpu path&\#x27;s tighter integration with terminal text against the Ladybird path&\#x27;s isolated web and media rendering, and whether either approach is preferable to a conventional GUI application.

**「Community discussion」** Commenters split on whether embedding graphics in terminals is worthwhile: skeptics argued that users should use a normal GUI, which can already be accessed over SSH port forwarding, or build a dedicated GUI application, while a supporter said the distinction between GUIs and terminals is blurring. Another commenter pointed to the Pixel library as a similar project and suggested having a coding agent write a TGK adapter for app previews.

<details><summary>References</summary>
<ul>
<li>tgk: Terminal Graphics Kit</li>
<li>Terminal Graphics Kit | Hacker News</li>
<li>Release tgk 0.2.0 · terminal-graphics/tgk · GitHub</li>

</ul>
</details>

**Tags**: `#terminal graphics`, `#TUI`, `#WebGPU`, `#wgpu`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [Fingerprinting Terminal Emulators With Crafted Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 conference talk examines how much a terminal emulator may disclose when it receives kilobytes of carefully crafted escape sequences. The presentation focuses on terminal-emulator fingerprinting and the identification techniques that can be used against software that does not self-identify. The supplied item is the talk video, with no written transcript or released code included.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Terminal identification beyond TERM」** Terminal emulators traditionally advertise their capabilities through the TERM environment variable—hence values such as xterm-256color—and tools such as tmux use that declaration to enable 256-color support. Rather than relying on that self-report, the 40C3 talk by Ryan Castellucci, listed in the congress stream schedule, examines how a terminal’s replies to crafted escape sequences—and timing differences across TCP/SSH and terminal behavior—can reveal which emulator is running.

**「Community Discussion」** Commenter jquast reports years of work on terminal identification, pointing to ttyscan&\#x27;s use of unique Unicode width measurements and the latency of automatic Cursor Position Report responses as identifying signals. In the thread, nuc1e0n argues that heuristic auto-detection of color support is unreliable and privacy-invasive and prefers asking the user, while icecheese describes a use case in which knowing the user&\#x27;s font would let the Durdraw ASCII-art editor export more accurate PNG and GIF renderings.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51118740">Fingerprinting the Terminally Online : Lies , Damned Lies , and Term ...</a></li>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#escape-sequences`, `#conference-talk`

---

<a id="item-tech-news-5"></a>
### [Qwen Releases Qwen-Image-3.5 With Multi-Turn Editing and Transparent Output](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5 on December 30, an image generation and editing model supporting text-to-image, image-to-image, and multi-turn editing. The company says the model remains pixel-consistent across more than 100 editing rounds, can reference up to 10 images, natively outputs RGBA transparent images, and renders text in dozens of languages. Pricing is $0.008 per input image at both 1K and 2K, with output at $0.012 per 1K image and $0.024 per 2K image; the capability figures are Qwen&\#x27;s own claims, and the supplied material includes no independent benchmarks or architectural details.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Qwen-Image-3.5 is the latest release in Alibaba&\#x27;s Qwen-Image model family, positioned as a single model covering both image generation and editing. Chinese tech coverage reports that, compared with the previous generation, the new version improves inference speed, instruction understanding and consistency, and it claims top scores among domestic models on three Arena image leaderboards, including a single-image editing score of 1481, reported as second globally.

**「Cost and deployment implications」** Because Qwen-Image-3.5 is listed as closed-source, teams that want its native RGBA output or multi-language rendering must use the hosted API rather than self-host, and pay per image: $0.008 per input image \(1K and 2K alike\), $0.012 per 1K output, and $0.024 per 2K output, with each round of multi-turn editing billed again for its inputs and its result. Requests that use the advertised maximum of 10 reference images therefore carry $0.08 in input charges before any generated output is counted.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.cloud.tencent.com/article/2826195">阿里千问图像模型 Qwen-Image-3.5 发布：百轮编辑不跑偏，附 API 调用...</a></li>
<li><a href="https://news.qq.com/rain/a/20261230A0DS8L00">单图编辑国模第一！Qwen-Image-3.5来了_腾讯新闻</a></li>
<li><a href="https://www.datalearner.com/ai-models/pretrained-models/qwen-image-3-5">Qwen - Image - 3 . 5 价格、Token Plan Credits 与规格</a></li>

</ul>
</details>

**Tags**: `#Qwen-Image-3.5`, `#图像生成与编辑`, `#多轮编辑`, `#模型发布`, `#API定价`

---

<a id="item-tech-news-6"></a>
### [Xiaomi Announces Xiaomi-Robotics-2, Claims 20-Hour Factory Run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied robotics model it claims is China&\#x27;s first to work out of the box in real-world settings. Xiaomi says the model achieved 78.1% average task progress and a 54.2% success rate across 48 open tasks, and that two robots ran autonomously for 20 hours at a Xiaomi EV factory bin-unpacking station, folding 3,294 bins. The company also claims one-fifth of the fine-tuning data is enough to match the previous generation&\#x27;s full-data performance, and says it plans to open-source the model and offer an API. These are unverified vendor claims reported secondhand, and neither model weights nor API availability have been released.

telegram · zaihuapd · Dec 30, 11:40

**「Background: Embodied models and the prior generation」** Embodied foundation models combine a general-purpose model with robot hardware so one system can be adapted to tasks such as folding bins using limited task-specific fine-tuning data. Xiaomi presents Xiaomi-Robotics-2 as the successor to its previous-generation embodied model, claiming the new version matches that predecessor&\#x27;s full-data performance while using only one-fifth of the fine-tuning data.

**「Impact」** Until the model weights or API are released, robotics teams cannot independently reproduce the reported 48-task results or the 20-hour deployment, so evaluation and integration decisions should treat the figures as provisional.

<details><summary>References</summary>
<ul>
<li>小米发布Xiaomi-Robotics-2具身模型，汽车产线连续作业20小时 · 新闻 | 具身开发者社区</li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#foundation models`, `#open source`

---

<a id="item-tech-news-7"></a>
### [China&\#x27;s First Mandatory L2 Assistance Standard to Take Effect in 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced on December 30 that GB 47955—2026, the country&\#x27;s first mandatory national standard for L2 combined driving assistance, will take effect on January 1, 2027. The standard divides systems into three categories—basic single-lane, basic multi-lane, and navigation-assisted driving—and sets requirements for driver-state monitoring, human-machine interaction, the boundary of responsibility between driver and system, and data recording. Its test scenarios include domestic road situations such as recognizing and responding to construction zones and traversing roundabouts.

telegram · zaihuapd · Dec 30, 13:38

**「背景」** 此前，我国 L2 级组合驾驶辅助没有强制性国家标准。GB 47955—2026 由工业和信息化部组织制定并归口，经市场监管总局和国家标准化管理委员会批准，定于 2027 年 1 月 1 日起实施。

**「Impact」** Developers of L2 combined driving assistance systems for the Chinese market will need to demonstrate compliance with GB 47955—2026 from January 1, 2027, accounting for its three functional categories, driver-state monitoring and human-machine interaction requirements, data-recording rules, and test scenarios covering construction zones and roundabouts.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://www.jjckb.cn/20260702/44ab775665554a4eb82576789021591b/c.html">jjckb.cn/20260702/44ab775665554a4eb82576789021591b/c.html</a></li>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>

</ul>
</details>

**Tags**: `#自动驾驶`, `#L2辅助驾驶`, `#智能网联汽车`, `#汽车安全标准`, `#法规政策`

---

<a id="item-tech-news-8"></a>
### [SpaceX Allegedly Used Anthropic Models to Train Grok, Access Cut](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to a brief secondhand summary of a New York Times report citing unnamed sources, SpaceX engineers secretly used Anthropic&\#x27;s AI models to train the Grok chatbot. When Anthropic executives learned of this and objected, SpaceX immediately shut off employee access to Anthropic models and halted a Grok-training project involving hundreds of employees; Tesla engineers&\#x27; access was severed at the same time. Days later, Tesla access was restored and some SpaceX engineers regained access, but staff involved in Grok training were permanently blocked. No confirmation or comment from SpaceX, xAI, Tesla, or Anthropic is included in the supplied material.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Grok is the chatbot produced by Elon Musk&\#x27;s xAI, while Anthropic&\#x27;s Claude is a competing model; engineers at Musk&\#x27;s SpaceX and Tesla had access to Claude through their employers. According to coverage of the New York Times report, Anthropic cut that Claude access last month after discovering the covert use to train Grok.

**「Why It Matters」** For organizations that rely on commercial model access, the reported response — cutting off hundreds of employees still on the vendor&\#x27;s model and permanently barring those linked to the competing training effort — illustrates that a vendor&\#x27;s terms-of-service enforcement can remove tooling broadly from a company, not just from the team that triggered the objection. Companies using third-party models for internal work, including research or evaluation intended to inform a competing model, have reason to review how those uses map to provider license terms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">Elon Musk’s SpaceX Caught Using Rival AI Models to Train Grok ...</a></li>
<li><a href="https://electrek.co/2026/12/30/tesla-claude-access-spacex-grok-training/">Tesla lost access to Claude after SpaceX used it to train ...</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#Anthropic`, `#Grok/xAI`, `#model licensing`, `#SpaceX/Tesla`

---

<a id="item-tech-news-9"></a>
### [Open-source nv-uefi-unlocker temporarily unlocks disabled RTX 40-series cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

The open-source nv-uefi-unlocker tool reportedly re-enables soft-disabled compute units on several RTX 40-series GPUs by changing temporary registers during UEFI execution, without flashing a VBIOS or modifying the card; a power cycle restores the factory configuration. Community tests cited by the source report an RTX 4050 Laptop gaining 20% more cores, reaching 3,072 and a 13% benchmark increase, while an RTX 4080 reportedly unlocks to match a 4080 Super and an RTX 4090 reaches 16,896 cores. The tool cannot bypass physical fuses or change memory specifications, and it requires adjusting Secure Boot settings. These limitations mean the “4050 becomes a 4060” framing is overstated, and the source recommends the tool only for hardcore users.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** The nv-uefi-unlocker project modifies GPU behavior at the UEFI pre-driver stage, before NVIDIA&\#x27;s graphics driver initializes, and is documented as targeting RTX 20- to 40-series cards from a USB boot without VBIOS flashing. Its register-level changes are temporary and revert on power loss, so they can only address units that are soft-disabled rather than physically fused off.

**「Impact」** Users who try the tool must adjust Secure Boot settings, and any gains are limited to additional compute units: memory capacity and bandwidth remain unchanged, so an unlocked lower-tier card will not fully match the specification of the higher-tier model. Physical fuses also limit which disabled units can be recovered.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/new-nvidia-uefi-gpu-unlocker-brings-up-to-75-higher-ai-compute-performance-to-rtx-20-30-40-series-gpus-on-windows/">New NVIDIA UEFI GPU Unlocker Brings Up To 75% Higher AI...</a></li>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU unlocker for Windows...</a></li>

</ul>
</details>

**Tags**: `#GPU unlocking`, `#RTX 40 series`, `#UEFI`, `#open-source hardware tools`, `#hardware hacking`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Regulator Issues Rules on Food-Delivery Platform Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on food-delivery platform subsidies, barring platforms from forcing merchants or riders to participate in subsidy programs or bear their costs. Platforms must disclose subsidy terms—including amount, type and duration—at least seven days in advance, and may not use long-term, large-scale subsidies to exclude or restrict competition, the regulator said.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The final rules follow a public consultation that SAMR opened on June 17, 2026, on a draft of the same ten-measure framework, saying that food-delivery platforms&\#x27; subsidy and price wars were squeezing merchants, riders and consumers and worsening cutthroat competition.

**「Impact」** The rules apply to food-delivery platforms and the merchants and riders who participate in their promotions, limiting how subsidy costs can be allocated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**Tags**: `#中国监管`, `#外卖平台`, `#平台经济`, `#灵活就业`, `#消费者权益`

---

<a id="item-finance-news-2"></a>
### [China Ministries Review Automaker Payment Terms at BYD, Seres](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology and the State Administration for Market Regulation conducted on-site reviews of supplier payment terms at BYD, Seres, SAIC, Sunwoda and CALB, urging compliance with rules requiring timely payment to small and medium-sized suppliers. The ministry said it will set up regular inspections and publicly release assessments of payment practices at automakers and battery makers.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** China&\#x27;s revised regulation on payments to small and medium-sized enterprises took effect on June 1, 2025, requiring large companies to pay suppliers within 60 days of delivery. In June 2025, 17 major automakers, including BYD and SAIC, publicly pledged to cap supplier payment terms at 60 days.

**「Impact」** The planned public assessments could increase pressure on automakers and battery makers to shorten payment cycles, affecting working capital for suppliers, particularly smaller firms that depend on prompt payment.

<details><summary>References</summary>
<ul>
<li>修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子”更有保障-政策一点通-深圳市发展和改革委员会网站</li>
<li><a href="https://news.qq.com/rain/a/20250611A068NN00">17家车企给出“60天账期”承诺，内部人士：具体还要看执行细节</a></li>

</ul>
</details>

**Tags**: `#China industrial policy`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#regulatory supervision`

---