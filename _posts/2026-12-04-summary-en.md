---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 45 items, 12 important content pieces were selected

---

**Technology News**
1. [Chrome Sets 2027 Deadline for ECDSA P-256 CA Keys](#item-tech-news-1) ⭐️ 8.0/10
2. [Raschka analysis examines how far open-weight models trail closed models](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare plans fully post-quantum infrastructure by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B weights released, drawing local-inference and benchmark tests](#item-tech-news-4) ⭐️ 8.0/10
5. [MiniMax-M4: 2.74T-parameter multimodal MoE, 1M-token context](#item-tech-news-5) ⭐️ 8.0/10
6. [Noema Essay Warns Generative AI Can Accumulate &\#x27;Intellectual Debt&\#x27;](#item-tech-news-6) ⭐️ 7.0/10
7. [Claimed Unmodified 748B DeepSeek-v4.1-Flash Run on One RTX 4090 Draws RAM Scrutiny](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 adds post-quantum key exchange to WireGuard mesh VPN](#item-tech-news-8) ⭐️ 7.0/10
9. [Prelude 9B releases fully open European LLM under Apache 2.0](#item-tech-news-9) ⭐️ 7.0/10
10. [How to hard-fork to save most funds in a quantum emergency \(2024\)](#item-tech-news-10) ⭐️ 7.0/10
11. [Blog Post Demonstrates Fingerprinting Chess Players by Move Timing](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law easing US power infrastructure permitting](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome Sets 2027 Deadline for ECDSA P-256 CA Keys](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome plans to stop trusting certification authority keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027, the Chrome security team announced. Sites whose certificate chains depend on such CA keys will need to move to a CA using another key algorithm before that date, or Chrome will no longer treat those chains as trusted. The deadline applies to CA keys, not automatically to every leaf certificate that uses P-256, and it is an announced future policy rather than an immediate change.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is a NIST-standard elliptic curve used for TLS signatures and CA signing keys. Chrome&\#x27;s trust store determines which CA keys the browser accepts, so the announced March 15, 2027 cutoff requires CAs and site operators to move certificate chains off P-256 CA keys before that date.

**「Migration deadline」** Organizations whose certificate chains rely on an ECDSA P-256 CA key must inventory and replace those certificates before March 15, 2027. After that date, Chrome will block certificate chains containing P-256 CA keys and show a full-page trust warning, so sites that keep the old chain will lose normal Chrome access.

**「Community Discussion」** Commenters debated why browsers are converging on the hybrid X25519MLKEM768 key exchange when NSA guidance favors P-384 with MLKEM-1024, with one asking whether packet-size or other practical limits explain the choice. Others speculated that P-256 has been weakened or broken, but that claim was presented as an unverified rumor rather than an established cryptographic result.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://securityarsenal.com/blog/chrome-to-distrust-ecdsa-p-256-ca-keys-in-march-2027-pki-inventory-and-migration-guide-for-defenders">Chrome to Distrust ECDSA P-256 CA Keys in March 2027: PKI ...</a></li>
<li><a href="https://www.techflowpost.com/en-US/newsletter/148246/google-chrome-stop-trusting-ecdsa-p256-ca-2027">Google: Chrome to Stop Trusting ECDSA P-256 Certificate ...</a></li>

</ul>
</details>

**Tags**: `#HTTPS`, `#post-quantum cryptography`, `#Chrome`, `#PKI`, `#ECDSA`

---

<a id="item-tech-news-2"></a>
### [Raschka analysis examines how far open-weight models trail closed models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published an analysis for AI/ML readers asking how far open-weight language models lag closed models, covering benchmark comparisons, resource asymmetries, and cross-pollination between open and closed labs. The supplied material does not include the article&\#x27;s measurements or a specific performance-gap estimate, so it should be treated as an analytical argument rather than a new model release or an independently verified benchmark. The piece drew 683 points and 545 comments on Hacker News.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Open-weight models and DeepSeek-R1」** Open-weight models are those whose parameters are published for download, self-hosting, and fine-tuning, as opposed to closed models reachable only through a vendor API — the contrast Raschka&\#x27;s gap analysis rests on. The current open-weight wave is often traced to DeepSeek-R1, released in late January 2025 and described in contemporaneous analysis as competitive with OpenAI&\#x27;s models despite being built at a fraction of the cost; DeepSeek published R1&\#x27;s reasoning outputs so the community could distill smaller dense models, and R1 was trained with the GRPO reinforcement-learning recipe.

**「Procurement implications」** Because open-weight releases now arrive roughly 6–12 months after frontier models—down from about 24 months in 2023—organizations can plan procurement and self-hosting around a predictable lag instead of assuming open models are permanently outclassed. Teams should still validate candidates on their own tasks, since the headline gap is benchmark-based and does not establish fitness for a specific workload.

**「Community Discussion」** Commenters challenged the idea of a straightforward race, with one arguing that two-year-old models remain adequate for many tasks and another that benchmarks are unreliable because models &quot;benchmax&quot;; several focused instead on asymmetrical information and hardware resources, including claims that closed labs have benefited from open-model innovations such as GRPO. Another commenter estimated a 6–7 month lag and argued Western labs have accelerated since September, while a different user reported running Deepseek Flash 1017 through a US provider with cache hits at 100 million tokens per dollar and not paying for frontier models for over six months.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/DeepSeek-R1">GitHub - deepseek-ai/DeepSeek-R1 · GitHub</a></li>
<li><a href="https://arxiv.org/html/2502.02523v2">Brief analysis of DeepSeek R1 and its implications for ...</a></li>
<li><a href="https://futureagi.com/blog/how-grpo-trains-deepseek-reasoning-llms-2026/">How DeepSeek-R1 Was Trained: The GRPO Recipe</a></li>
<li><a href="https://news.treeofalpha.com/news/why-open-weights-decide-who-owns-ai-infrastructure-muy2qi4on3">Why Open Weights Decide Who Owns AI Infrastructure - Tree News</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI industry`, `#model distillation`, `#open source AI`

---

<a id="item-tech-news-3"></a>
### [Cloudflare plans fully post-quantum infrastructure by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare says it plans to become fully post-quantum by 2027, a migration target for the TLS and web-security infrastructure it operates for websites and internet users. This is an announced plan, not a demonstrated deployment; the supplied material does not specify which post-quantum algorithms, products, or customer-facing endpoints are covered or already live.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography is designed to resist quantum algorithms such as Shor’s, which threaten the RSA and elliptic-curve primitives widely used in TLS. Cloudflare’s stated scope is to upgrade “all our systems,” which it describes as an effort of massive size and scope.

**「Impact」** If Cloudflare meets the 2027 target, sites and applications using its edge would receive post-quantum TLS and related security changes on Cloudflare’s schedule, making compatibility testing with clients and origin configurations the practical concern for those customers.

**「Community discussion」** Commenters questioned the rationale and framing, with one asking how post-quantum cryptography helps against AI-driven cryptanalysis and another citing no useful quantum computers plus reported weaknesses in some post-quantum algorithms. Others welcomed the effort but warned that users outside Cloudflare should not become complacent about decentralization and security.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#cryptography migration`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B weights released, drawing local-inference and benchmark tests](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen published Qwen4-35B-A3B on Hugging Face, and commenters quickly pointed to an Artificial Analysis listing that scores the model 25 on the AA Intelligence Index v5.0.2 — below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28. Unsloth has posted GGUF quantized weights along with quantization-analysis charts to help users choose a version. A commenter running a single-client setup on an RTX 6000 reported more than 100 tokens/sec, while another cited roughly 438 tokens/sec with NVFP4 plus DFlash2 at 1M context on an RTX 6000 MaxQ 96GB \(359 tokens/sec for FP8\), claims that have not been independently verified here. These throughput and benchmark figures come from community posts and third-party listings, not from the model card itself.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Context」** Qwen4-35B-A3B arrives into an existing Qwen local-model lineage: commenters compare it with Qwen3.8-Flash-Next, which they describe as a prior daily-driver model, and recall that Qwen3.8-27B attracted a substantial fine-tuning ecosystem. Artificial Analysis&\#x27; Intelligence Index v5.0.2 supplies the comparison scale, with the new model reported at 25 versus 26 for Mistral Large 4 and 28 for Qwen3.8-Flash-Next.

**「Impact」** For practitioners, the availability of Unsloth GGUF quantizations means the 35B model can be tried on a single workstation GPU rather than a multi-GPU cluster, with the accompanying quant charts serving as the guide for trading accuracy against memory and speed. One commenter&\#x27;s image-to-HTML comparison against Minimax M4 and Opus 5.5 rated it the first local model to handle that task well, though the same thread reports weaker prompt adherence than Qwen3.8-Flash-Next on complex tasks.

**「Community discussion」** Commenters split on where the model fits: one called coding &quot;quite good&quot; but said it is &quot;not even close&quot; to Qwen3.8-Flash-Next in prompt adherence for complex tasks, while another was &quot;very impressed&quot; by its image-to-HTML output for a local model. Others expect a finetuning ecosystem to form around it, citing the cottage industry that grew around Qwen3.8-27B at a similar size and intelligence level.

**Tags**: `#Qwen4-35B-A3B`, `#LLM release`, `#AI benchmarks`, `#local inference`, `#image-to-HTML`

---

<a id="item-tech-news-5"></a>
### [MiniMax-M4: 2.74T-parameter multimodal MoE, 1M-token context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for MiniMax-M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window. MiniMax says M4 leads open models on long-horizon coding and agent tasks, but the weights have not yet been published, so the open-weight release and benchmark results are not yet independently established. The company also claims that M4 on domestic chips—Huawei&\#x27;s Ascend 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode—reaches 1,589 tokens per second in single-chip decoding on the 950DT and 100 tokens per second per user, and that at 100 TPS it delivers 3× the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300 despite the 950DT having 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. Those serving figures are vendor claims and were not independently verified in the supplied material.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts models route each token through only a subset of their parameters, separating total model capacity from per-token compute. MiniMax&\#x27;s technical report lists M4 at 2.74 trillion total parameters but 66 billion active parameters per token, a ratio that matters when interpreting serving-throughput claims because memory capacity and compute load scale differently.

**「Deployment caveat」** For teams considering M4, MiniMax&\#x27;s serving-efficiency claims are tied to Huawei 950DT and T-Head Zhenwu M890 SuperNode deployments, so they do not establish comparable throughput on other hardware or serving stacks. The source item also says the model weights are not yet published, meaning developers cannot yet self-host or independently verify the benchmark claims despite the open-weight label.

**「Community discussion」** Commenters focused on the Huawei serving claim: one called the claimed cost efficiency on Huawei chips “insane,” and another suggested it could justify Nvidia&\#x27;s competitive concerns, but these reactions treated MiniMax&\#x27;s figures as unverified. A separate user cautioned that MiniMax&\#x27;s M2 and M3 were “heavily overfit to benchmarks” and did not hold up in real-world use for them, while another reported testing M4 through OpenRouter at several reasoning levels and finding the outputs “pretty good.”

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**Tags**: `#MiniMax-M4`, `#open-weight models`, `#multimodal LLM`, `#Mixture-of-Experts`, `#AI hardware`

---

<a id="item-tech-news-6"></a>
### [Noema Essay Warns Generative AI Can Accumulate &\#x27;Intellectual Debt&\#x27;](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema essay argues that generative AI can create &quot;intellectual debt&quot; when developers delegate thinking—not just implementation—to models, weakening the technical judgment needed to understand and maintain systems. The piece is an opinion essay rather than a study or measured finding; it supplies no empirical data on how often this occurs or how large the effect is. The accompanying Hacker News discussion largely accepted a distinction between delegating code and delegating technical decisions, while one commenter reported the opposite experience of AI agents speeding up engineering work.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** “Intellectual debt” describes the cost of depending on systems whose outputs users cannot inspect, explain, or reproduce. The essay extends a term previously applied to institutions such as hospitals and credit bureaus, arguing that generative AI has now made intellectual debt routine in knowledge work, including how culture is produced.

**「Community Discussion」** Commenters generally agreed with the essay&\#x27;s core distinction: Overdrivr argued it is acceptable to delegate coding but not technical decision-making, and pif described rejecting a first AI-written pull request because the author could not summarize code the team would have to maintain. kaon\_2 offered a counterpoint, saying agents at their company have accelerated CI/CD, monitoring, and debugging, and asked whether &quot;technical dividends&quot; are arriving alongside the debt.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#software engineering`, `#intellectual debt`, `#AI-assisted coding`, `#developer responsibility`

---

<a id="item-tech-news-7"></a>
### [Claimed Unmodified 748B DeepSeek-v4.1-Flash Run on One RTX 4090 Draws RAM Scrutiny](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A Hacker News post claims an unmodified 748B DeepSeek-v4.1-Flash model can run on a single RTX 4090. The submitted item provides no article text or measured throughput, so the claim is not independently verified here; discussion frames it as aggressive RAM offloading rather than a demonstrated speed result. Commenters highlight that hundreds of gigabytes of system RAM—one estimate put the memory alone near $20,000—make the setup far from a typical consumer-GPU deployment.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「RAM offloading context」** Running a 748B-parameter model at original precision requires roughly 510 GB of weights, far beyond the 24 GB of VRAM on an RTX 4090; inference engines can instead keep most weights in system RAM and stream them to the GPU as needed. Axel&\#x27;s demo used 468.1 GiB of host RAM on a single AMD EPYC 9534 socket, so the single-GPU result depends on a large server-memory budget rather than fitting the model in VRAM.

**「Impact」** For local-inference users, the practical constraint is system RAM capacity and cost rather than the RTX 4090 itself: commenters cite a 500GB configuration and roughly $20,000 for memory, while one says a 128GB version would be the more consequential result.

**「Community Discussion」** One commenter running a 32-core Epyc with 512GB DDR4 and four GPUs reported about 40 tok/s decode on a quantized DeepSeek 4.1 Flash setup using Project Maya and said they were interested in trying the posted inference engine. Others questioned whether the result is more than maxed-out RAM offloading and argued that NVMe offloading or a 128GB-RAM configuration would be more practically useful; these are individual experiences and opinions, not verified benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#inference optimization`, `#RAM offloading`, `#consumer GPUs`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard mesh VPN](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based mesh VPN, adding mitigation against harvest-now-decrypt-later attacks for users on that release. Discussion of the change notes that it provides a quantum-resistant ephemeral key exchange rather than quantum resistance across all security properties of WireGuard&\#x27;s Noise handshake. That distinction matters because the protection targets future decryption of recorded traffic, not every authentication or handshake guarantee.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard&\#x27;s Noise handshake relies on an X25519 key exchange, which a future quantum computer could break; a harvest-now-decrypt-later attacker can therefore record tunnel traffic today and decrypt it later. Tailscale&\#x27;s documentation had previously pointed to WireGuard&\#x27;s optional pre-shared key as one mitigation, but v1.106 instead layers an ephemeral ML-KEM-768 agreement on top of X25519, negotiated automatically when both peers run 1.106 or later and falling back to the classical handshake for older clients.

**「Impact」** The upgrade protects recorded traffic inside the Tailscale tunnel against later quantum decryption, but it does not cover data at rest or traffic outside the tunnel; those segments still require separate post-quantum handling. Users should not treat v1.106 as end-to-end post-quantum protection for every path.

**「Community discussion」** Commenters focused on scope: one noted that Tailscale gets a quantum-resistant ephemeral key exchange, not quantum resistance across all WireGuard Noise security properties, and that man-in-the-middle attacks are outside the harvest-now-decrypt-later threat model. Another described using Tailscale to wrap non-PQC applications and infrastructure for HNDL protection, while cautioning that traffic outside the tunnel and data at rest remain unprotected.

<details><summary>References</summary>
<ul>
<li><a href="https://listedarticles.com/articles/post-quantum-key-exchange-in-tailscale-v1-106">Post-quantum key exchange in Tailscale v1.106 - Listed Articles</a></li>
<li><a href="https://www.youtube.com/watch?v=hfYAFE28Npo">Tailscale v1.106: Hybrid Post-Quantum Key Exchange, No Setup Post-quantum cryptography · Tailscale Docs Post-quantum key exchange in Tailscale v1.106 - daily.dev Post-quantum key exchange in Tailscale v1.106 | Hacker News Tailscale v1.106 ships post-quantum key exchange — AICrier Post-quantum guide still describes hybrid WireGuard ... - GitHub</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#networking`

---

<a id="item-tech-news-9"></a>
### [Prelude 9B releases fully open European LLM under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Open Euro LLM has released Prelude 9B, a fully open European LLM published under Apache 2.0. The release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results; an instruct version is still pending.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Context」** OpenEuroLLM is a European consortium, and Prelude 9B is its first official model release. According to the project, Prelude is a 9B dense base model trained on CINECA&\#x27;s Leonardo supercomputer and works out of the box with transformers, vLLM, and SGLang.

**「Impact」** For developers, the practical difference from an open-weights release is reuse: Apache 2.0 covers the data-preparation scripts, training configuration, W&amp;B logs, and intermediate checkpoints, so a team can re-run or audit training and ship derivatives without weight-only license terms. The gap to plan around is that the instruct variant is still pending, so instruction-following deployments need their own post-training on the released base model, and a 32B run is described as next rather than available now.

**「Community discussion」** Commenters welcomed the full openness and public observability into training runs, with one describing it as an actual open source model because the training and data-preparation code are open. Others questioned whether such initiatives will have limited impact or are mainly motivated by access to European funding, while another argued that the signal of Europe trying to catch up may matter more than the immediate result; a commenter also noted that a 32B model is next and its training progress can be monitored publicly.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#training transparency`, `#European AI`, `#HPC`

---

<a id="item-tech-news-10"></a>
### [How to hard-fork to save most funds in a quantum emergency \(2024\)](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch proposal and Hacker News discussion examine how Ethereum could hard-fork to preserve most user funds in a quantum-computing emergency.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**Tags**: `#quantum computing`, `#cryptography`, `#Ethereum`, `#blockchain security`, `#hard forks`

---

<a id="item-tech-news-11"></a>
### [Blog Post Demonstrates Fingerprinting Chess Players by Move Timing](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings) ⭐️ 7.0/10

A technical blog post reports that chess players can be identified with reasonable accuracy from how long they take to move, using move-timing patterns rather than account names or other explicit identifiers. The author presents this as behavioral deanonymization and argues that it raises privacy questions beyond chess. The post describes the accuracy only as reasonable; the supplied material does not include a specific error rate, dataset size, or independent validation.

hackernews · healeycodes · Dec 3, 15:40 · [Discussion](https://news.ycombinator.com/item?id=50747426)

**「Background」** The method is a form of behavioral biometrics: it identifies a player from how they act—here, the timing of moves—rather than from a password or a physical trait. The author frames the matching task like Face ID, training on other players and then comparing a new game&\#x27;s timing pattern to a previously recorded sample; the main test covered 1,490 titled Chess.com players the model had not seen during training.

**「Impact」** For players and platform operators, the practical consequence is that supposedly anonymous game records with per-move timestamps may still be linkable to a known player, so platforms that promise anonymity may need to coarsen or withhold timing metadata.

**「Community Discussion」** Commenters compared the technique to other behavioral fingerprints: one said StarCraft observers could identify famous players on alternate accounts by their control-group usage, and another likened it to identifying WWII telegraph operators by their “fist.” A third commenter asked whether the same approach could apply to web-page scrolling or text selection, extending the privacy concern to ordinary interfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings">Fingerprinting Chess Players by Their Move Timings</a></li>
<li><a href="https://proglib.io/p/kak-transformer-uznaet-shahmatista-po-taymingam-hodov-razbor-opyta-2026-12-04">Поведенческий отпечаток шахматиста: трансформер по таймингам...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#fingerprinting`, `#chess`, `#timing-analysis`, `#behavioral-biometrics`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law easing US power infrastructure permitting](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power plants, transmission grids and pipelines and, in principle, bars later administrations from intervening in already-approved projects. The law also requires data-center operators to bear all transmission costs; Trump said the US would catch up with China.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** Federal approval for power plants, transmission lines and pipelines has typically involved several environmental reviews and permit steps before construction could begin. The new law, which passed with bipartisan support, sets enforceable deadlines for federal permitting decisions and changes judicial review so that lawsuits cannot delay projects indefinitely, according to the Senate Energy and Natural Resources Committee.

**「Who pays」** Data-center operators would have to cover the full transmission cost of the power lines they need, a bill that would otherwise be spread across other electricity customers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/most-significant-bipartisan-victory-in-decades-congress-sends-landmark-permitting-reform-to-president-trumps-desk/">“Most Significant Bipartisan Victory in Decades”: Congress ...</a></li>
<li><a href="https://www.energy.senate.gov/press/rep/trump-signs-lees-landmark-bipartisan-affordability-and-jobs-act-into-law/">Trump Signs Lee’s Landmark Bipartisan Affordability and Jobs ...</a></li>

</ul>
</details>

**Tags**: `#US energy permitting`, `#electricity infrastructure`, `#data centers`, `#environmental regulation`, `#Trump policy`

---