---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 39 items, 13 important content pieces were selected

---

**Technology News**
1. [.NET Framework ASP.NET/IIS flaw allows unauthenticated remote code execution](#item-tech-news-1) ⭐️ 8.0/10
2. [Cisco Secure Email Gateway has exploited unauthenticated root RCE](#item-tech-news-2) ⭐️ 8.0/10
3. [Researchers claim q-stability proof for Boolean functions, verified in Lean 4](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare withdraws 1.1.1.1 DNS resolver from Belgium](#item-tech-news-4) ⭐️ 7.0/10
5. [Meta releases universal brain encoder for five devices, 113k hours](#item-tech-news-5) ⭐️ 7.0/10
6. [Fortinet confirms exploited FortiManager authentication bypass rated CVSS 9.6](#item-tech-news-6) ⭐️ 7.0/10
7. [Weight Space Labs&\#x27; Theta trains a VAE directly on network weights](#item-tech-news-7) ⭐️ 7.0/10
8. [Draft bill from Rep. Sara Jacobs proposes strict liability for frontier AI developers](#item-tech-news-8) ⭐️ 7.0/10
9. [Filing alleges Amodei approved torrenting 5M LibGen books](#item-tech-news-9) ⭐️ 7.0/10
10. [Datasette plugin runs local Qwen models via llama.cpp for data apps](#item-tech-news-10) ⭐️ 7.0/10
11. [OpenAI&\#x27;s textGrain watermark detects about 90% of unedited GPT-5.4 text](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Evergrande Real Estate administrators report 1.06 trillion yuan in claims](#item-finance-news-1) ⭐️ 8.0/10
2. [Nvidia Files Delayed 10-Q, Cuts CEO Base Salary to $1](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [.NET Framework ASP.NET/IIS flaw allows unauthenticated remote code execution](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A critical unauthenticated remote code execution vulnerability in .NET Framework&\#x27;s ASP.NET/IIS pipeline affects organizations still running legacy Framework applications; .NET Core and .NET 5 and later are unaffected. Exploitation details are conflicting: the linked page said there was no exploitation as of December 8, while a commenter said the UK NCSC was aware of active exploitation. The supplied material does not include a CVE identifier, specific affected Framework versions, or patch information.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Legacy runtime exposure」** .NET Framework is the older runtime behind many ASP.NET applications hosted on IIS, while .NET Core and .NET 5+ are separate runtimes that the reported flaw does not affect. One commenter noted that IIS can enable .NET Framework support by default, including on a default website, even when the applications themselves target .NET Core.

**「Impact」** Because the flaw is under active exploitation — the UK NCSC confirmed attacks on December 9 and CISA added CVE-2026-142748 to its Known Exploited Vulnerabilities catalog the same day — operators of IIS servers with classic ASP.NET enabled should treat exposure as urgent, following guidance to patch, restart IIS, and hunt for signs of compromise. Applications moved to .NET Core or .NET 5 and later are not affected by the Framework runtime flaw, but IIS&\#x27;s default website can leave the old Framework enabled even on servers whose own apps target newer .NET.

**「Community Discussion」** Commenters reported probes against an IIS default website where .NET Framework was enabled even though their applications run on .NET Core, and one said a friend&\#x27;s company was hit. Others raised migration barriers for ASP.NET Razor Pages and WCF, while some said patching alone may be insufficient for exposed services and favored managed WAFs or managed hosting.

<details><summary>References</summary>
<ul>
<li>Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET | National Cyber Security Centre</li>
<li>How to fix NemesIIS: patch, restart, hunt | Qualys</li>
<li>CVE-2026-142748: NCSC Warns of Active Attacks on Classic ASP.NET Servers</li>

</ul>
</details>

**Tags**: `#.NET Framework`, `#ASP.NET`, `#IIS`, `#Remote Code Execution`, `#Security Vulnerability`

---

<a id="item-tech-news-2"></a>
### [Cisco Secure Email Gateway has exploited unauthenticated root RCE](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

Cisco Secure Email Gateway is affected by an unauthenticated root remote code execution vulnerability that is reportedly under active exploitation, according to the supplied item. The item does not include technical exploit detail, an affected-release list, or fixed-version information, so the practical scope cannot be confirmed from the source. It frames patching as urgent for enterprise email administrators.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**「Context: an edge appliance with a repeat record」** Cisco Secure Email Gateway is the mail-security appliance line Cisco gained through its acquisition of IronPort; it sits inline at the network perimeter inspecting inbound and outbound mail, so a root-level flaw there is reachable by anyone who can send a message. In the supplied discussion, one commenter counted three earlier root-level CVEs in Cisco&\#x27;s email products within less than a year \(CVE-2025-20393, CVE-2026-76461, CVE-2026-76519\), framing this as a recurring pattern rather than an isolated bug; that count is a community claim, not something the item&\#x27;s source material confirms.

**「Impact」** For an affected deployment, an unauthenticated root flaw means an attacker who can reach the vulnerable service could execute code with the gateway&\#x27;s highest privileges, making exposed service interfaces the immediate operational concern. The supplied item does not specify which releases are affected or which fix to apply, so administrators cannot confirm remediation from this item alone.

**「Community discussion」** Commenters framed the flaw as part of a pattern: neom counted the current issue as the fourth root-level problem in Cisco email products in under a year, citing CVE-2025-20393, CVE-2026-76461, and CVE-2026-76519, while tmn007 attributed the trend to reduced staffing after Cisco&\#x27;s IronPort acquisition. Another commenter asked whether such enterprise-product bugs are found through broad scanning, fuzzing, or AI rather than targeted research.

**Tags**: `#Cisco`, `#security vulnerability`, `#remote code execution`, `#active exploitation`, `#email gateway`

---

<a id="item-tech-news-3"></a>
### [Researchers claim q-stability proof for Boolean functions, verified in Lean 4](https://arxiv.org/abs/2612.11578) ⭐️ 8.0/10

Adel Javanmard, Vahab Mirrokni, and David P. Woodruff posted a paper to arXiv on December 7, 2026, claiming to prove the symmetric q-stability conjecture for Boolean functions for q∈\[1/2,9\] and correlation coefficient ρ∈\[-1,1\]. The paper says the theorem has been formalized in Lean 4, with code released in a google-research GitHub repository, and that the endpoints q=1/2 and q=9 cannot be relaxed further. The claim comes from the authors and has not been independently confirmed in the supplied material.

telegram · zaihuapd · Dec 10, 08:30

**「Background」** Boolean functions are functions on bit strings, and the conjecture concerns their symmetric q-stability as a parameter q and correlation coefficient ρ vary. Lean 4 is a proof assistant: a formalization encodes definitions and proof steps so a machine can check them, which is the role the authors say it plays here alongside the arXiv paper.

**「What the claimed proof changes for users」** Groups that currently cite symmetric q-stability as a conjecture inside q∈\[1/2,9\] would need to re-check how their results depend on it before restating them as unconditional: the claim rests on a preprint, and the Lean 4 development has to be built and checked at the repository&\#x27;s pinned toolchain before it counts as machine-verified. Because the authors state that the endpoints q=1/2 and q=9 cannot be relaxed, the argument offers no route to extending the interval beyond that range.

**Tags**: `#Boolean functions`, `#q-stability`, `#Lean 4`, `#formal verification`, `#theoretical computer science`

---

<a id="item-tech-news-4"></a>
### [Cloudflare withdraws 1.1.1.1 DNS resolver from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) ⭐️ 7.0/10

Cloudflare is withdrawing its 1.1.1.1 public DNS resolver from Belgium, a forced move that affects Belgian users of the widely used service and has implications for DNS privacy, censorship, and network routing. The supplied material does not identify the legal order, its terms, or a timeline for the withdrawal. The company&\#x27;s blog post is the primary account, but no source text was available to verify further technical details.

hackernews · janee · Dec 10, 10:10 · [Discussion](https://news.ycombinator.com/item?id=50836021)

**「Background」** Cloudflare&\#x27;s 1.1.1.1 is a public DNS resolver that answers domain-name queries for end users, a separate layer from the websites and content-delivery services that use Cloudflare. A country-level restriction on that resolver therefore affects how Belgian users and networks look up sites, not whether those sites are hosted on Cloudflare. The supplied item does not include the primary source text, so the specific legal basis and scope of the reported withdrawal are not established here.

**「Replacement resolvers for Belgian users」** Belgian users who relied on 1.1.1.1 will need to reconfigure their DNS to a different resolver, and the practical substitutes cited are European-operated encrypted services: DNS4EU, an EU-co-funded public resolver that external reviews describe as a free, GDPR-oriented alternative to Cloudflare and Google offering DoH and DoT, and Denmark&\#x27;s UncensoredDNS, which supports DNS over TLS and DNS over HTTPS. One commenter also noted that Cloudflare&\#x27;s IPv6 resolver address was not blocked, though that is a community observation rather than a stated Cloudflare position.

**「Community discussion」** Commenters pointed Belgian users to alternatives such as the EU-funded DNS4EU service and Cloudflare&\#x27;s IPv6 resolver, which one said is not blocked. One commenter disputed the argument that country-specific website blocking would be far more technically difficult than withdrawing the resolver, arguing Cloudflare likely wants to avoid setting a precedent for similar legal requests.

<details><summary>References</summary>
<ul>
<li>European alternatives to 1.1.1.1 | European Alternatives</li>
<li>DNS4EU Review: Privacy, DNS Addresses, DoH, DoT and Alternatives</li>

</ul>
</details>

**Tags**: `#DNS`, `#Cloudflare`, `#internet censorship`, `#Belgium`, `#network infrastructure`

---

<a id="item-tech-news-5"></a>
### [Meta releases universal brain encoder for five devices, 113k hours](https://github.com/facebookresearch/universal-brain) ⭐️ 7.0/10

Meta Research has published a universal brain-activity encoder intended to work across five brain devices, built from 113k hours of data. The release is a research code repository on GitHub, not a described consumer or medical product. The supplied material does not include comparative benchmark results, named device compatibility, or deployment plans, so the practical advantage over device-specific models is not established here.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**「Why cross-device brain encoding is hard」** Brain-activity encoders apply the self-supervised pretraining recipe — learn reusable representations from large volumes of unlabeled recordings — to neural signals, and earlier work has generally trained a separate model per device or dataset. A single encoder spanning several devices is difficult because recording modalities differ in electrode configuration, sampling rate, and signal statistics, so the shared representation must absorb that mismatch rather than exploit one rig&\#x27;s idiosyncrasies. The supplied material does not identify the five devices or provide benchmark comparisons.

**「Who can use it」** Because Meta published the encoder as open code covering five device types, research groups can fine-tune a single shared representation across different headsets and lab rigs instead of training a separate model per device. The item supplies no benchmark comparisons, per-device accuracy figures, or deployment details, so anyone adopting it should verify device-specific preprocessing and alignment requirements before assuming the encoder transfers cleanly across hardware.

**「Community discussion」** Commenters pushed back on thought-reading framings, with utopiah arguing the work concerns brain activity rather than thoughts and niemandhier noting that reconstructing activity from far-field dipole signals is underdetermined and comparing it to unsuccessful cardiac reconstruction. Others asked whether consumer hardware can record such signals or whether medical-grade equipment is required.

**Tags**: `#brain-computer interfaces`, `#machine learning`, `#neuroscience`, `#Meta AI`, `#open-source research`

---

<a id="item-tech-news-6"></a>
### [Fortinet confirms exploited FortiManager authentication bypass rated CVSS 9.6](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 7.0/10

Fortinet has confirmed that a critical FortiManager authentication bypass with a CVSS score of 9.6 has been exploited in the wild, per advisory FG-IR-26-290. The confirmation makes active exploitation, not just theoretical exposure, the relevant risk for administrators running the product; the supplied summary does not specify affected versions or remediation steps.

hackernews · wondersky · Dec 10, 01:10 · [Discussion](https://news.ycombinator.com/item?id=50831882)

**「Background」** An authentication bypass is a flaw that lets an attacker reach protected functions without presenting valid credentials. Tenable&\#x27;s plugin entry for a FortiManager SSO authentication bypass cites Fortinet advisory FG-IR-26-060 and says it affects FortiManager releases before a tested version, indicating that this product line has required authentication-bypass fixes before the newly confirmed FG-IR-26-290 issue.

**「Impact」** The confirmation raises the operational priority for FortiManager administrators: an authentication bypass at CVSS 9.6 is known to be under active exploitation, so exposure of the management interface warrants immediate review against Fortinet&\#x27;s advisory.

**「Community discussion」** One commenter argued the 9.6 score overstates real-world risk because FortiManager should be segregated behind bastion hosts, while flagging that FortiAnalyzer&\#x27;s status under such standards is less clear. Other commenters criticized Fortinet&\#x27;s software quality from experience with FortiClient and macOS apps, and one operator considering a large deployment asked whether to reconsider.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tenable.com/plugins/nessus/296980">Fortinet FortiManager SSO authentication bypass ... | Tenable</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#vulnerabilities`, `#Fortinet`, `#authentication-bypass`, `#exploited-in-the-wild`

---

<a id="item-tech-news-7"></a>
### [Weight Space Labs&\#x27; Theta trains a VAE directly on network weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Weight Space Labs has published Theta, a variational autoencoder trained directly on neural network weights rather than on data, and presents it under the &quot;foundation model&quot; label. The material reviewed offers no benchmarks, parameter counts, or scaling results for Theta itself, so the release reads as a research demonstration rather than a validated capability. Commenters dispute the framing, arguing that a VAE over a weight distribution is not what &quot;foundation model&quot; normally denotes — a model pretrained on a large thematic corpus — and that the claim that sampling functional networks from the latent could make network training &quot;practically obsolete&quot; is unsupported.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Background」** Theta builds on weight-space learning, a research area that treats a neural network&\#x27;s weights as a data modality: instead of learning from text, images, or code, it encodes and decodes model weights directly. The released model is a variational autoencoder, a generative model that learns a latent distribution and can sample from it—here, in principle, producing functional networks.

**「Impact」** The practical question for anyone evaluating Theta is scale: a commenter reports that weight-space steering produced little improvement on a 35B model and on a locally run quantized DeepSeek, compared with the 0.8B model used in the paper behind the method. Until results above that size are shown, the technique should be treated as applicable to small models rather than a drop-in method for production-scale networks.

**「Community Discussion」** The dominant argument in the comments is terminological and technical: several readers say the release should be described plainly as a trained VAE for network weights, and question whether a VAE&\#x27;s approximated latent distribution can justify claims about replacing network training. A practitioner also reports limited gains from weight-space programming on a 35B model and a quantized DeepSeek versus a 0.8B model, while another commenter connects the idea to Geoffrey Hinton&\#x27;s talk on machines communicating at far higher bandwidth than humans.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Variational_autoencoder">Variational autoencoder - Wikipedia</a></li>
<li><a href="https://weightspacelabs.ai/theta/">Theta : the first foundation model of neural networks , by Weight ...</a></li>
<li><a href="https://huggingface.co/weightspacelabs/theta-3B">weightspacelabs/ theta -3B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#weight-space learning`, `#generative models`, `#variational autoencoders`, `#model scaling`, `#AI research claims`

---

<a id="item-tech-news-8"></a>
### [Draft bill from Rep. Sara Jacobs proposes strict liability for frontier AI developers](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 7.0/10

A draft bill posted on Rep. Sara Jacobs&\#x27;s House website would establish federal oversight and a liability regime for frontier AI models; it is a proposal, not enacted law, and the full text was not available in the source. Section 802\(a\)\(2\), as quoted by commenters, would make developers of frontier models liable for all reasonably foreseeable injuries to third parties &quot;regardless of the degree of care exercised,&quot; except for defamation claims and for conduct intended by a user or by an intermediary that fine-tuned, scaffolded, or otherwise modified the model. The draft&\#x27;s definition of &quot;artificial intelligence&quot; — a machine-based system that makes predictions, recommendations, or decisions influencing real or virtual environments — would reach a wide range of ordinary software, a commenter noted.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**「Draft status」** The document is a draft federal bill, not enacted law, so its oversight and liability provisions would bind developers only if Congress passes it and it is signed. As proposed, it targets developers of “frontier models”; the liability text quoted in comments would impose liability regardless of the degree of care exercised for reasonably foreseeable third-party injuries in specified cases.

**「Open-weight exposure」** Under the liability provision quoted in the discussion \(Sec. 802\(a\)\(2\)\), a frontier-model developer would be liable &quot;regardless of the degree of care exercised&quot; for all reasonably foreseeable third-party injuries, with an exception for defamation — so a lab that releases open weights could carry legal risk for fine-tunes, scaffolding, or deployments it does not control, the chilling-effect concern several commenters raised for US open-weight releases. The text is still a draft bill, so nothing here creates a compliance obligation yet; what developers would need to watch is whether that strict-liability clause survives and how narrowly &quot;frontier model&quot; is drawn against the very broad definition of &quot;artificial intelligence&quot; in the draft, which commenters noted covers any system that makes predictions, recommendations, or decisions influencing real or virtual environments.

**「Community discussion」** Commenters concentrated on how strict liability would hit open-weight releases: one read the clause as exposing a developer to liability for downstream deployments or fine-tunes it does not control, and another argued this would chill US open-weight publishing while helping Chinese model labs, prompting a third to ask how US law could bind foreign releasers at all. Others objected that the AI definition is broad enough to cover software most people would not call AI, and one commenter argued instead for seizing frontier labs&\#x27; model weights and training data.

**Tags**: `#AI regulation`, `#frontier AI`, `#open-weight models`, `#US policy`, `#AI liability`

---

<a id="item-tech-news-9"></a>
### [Filing alleges Amodei approved torrenting 5M LibGen books](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

Lawsuit filings referenced in a Hacker News discussion allege that Dario Amodei approved torrenting about 5 million books from LibGen, putting executive-level approval of AI training-data acquisition at issue for developers and their employers. The item is a link to a TorrentFreak-hosted PDF plus commentary, not an independent technical analysis, and the allegation is a filing claim rather than a court finding. Commenters dispute the headline’s &\#x27;Anthropic CEO&\#x27; framing, saying the alleged conduct occurred while Amodei was at OpenAI, before Anthropic existed.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**「Background」** Dario Amodei co-founded Anthropic with Daniela Amodei in 2021, after earlier working at OpenAI. Commenters noted that the alleged conduct described in the filing predates Anthropic, so the headline&\#x27;s “Anthropic CEO” label describes Amodei&\#x27;s current role rather than the period at issue.

**「Impact」** For AI developers, the filing’s focus on who approved the data acquisition—not only whether the corpus was used—makes records of training-data provenance and authorization a potential discovery issue.

**「Community discussion」** Commenters challenged the &\#x27;Anthropic CEO&\#x27; label because the alleged conduct occurred while Amodei was at OpenAI, and one asked whether 5 million books would be enough to train a frontier model. Others debated copyright’s duration and effects, invoked Aaron Swartz, and raised the prospect of personal liability for individual torrenting.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dario_Amodei">Dario Amodei - Wikipedia</a></li>
<li><a href="https://www.zerohedge.com/ai/revealed-anthropics-weird-billionaire-boss-once-had-plan-pacify-masses-ai-puts-out-work">Revealed: Anthropic &#x27;s &quot;Weird&quot; Billionaire Boss Once Had... | Zero...</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#copyright`, `#Anthropic`, `#OpenAI`, `#LibGen`

---

<a id="item-tech-news-10"></a>
### [Datasette plugin runs local Qwen models via llama.cpp for data apps](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 7.0/10

Simon Willison demonstrated datasette-llama-server, a new Datasette plugin that launches a llama-server subprocess from llama.cpp to serve local models prompted through Datasette Agent. In the video, he ran Qwen 3.5 4B \(2.7 GB\) and Qwen 4 35B-A3B \(58.8 GB\) to explore data, answer questions, and build a custom dashboard with Datasette Apps, all offline once the models are installed. The demonstrated command uses uvx with datasette-apps, datasette-llama-server-mac—which includes a bundled llama-server—and datasette-agent, plus a downloadable content.db.

rss · Simon Willison · Dec 9, 23:56

**「Background」** Datasette is a tool for exploring and publishing SQLite databases, and Datasette Agent provides a prompting interface for working with data in Datasette. llama.cpp ships a \`llama-server\` component for serving local models; the new \`datasette-llama-server\` plugin starts that subprocess so Datasette Agent can prompt local Qwen models instead of relying on a hosted model API.

**「Impact」** Developers following the demo need the datasette-llama-server-mac package for the bundled llama-server on macOS, along with datasette-agent and datasette-apps; the post does not describe installation for other platforms.

**Tags**: `#local LLMs`, `#Datasette`, `#llama.cpp`, `#Qwen`, `#developer tools`

---

<a id="item-tech-news-11"></a>
### [OpenAI&\#x27;s textGrain watermark detects about 90% of unedited GPT-5.4 text](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 7.0/10

OpenAI and researchers from the University of Pennsylvania and Yale published a paper describing textGrain, a language-model text watermarking method. In tests, about 90% of unedited GPT-5.4 watermarked text was detected, but randomly deleting 20% of words reduced detection to 47.26%, still above SynthID-Text and TextSeal. The method is already used for eligible ChatGPT and Codex text outputs in the EU, and API customers can opt in on supported models.

telegram · zaihuapd · Dec 10, 06:30

**「Background」** Text watermarking embeds a detectable statistical signal during generation, typically by influencing which among several plausible next tokens is chosen, so that a detector can later test whether text came from the model. These schemes must balance detection reliability against output quality, and edits that delete or reorder words can weaken the embedded signal.

**「EU rollout and verification limits」** Eligible ChatGPT and Codex outputs in the EU are being watermarked by default to meet AI Act transparency requirements, while API customers can opt in on supported models. Because detection falls from about 90% on unedited text to 47.26% after random deletion of 20% of words, watermark checks should be treated as probabilistic signals rather than definitive proof of AI authorship, particularly for edited text.

<details><summary>References</summary>
<ul>
<li><a href="https://sarmayanext.com/openai-will-watermark-chatgpt-openai-watermarks/">OpenAI Will Watermark ChatGPT Content Under EU AI Act Rules</a></li>
<li><a href="https://timesof.ai/2026/10/openai-textgrain-eu-text-watermark">OpenAI textGrain: EU ChatGPT / Codex Watermark | Times of AI</a></li>

</ul>
</details>

**Tags**: `#AI watermarking`, `#OpenAI`, `#text provenance`, `#AI safety`, `#model deployment`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Evergrande Real Estate administrators report 1.06 trillion yuan in claims](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 8.0/10

At Evergrande Real Estate&\#x27;s first bankruptcy creditors&\#x27; meeting, administrators said 7,481 known creditors had claims totaling about 1.06 trillion yuan, while the company had only 384 million yuan in cash—enough to cover roughly 0.036% of those claims. They preliminarily judged the developer insolvent and said the actual recovery from 370.76 billion yuan of mostly related-party receivables, and the final repayment rate, remain unclear.

telegram · zaihuapd · Dec 10, 07:00

**「Background」** Evergrande Real Estate is part of China Evergrande Group, which reported 2.437 trillion yuan of liabilities at the end of 2022; a Hong Kong court later ordered its offshore financing unit Tianji Holding into liquidation in February 2025.

<details><summary>References</summary>
<ul>
<li><a href="https://www.caproasia.com/2026/02/06/bankrupt-property-giant-china-evergrande-liquidators-in-talks-to-sell-controlling-stake-in-1-6-billion-hong-kong-listed-evergrande-property-services-group-to-private-equity-firm-pag-china-guangdong/">Bankrupt Property Giant China Evergrande Liquidators ... | Caproasia</a></li>
<li><a href="https://www.zerohedge.com/geopolitical/evergrande-founder-gets-life-homebuyers-suppliers-bear-costs-chinas-property-collapse">Evergrande Founder Gets Life But Homebuyers... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#Evergrande`, `#China property`, `#bankruptcy liquidation`, `#creditors`, `#insolvency`

---

<a id="item-finance-news-2"></a>
### [Nvidia Files Delayed 10-Q, Cuts CEO Base Salary to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 7.0/10

Nvidia filed its delayed quarterly 10-Q on Dec. 9, disclosing a material weakness in financial-reporting controls that did not cause prior financial statements to be misstated, and a separate filing showed CEO Jensen Huang’s annual base salary will be cut from $1.5 million to $1 through fiscal 2028 with no additional cash or equity incentives.

telegram · zaihuapd · Dec 10, 01:05

**「Background」** A 10-Q is the quarterly financial report U.S. public companies must file with the SEC; this one had been delayed, and the filing said an internal investigation found a &quot;material weakness&quot; — a significant deficiency in the controls behind financial reporting — without past results being misstated. CEO Jensen Huang had resigned on Nov. 11, giving up about $189 million in unvested equity awards, and returned as president and CEO on Nov. 23, before the board&\#x27;s compensation committee set the $1 salary.

**Tags**: `#Nvidia`, `#SEC filing`, `#internal controls`, `#executive compensation`, `#corporate governance`

---