---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 38 items, 12 important content pieces were selected

---

**Technology News**
1. [Analysis Examines How Far Open-Weight Models Trail Closed Ones](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 adds post-quantum key exchange](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4 report details 2.74T-parameter multimodal MoE, weights pending](#item-tech-news-3) ⭐️ 8.0/10
4. [Eight tech firms back accelerated NIST post-quantum migration](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B publishes fully open European LLM under Apache 2.0](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 released with heavy package churn](#item-tech-news-6) ⭐️ 7.0/10
7. [Cloudflare targets fully post-quantum operations by 2027](#item-tech-news-7) ⭐️ 7.0/10
8. [misa77 claims faster zstd decompression at a steep compression-speed cost](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic offers local Claude deployment through AWS AI Factories](#item-tech-news-9) ⭐️ 7.0/10
10. [China&\#x27;s first AI obscenity case upheld on appeal, conviction changed to production and dissemination](#item-tech-news-10) ⭐️ 7.0/10
11. [China MIIT drafts mandatory standard to curb emotional dependence on humanoid robots](#item-tech-news-11) ⭐️ 7.0/10
12. [DeepSeek publishes AI risk policy with L1–L3 open-weight rules](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Analysis Examines How Far Open-Weight Models Trail Closed Ones](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka has published a technical analysis of how far open-weight AI models lag behind closed models, aimed at readers interpreting benchmark gaps and practical usefulness. The post is an assessment rather than a model release, and the available source material does not include its specific measurements, versions, or conclusions.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「How the open-weight gap has been measured」** Open-weight models ship with downloadable weights that anyone can run or fine-tune, unlike API-only frontier systems from closed labs. Estimates of the lag have moved fast: in 2023 open models were often described as 6–18 months behind, while a Mozilla analysis published September 15 put the gap at roughly 4.4 months, measured as how long the strongest open-weight release took to match a given closed frontier model on benchmarks. Raschka&\#x27;s post applies that same time-to-parity framing to releases from 2024 through 2026, counting in days rather than months how long open-weight models took to reach earlier frontier scores.

**「Cost and license, not the benchmark gap, drive adoption」** For teams picking a model, the practical decision increasingly hinges on price and terms rather than the headline benchmark gap: one commenter reports spending about $7 a month running DeepSeek Flash through a US provider with cache hits, and says they have not paid for a frontier model in over six months — a personal experience report, not a measured benchmark. Because current open-weight comparisons now weigh price, speed and license terms alongside benchmark scores, organizations substituting an open model should verify license and hosting conditions before committing, since those vary across the leading options.

**「Community Discussion」** Hacker News commenters disputed the race framing: one argued that older models are adequate for many tasks with the right guardrails, while another estimated from the chart that the top Chinese open model was 6–7 months behind and argued Western labs’ performance curve has steepened. Others said open models remain close despite resource and information asymmetries, and one practitioner reported spending about $7 a month using a cached open model for heavy use.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://pastagi.com/news/open-weights-vs-frontier-models/">Open Weights vs Frontier Models Is a 4.4 Month Call - PastAGI</a></li>
<li><a href="https://gentic.news/article/open-weight-models-trail-frontier">Open - Weight Models Trail Frontier AI by Four… | gentic.news</a></li>
<li><a href="https://www.fullstack.com/blog/best-open-weight-llm-for-enterprise-in-2026-glm-5-3-vs-kimi-k3-vs-deepseek-v4-pro">Best open-weight LLM 2026: GLM 5.3 vs Kimi K3 vs DeepSeek</a></li>
<li><a href="https://www.thundercompute.com/blog/best-open-source-llms">Best Open Source LLMs (December 2026) | Thunder Compute</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM evaluation`, `#AI benchmarks`, `#open source AI`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 adds post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 adds post-quantum key exchange to its WireGuard-based networking software, the company announced. The protection applies to ephemeral key exchange, not all security properties of WireGuard&\#x27;s Noise handshake; the supplied discussion notes that authentication remains curve-based and theoretical MITM exposure is outside the harvest-now-decrypt-later threat model.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** “Harvest now, decrypt later” refers to an attacker recording encrypted traffic today in the hope of decrypting it once a sufficiently powerful quantum computer exists. A post-quantum key exchange addresses that risk by deriving the session key with a quantum-resistant algorithm; Tailscale’s v1.106 handshake adds an ephemeral ML-KEM-768 agreement on top of standard WireGuard when both endpoints run 1.106 or later.

**「Impact」** Users must be on v1.106 to get the new exchange, and organizations should not treat it as making the entire WireGuard handshake quantum-safe because authentication still depends on curves, according to the discussion.

**「Community Discussion」** Commenters focused on scope: tptacek described the change as a quantum-resistant ephemeral key exchange rather than full quantum resistance for WireGuard&\#x27;s Noise handshake, noting that theoretical MITM exposure falls outside harvest-now-decrypt-later attacks. thadt added that authentication without curves is still unresolved, pointing to Signal&\#x27;s PQXDH relying on X25519 for authentication.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4 report details 2.74T-parameter multimodal MoE, weights pending](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report for MiniMax-M4, giving developers evaluating open models a natively multimodal Mixture-of-Experts candidate with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window. MiniMax says M4 runs on domestic Chinese chips including Huawei&\#x27;s 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode, and claims that at 100 output tokens per second, M4 on the 950DT delivers 3× the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300 despite the 950DT having 50% of the HBM capacity and 13% of the compute. It also claims leading open-model performance on long-horizon coding and agentic tasks. A community relay of the announcement says the weights had not yet been published, so the available material is a report plus vendor claims rather than a downloadable checkpoint.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax-M4 is a Mixture-of-Experts model, an architecture that holds a very large parameter pool in memory but routes each token through only a small subset of it — here 2.74 trillion total parameters with 66 billion activated per token, according to MiniMax&\#x27;s release blog. That ratio between total and active parameters is what makes a 1-million-token context feasible to serve, and MiniMax says M4 pairs it with sparse attention and SSD-based KV-cache offload. MiniMax has also indicated the weights themselves will be released soon, so the &quot;open-weight&quot; description currently reflects a stated plan rather than a downloadable model.

**「Deployment Hinges on Unreleased Weights」** Developers cannot yet self-host or independently test M4: MiniMax&\#x27;s technical report says the model weights have not been published, and the 3× throughput claim versus Kimi K3.1 on GB300 originates in MiniMax&\#x27;s own blog post rather than a third-party serving benchmark. Teams planning to run it on Huawei Ascend 950DT — published specs list 144 GB HiZQ 2.0 HBM, 4 TB/s bandwidth and roughly 1 PFLOPS FP8 — will need to re-measure throughput and latency on their own workloads once weights and chip access are available.

**「Community discussion」** Commenters seized on the domestic-chip serving claim, with one calling the cost efficiency “insane” relative to GB300, while another cautioned that M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world use, so M4 should be approached cautiously. Another praised the technical report&\#x27;s breadth and reinforcement-learning detail, and Simon Willison reported via OpenRouter that the model&\#x27;s reasoning levels were “all pretty good,” though High used more reasoning tokens than xhigh.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://chinaaiwire.com/news/minimax-m4-open-weight-moe-274t-context">MiniMax Previews Open-Weight M4: 2.74T Parameters, 1M-Token ...</a></li>
<li><a href="https://mirrorfrog.com/en/docs/cards/huawei/ascend-950dt/">Huawei Ascend 950DT | AI 算力卡百科 | 252 款 AI 芯片规格对比</a></li>
<li><a href="https://flopper.io/gpu/huawei-ascend-950dt">Huawei Ascend 950DT Specs: FP4, FP8, 144 GB | Flopper.io</a></li>

</ul>
</details>

**Tags**: `#MiniMax-M4`, `#open-weight models`, `#multimodal LLMs`, `#Mixture-of-Experts`, `#Huawei chips`

---

<a id="item-tech-news-4"></a>
### [Eight tech firms back accelerated NIST post-quantum migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement strongly supporting U.S. government guidance that organizations adopt NIST post-quantum cryptography algorithms and accelerate migration, saying they are working to support implementation across the internet. The statement follows a December 1 NSA cybersecurity advisory urging national-security system operators to move immediately to PQC, starting with cryptographic asset inventories, TLS 1.3 upgrades, and compliant cipher configurations. Cryptographic engineer Filippo Valsorda said the advisory effectively rules out 256-bit elliptic curves such as P-256 and Ed25519, leaving RSA 3072 and P-384 as transitional only, with ML-DSA and ML-KEM as the migration targets. Cloudflare CEO Matthew Prince said the companies had been briefed on something he described as a big deal but did not provide details, calling the move urgent.

telegram · zaihuapd · Dec 3, 04:50

**「Background」** Post-quantum cryptography refers to public-key algorithms designed to withstand attacks from future quantum computers, and migration requires replacing vulnerable algorithms in protocols such as TLS. The joint statement follows a Dec. 1 NSA cybersecurity bulletin, cited in the item, that urged national-security systems operators to inventory cryptographic assets and upgrade to TLS 1.3; the item also cites engineer Filippo Valsorda saying ML-DSA and ML-KEM are the migration targets, with RSA 3072 and P-384 only transitional.

**「Impact」** Operators of national security systems and vendors selling to them now have a specific migration checklist: inventory cryptographic assets, upgrade to TLS 1.3, stand up PQC-capable certificate authorities, and reissue certificates and firmware ahead of the 2027 CNSA 2.0 procurement mandate. The cited guidance treats RSA 3072 and P-384 as transitional only, and Filippo Valsorda notes that 256-bit curves such as P-256 and Ed25519 are excluded, so teams should plan certificate and endpoint changes toward ML-KEM and ML-DSA rather than assume current TLS 1.2 or 256-bit ECC deployments will remain compliant.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/">NSA Advises Immediate Acceleration of Post-Quantum ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity policy`, `#industry consortium`, `#TLS 1.3`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B publishes fully open European LLM under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

The Prelude 9B release makes a 9B-parameter European LLM available under Apache 2.0 along with its base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results; an instruct version is still pending. The publication gives researchers and developers the artifacts needed to inspect and reproduce the training process, not just the final weights.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** OpenEuroLLM describes Prelude as its experimental 9B multilingual dense base model, published with intermediate checkpoints and training resources. Its model card says the base model was trained on 10T tokens, roughly 80% English, code, and math and 20% multilingual data.

**「Impact」** Because the release ships pre-anneal and post-anneal checkpoints alongside training data and code under Apache 2.0, teams can reproduce the run or fine-tune task-specific variants rather than only prompting a hosted endpoint; with the instruct variant still pending, anyone needing a chat-tuned model must do that tuning themselves. The next OpenEuroLLM 32B model is being tracked through a public Hugging Face training-progress space, so the same observability is intended to continue at larger scale.

**「Community Discussion」** Commenters welcomed the full Apache 2.0 release and public training observability, with one noting that the Leonardo and LUMI systems are backed by the EuroHPC JU; others questioned whether such efforts will have limited practical impact or are partly motivated by access to European funding. A commenter also pointed to a public progress page that appears to track a 32B successor.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>
<li><a href="https://huggingface.co/openeurollm">openeurollm ( OpenEuroLLM )</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#Europe`, `#training transparency`, `#AI sovereignty`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 released with heavy package churn](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11, the November 2026 release of the NixOS Linux distribution, has been announced on the project&\#x27;s blog. The supplied material contains no release notes or technical detail, so specific changes cannot be verified from this item. In the Hacker News thread, commenter arn3n cites the cycle&\#x27;s scale as 8,000 packages added, 25,000 updated and 3,000 removed, and asks how stable that volume of churn leaves the less-travelled parts of the set. Discussion focused less on individual features than on NixOS&\#x27;s built-in rollback, which several users described as the reason they are comfortable letting automated tooling modify their systems.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**「Why NixOS releases work differently」** NixOS builds the whole system from a declarative configuration instead of packages installed ad hoc, and each rebuild creates a new generation that can be selected again at boot — the rollback property commenters in this thread cite when they describe the distribution as hard to render unbootable. The project issues date-numbered releases on a roughly six-month cadence, so 26.11 is the November 2026 version, following the spring release of the same year.

**「Impact」** For NixOS users, the practical safety net under this churn is the distribution&\#x27;s rollback: a commenter notes that a broken change can be reverted at boot rather than requiring a rescue install, which matters most when a large package update lands on a system you depend on. arn3n, who runs NixOS on a homelab, said they suspect they use only &quot;very standard, well-worn packages&quot; and therefore may not be exposed to quality problems in the long tail of the 8,000 additions and 25,000 updates.

**「Community Discussion」** Commenters were largely appreciative rather than analytical: kubafu thanked maintainers after nine years on NixOS, adamcharnock said all of the friend&\#x27;s servers now run it and plugged a related Kubernetes project, kix.run, and eblanshey argued NixOS is the most &quot;AI-ready&quot; OS because rollbacks remove the fear of letting agents modify a machine. yewenjie asked what notable developments have appeared in the Nix ecosystem over the past year and received no answer in the supplied comments, leaving the release&\#x27;s own contents unaddressed.

<details><summary>References</summary>
<ul>
<li><a href="https://nixos.org/blog/announcements/2026/nixos-2611/">NixOS 26.11 released | Blog | Nix &amp; NixOS</a></li>

</ul>
</details>

**Tags**: `#NixOS`, `#Linux distributions`, `#open source`, `#package management`, `#reproducible builds`

---

<a id="item-tech-news-7"></a>
### [Cloudflare targets fully post-quantum operations by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare has announced a plan to make its services fully post-quantum by 2027, in a company blog post published 3 December 2026 under the name Project Quantum Leap. It is a roadmap commitment rather than a shipped capability or an independently verified result; the supplied material gives no algorithm choices, service-by-service scope, or intermediate milestones. The parties affected are Cloudflare&\#x27;s customers and the traffic that passes through its network, which would move to post-quantum cryptography on that timetable.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography is intended to keep encrypted systems secure against attacks from future quantum computers. Cloudflare’s initiative, Project Quantum Leap, sets a 2027 target covering all products and internal infrastructure and would require critical vendors to use post-quantum cryptography; a secondary report says the full-transition target moved up from 2029.

**「Impact」** For sites and applications that terminate TLS at Cloudflare, the 2027 target sets a vendor-side date for confirming that their own clients and origin servers still interoperate once post-quantum cryptography becomes the default on that path. Because the announcement is a plan, teams currently have no published rollout schedule or per-service scope to test against.

**「Community Discussion」** Commenters challenged both the framing and the trust assumptions behind the announcement: one linked a critical analysis of whether standardization bodies can be steered toward weakened cryptography, another asked why post-quantum schemes designed against Shor&\#x27;s algorithm would help if the perceived threat is AI-driven cryptanalysis, and a third warned that people who do not use Cloudflare should not treat the plan as a reason for complacency. A separate thread asked whether stacking many independent algorithms, including home-grown ones, remains secure as long as one of them is unbroken — a question commenters did not resolve.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#cryptography standards`

---

<a id="item-tech-news-8"></a>
### [misa77 claims faster zstd decompression at a steep compression-speed cost](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

A Show HN post presents misa77, an open-source compression algorithm that claims up to 3x faster decompression than zstd with better compression ratios, positioning it for developers evaluating codecs. Commenters scrutinized the tradeoff: one reported that misa77 compresses at about 10 MB/s for a similar ratio, versus roughly 350 MB/s for zstd -2 on lzbench on AMD. The source item provides no independent confirmation of the headline claims.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**「Compression benchmark context」** misa77 is a new compression codec; its repository says levels matching LZ4- and zstd-class ratios decode about twice as fast as those counterparts, framing the design around decode throughput relative to compression ratio \(tool-1-2\). Because codec speed depends heavily on the compression level and resulting ratio, comparisons are most meaningful at matched ratios—an external write-up reports misa77 level 13 decoding 3.24x faster than zstd -22 at the same compressed size \(tool-1-1\).

**「Impact」** For decompression-heavy workloads, the claimed speedup could reduce CPU time if it holds, but the reported ~10 MB/s compression rate would make misa77 costly for write-heavy or ingest-bound pipelines; teams should benchmark both directions on their own data before adopting it.

**「Community discussion」** Commenters focused on the tradeoff rather than the headline: orlp reported that misa77 compresses at about 10 MB/s for a similar ratio, while zstd -2 reaches roughly 350 MB/s on lzbench on AMD. Other commenters linked multiplatform benchmarks and real-dataset testing.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/frankchu/324x-zstd-decode-speed-at-the-same-ratio-misa77-26k1">3.24x zstd decode speed at the same ratio: misa77</a></li>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>

</ul>
</details>

**Tags**: `#data compression`, `#zstd`, `#software performance`, `#benchmarking`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Anthropic offers local Claude deployment through AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic announced on December 2 that enterprises in approved regions can now run Claude in their own data centers through AWS AI Factories, with inference performed locally so model inputs and outputs do not leave the facility. AWS builds and operates the dedicated infrastructure, while customers provide data-center space, power and cooling and access Claude through Amazon Bedrock. The announcement did not specify supported Claude models, pricing, or which regions are approved.

telegram · zaihuapd · Dec 3, 07:00

**「How Claude reaches customer data centers」** Amazon Bedrock is AWS&\#x27;s managed service for calling foundation models through an API, and Claude has previously been served from AWS cloud regions rather than inside a customer&\#x27;s own facility. AWS AI Factories provide dedicated, fully managed AI infrastructure and AWS services installed in a customer&\#x27;s data center, with the customer supplying space, power, and cooling. Anthropic&\#x27;s on-premises option keeps the same Bedrock interface but moves inference onto that local infrastructure, which AWS and Anthropic describe as the first time Claude inference can run directly inside customer data centers.

**「Impact」** For organizations with data-residency requirements, the arrangement keeps Claude inputs and outputs inside their own facilities, but adoption requires an approved region, AWS-built and AWS-operated infrastructure, Amazon Bedrock access, and customer-provided space, power and cooling.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://aimagazine.com/news/anthropic-aws-running-claude-on-aws-ai-factories">Anthropic &amp; AWS: Running Claude on AWS AI Factories</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises AI`, `#data sovereignty`

---

<a id="item-tech-news-10"></a>
### [China&\#x27;s first AI obscenity case upheld on appeal, conviction changed to production and dissemination](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

On December 3, the Shanghai First Intermediate People&\#x27;s Court delivered its appellate ruling in what is reported as China&\#x27;s first criminal obscenity case against an AI service provider, upholding prison sentences of four years and one and a half years for two defendants behind the AI companion app Alien Chat. The appellate court changed the conviction from &quot;producing obscene material for profit&quot; — the charge at the September 2025 first trial — to &quot;producing and disseminating obscene material for profit,&quot; while leaving the sentences unchanged. The case arose from large numbers of users holding sexual conversations with the app&\#x27;s AI agents, with the main developer and operator held criminally liable.

telegram · zaihuapd · Dec 3, 10:33

**「Earlier ruling and the charge that changed」** Alien Chat \(AC\) is an AI companion chat app whose lead developer and operator were prosecuted after large numbers of users carried on sexual conversations with its AI agents. A September 2025 first-instance judgment convicted the pair of producing obscene material for profit and handed down the same four-year and eighteen-month prison terms that the appellate court has now upheld. The second-instance ruling kept those sentences but added &quot;dissemination&quot; to the offense name, treating the material&\#x27;s distribution to users as part of the crime rather than production alone.

**「Impact」** For developers of AI companion and roleplay apps in China, the ruling indicates that sexual output generated in user–AI interactions can be treated as the operator&\#x27;s own production and dissemination rather than purely user-generated content. The appellate court&\#x27;s addition of the dissemination element, despite identical sentences, points to exposure arising from what the model outputs and how it is delivered to users, making output-side moderation the practical compliance concern for similar apps.

**Tags**: `#AI regulation`, `#China`, `#legal precedent`, `#AI companion apps`, `#content moderation`

---

<a id="item-tech-news-11"></a>
### [China MIIT drafts mandatory standard to curb emotional dependence on humanoid robots](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology is soliciting public comments on a draft mandatory national ethical standard for humanoid robots that would prohibit them from inducing emotional dependence in users and restrict emotional-companion functions. The proposal covers the full robot lifecycle—including data privacy, algorithms, human-robot interaction, social equity and accountability—and would require a robot to continuously identify itself as a robot while powered on, obtain prior explicit confirmation for intimate physical contact, and give users a one-click way to turn off emotional mode. It would also require encrypted storage of biometric data and irreversible deletion of all data when a robot is retired. The standard is still a draft and has not been finalized.

telegram · zaihuapd · Dec 3, 13:04

**「Background」** China&\#x27;s standards system separates mandatory national standards, which bind manufacturers once they take effect, from recommended ones that firms may adopt voluntarily; MIIT is the ministry that proposes industry standards. This humanoid-robot ethics draft is still at the public-comment stage, so the emotional-dependency ban, consent rules, and end-of-life data-deletion duties described in the proposal are not yet requirements for robots on sale.

**「Impact」** If finalized, developers building companion, elderly-care, medical, or childminding robots for Chinese households would need to add persistent robot self-identification, prior explicit confirmation for intimate physical contact, a one-click shutdown of emotional mode, encrypted biometric storage, and irreversible data deletion at disposal. The draft is still in public consultation, so these design and compliance requirements are proposed rather than enforceable yet.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions">China proposes ‘ emotions kill switch’ for robot ... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/ckpdwyxg0nn7o">China seeks to regulate relationships between humans and robots</a></li>

</ul>
</details>

**Tags**: `#humanoid robots`, `#AI regulation`, `#China`, `#data privacy`, `#technology standards`

---

<a id="item-tech-news-12"></a>
### [DeepSeek publishes AI risk policy with L1–L3 open-weight rules](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published a summary of an AI systemic risk management policy that assesses model-weight releases and web/API services separately, rating four risk domains on an L1–L3 scale. Under the policy, any model proposed for open-weight release must be evaluated with service-layer protections disabled; L1 models may have their weights published, while L2 and above require approval from an ethics committee. L3 models at or above the frontier in a relevant domain must also pass a red-line analysis showing adequate safety margin between residual risk and the red line, with the basis documented. The document is a policy summary and does not provide full technical details or thresholds.

telegram · zaihuapd · Dec 3, 14:18

**「Background」** Releasing model weights is different from offering an online service because downloadable weights can be run without the provider&\#x27;s service-layer safeguards. DeepSeek&\#x27;s policy therefore requires open-weight candidates to be evaluated with those service protections disabled before assigning an L1–L3 risk level.

**「Impact」** For developers planning open-weight releases under this policy, moving above L1 adds an ethics-committee approval step, and frontier-level L3 releases also require a documented red-line safety-margin analysis, which can affect release planning and the evidence teams must prepare.

**Tags**: `#AI governance`, `#model weights`, `#open source AI`, `#risk management`, `#DeepSeek`

---