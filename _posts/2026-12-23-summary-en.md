---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 43 items, 12 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 adds model coverage, PyTorch 2.15 and new Docker layout](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba fixes CVSS 9.8 anonymous memory leak exposing password hashes](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command flaw](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral announces Discovery initiative for frontier AI in scientific research](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Linux Beta Targets Apple Silicon M1–M6 Macs](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic&\#x27;s crypto-notes repository explores verifiable cryptographic lower bounds](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic pilots 14-day pause on capability research for new models](#item-tech-news-7) ⭐️ 7.0/10
8. [Meta&\#x27;s Muse Network lets AI agents coordinate schedules](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98 speeds large-repo pushes as version jump points to 3.0](#item-tech-news-9) ⭐️ 7.0/10
10. [Kansas Declares Emergency After AI-Linked Cyberattack Forces Unemployment System Offline](#item-tech-news-10) ⭐️ 7.0/10
11. [SpaceX Starship Flight 16 Recovers Both Stages in First Full Orbital System Recovery](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [U.S. Congress Passes &\#x27;Death Bets Act&\#x27; Banning Prediction-Market Wagers on Death and War](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 adds model coverage, PyTorch 2.15 and new Docker layout](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang v1.0.1 incorporates 2,256 pull requests from 485 contributors and adds support for many new LLM, VLM, rerank, diffusion and VLA models, including Qwen4-35B-A3B, Mistral-Large-4 and NVIDIA Nemotron 3.5 variants. The release requires PyTorch 2.15 for CUDA 13.4 and moves to a per-platform Docker Hub layout, with nightlies separated from releases. Release notes report optimizations including a training-free loop option that runs a model&\#x27;s middle layers more than once—reported to raise gpt-oss-20b at low reasoning effort by 7.6 points on AIME 2025 while using about 40% more reasoning tokens—and online NVFP4 quantization for dense models. They also note that the alpha \`sglang serve &lt;model&gt;\` command can detect hardware and recommend a Cookbook launch command.

github · Fridge003 · Dec 22, 05:08

**「Background」** SGLang is an open-source serving framework that runs LLM, VLM, diffusion, and VLA models across NVIDIA, AMD, Intel, and Arm targets. Because its runtime and images are tied to specific PyTorch and CUDA builds, the v1.0.1 release changes the install path to PyTorch 2.15 for CUDA 13.4 and splits Docker images by platform, with nightly builds kept in separate repositories from releases.

**「Impact」** Upgrading operators must install \`sglang==1.0.1\` with \`--prerelease=allow\` and the CUDA 13.4 PyTorch index \(\`https://download.pytorch.org/whl/cu134\`\) because the release requires PyTorch 2.15. Docker users must update image repositories: AMD images move to \`lmsysorg/sglang-rocm\`, and nightly builds are published separately from releases under \`lmsysorg/sglang-nightly\` and \`lmsysorg/sglang-rocm-nightly\`.

**Tags**: `#SGLang`, `#LLM inference`, `#open source`, `#model support`, `#release`

---

<a id="item-tech-news-2"></a>
### [Samba fixes CVSS 9.8 anonymous memory leak exposing password hashes](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 memory disclosure affecting all versions since 3.4.0. An unauthenticated attacker can read up to 8 KiB of server memory per request, enabling theft of password hashes and possibly takeover of a domain controller. Because leaked passwords remain valid after upgrading, administrators who suspect exposure should rotate the affected credentials; setting &quot;restrict anonymous = 2&quot; only blocks anonymous attacks, not authenticated ones.

telegram · zaihuapd · Dec 22, 06:31

**「Background」** Samba is an open-source implementation of the SMB protocol used for file sharing and, in some deployments, as an Active Directory domain controller. The advisory states that the flaw has existed in every release since 3.4.0 and can be triggered without authentication, placing any exposed Samba service in the affected risk surface.

**「Impact」** Patching alone does not remediate a host where hashes were already captured, since the leaked credentials keep working; administrators must rotate passwords in addition to upgrading. The &quot;restrict anonymous = 2&quot; setting is only a partial mitigation because it does not stop attacks from authenticated sessions.

**Tags**: `#Samba`, `#安全漏洞`, `#开源软件`, `#身份认证`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 fixes 13-year-old uhttpd root command flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt has released 25.12.7 to fix a CVSS 9.8 vulnerability in uhttpd that lets anyone able to reach the router&\#x27;s web interface execute commands as root without logging in. The project said the affected code dates back to 2013 and that all versions containing uhttpd-mod-ubus are affected. Exploitation has been demonstrated only on one build, and the default firewall prevents access from the internet, so an attacker must be on a network that can reach the web interface; the unsupported 24.10 branch has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is OpenWrt&\#x27;s default web server, and the optional uhttpd-mod-ubus package exposes the ubus JSON-RPC endpoint at /ubus that LuCI, OpenWrt&\#x27;s web interface, relies on. The project&\#x27;s release notes describe the flaw as heap corruption in the list method of that endpoint, with the affected code dating back to 2013 and no CVE assigned at the time of the 25.12.7 service release. According to the oss-security advisory, the same release also fixes vulnerabilities in dnsmasq, odhcpd, busybox, hostapd, procd and other components enabled by default.

**「Impact」** Routers with uhttpd-mod-ubus are only remotely exploitable if attackers can reach the web interface, since the default firewall blocks internet access to it; devices exposing LuCI to untrusted networks should be upgraded to 25.12.7. Because 24.10 is end-of-life with no dedicated fix, users on that series would need to move to 25.12, which the project says supports sysupgrade from 24.10 in many cases while preserving configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html">OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can...</a></li>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#安全漏洞`, `#uhttpd`, `#路由器固件`, `#远程代码执行`

---

<a id="item-tech-news-4"></a>
### [Mistral announces Discovery initiative for frontier AI in scientific research](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral announced its Discovery initiative, a program aimed at bringing frontier AI into scientific research through partnerships with major research organizations and industry. The supplied material is program-level and gives no concrete technical results, model version, or availability details, so it describes an announced partnership effort rather than a demonstrated scientific capability.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Earlier CERN partnership」** In October 2026, CERN and Mistral signed a statement of intent establishing a long-term strategic partnership to develop foundation models for scientific discovery, including a model reported as Flare. Mistral Discovery extends that groundwork into a dedicated research team working with partners such as CNRS, INRIA, and CERN.

**「Who gets access」** Access to Discovery runs through the named partners—CNRS, INRIA, universities, CERN, ASML and Samsung—so researchers elsewhere have no stated route into the program. That partner-gated structure parallels OpenAI&\#x27;s Voyager, which offers GPT-Ada to a limited group of companies and research organizations rather than as a general release, meaning labs choosing between the two programs are picking a selective partner channel rather than an open one.

**「Community discussion」** One commenter quoted Mistral&\#x27;s announcement as naming CNRS, INRIA, universities, CERN, ASML, and Samsung as partners and compared the effort to OpenAI&\#x27;s Voyager program, arguing that the main difference may be public perception and trust and that outcomes remain to be seen. Another reported testing a new Mistral &quot;nano&quot; release as an alternative to Qwen 3.8 Flash Next and praised how much capability it packed into a small model.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://www.reuters.com/science/cern-mistral-partner-build-ai-foundation-models-physics-2026-10-15/">CERN and Mistral partner to build Flare, a new AI model for ...</a></li>
<li><a href="https://docs.cubence.com/en/news/2026-12-22/20261222-openai-voyager-gpt-ada">OpenAI launches Voyager to give select partners access to GPT ...</a></li>

</ul>
</details>

**Tags**: `#Mistral AI`, `#AI for science`, `#frontier AI`, `#research partnerships`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [Aurora Linux Beta Targets Apple Silicon M1–M6 Macs](https://aurorasilicon.org/) ⭐️ 7.0/10

The Aurora Linux project has announced a beta for Apple Silicon Macs covering M1 through M6 chips, according to a Hacker News submission linking to the project&\#x27;s announcement. In comments, early users say the earlier alpha builds have been daily-drivable on M1 and M4 MacBook Airs and an M5 Max MacBook Pro, and one reports running the software on an M6 Mac Mini for one to two weeks. Those accounts are user reports rather than independent benchmarks: one M6 user described setup as not painless and said display and GPU issues required patches, and another said M3 models are not yet great for gaming.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Native Linux support on Apple Silicon has largely depended on the long-running Asahi Linux project, while mainline kernel support has been strongest for M1 and M2 machines and Asahi has reached M3 and earlier chips. Aurora Silicon is a separate project whose public beta targets Macs from M1 through M6, a broader range than those existing efforts.

**「Impact」** For Mac owners who want Linux as a daily driver or dual-boot setup, Aurora is now a beta option across M1–M6, but they should verify model-specific display, GPU, and gaming support before committing; the early reports specifically flag rough edges on M6 and M3 systems.

**「Community Discussion」** Several commenters reported strong early usability—one called the alpha experience excellent on M1, M4, and M5 Macs—while others disagreed over Aurora&\#x27;s Omarchy base, with one saying they would not use it and another crediting Omarchy with raising hardware-support expectations. A separate commenter argued that Asahi Linux is falling behind because it disallows LLM-generated code, a viewpoint offered without supporting evidence in the thread.

<details><summary>References</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware support`, `#operating systems`

---

<a id="item-tech-news-6"></a>
### [Anthropic&\#x27;s crypto-notes repository explores verifiable cryptographic lower bounds](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic&\#x27;s GitHub repository anthropics/crypto-notes collects research notes on verifiable lower bounds for cryptographic functions. A note quoted in the discussion describes a theorem stating that, for some c &gt; 0 and all large n, a public-key encryption scheme can be used in n gates but requires more than n\(log n\)^c gates to break. The repository presents research notes rather than an announced practical cryptographic system, and commenters emphasized that the cited bound is too weak for use in cryptography. Existing public-key systems still rely on unproven hardness assumptions, according to the discussion.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Background」** Public-key cryptography generally rests on unproven hardness assumptions—such as the difficulty of integer factoring or lattice problems—rather than on proved lower bounds for the computation needed to break a scheme. Anthropic&\#x27;s repository is explicitly a collection of rough notes and working ideas in cryptography research, so its material is exploratory rather than a finished specification or peer-reviewed result.

**「Impact」** The repository should be read as exploratory research rather than evidence about deployed security: its sample verifiable lower bound is, by the commenter&\#x27;s own description, too weak for cryptography, so practitioners still depend on unproven hardness assumptions rather than proven bounds.

**「Community discussion」** Commenters treated the material as technically interesting but not a breakthrough, with the quoted circuit-size gap described as too weak for practical cryptography. One commenter noted that practical public-key systems rely on assumptions such as the hardness of integer factorization and lattice problems, while others contributed searchable or ranked indexes of the notes.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics / crypto - notes · GitHub</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI-assisted research`, `#provable security`, `#lower bounds`, `#theoretical computer science`

---

<a id="item-tech-news-7"></a>
### [Anthropic pilots 14-day pause on capability research for new models](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic said on December 21 that it had completed its first 14-day post-launch waiting-period pilot for a new frontier model, referred to in the report as Model 8, during which the model was available for safety work but paused for capability research. Preliminary results showed about 0.3% of usage went directly to restricted research, compared with about 12% during the previous frontier model&\#x27;s first 14 days. Anthropic described the pilot as leaving time for human oversight of AI self-improvement and said it sets and interprets the rules itself. According to the report, the waiting period could be extended in future, while legislation has yet to clarify which models and uses the limits cover.

telegram · zaihuapd · Dec 22, 03:43

**「Earlier context」** Anthropic had previously delayed pretraining of its next frontier model by at least six weeks to improve alignment and security, and said it would experiment with a 14-day waiting period before a new model could help develop more powerful successors \(tool-1-3\). CEO Dario Amodei had also proposed a “speed limit” on recursive self-improvement so the latest models cannot immediately start building a successor \(tool-1-2\).

**「Impact」** Organizations planning capability research on a newly launched Anthropic frontier model may need to account for a 14-day delay before starting that work if the pilot becomes standing practice. During the pilot, safety-related work remained permitted, so the restriction applied specifically to capability-research workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://clashreport.com/world/articles/anthropic-expects-ai-to-build-and-improve-itself-by-next-summer-ft-reports-4wu3f8a3mg7">Anthropic Expects Self-Improving AI by Next Summer, FT Report...</a></li>
<li><a href="https://decrypt.co/384274/anthropic-delays-next-ai-models-training-puts-speed-limit-self-improvin">Anthropic Delays Its Next AI Model ’s Training, Puts Speed Limit on...</a></li>

</ul>
</details>

**Tags**: `#AI safety policy`, `#Anthropic`, `#frontier model deployment`, `#AI self-improvement`, `#AI governance`

---

<a id="item-tech-news-8"></a>
### [Meta&\#x27;s Muse Network lets AI agents coordinate schedules](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

Meta reportedly launched Muse Network on December 21, letting a user&\#x27;s Muse AI agent coordinate schedules, make itinerary changes, and follow up directly with friends&\#x27; and colleagues&\#x27; Muse agents. Messages travel over encrypted direct channels rather than a central server; an agent that reads a message cannot send a reply, replies must undergo independent review, and either party can disconnect. Users can view conversations in real time, information beyond existing authorization requires consent first, and a new shared-spaces feature allows inviting others to collaborate. The entry point is the Muse app sidebar, with WhatsApp support also planned.

telegram · zaihuapd · Dec 22, 04:58

**「Background」** Meta introduced Muse as a personal AI agent in September 2026, describing it as a general-purpose assistant that can handle tasks such as sending email or booking travel without technical setup. Muse Network extends that product by connecting a user&\#x27;s Muse to other users&\#x27; Muses for coordination.

**「Verify access scope before connecting」** Before enabling agent-to-agent connections, users should confirm which conversations and data each connection grants, since reporting on Muse&\#x27;s earlier rollout found staff warning that the agent accessed encrypted private messages users did not expect it to review, mixed up conversations, and that its broad reading of permissions could expose non-users&\#x27; data. Coordination also routes schedule details and follow-ups into a contact&\#x27;s Muse agent that the user does not control, so connections should be limited to contacts whose handling of that information is acceptable.

<details><summary>References</summary>
<ul>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for...</a></li>
<li><a href="https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/">As Meta bets big on Muse AI agent, early safety mishaps ...</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/11/muse-privacy-invasions-are-freaking-out-meta-staffers-internal-chats-show/">Muse privacy invasions are freaking out Meta staffers ...</a></li>
<li><a href="https://cybernews.com/ai-news/meta-muse-privacy/">Meta Muse AI agent may expose non-users’ private data | Cybernews</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Meta`, `#agent interoperability`, `#privacy`, `#scheduling`

---

<a id="item-tech-news-9"></a>
### [Git 2.98 speeds large-repo pushes as version jump points to 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 is out with 707 non-merge commits, faster pushes to large repositories, and improved performance for repositories that share objects through alternates. The release also adds a squash subcommand to git history. The version number jumps from 2.56.1 to 2.98 to signal that Git 3.0 is approaching: under the current plan, 3.0 will follow 2.99, make SHA-256 and reftable the defaults for new repositories, and require Rust to build from source, though no date has been set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git has remained in the 2.x series, and the jump to 2.98 is intended to signal that the long-planned 3.0 transition is approaching. Under the current plan, 2.99 will precede 3.0, which is expected to default new repositories to SHA-256 and reftable and to require Rust for source builds, though no release date has been set.

**「Impact」** Developers who build Git from source should plan for a Rust toolchain before 3.0, while users with large repositories or alternates can already benefit from the 2.98 performance work. Because the 3.0 date is undetermined, the announcement sets no immediate migration deadline.

**Tags**: `#Git`, `#版本控制`, `#开源`, `#性能`, `#SHA-256`

---

<a id="item-tech-news-10"></a>
### [Kansas Declares Emergency After AI-Linked Cyberattack Forces Unemployment System Offline](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a disaster emergency on December 21 and signed an executive order temporarily relaxing unemployment benefit filing deadlines after an AI-related cyberattack took the state&\#x27;s unemployment insurance system offline. The state labor department said the Social Security numbers, bank account details and other personal information of people who filed claims between July 1, 2018 and December 9, 2026 may have been exposed. The attack is described as contained, but no timeline has been given for fully restoring the system, and the executive order states that unemployment systems in more than 30 states have been affected by attacks of this kind. The available account is a secondary summary of the executive order and does not specify how AI was used in the intrusion, so the technical mechanism behind the &quot;AI&quot; characterization remains unverified.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas’s disruption is part of a wider wave of cyberattacks against state unemployment insurance systems reported earlier in December. CNBC reported on Dec. 17 that some workers were already facing delays filing unemployment claims or receiving payments, and that the U.S. Department of Labor had commented on the disruptions.

**「Impact on claimants」** Kansas unemployment claimants who filed between July 1, 2018, and December 9, 2026 should treat their Social Security numbers and bank details as potentially exposed and monitor accounts for identity theft or fraudulent activity. Because the online system remains unavailable, weekly benefit payments are being delayed, and the executive order only relaxes late-filing deadlines rather than restoring service.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/17/cyberattacks-unemployment-benefits.html">Cyberattacks delay unemployment benefits in some states .</a></li>
<li><a href="https://www.alexjoneslive.com/2026/12/22/wave-of-cyberattacks-strikes-31-states-sends-kansas-into-state-of-disaster/">Wave Of Cyberattacks Strikes 31 States, Sends... - Alex Jones Live</a></li>
<li><a href="https://amg-news.com/america-under-cyberattack-kansas-disaster-ai-attacks-30-states/">BREAKING! AMERICA UNDER CYBERATTACK — Kansas Declares...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI`, `#data breach`, `#government systems`, `#critical infrastructure`

---

<a id="item-tech-news-11"></a>
### [SpaceX Starship Flight 16 Recovers Both Stages in First Full Orbital System Recovery](https://www.spacex.com/launches/starship-flight-16) ⭐️ 7.0/10

SpaceX&\#x27;s Starship Flight 16 reportedly recovered both the Super Heavy booster and the upper stage, which the source describes as the first complete recovery of an orbital launch system. According to the post, the vehicle lifted off from Pad 2 at SpaceX&\#x27;s Starbase facility in Texas on December 21 and the upper stage returned on December 22. The Super Heavy booster, propelled by 33 Raptor engines, completed hot-staging and a return flight before being caught by the mechanical arms of Tower 2, making it the first V3 booster to complete both launch and return. The Starship upper stage deployed 24 Starlink V3 satellites, then fired its engines to re-enter after roughly 22 hours in space and was also caught by the launch tower&\#x27;s arms. The source is a brief Telegram relay of SpaceX&\#x27;s own material and does not detail flight data or independent verification.

telegram · zaihuapd · Dec 23, 00:58

**「Background」** Starship is a two-stage launch system whose Super Heavy booster and Ship upper stage are designed to return to the launch tower, where mechanical arms catch them. For Flight 16, SpaceX planned a roughly 22.5-hour orbital mission deploying 24 Starlink V3 satellites and attempting catches of both stages, which was described in advance as the first full recovery of an orbital launch system.

**「What it means」** For SpaceX, the reported flight combined orbital satellite deployment with recovery of both stages: the booster is identified as the first V3 vehicle to launch and be caught, and the upper stage returned after a multi-hour mission rather than a short suborbital hop. The source does not state whether either recovered stage will be reflown, so reuse remains unconfirmed.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=0-8PV75fLT4">LIVE: Starship booster catch ; flight 16 ! (21 Dec 2026 ) - YouTube</a></li>
<li><a href="https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-21-2026-starship-launch-double-landing-attempt">SpaceX Starship Flight 16 live updates: Starship Flight 16 ... | Space</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Starship`, `#reusable launch systems`, `#spaceflight`, `#hardware engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Congress Passes &\#x27;Death Bets Act&\#x27; Banning Prediction-Market Wagers on Death and War](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The U.S. Congress passed the Death Bets Act on December 21, barring federally regulated prediction markets such as Kalshi and Polymarket from offering contracts tied to death, assassination, terrorism, war and U.S. military actions. The law applies to firms overseen by the Commodity Futures Trading Commission, which already had authority to block contracts it deemed contrary to the public interest but will now see these categories banned outright.

telegram · zaihuapd · Dec 22, 10:32

**「Background」** Prediction markets such as Kalshi and Polymarket are regulated by the Commodity Futures Trading Commission, which already had authority to block contracts it considers contrary to the public interest; the bill amends the Commodity Exchange Act to make the ban on terrorism, assassination, war and U.S. military-action contracts explicit.

**「What it means」** The ban removes an entire product category from CFTC-regulated platforms such as Kalshi and Polymarket, following a CFTC final rule issued on December 4 that had already set a test for whether event contracts run contrary to the public interest.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usatoday.com/story/news/politics/2026/12/21/death-bets-bill-passes/93340320007/">Congress passes &#x27;Death Bets Act&#x27; to ban prediction market ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/congress-passes-first-prediction-market-bill.html">Congress passes first bill governing prediction markets - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/11/21/prediction-market-regulation-kalshi-cftc.html">Prediction market regulation: Kalshi charges, CFTC moves - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/cftc-prediction-market-event-contract-rule.html">CFTC finalizes rules for reviewing prediction-market event ...</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#regulation`, `#CFTC`, `#U.S. Congress`, `#Kalshi`

---