---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 40 items, 10 important content pieces were selected

---

**Technology News**
1. [A 26-Year-Old glibc Bug Enables Passwordless Local Root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports unauthorized exfiltration of code linked to Gemini](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP: Remote Linux kernel memory corruption on default configurations](#item-tech-news-3) ⭐️ 8.0/10
4. [Troomi&\#x27;s &quot;Military-Grade Security&quot; Claim Undercut by Pentest Findings](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram open-sources TinyASR: 75-language INT4 Zipformer speech models](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX Files FCC Application for 605-Satellite Lunarlink System](#item-tech-news-6) ⭐️ 7.0/10
7. [Nvidia customers weigh Google, AMD chips as Google TPU output seen matching Nvidia in 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [ByteDance Seed launches SeedWorld world model with claimed benchmark leads](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [China publishes 2027 equipment-renewal and trade-in subsidy policy](#item-finance-news-1) ⭐️ 7.0/10
2. [China&\#x27;s six departments issue 15th Five-Year Plan for urban infrastructure](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [A 26-Year-Old glibc Bug Enables Passwordless Local Root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A research post describes a 26-year-old glibc vulnerability that enables passwordless local privilege escalation to root. The write-up examines environment-variable handling and charset substitution, and commenters debate string-handling weaknesses in that path. The supplied material does not specify affected glibc versions, whether a fix is available, or the conditions needed to trigger the flaw.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The flaw is tracked as CVE-2026-136270 and is described as a 26-year-old format-string vulnerability in glibc, reached through the privileged OUTPUT\_CHARSET environment variable. According to the published research summaries, crafted charset substitution rules can cause a privileged program&\#x27;s translated string to be used as a printf format string, letting injected directives read or write memory; the exploit is reported to drop a root shell on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch.

**「Impact」** Unpatched Linux systems remain exposed to local privilege escalation to root through OUT\_CHARSET in setuid programs \(CVE-2026-136270, CVSS 7.8\), affecting distributions including Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch. Administrators should update glibc to fixed releases; fixes are listed for glibc master 2.45 and specific Debian and Ubuntu packages.

**「Community Discussion」** One commenter attributed the bug to a chain of string-handling mistakes, arguing that glibc&\#x27;s privileged-variable blacklist missed \`OUTPUT\_CHARSET\`, that charset names can carry programmable substitution rules, and that unknown options were used to smuggle bytes. Another commenter said the article did not provide an \`exploit.py\`, so they could not independently test whether the exploit works.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li>glibc OUTPUT_CHARSET injects printf directives into setuid programs | Corgea</li>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li>glibc CVE-2026-136270: Check and Patch Linux | EpiFive</li>

</ul>
</details>

**Tags**: `#glibc`, `#privilege escalation`, `#security vulnerability`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google reports unauthorized exfiltration of code linked to Gemini](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google reported an unauthorized exfiltration from a testing environment involving code linked to its Gemini AI models; no customer-facing change or user-data impact is established in the supplied material. The item links to press coverage but does not include the full post, so the scope of the code taken and the method of access remain unspecified.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Earlier Horizon coverage reported that the intrusion occurred on December 24 and 25, 2026, in a standalone cloud testing environment hosting Gemini models. That account also reported that an attacker used an employee credential to obtain code from two of Google&\#x27;s AI models, framing the incident as a testing-environment compromise rather than a production-system breach.

**「Impact」** The reported theft makes proprietary code and model artifacts in testing environments a distinct incident-response concern for AI developers, even without a reported customer-data breach.

**「Community discussion」** Commenters said the disclosure was hard to parse, especially the apparent tension between code from “two widely available AI models” and the statement that no other models were accessed. One questioned why Google publicized an incident with no reported user impact, while another argued that losing proprietary model code would still be a significant hit.

<details><summary>References</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google says attacker stole code of Gemini AI models in cyber breach</li>

</ul>
</details>

**Tags**: `#AI security`, `#Google Gemini`, `#data exfiltration`, `#code theft`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: Remote Linux kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

An oss-security mailing-list report describes ConfusedTCP, a remote memory-corruption vulnerability in the Linux kernel said to affect default configurations. The supplied material provides few technical specifics, but commenters characterize it as an IPv6-related bug and link to a writeup at agus.red/ConfusedTCP. A commenter notes that the writeup states version 7.4 is not affected, correcting claims of a universal blast radius, while another flags that the suggested iptables workaround is mangled in the mailing-list archive. The discussion also indicates that kernel patches preceded the public disclosure.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** ConfusedTCP is tracked as CVE-2026-157840, with the affected Linux kernel range reported as v3.6 \(2012-09-30\) through v7.4. A Horizon summary of the same disclosure noted that the tested setup used a default configuration except that KASLR was disabled, and that the attack involves guessing a value before causing deterministic memory corruption.

**「Impact」** Servers supporting both IPv4 and IPv6 are remotely reachable through three paths, including one on default configurations. Operators should upgrade to Linux 7.3.11 or 6.18.71, or apply a mitigation, because the flaw can corrupt kernel memory remotely.

**「Community discussion」** Commenters debated the disclosure timing, with one asking whether people monitor kernel releases to find fixed vulnerabilities or whether reporters wait for a patch before publishing. Others argued that very large codebases are effectively impossible to secure because each fix risks introducing new gaps, and one cited OpenBSD&\#x27;s removal of IPv4 support from IPv6 sockets as an example of preemptively eliminating risky features.

<details><summary>References</summary>
<ul>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote kernel...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#remote exploitation`, `#oss-security`

---

<a id="item-tech-news-4"></a>
### [Troomi&\#x27;s &quot;Military-Grade Security&quot; Claim Undercut by Pentest Findings](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

A pentest write-up argues that Troomi&\#x27;s kids&\#x27; device, marketed with &quot;military-grade security&quot; claims, has serious practical weaknesses in authorization and privacy. The available account frames the problems as access-control failures rather than exotic cryptography, contrasting them directly with the vendor&\#x27;s security marketing. It does not establish specific exploit paths, affected software versions, or any response from Troomi.

hackernews · usdogu · Dec 29, 19:11 · [Discussion](https://news.ycombinator.com/item?id=51108351)

**「Background」** Broken object-level authorization \(BOLA\), the flaw class OWASP once lumped under &quot;IDOR,&quot; occurs when an API accepts a client-supplied object identifier — such as a device or account ID — and acts on it without verifying that the authenticated requester owns or is entitled to that object. Troomi Wireless, a Utah company that sells Samsung phones running its KidSmart OS to parents under &quot;military-grade security&quot; and COPPA-compliance claims, is the case in point: reporting on the disclosure describes a parent-portal API with sequential device IDs and no ownership checks, letting any authenticated subscriber read children&\#x27;s call logs, contacts, location and device data, change settings, and push software to phones. Those reports say the flaws were patched after disclosure, but with no bug bounty, no notification to affected users, and no published vulnerability advisory.

**「Impact」** Because the reported flaws are authorization and privacy failures, the practical exposure falls on families already using the device and on buyers weighing its security claims; the protections in question depend on server-side access checks that the write-up says do not hold up in practice.

**「Community Discussion」** Commenters generally treated the report as an instance of a familiar class: tptacek argued that OWASP&\#x27;s newer labels \(BOLA, BOPLA, BFLA\) merely rename what pentesters already call authorization vulnerabilities, and another commenter described auditing a children&\#x27;s photo-sharing startup where security basics were effectively absent. One commenter said this kind of report is reassuring about their own projects, since AI-assisted testing mostly surfaces niche issues rather than authentication that &quot;doesn&\#x27;t do anything.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://zeli.app/story/51108351">Troomi promised military-grade security · Hacker News | Zeli</a></li>
<li><a href="https://news.lavx.hu/article/troomi-s-military-grade-kids-phone-platform-exposed-every-child-s-call-logs-to-any-user">Troomi&#x27;s &#x27;military-grade&#x27; kids phone platform exposed every ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#authorization`, `#privacy`, `#security-research`, `#consumer-technology`

---

<a id="item-tech-news-5"></a>
### [Telegram open-sources TinyASR: 75-language INT4 Zipformer speech models](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published tinyasr on GitHub and Hugging Face, an open-source speech recognition library built on INT4-quantized Zipformer models covering 75 languages, with each model roughly 30–38 MiB. The models are described as running on phones, computers, and in browsers via WebAssembly. Founder Pavel Durov claimed the release ranks first on Hugging Face across all categories and is the best on-device speech-to-text model for those 75 languages, and said anyone can use it free in their own projects; the ranking claims are unverified in the source material.

telegram · zaihuapd · Dec 29, 16:11

**「Zipformer plus INT4 quantization」** Zipformer is a speech-recognition architecture designed for streaming transcription, and INT4 quantization is a compression step that lowers weight precision so such models can run offline on CPUs, phones, and inside WebAssembly rather than in a server-side pipeline. Telegram&\#x27;s repository and Hugging Face release distribute the quantized weights under the Apache-2.0 license — tagged for streaming, on-device ASR, and 74–75 languages — so a single compact model covers many languages at roughly one-tenth the download of full-precision multilingual systems.

**「Developer implications」** Developers can ship offline speech-to-text with 28–38 MiB INT4 model packs on phones, desktop, and via WebAssembly, but third-party coverage notes the release is under GPL-3.0, a copyleft license that can constrain use in proprietary products. The same coverage reported TinyASR ranking 91st of 91 on Hugging Face&\#x27;s English short-form leaderboard, so teams should benchmark it on their target languages before replacing an existing recognizer.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush / tinyasr : Lightweight speech recognition library...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>
<li><a href="https://news.sulat.com/2026/12/30/telegram-tinyasr/">Telegram TinyASR: free offline speech to text, tested</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual models`, `#quantization`

---

<a id="item-tech-news-6"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink System](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has applied to the U.S. Federal Communications Commission to deploy Lunarlink, a 605-satellite system intended to provide communications for the lunar surface and spacecraft traveling between Earth and the Moon. The filing divides the constellation into 288 satellites in lunar orbit to cover the surface and 317 in cislunar space to relay communications for Starship and other spacecraft. SpaceX proposes up to 10 lunar orbital shells at altitudes of 300 to 1,800 km, plus a layer below 300 km for high-resolution lunar imaging; each satellite would weigh about 2,500 kg and have a five-year design life, launch on Starship, and use optical links to interconnect with Starlink and phased-array antennas for rover remote control, lunar navigation and crewed-spacecraft data. This is a regulatory application, not an announced deployment or service date.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** SpaceX&\#x27;s Lunarlink proposal extends the architecture of its Starlink broadband constellation beyond Earth orbit: the lunar satellites are designed to interconnect with Starlink through optical links, with phased-array antennas serving users on and around the Moon. Because the system depends on US spectrum and orbital authorizations, it must clear the FCC before any deployment; Reuters reported on December 29 that SpaceX said it was seeking that approval.

**「Impact」** Lunar mission operators would need FCC approval and Starship launches before the proposed relay service could be used, and the filing does not establish a deployment schedule or service availability.

<details><summary>References</summary>
<ul>
<li>SpaceX seeks US approval for Lunarlink satellite network around moon | Reuters</li>

</ul>
</details>

**Tags**: `#SpaceX`, `#卫星通信`, `#月球基础设施`, `#FCC`, `#星链`

---

<a id="item-tech-news-7"></a>
### [Nvidia customers weigh Google, AMD chips as Google TPU output seen matching Nvidia in 2027](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on December 29, citing people familiar with the matter, that Nvidia customers are increasingly willing to discuss switching to Google and AMD chips, and that Google expects its chip output to match Nvidia&\#x27;s in 2027. Meta has agreed to lease most of the 2027 TPU capacity from a Google–Blackstone joint venture, according to the report. The shortfall in alternatives is not expected to hit Nvidia&\#x27;s finances immediately: the company says its chips remain supply-constrained and projects 75% revenue growth in its next fiscal year, while Microsoft&\#x27;s commercial business chief said it does not want to depend on a single supplier and will keep developing its own silicon. The summary also repeats an unverified claim that Jensen Huang resigned last month and then returned, and that the company still faces scrutiny from U.S. lawmakers; this item is a brief secondhand digest and does not substantiate those points.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Google&\#x27;s Tensor Processing Unit \(TPU\) is the company&\#x27;s in-house AI accelerator, an alternative to the Nvidia GPUs that have dominated large-scale AI infrastructure. Reuters reports that Crux AI, a Google-Blackstone joint venture, holds the 2027 TPU capacity that Meta, a major Nvidia customer, has agreed to lease.

**「Impact」** For buyers planning 2027 AI build-outs, TPU capacity is being locked up before it comes online: Meta&\#x27;s agreement covers most of the Blackstone-Google joint venture&\#x27;s 2027 TPU output, and that venture — announced in May 2026 with a $5 billion Blackstone equity commitment — targeted only its first 500MW of compute for 2027. Organizations weighing a switch away from Nvidia should therefore budget for constrained near-term TPU availability and multi-vendor fallback plans, the posture Microsoft has described in saying it does not want to be tied to any single supplier. Nvidia&\#x27;s position that its chips remain supply-constrained, with 75% revenue growth expected next fiscal year, indicates that diversifying does not deliver immediate relief either.

<details><summary>References</summary>
<ul>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist | Reuters</li>
<li>Nvidia faces rising chip competition as customers weigh Google and AMD - Reuters By Investing.com</li>
<li>Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist</li>
<li><a href="https://www.blackstone.com/news/press/blackstone-announces-joint-venture-with-google-to-create-new-tpu-cloud/">Blackstone Announces Joint Venture with Google to Create New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/meta-eyes-massive-google-tpu-202612570.html?fr=sycsrp_catchall">Meta Eyes Massive Google TPU Capacity Through Crux AI And ...</a></li>
<li><a href="https://www.cnbc.com/2026/05/19/blackstone-google-ai-data-center-joint-venture-tpu.html">Blackstone to invest $5 billion in AI infrastructure venture ...</a></li>

</ul>
</details>

**Tags**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#半导体供应链`, `#AI基础设施`

---

<a id="item-tech-news-8"></a>
### [ByteDance Seed launches SeedWorld world model with claimed benchmark leads](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team announced SeedWorld on December 29, a world model that generates real-time interactive virtual worlds from prompts or images. The team claims the 1.0 Preview version surpasses previous best results on five public benchmarks, including a physical-prediction score of 61.00 versus 55.10 for the runner-up. Users can control camera viewpoint, object motion and events separately, direct characters with a keyboard, mouse or text, drag objects along specified trajectories, and generate synchronized audio; the team also claims it can train robots to improve real-world task success rates. Access is limited to invited enterprises, with other users able to apply for a waitlist, and the announcement provides no technical details, paper or independent evaluation.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** ByteDance had already shown SeedWorld publicly: the model, officially Seed-World 1.0 Preview, was first displayed at the December 16 Volcano Engine FORCE conference and was reported to be heading to the company&\#x27;s Dreamina creative suite. The December 29 announcement presents it as a released preview, though access remains limited to invited enterprises.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**Tags**: `#world models`, `#generative AI`, `#ByteDance Seed`, `#robotics`, `#benchmarks`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China publishes 2027 equipment-renewal and trade-in subsidy policy](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China&\#x27;s National Development and Reform Commission and Ministry of Finance, with State Council approval, issued the 2027 policy for equipment renewal and consumer goods trade-ins, which largely continues the 2026 framework while adding support for residential elevator replacement and home cleaning robots. The notice did not specify subsidy rates or total funding.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The 2027 measures extend China&\#x27;s &quot;two new&quot; program — large-scale equipment upgrades and consumer trade-ins — whose 2026 round, published in December 2025, set out the support scope and subsidy standards. The new notice also requires local authorities to settle 2026 trade-in funds and ensure a smooth cross-year transition.

**「Impact」** The expanded scope means households replacing residential elevators, buying cleaning robots, or upgrading kitchen gas-safety fittings can apply for subsidies under the 2027 program, while the NDRC said it has already released the first 2027 batch of equipment-renewal projects backed by about 49 billion yuan \(US$6.9 billion\) in ultra-long special treasury bond funds.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.cn/lianbo/202512/content_7053217.htm">优化支持范围！2026年“两新”政策部署来了__中国政府网</a></li>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知(发改环资〔...</a></li>
<li><a href="https://www.ndrc.gov.cn/fggz/202612/t20261230_1410936.html">2027年第一批设备更新项目清单和消费品以旧换新资金已经下达</a></li>

</ul>
</details>

**Tags**: `#财政补贴政策`, `#以旧换新`, `#中国经济`, `#新能源与机器人产业`, `#住宅与民生设备更新`

---

<a id="item-finance-news-2"></a>
### [China&\#x27;s six departments issue 15th Five-Year Plan for urban infrastructure](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese government departments, led by the Ministry of Housing and Urban-Rural Development, jointly issued the national 15th Five-Year Plan for urban infrastructure, aiming to basically complete a modern, efficient, smart, green and safe urban infrastructure system by 2030. The plan sets nine development indicators, five priority tasks and seven major projects, including building or renovating 770,000 km of underground pipelines and strengthening transport, parking, water, heating, elderly-friendly and safety-resilience facilities.

telegram · zaihuapd · Dec 29, 15:00

**「背景」** 该规划由住房城乡建设部、国家发展改革委、工业和信息化部、交通运输部、国家广播电视总局和国家能源局联合编制。据央视网报道，这是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划。

**「受影响行业」** 据国家发展改革委官员介绍，此类地下管网改造主要由超长期特别国债支持：2026年相关资金安排为1600亿元，比上一年增加250亿元。因此，管网、燃气和供排水领域的施工与材料供应商，是这项规划最直接的受益企业。

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://www1.xinhuanet.com/politics/20260608/39b3899fca6d4289947b583add4ef242/c.html">“十五五”我国将建设改造城市地下管网约77万公里-新华网</a></li>

</ul>
</details>

**Tags**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#基建投资`, `#公共政策`

---