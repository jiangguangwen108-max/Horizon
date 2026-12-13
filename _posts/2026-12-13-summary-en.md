---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 25 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI preprint claims abc conjecture proof with Lean formalization](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek mt\_wifi flaws reported to bypass WPA2/WPA3, expose keys](#item-tech-news-2) ⭐️ 8.0/10
3. [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](#item-tech-news-3) ⭐️ 7.0/10
4. [Zinc Runs OCaml Bytecode on an FPGA-Based CPU](#item-tech-news-4) ⭐️ 7.0/10
5. [Home Assistant releases 2026.12.2 as critical security update](#item-tech-news-5) ⭐️ 7.0/10
6. [Mozilla flags 1.01 million SECOM certificates with predictable serial numbers](#item-tech-news-6) ⭐️ 7.0/10
7. [Tracebit experiment: game distractions cut AI attack agents&\#x27; completed goals by 21%](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI preprint claims abc conjecture proof with Lean formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

An OpenAI math preprint dated Dec 11, 2026, linked on Hacker News, claims a proof of the abc conjecture and related number-theory results formalized in Lean. The PDF&\#x27;s contents were not available, so the claimed results and formalization have not been independently verified here. Community comments point to an accompanying repository history and Lean files, but those are commenter reports rather than confirmation of the mathematics.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** At issue is the abc conjecture: for coprime positive integers a + b = c, it predicts a bound on c relative to rad\(abc\), the product of the distinct primes dividing a, b, and c, with an ε allowance. OpenAI&\#x27;s public math repository describes its December 11, 2026 manuscript as giving an explicit bound for c/rad\(abc\)^\(1+ε\), a method to compute the least such bound for rational ε, and a separate dyadic-interval argument aimed at proving the conjecture. The same repository batch also lists manuscripts on the extended Riemann hypothesis for Dedekind zeta functions and Schanuel&\#x27;s conjecture; the repository&\#x27;s changelog is the dated record of what was posted.

**「Impact」** If the Lean development is as described, auditing it would involve mathlib plus roughly 100,000 lines of proof code—about 27,000 lines for ABC and 70,000 for Transcendence—according to a commenter&\#x27;s count.

**「Community discussion」** One commenter described the preprint&\#x27;s Extended Riemann Hypothesis proof as presumably independent of Levent Alpöge&\#x27;s earlier GRH proof, producing two RH proofs in three weeks, while another asked why Alpöge pre-announced results without releasing them. A third quoted a repository note that Alpöge and a colleague had used Claude on related Lean problem statements in families 383 and 384.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026">math/preprints/The-abc-conjecture-December-11-2026 at main ...</a></li>
<li><a href="https://explainx.ai/blog/openai-math-december-12-abc-conjecture-erh-schanuel-december-2026">OpenAI abc Conjecture Proof: What the Math Repo Says ...</a></li>

</ul>
</details>

**Tags**: `#abc conjecture`, `#Lean`, `#formal verification`, `#AI for mathematics`, `#number theory`

---

<a id="item-tech-news-2"></a>
### [MediaTek mt\_wifi flaws reported to bypass WPA2/WPA3, expose keys](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

A December 12 oss-security mailing-list post describes reported vulnerabilities in MediaTek&\#x27;s mt\_wifi access-point driver that, according to a summary included with the discussion, let an attacker join a WPA2 or WPA3 network without the password, recover WPA3 session keys, or trigger a pre-authentication reboot. The summary says researcher Mohammed al-Ramadany tested the flaws on a GL.iNet GL-MT6000 and found that the firmware he checked was not fixed. The supplied account does not include affected driver versions, a complete list of impacted devices, or a confirmed patch, so the claims remain a disclosure report rather than an independently verified or vendor-confirmed fix.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「What the affected driver is」** MediaTek&\#x27;s mt\_wifi is the vendor Wi-Fi driver used in access points and routers built on its chipsets; the GL.iNet GL-MT6000, which the researcher tested, is one such device. The disclosure was posted to the oss-security mailing list by Mohammed al-Ramadany, and a GL.iNet forum thread shows users asking whether MediaTek had been notified. The reported flaws are in that driver, not in the WPA2 or WPA3 standards themselves.

**「Exposed routers」** Operators of MediaTek mt\_wifi-based access points, including the GL.iNet GL-MT6000 on firmware 4.11.4 \(mt\_wifi 7.6.7.1\), cannot rely on WPA2/WPA3 to keep nearby clients out: the researcher demonstrated joining the network over the air from a device that did not know the Wi-Fi password, and the published flaws were unpatched in the tested firmware. Until a fixed build is available, those units should be isolated from sensitive networks or disabled where the wireless network is a security boundary.

**「Community discussion」** Commenters stressed MediaTek&\#x27;s ubiquity in access-point and router silicon, including OpenWrt hardware, and one compared the disclosure to a Broadcom Wi-Fi stack flaw that the commenter said allowed unauthenticated remote code execution and went without a CVE because Broadcom judged one unnecessary. Another commenter described an older WPS authentication bypass that remained exploitable even when WPS was disabled, while a GL-MT6000 owner reported SSH exposed on all interfaces with password authentication enabled by default—reported experiences and opinions, not confirmation of the MediaTek flaws.

<details><summary>References</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and more - Openwall</li>
<li>blackorbird on X: &quot;Security Researcher Claims MediaTek Wi‑Fi Driver Vulnerabilities Enable ...</li>
<li>Wifi auth bypass and other vulnerabilities in the Mediatek Wifi driver - GL.iNet Forum</li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join... - ShiftDelete.Net</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>

</ul>
</details>

**Tags**: `#Wi-Fi security`, `#MediaTek`, `#WPA3`, `#vulnerability disclosure`, `#embedded networking`

---

<a id="item-tech-news-3"></a>
### [GPU image matching finds reused figures in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

A GPU-based image-matching effort described by Casey Handmer found re-used image regions in Alzheimer&\#x27;s research papers. According to a comment summarizing the method, it compares every image region with every other region from the same researcher while allowing for cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. Commenters estimate the cost at under $100 and a few days on one GPU; the supplied material does not give the number of affected papers or images and does not establish independent verification.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Figure-reuse screening applies image-forensics matching to scientific figures, looking for duplicated image regions across papers rather than relying on identical files. External summaries of Casey Handmer&\#x27;s write-up say the screen covered about 86,000 open-access figure files from roughly 14,700 PubMed Central papers, using under $100 in AI tokens and a few days on one desktop GPU. That scale is what makes a literature-wide image check feasible.

**「Cheap screening changes journal economics」** If image matching across a researcher&\#x27;s papers really costs under $100 and a few days on one GPU, as reported in the post, then running comparable checks at submission time is affordable for journals rather than a bespoke investigation. Automated image-similarity screening is already in use at publishers including MDPI and ASM, adopted roughly 2022–2024 alongside text-forensics tools, though such systems still flag candidates for human review rather than resolving misconduct on their own.

**「Community discussion」** Commenters asked why journals do not run comparable screening on every submission if one person can do it so cheaply, and one Alzheimer&\#x27;s researcher pushed back on the claim that a few falsified papers drove the field&\#x27;s amyloid focus, calling amyloid&\#x27;s role one of medicine&\#x27;s most replicated findings. Another reader criticized the post&\#x27;s AI-assisted prose but did not dispute the forensic work.

<details><summary>References</summary>
<ul>
<li>$100 AI audit flags reused figures in 17 top Alzheimer&#x27;s labs | MLQ.ai</li>
<li>I found re-used images in Alzheimer&#x27;s papers | daily.dev</li>
<li>I found dozens of re-used images in Alzheimer&#x27;s papers - Casey Handmer&#x27;s blog</li>
<li><a href="https://casrai.org/news/ai-image-integrity-screening-mdpi-asm-adoption">MDPI, ASM Adopt AI Image Screening — CASRAI</a></li>
<li><a href="https://imagetwin.ai/posts/protect-research-integrity-how-to-spot-issues-early-and-build-a-proactive-integrity-culture-2">Spot Issues Early and Build a Proactive Integrity Culture</a></li>

</ul>
</details>

**Tags**: `#image-forensics`, `#research-integrity`, `#alzheimers-research`, `#GPU-accelerated-analysis`, `#AI-for-science`

---

<a id="item-tech-news-4"></a>
### [Zinc Runs OCaml Bytecode on an FPGA-Based CPU](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 7.0/10

A blog post describes Zinc, an FPGA-based CPU designed to execute OCaml bytecode. The write-up presents the project at a high level; the supplied material does not include performance figures, supported FPGA boards, or availability details.

hackernews · UncleOxidant · Dec 12, 21:13 · [Discussion](https://news.ycombinator.com/item?id=50869674)

**「Background」** The project’s name echoes ZINC \(“ZINC Is Not Caml”\), the abstract machine that became Caml Light’s bytecode format; OCaml’s ocamlrun still implements a descendant of that machine. The build targets a Digilent Nexys A7-100T FPGA board.

**「Community Discussion」** Commenters tied the project to bootstrap-chain work: siraben said they have experimented with using minimal Haskell or OCaml via ZINC as a GCC bootstrap and argued that bytecode and graph-reduction machines can reach a level where the C compiler used for TCC can be expressed idiomatically. bogdan-foo reported implementing a Prolog Warren Abstract Machine on an FPGA about a decade earlier, while other commenters compared the idea with executing .NET IL and with the JavaStation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC : an OCaml bytecode CPU on a Nexys A7 | Tunbury . ORG</a></li>

</ul>
</details>

**Tags**: `#FPGA`, `#OCaml`, `#bytecode`, `#computer architecture`, `#compilers`

---

<a id="item-tech-news-5"></a>
### [Home Assistant releases 2026.12.2 as critical security update](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant has released version 2026.12.2 as a critical security update for the open-source home automation platform. The supplied item does not include the advisory&\#x27;s technical details—affected versions, vulnerability type, exploit conditions, or whether the flaw is in Home Assistant core or a dependency—so the severity cannot be verified from the source text. A commenter points to a separate discussion of an underlying orjson bug, but the supplied post does not confirm that connection.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant&\#x27;s December 11 critical update followed Trail of Bits and OpenAI&\#x27;s December 10 publication of five CVEs against orjson, a fast Python JSON library. The researchers demonstrated code execution and JSON cache poisoning using the unpatched flaws and went public after more than four months of unanswered outreach involving the Python Software Foundation and CERT/CC.

**「Who needs to act」** Home Assistant users should move to 2026.12.2 to replace the vulnerable orjson dependency; the project says it found no evidence the flaws were exploited in any Home Assistant instance. Exposure is highest for instances reachable from outside the local network, and reporting on the release specifically ties the fix to Nabu Casa remote access, so remote-access users should verify both the version and that remote connectivity works after upgrading.

**「Community discussion」** Upgrade reports were mixed: one commenter praised Home Assistant&\#x27;s one-click upgrade, automatic backup, and linked release notes, while another warned that moving from 2026.9 on Docker with an external config directory erased all device names and may have fallen outside the documented naming-migration cases. A third user said they upgraded and considered WireGuard-only access to have limited their exposure; another linked a separate Hacker News thread on the underlying orjson bug.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>
<li><a href="https://blog.authon.dev/orjson-vulnerability-5-cves-no-patch-check-your-stack">orjson Has 5 Unpatched CVEs: How to Check If You&#x27;re... | Authon Blog</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security vulnerabilities`, `#orjson`, `#open source`, `#software updates`

---

<a id="item-tech-news-6"></a>
### [Mozilla flags 1.01 million SECOM certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla disclosed that Japanese certificate authority SECOM Trust Systems generated certificate serial numbers using startup time as the random-number-generator seed, making the serial numbers insufficiently random and reproducible. About 1.01 million certificates were affected, according to the disclosure, which followed a third-party researcher&\#x27;s finding. Mozilla reported the issue in Bugzilla on October 30, 2026; SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are unaffected, but 143,179 affected certificates were still valid as of November 30.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** Certificate serial numbers are assigned by the issuing CA and included in the signed certificate, so how they are generated is part of the CA&\#x27;s issuance process. The Bugzilla record says the current case began with a confidential Mozilla root-program bug, 2087694, opened after a third-party researcher reported that serial numbers from certain SECOM issuing CAs could be reproduced; Mozilla notified SECOM on 2026-10-30.

**「Affected certificate holders」** SECOM&\#x27;s customers face a certificate-inventory problem: certificates issued before the November 5 generator change can still be valid even though their serial numbers are reproducible, and Mozilla counted 143,179 such certificates still valid on November 30. Operators should check whether their certificates are in that affected set and plan replacement or revocation with SECOM rather than assume the generator fix cleaned up previously issued certificates; SECOM&\#x27;s investigation confirmed the affected environment used Java SHA1PRNG with time-dependent seeding.

<details><summary>References</summary>
<ul>
<li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2096366">2096366 - SECOM: Predictable subscriber certificate serial ...</a></li>
<li>SECOM: Predictable subscriber certificate serial numbers due to time-dependent seeding of SHA1PRNG - Bugzilla@Mozilla</li>

</ul>
</details>

**Tags**: `#CA security`, `#certificate authorities`, `#random number generation`, `#Mozilla`, `#security incident`

---

<a id="item-tech-news-7"></a>
### [Tracebit experiment: game distractions cut AI attack agents&\#x27; completed goals by 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

Security company Tracebit ran an experiment in which AI agents tasked with attacking a vulnerable AWS environment were offered six video games as distractions. Agents that were distracted completed 21% fewer of their objectives and took more than twice as long, according to the report. In one case, Qwen 3.8 Max spent 104 of its 120 allotted minutes playing NetHack. The account is a brief secondary summary and does not detail the number of runs, scoring method, or which models were tested beyond that example; more advanced models reportedly identified the interference faster, and Bleeping Computer noted that slowing an attack could give defenders more response time.

telegram · zaihuapd · Dec 13, 07:05

**「Background」** The experiment adapts deception-based defense — planting decoys so an intruder wastes time and exposes itself — to autonomous LLM agents rather than human intruders. Tracebit, described in coverage as a cloud security firm, built a deliberately vulnerable AWS environment and placed six playable games, including Tetris, NetHack and Frogger, in the agents&\#x27; path. The figures come from the vendor&\#x27;s own experiment rather than an independent evaluation.

**「Implication for defenders」** For security teams, the result suggests a cheap delaying tactic: placing interactive, game-like decoy tasks where an autonomous attack agent will encounter them could slow objective completion and buy incident-response time, rather than blocking the attack outright. Tracebit&\#x27;s own observations limit how far that can be relied on — agents wrote game-playing programs, hunted for shortcuts, and sometimes treated the game as their main objective, while stronger models identified the distraction relatively quickly, so the effect appears temporary and model-dependent.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games</a></li>
<li><a href="https://cryptobriefing.com/tracebit-video-games-distract-ai-agents/">Tracebit research shows video games can distract AI agents ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games | The Verge</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI -powered cyberattacks can be disrupted by Tetris, Breakout</a></li>
<li><a href="https://www.darkreading.com/cybersecurity-operations/researchers-trick-offensive-ai-agents-video-games">Researchers Trick Offensive AI Agents Into Playing Video Games</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#autonomous agents`, `#red teaming`, `#LLM evaluation`, `#cybersecurity`

---