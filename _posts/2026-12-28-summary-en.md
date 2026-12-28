---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 31 items, 9 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 progress report covers Apple Silicon reverse engineering](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Starts Early Mass Production of HBM4E, Led by 8-Layer 32 GB](#item-tech-news-2) ⭐️ 8.0/10
3. [Essay Warns AI Control Could Concentrate Among a Few Corporations](#item-tech-news-3) ⭐️ 7.0/10
4. [JSON Huang: a GPU JSON parsing algorithm and pleasant library](#item-tech-news-4) ⭐️ 7.0/10
5. [Reduced-Round SHA-512 Collision Attack Reaches 38 of 80 Rounds](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia AI chips take 6–9% of global EUV capacity, up from 1%](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI claims its AI proved stronger BSD conjecture, pending review](#item-tech-news-7) ⭐️ 7.0/10
8. [Trump won&\#x27;t sign chip export control bill but declines to veto it](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [中国前11个月工业企业利润同比增长14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 progress report covers Apple Silicon reverse engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux has published its 7.4 progress report, documenting continued reverse-engineering and hardware-support work for running Linux on Apple Silicon. The available analysis characterizes the update as incremental rather than a major breakthrough. The report&\#x27;s full contents were not supplied, so specific hardware additions, fixes, and availability cannot be verified.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux publishes periodic progress reports documenting its kernel and hardware-support work for Apple Silicon; the Linux 7.4 report describes new upstream kernel patches. It notes that workarounds for a behavior seen on all supported Apple SoCs were already in the kernel for M1 and M2 systems, while newer patches include initial M5 family DeviceTrees.

**「Community discussion」** Commenters praised the report&\#x27;s technical depth, particularly its explanation of the Apple trackpad and Taptic Engine and its coverage of audio sample-rate reverse engineering. One user reported preferring Asahi Linux over Aurora Silicon for NixOS on an M1 Pro, while another said they are waiting for Touch ID support before installing; a separate commenter asked for a comparison of the various Linux-on-ARM-Mac projects.

<details><summary>References</summary>
<ul>
<li>Progress Report: Linux 7.4 - Asahi Linux</li>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Linux on Apple Silicon`, `#reverse engineering`, `#hardware support`, `#open source`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Starts Early Mass Production of HBM4E, Led by 8-Layer 32 GB](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix said on December 27 that it has completed development of HBM4E, its next-generation AI DRAM, and has begun mass production ahead of its original schedule, starting with an 8-layer 32 GB version built from eight vertically stacked 32 Gb DRAM dies. The device uses sixth-generation 10nm-class DRAM, a 12nm base die and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than the previous HBM4 generation. The company began sampling a 12-layer 48 GB variant in June, and Bloomberg frames the accelerated ramp as part of intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** HBM is stacked DRAM designed to feed AI accelerators with high bandwidth, and HBM4E is SK Hynix&\#x27;s successor to HBM4. SK Hynix had already begun sampling a 12-layer, 48 GB HBM4E variant in June, while the 8-layer, 32 GB configuration is the first version to enter volume production.

**「Availability Gap for the Denser Stack」** Volume supply of HBM4E initially covers only the 8-layer 32 GB configuration, so designers wanting the higher-capacity 48 GB stack must still rely on samples that SK Hynix has been shipping since June rather than mass-produced parts.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory/DRAM`, `#semiconductor packaging`, `#AI hardware`

---

<a id="item-tech-news-3"></a>
### [Essay Warns AI Control Could Concentrate Among a Few Corporations](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange&\#x27;s essay “Pulling up the ladder, locking down the future” argues that control over advanced AI could become concentrated among a few corporations, limiting public access and constraining research by outsiders. It is an opinion piece, not a report of a new capability, release, or measured result. The core concern is that access to frontier models could depend on corporate permission rather than being broadly available.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**「Background」** The debate turns on platform dependence: advanced models are expensive to build and are often used through company-controlled products and terms, so decisions about who may use them shape what independent researchers and smaller developers can do. The essay places that access question in the broader context of concentrated power over AI.

**「Community Discussion」** One commenter warned that if control remains with a handful of US corporations, research could come to require employment at one of them, pointing to a screenshot of Terence Tao asking an open model math questions. Another argued that independence is a more realistic goal than equality: the practical defense against an AI lab&\#x27;s rules is being ready to switch to another model, not competing with the lab.

**Tags**: `#AI access`, `#open models`, `#tech regulation`, `#power concentration`, `#platform independence`

---

<a id="item-tech-news-4"></a>
### [JSON Huang: a GPU JSON parsing algorithm and pleasant library](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

Matthew \(\`matthewmatthew\`\) published “JSON Huang,” a technical explainer on parsing JSON on GPUs, together with his open-source library \`pleasant\`. The post focuses on the underlying algorithm—including parallel prefix sums and a state-machine formulation—and presents \`pleasant\` as a demonstration rather than publishing benchmark comparisons. The author says he is working locally to make the parser outperform simdjson in raw throughput and energy efficiency, using \`graph.profile\(\)\` to guide GPU-time optimizations.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** GPU-based JSON parsing already has prior art: AutomataLab&\#x27;s cuJSON is presented as a highly parallel JSON parser built on an algorithm specifically tailored for GPUs, challenging the conventional view that branch-heavy parsing is ill-suited to GPU execution. The current post&\#x27;s algorithm and library therefore sit alongside existing GPU JSON parser research rather than introducing the first such approach.

**「Impact」** Developers evaluating GPU JSON parsing should treat the article as an algorithmic demonstration until transfer-aware benchmarks are available: commenters note that launch and data-transfer overhead can erase gains for small documents, leaving large files or batches that remain on the GPU as the more plausible target.

**「Community Discussion」** Commenters raised prior work and alternatives: \`yangrq\` asked whether the approach re-invents cuJSON, a GPU JSON parser with an ASPLOS paper, while \`ashvardanian\` said StringZilla v6’s release candidate already includes SIMD CPU and GPU backends for NVIDIA, AMD, and Apple hardware. \`resarytrew\` argued that small documents are unlikely to benefit from GPU parsing and that transfer-aware measurements are needed to find the crossover point for large files and batches.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#parsing algorithms`, `#performance engineering`, `#open-source libraries`

---

<a id="item-tech-news-5"></a>
### [Reduced-Round SHA-512 Collision Attack Reaches 38 of 80 Rounds](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new preprint reports improved collision attacks against reduced-round SHA-512, reaching 38 of the algorithm&\#x27;s 80 rounds at substantially lower cost and claiming applicability to 38–39 rounds of SHA-256. The work does not break full-round SHA-512 or SHA-256 as deployed, and its practical effect on existing systems is limited. The item is a preprint, so the claimed cost reductions and SHA-256 extension have not been independently confirmed here.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is the 64-bit member of NIST&\#x27;s SHA-2 hash family and runs for 80 steps; cryptanalysis papers commonly study collision resistance on step-reduced versions to assess its remaining security margin. The new preprint from Hongbo Yu and colleagues reports improved attacks on 38-step SHA-512 and claims applicability to 38-39 steps of SHA-256, rather than a break of the deployed full-round algorithms.

**「Impact」** The immediate consequence for deployed systems is none: full 80-round SHA-512 and SHA-256 remain unbroken, so operators have no evidence-based reason to migrate on the basis of this result. The finding matters primarily to cryptanalysts tracking security margins and to anyone assessing how quickly reduced-round collision techniques are advancing.

**「Community Discussion」** Commenters emphasized that 38 rounds is less than half of SHA-512&\#x27;s 80 rounds, with one saying known attacks already reach 57 rounds and another pointing to the sharp cost increase from 2^53.58 to 2^93.01 compressions between 38 and 39 rounds as the most interesting result. One commenter argued for larger security margins, while others cautioned against treating the preprint as a break of a deployed algorithm.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#sha-512`, `#cryptanalysis`, `#collision-attacks`, `#security`

---

<a id="item-tech-news-6"></a>
### [Nvidia AI chips take 6–9% of global EUV capacity, up from 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia&\#x27;s AI chips now account for 6–9% of global EUV lithography capacity, according to Epoch AI data cited in the item, up from 1% in 2023. The figure quantifies Nvidia&\#x27;s growing footprint in leading-edge semiconductor production, though the supplied material is a brief data insight and does not include its underlying methodology.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme-ultraviolet lithography patterns the finest features on leading-edge chips using very short-wavelength light, making EUV scanner capacity a scarce, closely watched input for advanced logic and memory production. Epoch AI&\#x27;s chart, updated on 22 December 2026, tracks how much of that global capacity Nvidia&\#x27;s AI chips absorb against a 2023 baseline of roughly 1%.

**「Impact」** Because EUV lithography is shared across leading-edge logic and memory production, Nvidia&\#x27;s rising share means its AI accelerators now claim a larger portion of capacity that other chipmakers also depend on, making lithography allocation a more material supply concern for AI hardware.

**「Community discussion」** Commenters debated what consumes the rest of EUV capacity, with one asserting that HBM production accounts for a large share and another asking what beyond CPUs, GPUs, and Bitcoin miners uses the remaining capacity. Another argued that ASML&\#x27;s position as the sole supplier makes the supply chain vulnerable.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#HBM`

---

<a id="item-tech-news-7"></a>
### [OpenAI claims its AI proved stronger BSD conjecture, pending review](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize Problems, and has posted the work on GitHub. The claim comes six days after the company proposed a proof of a weaker form on December 19; both proofs still require independent review and verification. The model introduced two new mathematical theories during the work, one of which alone spans four companion long papers, and London mathematics professor Abhishek Saha said this shows signs resembling recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture links the rank of an elliptic curve over the rationals to the behavior of its L-function at s = 1; stronger formulations sharpen this into a precise formula for the L-function&\#x27;s leading coefficient. It is one of mathematics&\#x27; seven Millennium Prize Problems. The source reports that OpenAI announced a proof of a weaker form on December 19, six days before this stronger claim.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#mathematical research`, `#verification`

---

<a id="item-tech-news-8"></a>
### [Trump won&\#x27;t sign chip export control bill but declines to veto it](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

President Trump said he would not sign the Export Control Modernization Act — described in the relayed account as a &quot;2026&quot; act — calling it unnecessary and harmful to U.S.-China relations, but said he would not veto it, letting it become law without his signature; the account gives an effective date of January 1, 2027 in the body while the headline says January 1, and these inconsistencies should be checked against the primary text. According to the account, the bill would write specific chip thresholds such as total processing performance and DRAM bandwidth into federal law, barring exports of top-tier AI parts such as Nvidia&\#x27;s Blackwell-class chips to China and pushing any easing to a congressional amendment. It would also require location-verification security mechanisms on controlled chips to track hardware flows, direct the Commerce Department to issue a final rule within 60 days licensing remote access by entities of concern to U.S.-controlled AI chips via foreign cloud data centers, bar foundries from diverting capacity serving U.S. customers, and cap cumulative shipments of covered chips to China and Macau at 50% of U.S. domestic deliveries. The account further says controls would reach critical equipment such as ASML lithography and Tokyo Electron tools — including maintenance and technical service on already-sold machines — require allies to align rules within 150 days \(extendable by 90\) or face broader U.S. extraterritorial enforcement, exempt Samsung and SK Hynix memory fabs in China with annual license applications, target unauthorized &quot;model distillation&quot; extraction attacks, raise civil penalties from $300,000 to $1.2 million or four times the transaction value, and require 15 days&\#x27; congressional notice before export licenses are granted.

telegram · zaihuapd · Dec 28, 01:01

**「Earlier export controls and the bill&\#x27;s scope」** Previously, U.S. restrictions on advanced AI-chip exports to China relied largely on Commerce Department administrative rules, which the executive branch could tighten or loosen without Congress. The Export Control Modernization Act would instead write specific chip-performance thresholds into federal law and reportedly combines the AI OVERWATCH, Chip Security and MATCH proposals, including location-verification requirements for exported chips.

**「Impact」** Exporters, cloud providers and foundries serving China would shift from discretionary administrative rules to statutory limits, with per-transaction licensing replacing blanket general licenses and any relaxation requiring Congress rather than a Commerce Department rule change. The European Commission and the Dutch government objected to the extraterritorial provisions, so allied equipment makers and their customers may face conflicting U.S. and national servicing rules; companies handling covered AI chips should expect location-tracking requirements and a 15-day congressional review window before licenses issue.

<details><summary>References</summary>
<ul>
<li><a href="https://en.haberler.com/the-nvidia-boss-s-forbidden-love-scandal-became-2363774/">The Nvidia boss&#x27;s forbidden love scandal became law.</a></li>

</ul>
</details>

**Tags**: `#semiconductor export controls`, `#AI chips`, `#Nvidia`, `#US-China tech policy`, `#supply chain`

---

## Financial News

<a id="item-finance-news-1"></a>
### [中国前11个月工业企业利润同比增长14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局数据显示，2026年前11个月中国工业企业利润同比增长14.8%，至7.45万亿元人民币；其中电子设备制造商利润同比增长103.1%，统计局称人工智能相关设备的持续需求带动了利润增长。

telegram · zaihuapd · Dec 27, 04:27

**「背景」** 国家统计局11月27日公布的数据显示，1至10月规模以上工业企业利润同比增长16.0%，表明前11个月的增速较前三季度有所放缓；而1至5月计算机、通信和其他电子设备制造业利润已同比增长103.9%，说明电子行业利润翻倍并非11月单月新出现的现象。

<details><summary>References</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2026-06-28/4439799.html">m.nbd.com.cn/articles/ 2026 -06-28/4439799.html</a></li>
<li><a href="http://ah.news.cn/20261129/92635a6e3ddf4ace8b1d7f2e182a7dc8/c.html">三个维度透视前10个 月 规上 工 业 利 润 走势-新华网</a></li>

</ul>
</details>

**Tags**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#AI demand`, `#macroeconomic data`

---