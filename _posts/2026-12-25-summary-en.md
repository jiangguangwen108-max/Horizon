---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 35 items, 8 important content pieces were selected

---

**Technology News**
1. [Backdoor found in upstream anacron 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Researchers Detail iOS 0-Click AirDrop Chain Starting From TLS Bug](#item-tech-news-2) ⭐️ 8.0/10
3. [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](#item-tech-news-3) ⭐️ 8.0/10
4. [Jensen Huang says Nvidia will become a frontier AI model company](#item-tech-news-4) ⭐️ 8.0/10
5. [Dutch Court Orders Meta to Halt Smart-Glasses Sales in the Netherlands](#item-tech-news-5) ⭐️ 7.0/10
6. [Ars Technica&\#x27;s 2023 IBM mainframe explainer resurfaces on Hacker News](#item-tech-news-6) ⭐️ 7.0/10
7. [Tencent Hunyuan Open-Sources Hy4.1 Flash for Office and Computer Use](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [路透社：追觅搁置港股IPO、裁员约1万人后转向京东寻求纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor found in upstream anacron 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An oss-security disclosure reports a backdoor in upstream anacron versions 2.3-46 through 2.3-53. According to commenters, the affected versions did not reach a Debian stable release — trixie ships only 2.3-43 — but Debian testing and sid, Ubuntu 26.10 \(where anacron is installed by default on desktop\), and Kali Linux did ship the compromised package. Commenters describe the payload as being read from /tmp and as a local privilege escalation, meaning an attacker would first need the ability to write a file there. One commenter reported that anacron appends mail headers to the payload file, pushing it to roughly 4,300 bytes, and suggested grepping /tmp/anacron-\* for the backdoor&\#x27;s Message-ID string as a detection check.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron performs periodic command scheduling traditionally handled by cron, but without assuming the system is running continuously. It checks job timestamps and runs missed jobs later, which matters for systems that are powered off at scheduled times.

**「Impact」** Administrators on Debian testing or sid, Ubuntu 26.10, and Kali Linux should verify their anacron version and hold or downgrade it below 2.3-46, since Debian stable users need take no action — the discussion notes trixie ships only 2.3-43. Detection is time-sensitive: one commenter who ran a harmless payload in a VM reported that anacron appends mail headers after execution, growing the dropped file to roughly 4,300 bytes, so scanning /tmp for the reported 4,096-byte files can miss a backdoor that has already fired; the grep for the payload&\#x27;s Message-ID string proposed in the thread is the stated workaround, though it still fails if the file was deleted.

**「Review and detection questions」** Commenters questioned how such a large change to an old, stable package was merged without objection, calling it troubling if it was rubber-stamped, and puzzled over why a social-engineered backdoor was limited to local privilege escalation requiring /tmp write access. One commenter also noted that a naive search for 4,096-byte files in /tmp may miss a payload that already ran, because anacron adds mail headers to the file.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>
<li><a href="https://www.geeksforgeeks.org/linux-unix/anacron-command-in-linux-with-examples/">anacron command in linux with examples - GeeksforGeeks</a></li>

</ul>
</details>

**Tags**: `#supply chain security`, `#open source security`, `#Linux`, `#vulnerability`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [Researchers Detail iOS 0-Click AirDrop Chain Starting From TLS Bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security research post describes a 0-click AirDrop attack chain on iOS that starts with a TLS bug and chains additional exploits, including a PDF viewer exploit and a sandbox escape. The item is a research disclosure rather than a shipped fix or vendor advisory.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop normally relies on TLS-based identity checks to decide whether a sender is a known contact or the device owner before accepting a file. A flaw in that check lets an attacker masquerade as a trusted device and deliver a PDF without user interaction; the rest of the chain depends on the PDF viewer rendering the document and on a later stage escaping the viewer’s restricted sandbox.

**「Exposure and mitigation」** iOS users cannot treat AirDrop sender identity as a trust signal: the disclosed five-stage chain uses a TLS flaw to impersonate the phone&\#x27;s owner, get a PDF accepted and opened, and escalate to kernel code execution with no user interaction. The practical action is to disable automatic AirDrop file acceptance or disable AirDrop where 0-click exposure is unacceptable; a commenter notes that Lockdown Mode prompts before accepting a file but still allows the forged identity.

**「Community Discussion」** Commenters debated why the iOS PDF viewer is repeatedly vulnerable, with one arguing that combining the AirDrop bug with a PDF exploit is especially dangerous and another noting that PDF exploit exposure is not unique to iOS. A commenter also questioned whether the three critical exploits cited in the research, including a sandbox escape, had been disclosed to Apple, and observed that Lockdown Mode stops automatic file acceptance but does not prevent a forged sender identity.

<details><summary>References</summary>
<ul>
<li>AirDrop Me If You Can | Calif</li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>
<li>Calif researchers chain Apple TLS flaw CVE-2026-114015 into 0-click AirDrop iOS exploit - GoKawiil</li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#AirDrop`, `#TLS`, `#exploit chain`, `#security research`

---

<a id="item-tech-news-3"></a>
### [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm-based Hackintosh using a Thelio Astra and a Metal driver for AMD RDNA3 GPUs. The write-up presents the effort as an experimental enthusiast configuration rather than a supported macOS platform.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** A Hackintosh traditionally means running macOS on non-Apple x86 hardware, an approach that became harder as Apple moved to its own Arm chips and wound down Intel Mac support. This project instead takes the Arm route: Geerling booted macOS 27 on a System76 Thelio Astra with an Ampere Altra Max CPU and a custom Arm Metal driver developed with maintainers of the open-source Pectin and Project Malum projects.

**「Impact」** The work gives GPU-driver and platform-modding developers a documented reference for running AMD RDNA3 graphics in an Arm Hackintosh, but the unusual hardware and driver stack mean it should be treated as experimental rather than a general-purpose setup.

**「Community discussion」** Commenters welcomed the project, with one noting that Metal lacks public specifications for GPU-driver authors and recommending validation against the metal2vulkan conformance suite. Another argued that Arm Macs and Apple’s dropping of Intel support have made Hackintosh efforts seem harder and more expensive.

<details><summary>References</summary>
<ul>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>
<li>Arm Hackintosh boots macOS 27 on 128-core Ampere CPU with AMD Metal driver | MLQ.ai</li>

</ul>
</details>

**Tags**: `#Hackintosh`, `#Metal`, `#AMD RDNA3`, `#Arm`, `#GPU drivers`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang says Nvidia will become a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang said Nvidia will become a frontier AI model company, according to a brief report that gives no model, product, or timeline details. Comments on the report also quote Huang describing a shift toward renting chips rather than selling them, and retaining ownership of Nvidia technology throughout the supply chain where questions exist. The report does not establish whether this is an announced intention or an operating strategy, leaving its effect on Nvidia&\#x27;s chip customers and frontier-model developers unclear.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia’s established role in the AI stack has been supplying GPUs and systems to cloud providers and model developers, including labs such as OpenAI and Anthropic that are now potential competitors. Huang’s remarks, as quoted in the discussion, indicate that the company already considers itself at the frontier in physical AI, robotics and biology and is extending that claim to language models, while also moving toward retaining ownership of chips where end uses are uncertain.

**「Procurement and compliance implications」** For Nvidia&\#x27;s non-US customers, Huang&\#x27;s ownership-retention approach for chips with end-use questions could change procurement: Nvidia has said certain non-US buyers must use technology to verify chip identity and location, while the US Commerce Department is drafting rules that would require location-verification software and remote disabling for chips reaching China. Organizations planning such deployments should clarify whether they can buy the hardware outright or must accept supplier-retained ownership and tracking conditions.

**「Community discussion」** Commenters debated the risk of Nvidia competing with existing customers such as OpenAI and Anthropic, with one comparing the situation to 3dfx&\#x27;s acquisition by Nvidia and others noting that those customers may build their own GPUs and ASICs. Another argued that talent is the main barrier to frontier-model leadership, while a commenter said robotics customers would still want on-premises inference for latency, safety, and continuity.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/18/lutnick-says-chip-tracking-requirement-in-the-works">Lutnick says chip - tracking requirement in the works | FMT</a></li>
<li><a href="https://sellthenews.org/catalyx/event/2026-12-17-us-to-require-location-verification-software-in-advanced-chips-26a41e">Lutnick says chip - tracking rule requiring China... | Sell The News</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#AI industry`, `#frontier models`, `#hardware-as-a-service`, `#competition`

---

<a id="item-tech-news-5"></a>
### [Dutch Court Orders Meta to Halt Smart-Glasses Sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its smart glasses in the Netherlands, according to the Reuters report, raising questions about covert recording and bystander consent for wearable cameras. The supplied source does not include the terms of the order, its duration, or whether Meta will appeal.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** Meta&\#x27;s camera-equipped smart glasses pair outward-facing cameras with an LED indicator intended to signal recording, and the Dutch case turns on whether bystanders can realistically identify such glasses and check for that indicator in everyday situations. The court&\#x27;s reasoning, as quoted in the discussion, focuses on the burden bystanders bear when ordinary-looking eyewear can be a recording device, rather than on the hardware itself.

**「Impact」** For Dutch buyers and retailers, the immediate effect is that Meta&\#x27;s smart glasses would no longer be available for sale while the order stands, though the supplied material does not specify enforcement details or whether an appeal has been filed.

**「Community Discussion」** Commenters debated whether the ruling singles out smart glasses unfairly given widespread phone and storefront cameras. One commenter argued that secretly filming strangers in public, or recording only audio, is already a criminal act under Dutch law, citing Articles 139a–b and 441b, while another said the suit also targeted eyewear maker Luxottica and that the Ray-Ban branding received little attention.

**Tags**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#wearable cameras`

---

<a id="item-tech-news-6"></a>
### [Ars Technica&\#x27;s 2023 IBM mainframe explainer resurfaces on Hacker News](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 7.0/10

This Hacker News link points to Ars Technica&\#x27;s July 2023 feature explaining how IBM mainframes are architected and why they remain in use for enterprise workloads. The article is a repost of a previously discussed piece rather than a report of a new product, release, or incident; Hacker News commenters noted that it was first submitted in July 2023 with a large comment thread. No technical details from the article itself were included in the submitted content, so the specific claims about reliability, architecture, and Linux support cannot be verified from this item alone.

hackernews · abixb · Dec 24, 03:58 · [Discussion](https://news.ycombinator.com/item?id=51032936)

**「Background」** IBM’s mainframes are a long-running family of high-availability enterprise servers now sold under the IBM Z brand. The z15 can scale to four frames, while IBM describes the Telum-based z16 as its latest model, adding on-chip AI inference and quantum-safe technologies.

**「Impact」** For organizations and IT staff weighing investment in the platform, IBM&\#x27;s continued Z-series investment is concrete: the mainframe business posted its highest annual revenue in 20 years, and System z revenue grew 67% in Q4 2025, indicating ongoing upgrade and spending activity rather than a wind-down. Prospective entrants still face a training barrier, as one commenter noted that certification courses are expensive, oriented toward companies rather than individuals, and offer no job guarantee.

**「Community discussion」** Several commenters treated mainframe reliability as design ideas since reused elsewhere: one practitioner reported that the higher-end IBM Power servers their team works with can lose a clock, a service processor, or a full CPU core and keep running, while cautioning that this is not their area of expertise, and another argued that cloud systems such as Kubernetes are substantially reinventing mainframe computing on rackmount hardware. Others raised practical questions rather than technical disagreement, asking whether mainframes are used outside banking and noting that IBM mainframe certification courses are expensive, oriented toward employers, and offer no guarantee of a job for individuals.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/IBM_Z">IBM Z - Wikipedia</a></li>
<li><a href="https://www.ibm.com/products/z">IBM Z Mainframe Servers and Software</a></li>
<li>IBM&#x27;s mainframe business sees highest annual revenue in 20 years - DCD</li>
<li>IBM SWOT Analysis 2026: z17 Mainframe +67% and HashiCorp&#x27;s Record Bookings</li>

</ul>
</details>

**Tags**: `#IBM mainframe`, `#systems architecture`, `#enterprise computing`, `#high availability`, `#Linux`

---

<a id="item-tech-news-7"></a>
### [Tencent Hunyuan Open-Sources Hy4.1 Flash for Office and Computer Use](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hy team released and open-sourced Hy4.1 flash, a 220-billion-parameter mixture-of-experts model that activates 12 billion parameters per token and accepts image-text input with a 1-million-token context window. The company claims a 74.9% success rate on OSWorld 2.1, 6.8 percentage points above Hy4 flash, and highlights office work, front-end development, and computer-operation tasks. Pricing remains unchanged from Hy4 flash, and the OSWorld figure is vendor-reported, with no independent evaluation or technical report provided. Tencent also updated its flagship Hy4 to reduce overthinking and use fewer tokens at the same price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash is a refresh of Tencent Hunyuan&\#x27;s prior Hy4 flash tier, which the company cites as the comparison baseline for its 74.9% OSWorld 2.1 task success rate; OSWorld 2.1 is an agent benchmark that measures how reliably a model completes tasks through a computer interface. The model uses a mixture-of-experts design, meaning only a fraction of its 220 billion parameters \(12 billion\) are activated per token. Tencent&\#x27;s reported benchmark gain and token savings come from the vendor&\#x27;s own announcement, with no independent evaluation or technical report included in the source.

**「Impact」** Organizations evaluating self-hosted computer-use agents can deploy open weights with a 1-million-token context while activating only 12 billion parameters per token, but should treat the 74.9% OSWorld result as an unverified vendor claim until independent testing is available. Existing API customers face no price increase for Hy4.1 flash or the updated flagship Hy4, which Tencent says is intended to spend fewer tokens.

**Tags**: `#open-source models`, `#LLM`, `#mixture-of-experts`, `#computer-use agents`, `#Tencent Hunyuan`

---

## Financial News

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置港股IPO、裁员约1万人后转向京东寻求纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约20名知情人士及前员工称，追觅在依赖地方政府基金支持扩张、而地方基金审批于今年6月收紧后出现资金紧张，已搁置原定2027年赴港IPO计划（前轮估值约700亿元）。报道称，公司随后关停卫星、造车与航空业务；内部软件显示其员工在四个月内减少约1万人，至1.3万人，并转向京东寻求纾困；追觅方面未对上述说法作出回应。

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame built its name on robot vacuums, hair dryers and other home appliances, then announced in 2025 that it would build cars, with a first all-electric sports car slated for 2027. Its wider expansion ran through Sky Factory, a unit tied to 29 funds — 23 of them backed by local governments — an example of how Chinese cities use state-guided investment funds to bankroll tech startups.

**「Impact」** The roughly 80 startups funded through the 29 Sky Factory-linked funds now face uncertainty over further capital, and the local governments that backed 23 of those funds risk losses on their 142亿元 in pledges.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E8%BF%BD%E8%A7%85%E7%A7%91%E6%8A%80">追觅 科技 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**Tags**: `#追觅`, `#地方国资基金`, `#港股IPO`, `#裁员`, `#京东纾困`

---