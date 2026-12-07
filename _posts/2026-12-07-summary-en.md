---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 35 items, 7 important content pieces were selected

---

**Technology News**
1. [Tencent&\#x27;s open-source Hy4 models claim 65 of 140 open math problems](#item-tech-news-1) ⭐️ 8.0/10
2. [Anonymous Lean proof claims resolution of singularities](#item-tech-news-2) ⭐️ 7.0/10
3. [Open-source firmware project targets MediaTek MT7601U USB Wi-Fi adapters](#item-tech-news-3) ⭐️ 7.0/10
4. [NSA Weighs Clearance Rules for AI Cryptography Research](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepMind open-sources Formal Papers with 28,000 Lean 4 formalizations](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz, Labor Reach Preliminary Deal to Keep All German Plants](#item-finance-news-1) ⭐️ 7.0/10
2. [Nasdaq launches five-day, 23-hour trading](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tencent&\#x27;s open-source Hy4 models claim 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent has presented open-source Hy4 models and a multi-agent theorem-proving system called HyProver as reliable research assistants for mathematicians. In Tencent&\#x27;s account, the systems solved 65 of 140 open mathematical benchmark problems: 52 by the standalone Hy4 model and 13 additional ones when Hy4 was paired with HyProver. Those are vendor benchmark claims rather than independently verified results, and the supplied material does not give model versions, licenses, or reproduction details.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Why Lean and multi-agent provers matter here」** Lean is an interactive theorem prover that mechanically checks every step of a formal proof, which makes it both a target output format and an automated feedback signal for LLM proof search. Tencent&\#x27;s Hy4 is an open-weight mixture-of-experts model \(roughly 800B total, 50B active parameters per community discussion\), and HyProver is the multi-agent system layered on top to coordinate proof attempts. Reporting on the announcement describes Hy4 solving 52 problems on its own, with the multi-agent system adding solutions for roughly a dozen more.

**「What to verify before adopting Hy4 for Lean work」** For mathematicians and developers considering Hy4 for formal work, the practical test is Lean formalization rather than open-problem counts: AutoFormBench, a 341-task Lean 4 benchmark whose target statements were formalized and checked by mathematicians, is the kind of evaluation that shows whether a model fits an existing proof workflow. One commenter running a 74-question subset reports Hy4-Flash at 32% versus 74% for Astra 6.2, so teams should reproduce results on their own harness and problem set before treating Tencent&\#x27;s 65-of-140 figure — produced on the vendor&\#x27;s own benchmark — as a measure of day-to-day usefulness.

**「Community discussion」** Commenters were impressed that an 800B-parameter Hy4 model with 50B active parameters performed well relative to much larger models, while others argued the gains come mainly from Lean&\#x27;s trial-and-error feedback loop and the time and tokens spent, making Lean the real star. A commenter running the AutoFormBench Lean formalization benchmark reported Hy4-Flash at 32% on a 74-question subset—behind Astra 6.2 at 74% but ahead of several other models—and another questioned whether open models can reliably solve open math problems.

<details><summary>References</summary>
<ul>
<li><a href="https://candoru.ru/tencent-hy4-hyprover-math-problems/">ИИ-модель Tencent Hy 4 и система HyProver решили 64... - Candoru</a></li>
<li><a href="https://dzen.ru/a/awkJm8d-fTJLon0j">AutoformBench : бенчмарк из 341 задачи на формализацию... | Дзен</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#open-source LLMs`, `#theorem proving`, `#Lean`, `#multi-agent systems`

---

<a id="item-tech-news-2"></a>
### [Anonymous Lean proof claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 7.0/10

An anonymous Lean formalization posted at a math.ias.edu page claims to prove resolution of singularities, but the supplied material provides no independent verification, author attribution, or technical proof details. Commenters describe the claim as potentially significant because Heisuke Hironaka won a Fields Medal for a restricted version and the general problem has remained open for 60 years, while also flagging that verification is unresolved. A Lean Prover Zulip thread is cited for further discussion.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities replaces a singular algebraic variety with a smooth one, classically by repeatedly blowing up along nonsingular subvarieties. Hironaka&\#x27;s 1964 theorem established this in all dimensions over characteristic-zero fields; resolution in positive characteristic is a separate setting that later work has addressed.

**「Verification burden Falls on Readers」** Because the material surfaced as roughly 4.5 million lines of anonymous Lean code that Bhargav Bhatt and János Kollár report compiled over several days, anyone treating it as a proof must first check the formalization for unproven assumptions such as admitted goals or extra axioms rather than relying on compilation alone. The accompanying expositions were described as LLM-generated and explicitly not guaranteed, so mathematicians cannot use them as a substitute for auditing the code itself.

**「Community Discussion」** Commenters see potential significance—one notes Hironaka’s Fields Medal for a restricted case and the problem’s 60-year openness—while another argues the bigger story would be an anonymous non-lab group producing a result that may have required millions of dollars in inference. Others ask whether the algebraic-geometry result bears on singularities in quantum gravity and what exactly makes it important.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://hal.science/hal-02413995/document">Resolution of Singularities : an Introduction.</a></li>
<li><a href="https://runtimewire.com/article/anonymous-sender-claims-a-4-5-million-line-lean-proof-of-resolution-of">Anonymous sender claims a 4.5 million-line Lean proof of ...</a></li>
<li><a href="https://tldr.tech/story/22d2fa3f-0622-492a-a2a0-e85c2289fd24">Anonymous Lean Proof of Resolution of Singularities | TLDR</a></li>

</ul>
</details>

**Tags**: `#Lean theorem prover`, `#formal mathematics`, `#AI theorem proving`, `#algebraic geometry`, `#anonymous proof`

---

<a id="item-tech-news-3"></a>
### [Open-source firmware project targets MediaTek MT7601U USB Wi-Fi adapters](https://github.com/matu6968/open-mt7601u-fw) ⭐️ 7.0/10

A GitHub project called open-mt7601u-fw publishes open-source firmware for MediaTek MT7601U USB Wi-Fi adapters, offering an alternative for embedded-Linux and custom-wireless users working with that older, low-cost chip. The repository is the supplied artifact; no release version, hardware-validation results, or supported-feature matrix was provided, so its practical maturity and compatibility remain unestablished. The project is notable for open-firmware and reverse-engineering work rather than for current-generation Wi-Fi performance.

hackernews · mateusz6768 · Dec 6, 21:33 · [Discussion](https://news.ycombinator.com/item?id=50788025)

**「Background」** USB Wi-Fi adapters such as the MediaTek MT7601U need firmware, loaded by the host driver, before the radio can operate; this project targets that normally proprietary component with an open-source replacement. The MT7601U is an older, low-cost 2.4 GHz part, so the work mainly concerns legacy adapters and embedded Linux use rather than current Wi-Fi hardware.

**「Practical impact」** For developers and owners of MT7601U USB Wi-Fi adapters, the project provides a firmware path they can inspect and modify instead of treating the dongle’s firmware as a black box; MediaTek’s MT7601 driver downloads are designated for business-partner use. The scope is narrow: the hardware is an older, low-cost 802.11n USB 2.0 design, and a commenter notes that the repository currently covers only 2.4 GHz AP mode.

**「Community discussion」** Commenters see possible uses in wake-on-WLAN logic, such as letting a dongle listen for an authenticated knock while the host sleeps, but gbraad cautions that the chip is old, cited as up to 150 Mbps and, according to the repository, limited to 2.4 GHz AP mode, with cheap ESP alternatives available. Others speculate that AI-assisted reverse engineering could make closed firmware less common except where signing keys are fused into silicon; that is an opinion about future trends, not a demonstrated result of this project.

<details><summary>References</summary>
<ul>
<li><a href="https://electronics.alibaba.com/buyingguides/rt5370-vs-mt7601-usb-wifi-adapter-guide">RT5370 vs MT 7601 USB WiFi Adapter Guide</a></li>
<li><a href="https://www.mediatek.com/products/broadband-wifi/mt7601">MediaTek | MT 7601 | Broadband Wi - Fi Legacy Product</a></li>

</ul>
</details>

**Tags**: `#open-source firmware`, `#MediaTek MT7601U`, `#Wi-Fi`, `#reverse engineering`, `#embedded Linux`

---

<a id="item-tech-news-4"></a>
### [NSA Weighs Clearance Rules for AI Cryptography Research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

Reuters reported on Dec. 6, citing two people familiar with the matter, that the NSA is considering restrictions on AI companies&\#x27; cryptography research, including requiring researchers to hold security clearances and giving the agency priority access to major AI-assisted cryptanalysis findings. Google, OpenAI and Anthropic have paused such work at the NSA&\#x27;s request, according to the report. If adopted, the clearance requirement would be the tightest U.S. restriction on cryptographic technology since the 1990s. OpenAI and Anthropic said Saturday that slowing legitimate research would not stop adversaries from making similar discoveries.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** AI-powered cryptography research applies frontier models to the math and implementation of encryption, where a significant finding could expose weaknesses in schemes that protect everyday communications and commerce. The pause at Google, OpenAI and Anthropic came at the NSA&\#x27;s request rather than under a published rule; Reuters&\#x27; sources say the agency is weighing formal restrictions that could include security-clearance requirements and priority access to major discoveries.

**「Impact」** If implemented, the clearance requirement would add a government gatekeeping step for affected AI labs&\#x27; cryptography teams and could delay publication or external collaboration on AI-assisted cryptanalysis; the report does not specify the restrictions&\#x27; scope, timing, or legal basis.

**「Community Discussion」** Commenters drew a parallel to 1990s encryption restrictions and debated whether the NSA&\#x27;s interest implies it already knows of classical weaknesses in widely used schemes. Several questioned the agency&\#x27;s legal authority and warned that clearance requirements could give the government undue control over frontier labs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://economictimes.indiatimes.com/news/international/world-news/google-openai-anthropic-pause-ai-cryptography-research-as-us-nsa-weighs-curbs/articleshow/136511676.cms">Google, OpenAI, Anthropic pause AI cryptography research as ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cryptography`, `#technology policy`, `#NSA`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [DeepMind open-sources Formal Papers with 28,000 Lean 4 formalizations](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, an initial collection of about 28,000 Lean 4 formalizations of mathematics and computer-science papers across 43 repositories. The formalizations are described as AI-generated and kernel-checked by Lean 4. DeepMind flagged 1,109 papers as having &quot;key conclusions refuted&quot; and said it expects errors, with theorem statements possibly deviating from the original papers, so the release is not a uniformly validated corpus.

telegram · zaihuapd · Dec 7, 00:19

**「What Lean 4 kernel-checking means」** Lean 4 is a proof assistant with a small kernel that checks each proof term, so &quot;kernel-checked&quot; means the formal statement and its proof have been machine-verified, not that the formalization matches the original paper&\#x27;s prose or intent. DeepMind&\#x27;s collection is built on PaperLib, described on the project&\#x27;s GitHub page as a shared library of reusable definitions, structures, and theorems.

**「Impact」** Researchers and developers can use the collection as a large source of Lean 4 formalizations, but they should not treat kernel acceptance as validation of a paper&\#x27;s claim: DeepMind says the generated theorem statements may deviate from the originals and that the 1,109 flagged papers likely contain errors, so each formalization needs to be checked against the source paper before being cited or built upon.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#DeepMind`, `#AI for mathematics`, `#open source`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz, Labor Reach Preliminary Deal to Keep All German Plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants open, with the two sides saying the company will invest more than €7 billion \($7.6 billion\) in domestic assembly and parts plants and employees will work 2.5 extra unpaid hours per week.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The 35-hour week being given up is a pillar of Germany&\#x27;s high-wage auto manufacturing model, which Mercedes had warned was losing competitiveness before it froze new German investment in November.

**Tags**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#plant investment`, `#working time`

---

<a id="item-finance-news-2"></a>
### [Nasdaq launches five-day, 23-hour trading](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq launched a five-day, 23-hour trading schedule on Dec. 6 local time \(Dec. 7 Beijing time\), with regular trading running from 22:30 to 05:00 Beijing time and a daily maintenance pause from 09:00 to 10:00.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** Nasdaq announced the expansion in October 2026, saying U.S. equities would trade 23 hours a day, five days a week starting at 9 p.m. ET on Sunday, Dec. 6, 2026.

**「Who is affected」** Investors trading both U.S. and mainland Chinese equities will have overlapping trading windows, making it possible to react to news from one market during the other’s session.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading">Nasdaq Explains: What is 23/5 Trading?</a></li>
<li><a href="https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html">U.S. stock exchanges begin 23 /5 trading , moving ever closer to...</a></li>

</ul>
</details>

**Tags**: `#Nasdaq`, `#trading hours`, `#US equities`, `#market structure`, `#global market overlap`

---