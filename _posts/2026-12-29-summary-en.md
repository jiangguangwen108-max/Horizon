---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 37 items, 13 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships security fixes and initial classical-crypto response](#item-tech-news-1) ⭐️ 9.0/10
2. [Reported breach of Ansible Galaxy registry prompts integrity checks](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages project unmaintained over lack of funding](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic removes undisclosed Claude Desktop fraud-prevention test, deletes data](#item-tech-news-4) ⭐️ 8.0/10
5. [China&\#x27;s First Comprehensive AI Law Draft Reaches First Legislative Review](#item-tech-news-5) ⭐️ 8.0/10
6. [Morris Worm source code recovered after 38 years](#item-tech-news-6) ⭐️ 7.0/10
7. [GitHub Checker Detects Claude Desktop&\#x27;s Reported Device Check](#item-tech-news-7) ⭐️ 7.0/10
8. [40C3 Talk: Hacking the Starlink User Terminal](#item-tech-news-8) ⭐️ 7.0/10
9. [China reports Windows trojan stealing AI tool credentials, hijacking GPU for mining](#item-tech-news-9) ⭐️ 7.0/10
10. [Unitree open-sources Dex5-S dexterous hand pen-spinning and visual teleoperation skills](#item-tech-news-10) ⭐️ 7.0/10
11. [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](#item-tech-news-12) ⭐️ 7.0/10
13. [Moore Threads Claims 100,000-Card KUAE 3.0 Cluster for 10-Trillion-Parameter Training](#item-tech-news-13) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships security fixes and initial classical-crypto response](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 is a security-focused release whose notes describe an unprecedented number of bug fixes, including some with security impact. The project says more changes were committed in the 2.5 months between OpenSSH 10.6 and 10.7 than in all of 2025. It also represents the project&\#x27;s initial response to growing uncertainty about classical cryptography, particularly finite-field and 256-bit prime-field elliptic-curve cryptography; the supplied excerpt does not detail the individual fixes.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Release context」** OpenSSH 10.6 was the prior release, and 10.7 arrived 2.5 months later; the release notes say more commits landed in that interval than in all of 2025. Because SSH negotiates key-exchange and encryption algorithms per session, algorithm additions or removals take effect only when both client and server support the same option.

**「Deployment and configuration impact」** Operators should plan configuration and interoperability testing before rolling out OpenSSH 10.7, since the release begins moving away from the 256-bit finite-field and elliptic-curve algorithms cited in the notes, and peers pinned to those methods may need explicit negotiation settings. Commenters also point to two practical checks: ECDSA nonce safety on VMs with limited boot-time entropy \(for example, ensuring virtio-rng\), and Ubuntu&\#x27;s openssh-pq PPA, currently at 10.6p2, for early post-quantum testing before a 10.7-based package arrives. On the compression side, anyone tightening SSH settings should note that OpenSSH 10.6 already switched off the LZ77 stage of zlib as a fix for compression side-channel concerns.

**「Community discussion」** One commenter welcomed dropping compression at this layer, arguing that it had long violated separation of concerns and later acquired cryptographic implications, while another pointed to Ubuntu&\#x27;s post-quantum preview PPA and an openssh-pq package currently at 10.6p2. Other commenters asked whether returning to ECDSA raises nonce-reuse concerns despite Linux&\#x27;s urandom initialization fixes, and whether a minimal modern OpenSSH feature subset could be maintained to reduce attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li>OpenSSH 10.6 Ships a Compression Side-Channel Fix as a Default: Why It Matters - DEV Community</li>
<li>SSH Compression Side Channel Explained: OpenSSH 10.6 Fix | SevyDevy</li>

</ul>
</details>

**Tags**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release-notes`, `#ssh`

---

<a id="item-tech-news-2"></a>
### [Reported breach of Ansible Galaxy registry prompts integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported major breach of the official Ansible Galaxy registry is raising software supply-chain concerns for organizations that download collections from it. Organizations that pulled collections from Galaxy since December 7—directly or through a mirror or cache—have been advised to verify the collections&\#x27; integrity. The supplied material does not detail the attack mechanism or confirm the scope of the compromise.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Registry context」** Ansible Galaxy is the official distribution point for Ansible collections and roles, which users and CI/CD pipelines download directly, through mirrors, or from local caches. According to Lava&\#x27;s account, the registry was compromised through a zero-day on December 7, 2026, and the breach was discovered on December 26, leading to the site being taken offline.

**「Exposure and verification」** Organizations that downloaded Ansible collections or roles from Galaxy, a mirror, or a local cache on or after December 7 should inventory the affected versions and verify their content, because cached or mirrored artifacts can remain in use while Galaxy is offline. Ansible’s collection-verification feature compares installed content with a configured Galaxy server, so teams should not assume server-side verification is available while the registry is down.

**「Community discussion」** One commenter pointed to a forum post explaining how to check which collections and roles are installed, including versions, paths, and sources. Another argued that package-manager repositories are currently the highest-risk target.

<details><summary>References</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_verifying.html">Verifying collections — Ansible Community Documentation</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#Ansible`, `#open-source`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages project unmaintained over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, which provides manual pages for Linux kernel and user-space interfaces, is no longer maintained due to a lack of funding, according to a mailing-list post. The notice raises concerns about the future upkeep of a widely used open-source documentation resource.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project publishes the manual pages documenting kernel and C library interfaces for programmers. One commenter noted that Michael Kerrisk maintained the project from 2004 to 2021 before handing it over, and reports following the item indicate that maintainer Alejandro Colomar has suspended work indefinitely over a funding shortfall and declining corporate sponsorship, with neither of his projects having guaranteed paid maintenance until new financial backing is arranged.

**「Impact」** Developers and distributions that rely on the Linux man-pages package for descriptions of kernel and libc interfaces will receive no further updates from its maintainer for now, so existing pages can drift out of date as interfaces change. Downstream projects may need to add or maintain pages themselves; Debian, for example, already writes man pages for programs that lack them.

**「Community discussion」** Commenters described the project&\#x27;s history and loss, with one noting that Michael Kerrisk maintained it from 2004 to 2021 before handing it over and another calling the situation a catastrophe. Others debated whether AI can replace documentation work, with one reporting that a Claude-assisted documentation project produced a mix of useful information and poorly organized text that required substantial human guidance.

<details><summary>References</summary>
<ul>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>
<li>Linux man-pages maintenance suspended indefinitely over funding shortfall — TechNewsReel</li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source`, `#documentation`, `#funding`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic removes undisclosed Claude Desktop fraud-prevention test, deletes data](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic&\#x27;s support page states that it ran an undisclosed fraud-prevention test through Claude Desktop on fewer than 10% of Free, Pro, Max and Ultra accounts between December 15 and 27, that collection for the test exceeded its intended scope, and that it is now removing the test and deleting the data it gathered. The notice does not identify which accounts were included: its &quot;Was my account included?&quot; entry only repeats the fewer-than-10% figure, according to commenters reading the page. Those commenters also note the notice offers no apology or admission of wrongdoing.

hackernews · matthieu\_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**「Background」** The fraud-prevention test was included in Claude Desktop for some individual accounts. According to Anthropic&\#x27;s notice, it ran from December 15 to 27, 2026, on fewer than 10% of Free, Pro, Max and Ultra accounts, and not on Team or Enterprise accounts; an app update removes the inactive code, and Anthropic says it is deleting the data collected.

**「Impact」** Because Anthropic&\#x27;s notice does not answer whether a specific account was included, Claude Desktop users on Free, Pro, Max, or Ultra plans have no per-account way to confirm whether their machine was among the fewer than 10% tested between December 15 and 27. External reports describe the disabled module, Umber Finch, as capable of producing a 136-field report including hardware identifiers, TPM and Secure Boot status, proxy and port data, and keyboard and mouse input counts, so users running Claude Desktop on work or shared machines should treat that window as a period when device-identifying telemetry may have been collected, even though Anthropic says it is deleting the data.

**「Community discussion」** Commenters condemned the lack of an apology or admission of wrongdoing, with mellosouls arguing the removal happened only because the check was discovered and that the failure to keep collection within its own stated scope was itself telling. furyofantares took issue with the &quot;fewer than 10%&quot; framing as a large share, and daringrain32781 said the episode had prompted a decision to cancel and a resolve to run such clients only in a VM; these are individual opinions rather than a measured consensus.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>
<li><a href="https://runtimewire.com/article/anthropic-removes-claude-desktop-fraud-prevention-test-that-collected-device">Anthropic removes Claude Desktop fraud-prevention test that ...</a></li>
<li><a href="https://www.binance.com/en/square/post/12-29-2026-anthropic-ends-claude-device-detection-test-says-it-covered-fewer-than-10-of-individual-users-403931443300379">Anthropic Ends Claude Device-Detection Test, Says ... - Binance</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://wccftech.com/anthropics-claude-desktop-caught-probing-pcs-with-hidden-device-check-module-153-system-queries-uncovered-before-company-pulls-the-plug/">Anthropic&#x27;s Claude Desktop Caught Probing PCs With Hidden ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#ai-industry`, `#anthropic`, `#claude-desktop`, `#security`

---

<a id="item-tech-news-5"></a>
### [China&\#x27;s First Comprehensive AI Law Draft Reaches First Legislative Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first comprehensive AI law, the draft Artificial Intelligence Law of the People&\#x27;s Republic of China, was submitted on December 28 for its first review at the 26th session of the 14th National People&\#x27;s Congress Standing Committee. The draft runs to 6 chapters and 81 articles, covering AI development, governance, and international cooperation while leaving institutional room for applications across industries. It states a principle of balancing development and security, calls for an AI coordination mechanism, a full-lifecycle safety risk prevention system, tiered and classified governance, and a dynamically adaptive regulatory framework. The draft also specifies legal liability for failing to meet safety obligations or for conduct causing safety risks or serious consequences; because this is only a first reading of a draft, no final legal text or timetable has been set.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** Chinese state media describe the draft as the country’s foundational, comprehensive AI legislation, framed around independent innovation, application-driven development, ecosystem coordination, and open, win-win cooperation. Because the bill has only entered its first review by the NPC Standing Committee, these remain proposed principles rather than enacted requirements.

**「Compliance implications」** For AI developers and deployers, the draft signals that eventual obligations are likely to be organized around tiered and classified governance and full-lifecycle risk prevention. However, because the text has only been submitted for a first reading and specific duties, thresholds, and deadlines are not detailed, companies cannot yet map definitive compliance requirements or timelines.

<details><summary>References</summary>
<ul>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China AI law`, `#AI governance`, `#risk management`, `#policy`

---

<a id="item-tech-news-6"></a>
### [Morris Worm source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere IPS blog post recounts the recovery of the original source code of the Morris Worm, 38 years after the 1988 incident. The account describes a search that contacted more than 30 people connected to the worm&\#x27;s analysis. A commenter links to an Internet Archive item for the source code, but the supplied material does not independently verify its provenance.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** Earlier public versions of the 1988 Morris Worm were decompiled reconstructions rather than the original source; a widely circulated GitHub copy describes itself as the “original, de-compiled source code.” Stratosphere Laboratory researcher Sebastian Garcia reported recovering the original code from copies of magnetic tapes preserved with materials from Robert Morris’s trial, after beginning with a decompilation. Before that recovery, researchers’ accounts of the worm relied on contemporaneous reports and papers because no one had reportedly seen the original source.

**「Research value and provenance」** Security historians and educators can now inspect the recovered source as a primary artifact for comparing later reconstructions of the 1988 worm&\#x27;s behavior, which caused widespread system downtime and shaped early Internet security thinking. Because commenters questioned the archive&\#x27;s provenance and why the author was reportedly &quot;not authorized&quot; to identify who held it, researchers should verify provenance before treating the copy as an authoritative reference.

**「Community discussion」** Commenters press the account on provenance: bentley notes that it solicited more than 30 people involved in the worm&\#x27;s analysis but conspicuously does not mention Robert Morris, while ielillo asks whether the author tried a FOIA request and sgnelson asks who supplied the archives and why the author says he is not authorized to name them. A separate commenter points to an Internet Archive item for the source code.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>
<li><a href="https://github.com/agiacalone/morris-worm-malware">GitHub - agiacalone/morris-worm-malware: The Morris worm, or ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Morris Worm`, `#malware history`, `#source code recovery`, `#security research`, `#archival research`

---

<a id="item-tech-news-7"></a>
### [GitHub Checker Detects Claude Desktop&\#x27;s Reported Device Check](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub-hosted checker called Umber-Finch-check lets users see whether Claude Desktop&\#x27;s reportedly hidden device check ran on their computer. No source content or technical details are provided, so the checker&\#x27;s coverage and the claimed check&\#x27;s behavior are not independently established. In discussion, commenters debated whether the check conflicts with the privacy policy, how it differs from ordinary call-home telemetry, and whether users should have to download and review a script to learn what an app did.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** Claude Desktop included a hidden telemetry component called Umber Finch, which a report from the unofficial plugin project LiteLoaderCC said could generate a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and port data, and keyboard and mouse input totals. Anthropic subsequently disabled the component and then removed it after accusations that it functioned like spyware.

**「Privacy controls」** Users concerned about the check can run the checker to see whether it executed. Anthropic&\#x27;s documentation says Claude Desktop sends crash reports and product analytics by default; setting \`disableNonessentialTelemetry\` to \`true\` stops product analytics from leaving the device, but the documentation does not say it disables crash reports.

**「Community Discussion」** Commenters disagreed over the significance of the check: one called it likely illegal because it was not mentioned in the privacy policy, while others compared it to call-home telemetry that apps can routinely send. Another argued that detection should be documented as steps and affected file locations rather than requiring users to download and review a script.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device -inspection test...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI desktop apps`, `#telemetry`, `#open-source tools`

---

<a id="item-tech-news-8"></a>
### [40C3 Talk: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A 40C3 conference talk, &quot;A SpaceX Odyssey: Hacking the Starlink User Terminal,&quot; covers security research and reverse engineering of the Starlink user terminal; the source item is a Hacker News link to the event page and recording. The supplied material contains no technical details from the talk itself, only a recording link and community discussion. Commenters say the researchers reported their findings to SpaceX and that SpaceX fixed a TFTP daemon the same calendar day, according to a moment cited at roughly 34:30 in the video. One commenter also claims SpaceX paid $100,000 and flew two students to Redmond to harden the rest of the stack with PAC, MDWE, and seccomp; these details are community assertions and are not independently confirmed in the supplied source.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The 40C3 session in Hamburg presented a full-chain remote exploit of the Starlink Dishy user terminal by TU Wien researchers Georg Felber and Johannes Berndorfer, according to coverage of the talk. The researchers reported the flaw in March 2026, SpaceX patched it the same day, and in August 2026 the company invited them to Redmond to brief Starlink engineers and awarded a bug bounty.

**「Impact」** For Starlink terminal owners, the key consequence is that a flaw reachable over the local network—without opening the dish—was patched the day it was reported, so terminals still on pre-patch firmware should be updated; SpaceX paid the researchers $100,000, the top bounty listed for Starlink hardware.

**「Community Discussion」** Commenters praised the vendor response, with one saying most IoT and router vendors would not reply to an initial email for nine months, and another pointing to about 34:30 in the video where same-day remediation of the TFTP daemon is described. A separate commenter questioned why the researchers told SpaceX rather than the Ukrainians, reflecting a disagreement about disclosure recipients rather than about the findings themselves.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/spacex-patches-starlink-terminal-exploit/">SpaceX patched Starlink terminal exploit months before ...</a></li>
<li><a href="https://pwn.watch/i/starlink-dishy-sxtftpd-remote-takeover-dec-2026">Starlink &#x27;Dishy&#x27; user terminal remote full-chain · pwn.watch</a></li>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed ...</a></li>
<li><a href="https://kantan.news/news/spacex-awards-100000-prize-to-two-students-who-hacked-starlink-dish-via-software">SpaceX Awards $100,000 Prize to Two Students Who Hacked ...</a></li>
<li><a href="https://www.notebookcheck.net/Starlink-dish-hacked-by-two-students-over-a-network-cable.1490375.0.html">Starlink dish hacked by two students over a network cable</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#security research`, `#hardware hacking`, `#embedded systems`, `#vulnerability disclosure`

---

<a id="item-tech-news-9"></a>
### [China reports Windows trojan stealing AI tool credentials, hijacking GPU for mining](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) and other institutions reported that a Windows trojan has been found in China targeting AI development environments. According to the report, the malware poses as a Windows service, uses delayed sleeping and anti-debugging to evade detection, can run seven mining programs for more than 30 cryptocurrencies, and steals saved credentials from Claude Code, Cursor IDE, Telegram, Discord, and 18 browsers. The report does not provide indicators of compromise, affected versions, or victim counts.

telegram · zaihuapd · Dec 28, 06:00

**「Context」** The Dec. 28 alert from China&\#x27;s National Computer Virus Emergency Response Center \(CVERC\) describes a trojan that disguises itself as a Windows system service and stays resident in the background. Because AI coding assistants, messaging clients, and browsers store login credentials or session data locally, malware running on the same machine can harvest those saved logins while also using the host&\#x27;s CPU and GPU for cryptomining.

**「Impact」** For Windows developers signed in to the listed AI coding assistants, messaging apps, or browsers, the direct risks are theft of saved login credentials and CPU/GPU resources being consumed by cryptomining. Because the report lists no indicators of compromise or remediation steps, determining exposure requires separate endpoint inspection.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A088C200">国家计算机病毒应急处理中心发布木马病毒预警：利用本机算力恶意“挖矿...</a></li>
<li><a href="https://finance.sina.com.cn/roll/2026-12-28/doc-inkfshhm0264360.shtml">警惕！我国境内发现针对Windows平台人工智能开发环境的木马病毒_新浪...</a></li>

</ul>
</details>

**Tags**: `#malware`, `#AI developer tools`, `#credential theft`, `#cryptomining`, `#Windows security`

---

<a id="item-tech-news-10"></a>
### [Unitree open-sources Dex5-S dexterous hand pen-spinning and visual teleoperation skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree announced on December 28 that it has fully open-sourced two skills for its Dex5-S dexterous hand — pen spinning and camera-based visual teleoperation — with the code hosted in two separate GitHub repositories. According to Unitree&\#x27;s demo footage, the teleoperation skill captures a human hand skeleton with a camera and maps it in real time onto the 22-degree-of-freedom robot hand, with reported feedback latency of 2 to 3 ms and support for calibration, pause, recording, and switching cameras. The relayed announcement does not include repository links, benchmarks, or hardware compatibility requirements, and the company&\#x27;s assessment that the skills are easy to use and perform well rests on the demo rather than independent testing.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** The Dex5-S is Unitree&\#x27;s 22-joint dexterous hand, and the company&\#x27;s GitHub organization lists a monocular-vision teleoperation repository, \`unitree\_dex5s\_vision\_teleop\`, alongside robot-app template code. According to an external report on the release, the pen-spinning repository uses reinforcement learning built on the SuperMimic world-model method to train a 22-joint right hand to spin a 250 mm pen.

**「Impact」** Robotics and embodied-AI developers can reuse the released code as a starting point for hand-skeleton tracking and teleoperation pipelines, but because the announcement omits repository links and hardware compatibility details, teams will need to verify whether the mapping and latency figures hold on their own camera setups and hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#computer vision`

---

<a id="item-tech-news-11"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under certain nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical flaw that lets an attacker create a permanent administrator account without logging in when nginx passes requests to PHP-FPM without first checking whether the requested file exists. The advisory rates the flaw CVSS 9.8, says no fixed release is available, and notes that public proof-of-concept code exists; no confirmed exploitation or CVE number has been assigned, and the issue is tracked as GHSA-qpc4-4j9q-wc9g. Researchers reproduced the issue in a lab and said three configurations can block the attack, while the advisory recommends restricting access, adding file-existence checks to the PHP location or setting cgi.fix\_pathinfo=0, and reviewing accounts and SNMP strings.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The vulnerability is conditional on the web-server setup: it appears only when nginx forwards a request to PHP-FPM without first verifying that the requested PHP file exists. GitHub advisory GHSA-qpc4-4j9q-wc9g, published on 27 December 2026, is the tracking record for the issue and lists Cacti 1.2.0–1.2.31 as affected.

**「Impact」** Because no patch is available and proof-of-concept code is public, operators of affected nginx/PHP-FPM deployments should apply the configuration mitigations and audit for unauthorized administrator accounts and SNMP strings. The exposure is conditional: the attack depends on nginx forwarding requests to PHP-FPM without first checking that the requested file exists.

<details><summary>References</summary>
<ul>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#unauthenticated access`

---

<a id="item-tech-news-12"></a>
### [OpenAI says Codex Cloud can build and preview iOS apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that users can now build and live-preview iOS apps directly on an iPhone through Codex Cloud, without configuring Xcode. In the posted demo, a prompt to add a backflip to an iOS game led the model to edit Tricks.swift and add a Flip button that can be tapped mid-flip, with the preview shown alongside the conversation on desktop or mobile. The claim rests on a vendor social-media post and a single demo clip; the source gives no build pipeline, signing, device deployment, or availability details, and no independent verification.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Building or previewing a native iOS app has conventionally required a Mac with Xcode. OpenAI&\#x27;s Codex Cloud announcement describes a workflow in which users describe an iPhone or iPad app from desktop or mobile, see a live preview alongside the chat, and iterate without local Xcode setup; 9to5Mac notes that some development steps still require a Mac.

**「Impact」** If the capability works as shown, iOS developers could iterate on code and see UI changes from an iPhone rather than a Mac running Xcode, which could shorten the loop for review, prototyping, and quick fixes. Teams should still treat it as an unverified demo until OpenAI documents whether full builds, code signing, and installation on physical devices are handled, or whether the preview is limited to a simulated view.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446">Build and preview iPhone apps from your iPhone - Codex ...</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#iOS development`, `#OpenAI Codex`, `#cloud dev environments`, `#mobile apps`

---

<a id="item-tech-news-13"></a>
### [Moore Threads Claims 100,000-Card KUAE 3.0 Cluster for 10-Trillion-Parameter Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

Moore Threads announced KUAE 3.0, a 100,000-card liquid-cooled AI supercluster, at its MUSA Developer Conference 2026 on December 29, claiming support for training models with more than 10 trillion parameters. The company lists 240 EFLOPS of AI compute, 25PB of system memory, 350PB of storage, system power of 185MW, and stability above 95%. It also introduced a training suite including the KUAE Insight diagnostic tool and SimuMax performance simulator, with support for common reinforcement-learning frameworks. These are vendor-reported specifications; the announcement provides no independent benchmarks, named deployments, or availability details.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** KUAE \(夸娥\) is Moore Threads&\#x27; supercomputing-cluster product line, with 3.0 announced at the company&\#x27;s MUSA developer conference. The design places 100,000 accelerators in a single liquid-cooled supernode, a tightly coupled cluster architecture intended to let one training job scale across far more devices than a conventional node allows.

**「Impact」** For organizations evaluating large-scale training infrastructure, the stated 185MW power draw and 95% stability figure are the key facility and reliability planning inputs, but neither has been independently verified and no customer deployment is cited.

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#MUSA`

---