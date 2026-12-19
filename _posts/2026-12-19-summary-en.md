---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 49 items, 15 important content pieces were selected

---

**Technology News**
1. [Redis confirms GitHub breach that compromised signing key](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Releases Gemini Helium for High-Throughput Workloads](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic shares early Rattle research language and compiler for feedback](#item-tech-news-3) ⭐️ 8.0/10
4. [Report: GPT-Live-1.2 brings live video to ChatGPT voice](#item-tech-news-4) ⭐️ 8.0/10
5. [Three bugs surface in Anthropic’s verified Rattle parser](#item-tech-news-5) ⭐️ 7.0/10
6. [Meta Releases Muse Glimmer 1.5, an Open-Weights 30B Dense Model](#item-tech-news-6) ⭐️ 7.0/10
7. [Cockroach Labs to make new CockroachDB versions closed source](#item-tech-news-7) ⭐️ 7.0/10
8. [Show HN: chonk.cpp reports 107.9 tok/s on one RTX 3090](#item-tech-news-8) ⭐️ 7.0/10
9. [Immich v4.0.0 major release announced](#item-tech-news-9) ⭐️ 7.0/10
10. [Libjpeg-Turbo Maintainer Opens Discussion on Funding and Future](#item-tech-news-10) ⭐️ 7.0/10
11. [Lies, Damned Lies, and AI Benchmarks: A Critique of Evaluation Rigor](#item-tech-news-11) ⭐️ 7.0/10
12. [Report: HMRC Breach Exposed Data of 8.5 Million People](#item-tech-news-12) ⭐️ 7.0/10
13. [Huawei Targets Over 2 Million AI Chip Shipments in 2027 Despite HBM Shortage](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [英伟达据报向云服务商提出保留服务器所有权并分成的新模式](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia asks cloud chip customers to vet downstream users](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Redis confirms GitHub breach that compromised signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis has confirmed a GitHub breach in which hijacked accounts compromised a signing key. The disclosure identifies a supply-chain and CI/CD exposure, but the available material does not specify the key&\#x27;s scope, which artifacts it could validate, whether it has been revoked, or what remediation Redis has taken. Those missing details matter for anyone relying on Redis&\#x27;s signing chain.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** The incident traces to December 14, when attackers used compromised GitHub tokens to add malicious workflows via GitHub Actions and run unauthorized code on Redis build and test systems. According to reporting on the breach, two Redis engineers&\#x27; GitHub accounts were hijacked to target secrets across nine repositories, including a Linux package signing key.

**「Impact」** Redis revoked the compromised GitHub tokens, disabled GitHub Actions across 208 repositories, and replaced three GitHub App keys used for module releases, so pipelines or integrations depending on those credentials or workflows may need reconfiguration. Redis has not confirmed tampering with packages or container images, and its review continues; users should verify signatures and provenance for Redis releases rather than assume existing artifacts are unaffected.

**「Community discussion」** Commenters argued the incident reflects a broader CI/CD risk: one said secrets in CI/CD are a recurring weak point and called for a second factor for sensitive secrets used to publish packages or deploy infrastructure, while another said running workflows and tests on GitHub is a common attack vector. A commenter separately reported a server build script failing this week after the URL used to retrieve the project&\#x27;s public key changed, though the comment did not establish a link to the breach.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/17/redis-recovering-after-attackers-creamed-creds-boosted-backups/5317186">Redis recovering after attackers creamed creds, boosted backups</a></li>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://www.aikido.dev/blog/redis-github-accounts-compromised">Compromised Redis CI / CD environment puts Redis Stack users at risk</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#GitHub`, `#package-signing`, `#Redis`

---

<a id="item-tech-news-2"></a>
### [Google Releases Gemini Helium for High-Throughput Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google has released Gemini Helium, a model positioned for high-throughput workloads, parallel sub-agents, and complex multi-step tasks. Google claims that under default thinking settings Helium reaches the highest intelligence level of its Hydrogen model while producing more than 40% fewer output tokens, and that medium thinking mode is expected to cut costs by 20% to 30% in internal real-time coding tests. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens with a 1 million token context window, and is available today through the Gemini API, Google AI Studio, Google Antigravity, Gemini for Enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Predecessor model」** Gemini Helium follows Gemini 4 Hydrogen, the fast, low-cost Gemini model Google released in November 2026. External coverage reports that Helium succeeds Hydrogen while keeping the same $1.50 per million input token and $7.50 per million output token pricing, with cached input at $0.075 and batch processing at half the standard rate.

**「Cost and Migration Impact」** For teams running output-heavy multi-step or parallel-agent workloads, Helium&\#x27;s listed price of $1.50 per million input tokens and $7.50 per million output tokens makes output volume the dominant cost lever, so Google&\#x27;s vendor-reported claim of more than 40% fewer output tokens at Hydrogen&\#x27;s top intelligence level \(default thinking settings\) matters more than the headline rate; the 20–30% medium-thinking cost reduction is likewise an internal result, not an independent measurement. The model is available from launch day in the Gemini API, Google AI Studio, Antigravity, Gemini for enterprise, and the Gemini app, so existing pipelines can be benchmarked against it immediately — though developers in the thread report that Google&\#x27;s naming scheme already makes side-by-side model comparison difficult.

**「Community Discussion」** Commenters focused heavily on Google&\#x27;s model naming and branding, with several saying the overlapping Gemini names make it difficult to compare models across providers or even to know which model powers products such as Gmail and Docs. One commenter reported that their KradleBench multi-agent Minecraft benchmark found Helium to be Google&\#x27;s best-performing model for latency-sensitive work, while another argued that Gemini models are competitive but suffer from a perception problem tied to Google&\#x27;s search and assistant products.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datastudios.org/post/google-gemini-helium-api-pricing-1-50-input-7-50-output">Gemini Helium API Pricing: $1.50/$7.50, Same as Gemini 4 Hydrogen</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://www.kradle.ai/">KradleBench | Multi-Agent AI Benchmark in Minecraft</a></li>

</ul>
</details>

**Tags**: `#Gemini`, `#Google`, `#AI models`, `#LLM benchmarks`

---

<a id="item-tech-news-3"></a>
### [Anthropic shares early Rattle research language and compiler for feedback](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has published Rattle, an early-stage research programming language and compiler, as a GitHub artifact. Its creators describe it as an early research release shared to present design ideas and solicit feedback, not as a production tool. The available material does not establish specific language features, supported platforms, or formal-verification guarantees.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Why verification claims need context」** Compiler verification usually rests on a refinement proof: a theorem establishing that compiled output behaves according to the semantics of the source program, so guarantees survive compilation. In the discussion, the creators described Rattle as an early research artifact shared to present their ideas and solicit feedback rather than a finished or widely deployed language.

**「Impact」** Because Rattle is being shared as an early research artifact rather than a supported toolchain, developers evaluating it should treat its guarantees as conditional on its stated trust assumptions — external coverage notes it ships with its own checker \(AnTT\) and an x86 model alongside a threat model — and, per commenter johnbender, the refinement-theorem documentation enumerates unsupported features as one-off examples rather than stating general assumptions such as which fairness notion is assumed. Anyone weighing a byte-level x86 correctness claim for their own code must therefore read those assumptions and the unsupported-feature list directly rather than assuming the proof applies unconditionally.

**「Community discussion」** Commenters scrutinized the verification story: one reader said the documentation for the refinement theorem was hard to assess because it listed unsupported cases without clearly stating assumptions such as the fairness notion. Another argued that language design in the current AI paradigm needs a fourth pillar, human understanding, to reduce acceptance friction.

<details><summary>References</summary>
<ul>
<li><a href="https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes">Rattle vs. Rust: Anthropic&#x27;s New Programming Language Proves ...</a></li>
<li><a href="https://traictory.com/news/2026-12-19-anthropic-rattle">Anthropic&#x27;s Rattle verifies code down to the bytes. The proof ...</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#compilers`, `#formal verification`, `#research software`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [Report: GPT-Live-1.2 brings live video to ChatGPT voice](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 8.0/10

A Telegram aggregator report says OpenAI has released GPT-Live-1.2, a voice model that lets ChatGPT listen, speak, and see simultaneously, adding live camera video and mobile screen sharing. Plus, Pro, Business, and Enterprise users reportedly get it by default, while Free and Go users default to a variant called GPT-Live-1.2 Quip; video and screen sharing are offered on iOS and Android. Developers can reportedly use the model and video features through the API, and ChatGPT adds 15 voices for a total of 41. The report is the sole source, so the rollout and capabilities have not been independently verified.

telegram · zaihuapd · Dec 18, 16:03

**「Background」** GPT-Live-1.2 builds on GPT-Live, which OpenAI introduced in July 2026 with a full-duplex voice architecture that let the model listen and speak simultaneously — interjecting with phrases like &quot;mhmm,&quot; handling quick back-and-forth, or staying quiet while the user thinks. That first release addressed audio only; OpenAI&\#x27;s API documentation states that GPT-Live-1.2 now carries microphone audio and video over the same WebRTC connection, with the camera able to be switched on and off during a conversation.

**「Impact」** According to the report, video and screen sharing are scoped to iOS and Android, so users who need those inputs would require a mobile client; developers can instead access the model and video through the API.

**「Community discussion」** Commenters questioned the “full-duplex video” label, with lacoolj arguing it is misleading because users are not sending and receiving video simultaneously, while lookeey expected an avatar video stream. Developer mpeg reported wiring GPT-Live-1.2 into a PS5 MCP so it receives a full H.264 stream as a gaming companion, while Lucasoato argued that recent OpenAI audio models trade conversational naturalness for lower latency and search.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#multimodal AI`, `#realtime voice`, `#API`

---

<a id="item-tech-news-5"></a>
### [Three bugs surface in Anthropic’s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post reports three bugs in Anthropic’s formally verified Rattle parser, using them to examine how verification depends on trusted frontends and correct specifications. The report focuses on the boundary between the verified core and the parser and specification around it. Commenters cite Rattle’s README as saying the surface language lacks defined semantics and that the frontend’s compilation to MIR is trusted, with a section documenting known frontend bugs.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「What Rattle verifies — and what it trusts」** Anthropic&\#x27;s Rattle is a Rust-like, dependently typed language intended to enable end-to-end verification of general-purpose programs down to their executable&\#x27;s bytes. In such pipelines the verified core is only as sound as the surrounding layers that are left trusted — notably the frontend that compiles the surface language \(including the parser\) and the specification that defines correctness. The reported bugs fall in those trusted and specification layers rather than in proofs about the verified core.

**「Impact」** Developers relying on Rattle’s verification guarantees must still account for the trusted frontend and specification assumptions, because a verified core does not by itself establish that parsed source was compiled according to the intended semantics.

**「Community discussion」** Commenters argued that software specifications are lengthy, edge-case-heavy, and somewhat subjective, making specification bugs an important limit on formal verification. One commenter said specifications generated from code or prompts are better understood as redundancy-based validation than as verification, while another pointed to Rattle’s own documented trust assumptions and known frontend bugs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#parsers`, `#Lean`, `#Rattle`, `#software correctness`

---

<a id="item-tech-news-6"></a>
### [Meta Releases Muse Glimmer 1.5, an Open-Weights 30B Dense Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5 as an open-weights, 30-billion-parameter dense model, with the weights available on Hugging Face. The release is described as a meaningful but incremental improvement over Muse Glimmer 1.0, with community evaluation indicating large vision gains that remain limited for tasks such as image-to-HTML.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is the follow-up to Meta&\#x27;s original Muse Glimmer 30B, an open-weights image-text-to-text model with 30B parameters. Meta positions the 1.5 release as its strongest local open model, emphasizing agentic and coding performance for its size.

**「Impact」** Because the weights are publicly available, developers can test and self-host the model. Its dense 30B design means every token uses all 30 billion parameters, so inference speed on fixed hardware is likely to be lower than for models that activate fewer parameters per token, making throughput a practical trade-off against benchmark quality.

**「Community discussion」** One commenter reported that the model produced a useful solution for a macOS WebKit limitation after only a few hundred reasoning tokens, where Qwen 4 35B required heavy prompting, but found it much slower on an M1 Mac. Another linked an image-to-HTML evaluation showing a large improvement over Muse Glimmer 1.0 yet still judged the results &quot;barely usable,&quot; while a third called benchmark performance comparable to Mistral 5 Nano and expected the dense 30B design to be slower on the same hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.meta.ai/models/muse-glimmer">Muse Glimmer 1.5 | Meta</a></li>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta-models/Muse-Glimmer-30B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight LLMs`, `#multimodal models`, `#model benchmarks`, `#local inference`

---

<a id="item-tech-news-7"></a>
### [Cockroach Labs to make new CockroachDB versions closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs announced that new versions of CockroachDB will be closed source, ending source-available releases for the database. Commenters note that the post dates from September and that 23.1.28 was the last Business Source release before being relicensed under Apache-2 in April 2026; Oxide&\#x27;s fork continues from 22.1, and Cloudflare maintains another fork. The supplied material does not specify the exact version cutoff or release timetable for closed-source releases.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB has been source-available rather than open source since 2019; a commenter notes that the last Business Source release, 23.1.28, was relicensed to Apache 2.0 in April 2026. Cockroach Labs published its move to private development for CockroachDB and Pebble on September 15, 2026, saying the existing public repositories would remain available but no longer reflect ongoing work.

**「Impact」** Teams that depend on CockroachDB source for audits, patching, or independent forks will be limited to the last publicly released code—v23.1.28, which commenters note was relicensed as Apache-2.0 in April 2026—or to older forks such as Oxide&\#x27;s 22.1-based line. They should plan for future releases to be unavailable for such use.

**「Community discussion」** Commenters debated the business rationale and the limits of closed-source protection: one argued the change is simply better for Cockroach Labs&\#x27; business, while another argued that AI-assisted reverse engineering makes source concealment a weaker defense. Others focused on existing forks and pointed out that the announcement is from September.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>

</ul>
</details>

**Tags**: `#open source licensing`, `#databases`, `#CockroachDB`, `#software business models`, `#community forks`

---

<a id="item-tech-news-8"></a>
### [Show HN: chonk.cpp reports 107.9 tok/s on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

V3sr has released chonk.cpp, an open-source inference engine that, according to the author&\#x27;s benchmarks, decodes Mistral 5 Nano \(95B\) at 107.9 tok/s on a single RTX 3090. In a v1.1 update, the author reports that 32K-context runs using Q8\_0 and MTP-2 improved from 412.51 to 1,625.37 tok/s for prefill and from 67.63 to 79.33 tok/s for decode. These are self-reported results measured on a prompt that repeats a paragraph and a Python function, and they have not been independently validated.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Why a 95B model can fit a 24 GB card」** Mistral 5 Nano is an open-weight Mixture-of-Experts model with 95B total parameters but only about 6.7B active per token, jointly pretrained with NVIDIA through the Nemotron Coalition and post-trained by Mistral. That small active-parameter fraction is what makes single consumer-GPU inference plausible: only a subset of weights is touched per token, so the remainder can be quantized and offloaded rather than held fully resident in VRAM.

**「Impact」** Local-inference users with 24GB GPUs can try running a 95B mixture-of-experts model with this engine, but the reported throughput comes from specific quantizations such as Q8\_0 and Q6\_K and a repeating workload, so real-world performance and compatibility need to be checked on each hardware setup.

**「Community discussion」** Commenters focused on practical hardware experience: one reported getting 70 tok/s on an RTX 4090 after tweaking the setup, while another asked whether a 95B model could fit on two 16GB RTX 5060 Ti cards plus 64GB of DDR5. Another commenter called the project a strong start and questioned why Nvidia had not released a similar tool.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-nano">Mistral 5 Nano - Intelligence, Performance &amp; Price... | Artificial Analysis</a></li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#local inference`, `#MoE`, `#quantization`, `#GPU optimization`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Immich v4.0.0 major release announced](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich, the open-source self-hosted photo management tool, has published the announcement post for version 4.0.0, a new major version of the project. The supplied item contains only the post&\#x27;s title and URL, so the specific features, breaking changes, migration steps, and upgrade requirements of v4.0 are not established here; anyone running an instance should check the linked release notes before upgrading. Community reaction focused on operational concerns around the release rather than on new capabilities.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich is a self-hosted photo and video management server distributed as versioned releases; its release notes have flagged API breaking changes in earlier versions, and its upgrade documentation directs operators to review release notes and update IMMICH\_VERSION in the .env file when moving to a new version. That upgrade procedure is the context operators face when evaluating a major-version release such as v4.0.

**「Community discussion」** The most substantive concern raised was backup and restore: one commenter said it currently requires stopping the container and writing a custom shell script to back up the database, media, and other directories, and argued that non-technical family members would not be able to recover photos from such a setup. Others reported smooth day-to-day use — one mixed iOS/Android household chose Immich over Ente partly because it does not apply its own encryption, leaving photos directly readable on disk, while another running a local instance over Tailscale noted that the VPN occasionally drops and must be reconnected manually, prompting consideration of cloud hosting with better backup options. A separate commenter asked whether AI-assisted photo culling can be done privately without uploading images to services like OpenAI when local hardware is unavailable.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich -app/ immich · GitHub</a></li>
<li><a href="https://docs.immich.app/install/upgrading/">You can see versions that had breaking changes here. | Immich</a></li>

</ul>
</details>

**Tags**: `#Immich`, `#self-hosted`, `#photo management`, `#open source`, `#major release`

---

<a id="item-tech-news-10"></a>
### [Libjpeg-Turbo Maintainer Opens Discussion on Funding and Future](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

Libjpeg-turbo&\#x27;s maintainer has opened a public discussion on the project&\#x27;s future and funding sustainability, asking the companies that benefit from the widely used JPEG library whether his 17 years of experience with the codebase are “worth something.” The thread frames the problem as maintainer burnout and the terms of company support and outside contribution, not as a new release or technical change.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** libjpeg-turbo is a widely used open-source JPEG codec library whose upkeep has rested on a very small set of maintainers rather than the large companies that depend on it. According to coverage of the maintainer&\#x27;s writeup, AI-generated bug reports have roughly multiplied the incoming report volume tenfold, leaving him with about 300 hours of unfunded work over six months and prompting a feature freeze through at least 2028, which is the situation driving the debate over funding and contribution models.

**「Impact」** For organizations that depend on libjpeg-turbo, the discussion makes maintenance capacity an explicit planning issue: they may need to fund the project or accept a future with competing forks. A commenter who described being in a similar position recommends letting forks compete early rather than waiting for burnout.

**「Community Discussion」** Commenters floated competing sustainability models: one predicted “one-way open source” in which contributors must be vetted and join the project, while another proposed a SQLite-style model with free code but paid, hidden test suites and benchmarks and no pull requests. A separate disagreement concerns security reporting: one commenter says they filed a report in 2024 and the fix eventually landed, questioning the maintainer&\#x27;s statement that he has not received such a report for years.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959">The Future of Libjpeg-Turbo - GitHub</a></li>
<li><a href="https://tldr.tech/story/5232097d-967a-4563-828f-8d6776fb4f4a">AI-driven bug reports strain libjpeg-turbo maintainers | TLDR</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#sustainability`, `#libjpeg-turbo`, `#maintainer-burnout`, `#community-governance`

---

<a id="item-tech-news-11"></a>
### [Lies, Damned Lies, and AI Benchmarks: A Critique of Evaluation Rigor](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

Hamel published an essay titled &quot;Lies, Damned Lies, and AI Benchmarks&quot; that critiques the validity of AI benchmarks, a topic commenters connected to contamination, flawed benchmark design, and weak experimental rigor. The item is commentary on a known evaluation problem rather than a newly shipped tool or an independent benchmark result.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Why benchmark scores get used, and why they mislead」** AI benchmarks are standardized test sets used to rank models, and practitioners commonly choose a model by comparing published scores. Public benchmark results are vulnerable to contamination, where test questions or close variants leak into training data, and to narrow test design that rewards solutions passing a specific check rather than solving the underlying task. Hamel&\#x27;s essay makes the practical case that readers should not rely on someone else&\#x27;s score to pick a model.

**「Impact」** For practitioners, the practical takeaway is to treat leaderboard scores as weak evidence and test candidate models on their own workloads, since commenters report that frontier models perform unevenly across coding, agentic, and multimodal tasks.

**「Community Discussion」** Commenters argued that AI evaluation is harder than leaderboard scores suggest: one said frontier models are uneven enough that practitioners must test them on their own tasks, while others noted that visible tests can be gamed, hidden tests can reward guessing the test, and the field often lacks the controls and systematic variation of mature experimental science. Another commenter proposed calculating signal-to-noise ratios from repeated runs of the same model and question as a simpler way to flag unreliable benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#evaluation methodology`, `#benchmark contamination`, `#AI research`, `#model evaluation`

---

<a id="item-tech-news-12"></a>
### [Report: HMRC Breach Exposed Data of 8.5 Million People](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A report says HMRC, the UK tax authority, suffered a data breach affecting the contact data of 8.5 million people and alleges that those affected were never notified. The incident has drawn a regulatory reprimand, according to the report. Details such as the breach mechanism, timing, and HMRC&\#x27;s response are not established in the report summary.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** The UK Information Commissioner’s Office has previously used reprimands in high-profile breach cases. In July 2024, it reprimanded the Electoral Commission after a cyber attack compromised servers containing personal information on about 40 million people.

**「Community discussion」** Commenters disputed the characterization of the exposed data as low-sensitivity, with one arguing that callers&\#x27; names, addresses, and dates and times of contact are valuable metadata for scams impersonating HMRC. Another commenter asked whether the full text of the ICO reprimand is publicly available.

<details><summary>References</summary>
<ul>
<li><a href="https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/07/ico-reprimands-the-electoral-commission-after-cyber-attack-compromises-servers/">ICO reprimands the Electoral Commission after cyber attack...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#privacy regulation`, `#government IT`, `#UK`

---

<a id="item-tech-news-13"></a>
### [Huawei Targets Over 2 Million AI Chip Shipments in 2027 Despite HBM Shortage](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei has issued planning guidance to suppliers aiming to ship more than 2 million AI chips in 2027, roughly double its expected 2026 level, according to three sources cited by Reuters on December 18. The figure is a planning guideline rather than a committed delivery forecast, and Reuters reports that shortages of high-bandwidth memory \(HBM\) could prevent Huawei from reaching it. Huawei has asked some customers to supply their own HBM and has warned that certain products may fall back to older HBM2, HBM2E or LPDDR5 memory. Rotating chairman Xu Zhijun previously said Huawei&\#x27;s Ascend chip shipments had already exceeded 1 million units in 2026.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** HBM is the high-speed memory paired with AI accelerators, making its availability a key constraint on how many Ascend systems Huawei can build. Huawei rotating chairman Xu Zhijun has said Ascend shipments exceeded 1 million units in 2026, establishing the baseline for the reported 2027 planning target. That target is a planning guideline issued to suppliers, not a committed delivery forecast.

**「Procurement impact」** Huawei&\#x27;s customers planning 2027 AI deployments may need to source their own HBM or accept HBM2, HBM2E, or LPDDR5 alternatives, making memory procurement and system design a condition of supply. Because the 2 million-unit figure is planning guidance rather than a committed forecast, volume availability remains subject to the HBM shortage the report identifies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/">Huawei targets over 2 million AI chips in 2027 but ... - Reuters</a></li>

</ul>
</details>

**Tags**: `#Huawei`, `#AI chips`, `#HBM`, `#semiconductor supply chain`, `#Ascend`

---

## Financial News

<a id="item-finance-news-1"></a>
### [英伟达据报向云服务商提出保留服务器所有权并分成的新模式](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

据彭博社援引知情人士报道，英伟达已开始向云服务商提出一套新的商业条款：由英伟达保留其位于美国以外数据中心的服务器所有权，并与云服务商分享收入。知情人士称，云服务商需作出多年期承诺，使用英伟达最新的 Vera Rubin 200 芯片，分成比例取决于云服务商向客户收取的价格，通常按租用 GPU 的每小时费用计算。

telegram · zaihuapd · Dec 18, 05:00

**「Background」** Nvidia has traditionally sold its chips and server systems to cloud providers, which then rent out the computing capacity and keep the fees. The reported proposal would instead leave Nvidia owning data-center servers outside the US and compensate it through a share of rental revenue.

**「Impact」** Cloud providers outside the US would avoid carrying the servers on their own books, but in exchange would commit to multi-year use of Nvidia&\#x27;s Vera Rubin 200 chips and share per-hour GPU rental revenue with Nvidia, on terms the reported sources did not quantify.

<details><summary>References</summary>
<ul>
<li><a href="https://blogs.nvidia.com/blog/nvidia-unlocks-ai-compute-at-scale-capital-partners-to-power-ai-infrastructure-buildout/">NVIDIA Unlocks AI Compute at Scale, Inviting Partners to ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-rolls-revenue-sharing-model-205954577.html?fr=sycsrp_catchall">NVIDIA rolls out revenue-sharing model to finance AI cloud ...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#AI data centers`, `#cloud computing`, `#revenue sharing`, `#semiconductors`

---

<a id="item-finance-news-2"></a>
### [Nvidia asks cloud chip customers to vet downstream users](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia has asked cloud companies that rent its chips to check users of that computing capacity beyond their direct customers and report suspected export-control violations, providing vetting records when requested, according to a report on the document. The request followed a US rule that took effect on November 19 restricting Chinese companies’ remote access to advanced AI chips.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The request follows a U.S. rule that took effect on Nov. 19 restricting Chinese companies’ remote access to advanced AI chips; at a Senate hearing on Dec. 3, Nvidia CEO Jensen Huang said chipmakers can hardly know who uses a chip several layers further down the supply chain.

**「Impact」** The requirement extends export-control screening beyond direct chip buyers to companies that purchase remote computing capacity, adding a compliance step for cloud providers serving those users.

**Tags**: `#Nvidia`, `#export controls`, `#AI chips`, `#cloud computing`, `#US-China technology`

---