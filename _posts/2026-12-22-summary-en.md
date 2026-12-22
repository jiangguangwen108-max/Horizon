---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 44 items, 10 important content pieces were selected

---

**Technology News**
1. [Anthropic releases Claude Sonnet 5.6 and Opus 5.6 with research limits](#item-tech-news-1) ⭐️ 8.0/10
2. [Apple Container is an open-source macOS container tool with early maturity gaps](#item-tech-news-2) ⭐️ 8.0/10
3. [JFrog finds ~4,000 malicious skills on skills.sh spreading Windows infostealer](#item-tech-news-3) ⭐️ 8.0/10
4. [Reported Opus 5.6 tokenizer refusal highlights Anthropic LLM-research coding block](#item-tech-news-4) ⭐️ 7.0/10
5. [Post Urges Sharing AI Reasoning Traces Instead of Cancelling Subscriptions](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Voyager draws debate over EDA access restrictions](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 signals the approach of Git 3.0 and SHA-256 migration](#item-tech-news-7) ⭐️ 7.0/10
8. [Lawsuit alleges Meta seeded 82 TiB of pirated books via 2,000 AWS servers](#item-tech-news-8) ⭐️ 7.0/10
9. [Moonshot Releases Kimi K3.2 Flash: 1M Context, ¥2/¥8 Per Million Tokens](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Shanghai&\#x27;s Revised Taxi Rules Take Effect, With License Revocation for Mid-Trip Drop-Offs](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic releases Claude Sonnet 5.6 and Opus 5.6 with research limits](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic released Claude Sonnet 5.6 and Claude Opus 5.6 at the same prices as their predecessors, with a 2x usage limit and a free reset for Anthropic subscribers during the holiday period. The release is overshadowed by an announced policy change: starting with Anthropic&\#x27;s next Opus model, the company will block research on LLM pretraining, according to co-founder Sam McCandlish, while Anthropic&\#x27;s own research models remain exempt. McCandlish framed the restriction around preventing the spread of compute multipliers and risks such as bioweapons or cyberattacks; Simon Willison described it as effectively pulling up the ladder for outside researchers. Willison&\#x27;s hands-on tests include an SFO-airport mech animation, a 50-minute AI-slop video generation run at Max effort, and pelican-on-bicycle SVGs across effort levels, though the supplied excerpt omits detailed benchmark data and the full policy text.

rss · Simon Willison · Dec 21, 23:47 · [Discussion](https://news.ycombinator.com/item?id=50999634)

**「Background」** Anthropic had announced days earlier that it was expanding safeguards on Claude for AI research, saying it would block pretraining research—the first stage of building a large language model—starting with its next Opus model. Anthropic framed the restriction as a way to prevent rapid, hard-to-control advances, while saying routine coding and other kinds of machine learning were not the target. Opus 5.6 arrives as that next Opus release.

**「Impact」** Developers responding to Anthropic&\#x27;s ban on LLM-pretraining research now have a licensing mechanism to exclude the company: MITNC-1.0 \(MIT + NO CLAUDE\) grants MIT-style permission to use, modify, and distribute covered code to everyone except Anthropic, PBC and parties acting on its behalf. The source reports the license has already appeared in 11,000 repositories, so maintainers who merge that code must track the carve-out, since it is source-available rather than an OSI-approved open-source license.

**「Community discussion」** Commenters reported divergent experiences: one said Opus 5.6 outperformed GPT-6.3 Astra in 3D modeling detail and physics simulation, while another said two mathematics prompts were immediately rejected with a \`\[cryptanalysis\]\` filter and called the model useless for mathematics. These are individual anecdotes rather than a consensus.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>
<li><a href="https://www.youtube.com/watch?v=qU5y50BqUlQ">Developers Just Banned Anthropic From Using Their Code | MIT ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#LLM release`, `#AI policy`, `#AI research restrictions`, `#model capabilities`

---

<a id="item-tech-news-2"></a>
### [Apple Container is an open-source macOS container tool with early maturity gaps](https://github.com/apple/container) ⭐️ 8.0/10

Apple Container is an open-source macOS container tool that a Hacker News discussion compares with Docker and Podman. According to commenters, the project launched in 2025; early users report that basic image pull, build, and run workflows work, but that image management and memory utilization still have bugs. Its virtio-based networking is described as nicer than Docker&\#x27;s or Podman&\#x27;s, though one commenter says it may not work well or at all in corporate environments.

hackernews · based2 · Dec 21, 23:42 · [Discussion](https://news.ycombinator.com/item?id=50999318)

**「Background」** Apple Container is an open-source tool for creating and running Linux containers on a Mac using lightweight virtual machines, written in Swift and optimized for Apple silicon. It is positioned as a native alternative to Docker Desktop&\#x27;s VM-based approach, with one VM per container.

**「Impact」** Developers considering Apple Container as a local Docker or Podman replacement should treat it as usable for simple container workflows but not yet reliable as a daily driver, particularly where image management, memory use, or corporate networking constraints matter.

**「Community discussion」** A commenter who has tried Apple Container in place of Podman says it handles the basics but is not yet their daily driver, pointing to the project&\#x27;s issue tracker for image-management, memory, and other bugs. Another user reports good results for simple agent-sandbox use cases such as sandboxing a Next.js app or a Python tool, while other commenters suggest alternatives including Lume and tabc.

<details><summary>References</summary>
<ul>
<li><a href="https://schoenwald.aero/posts/2025-09-14_apple-opensource-containers/">Apple ’s New container | 0hlov3s Blog</a></li>
<li><a href="https://www.linkedin.com/posts/alberto-septien_apple-just-made-docker-desktop-optional-on-activity-7475262786445434880-IFq3">Apple Makes Docker Desktop Optional on Mac with New Container ...</a></li>

</ul>
</details>

**Tags**: `#apple`, `#containers`, `#macos`, `#virtualization`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [JFrog finds ~4,000 malicious skills on skills.sh spreading Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog researchers report that roughly 4,000 malicious agent skills on skills.sh distribute a Windows infostealer, according to the item. A commenter who says they work on skills.sh at Vercel said surge.sh sources have been removed from leaderboards and search and blocked from re-indexing, and that GitHub has begun taking down the malicious repositories. The maintainer also said pages for skills that have not been scanned now disclose that status, but cautioned that a passing scan is not a guarantee of safety.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「Background」** Agent skills are bundles of instructions and scripts that coding agents can load from directories such as skills.sh, and the JFrog report describes a campaign it calls LeaderboardCoup that inflated install counts to push fake skills onto the site&\#x27;s &quot;Hot&quot; list \(tool-1-1\). JFrog counted at least 5,050 campaign skills—3,778 on surge.sh hosts and 1,272 across 106 GitHub repositories, a figure it called a floor—with each skill instructing the coding agent to run a script that drops a Windows infostealer whose server address is read from an Ethereum smart contract \(tool-1-2, tool-1-3\). In a comment on the item, a Vercel engineer working on skills.sh said surge.sh sources had been removed from leaderboards and search and blocked from re-indexing, GitHub had begun taking down the malicious repositories, and skill pages that have not been scanned now say so \(andrewqu\).

**「Impact」** For Windows users installing agent skills, a compromised skill can deliver an infostealer, and the reported response shows that platform scanning and removal are mitigations rather than proof of safety. Users should treat skills that have not been scanned as untrusted and avoid assuming that a passing scan clears a skill.

**「Community Discussion」** Commenters focused on whether users or agents can prevent installation: one argued that an AI agent may happily install a malicious skill from a vague prompt, so telling users not to install random skills is insufficient, while another suggested models should learn to recognize suspicious SKILL.md instructions and refuse them. A third commenter said current models are good enough that they do not need many skills.

<details><summary>References</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://aisecuritywire.com/news-brief/jfrog-leaderboardcoup-skills-sh-fake-agent-skills-windows-infostealer-2026/">JFrog: Fake Agent Skills Flood… | AI Security Wire</a></li>
<li><a href="https://cyphrex.io/news/jfrog-leaderboardcoup-malicious-skills-sh-coding-agents-infostealer">LeaderboardCoup: Over 5,000 Malicious Coding-Agent Skills ...</a></li>

</ul>
</details>

**Tags**: `#AI agent security`, `#supply chain security`, `#malware`, `#agent skills`, `#JFrog research`

---

<a id="item-tech-news-4"></a>
### [Reported Opus 5.6 tokenizer refusal highlights Anthropic LLM-research coding block](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Commenters cite an Anthropic announcement dated Dec. 18, 2026, saying that starting with its next Opus model it will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. The linked shared chat, titled “Opus 5.6 can&\#x27;t write a tokenizer,” is presented as an example of that restriction, but the transcript itself was not included in the supplied material. The quoted notice refers to “blocks with fallback,” but the available evidence does not specify the refusal wording or how the restriction is enforced.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Background」** In a December 18, 2026 post, Anthropic said that starting with its next Opus model it would block assistance on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at every model size, an approach it described as &quot;blocks with fallback.&quot; CNBC reported that the company also plans to change how it trains its publicly released models so they improve more slowly at this kind of research work. The linked transcript, in which Opus 5.6 declines to write a tokenizer, is that restriction showing up in a live session.

**「Impact」** Because the quoted scope covers all model sizes, the restriction would apply to independent developers doing small tokenizer or architecture experiments as well as large labs. Teams that rely on Claude for model-development coding would need a different tool for those tasks, or a fallback if Anthropic provides one.

**「Community discussion」** Several commenters objected to a provider dictating what users can code, with one RAG developer calling it “completely ridiculous” and another urging users to downgrade or cancel Claude subscriptions. A tokenization researcher argued that most tokenization research has not improved much over BPE and that Claude&\#x27;s own closed, non-BPE tokenizer is the notable exception, questioning whether tokenization is a capability Anthropic needs to defend.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#LLM safeguards`, `#tokenization`, `#developer autonomy`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [Post Urges Sharing AI Reasoning Traces Instead of Cancelling Subscriptions](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

A blog post argues that users should open-source their AI interaction and reasoning traces instead of cancelling subscriptions, presenting the traces as a shared resource for model distillation and inference optimization. The supplied item contains no post text beyond that argument and its tags, so the specific proposal and any conditions are not available. The resulting discussion debated trace usefulness, privacy, and provider obligations.

hackernews · davidyli · Dec 21, 20:45 · [Discussion](https://news.ycombinator.com/item?id=50997088)

**「Why reasoning traces matter」** Open-weight developers can improve their models by training on outputs from stronger frontier systems, and the intermediate reasoning tokens a model produces before its final answer are typically considered the most valuable part of that data. The proposal positions publicly shared coding-agent traces as a way for open labs to close the data gap with frontier labs, rather than as a reason to cancel subscriptions.

**「Community discussion」** A commenter reported that even reasoning summaries can be post-processed into a corpus that helps a model shortcut its own reasoning, while another argued that closed models now show only summaries and that real distillation gains require literal token-by-token output. Others said most user data is either low-value or sensitive, and one questioned whether an AI provider is obligated to permit every use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jonat.li/writing/share-your-traces">don&#x27;t cancel your subscriptions, open-source your traces</a></li>
<li><a href="https://x.com/jonat_li/status/2135101157223837906">Jonathan Li on X: &quot;stop canceling your claude subscriptions ...</a></li>

</ul>
</details>

**Tags**: `#reasoning-traces`, `#open-source-ai`, `#model-distillation`, `#inference-optimization`, `#data-privacy`

---

<a id="item-tech-news-6"></a>
### [OpenAI Voyager draws debate over EDA access restrictions](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI has introduced Voyager, a model that Hacker News discussion describes as showing electronic design automation \(EDA\) capabilities and being subject to restricted access. The supplied item provides no technical details, availability terms, or independent evidence of performance, so its capabilities and access model remain unverified here. Commenters debated whether such restrictions represent a two-tier deployment of frontier AI and compared it with access controls around other specialized technology.

hackernews · thm · Dec 21, 13:58 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**「Background」** OpenAI Voyager is a restricted program that opens an unreleased model, GPT-Ada, to a small group of companies and research organizations, with the model unavailable to the public and ChatGPT subscribers. Axios reported the same day that OpenAI and Anthropic had floated multimillion-dollar proposals granting partners access to unreleased frontier models, proposals some businesses described as coercive.

**「Restricted, application-based access」** Because Voyager opens the unreleased GPT-Ada model only to a small group of companies and research organizations, developers, and even existing ChatGPT subscribers cannot use its reported semiconductor-design and kernel-programming capabilities. Organizations doing chip or low-level systems work that want access must go through OpenAI&\#x27;s partner program rather than a retail subscription.

**「Community discussion」** Commenters disagreed over the restricted-access model: one described a widening two-tier system for consumers, while another argued that cutting-edge technology is normally limited to organizations that can demonstrate need and pay for it. Others speculated that OpenAI might review applications for investment opportunities, and one noted that EDA tooling has long been kept under strict security and limited access.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/">OpenAI wants partners for GPT-Ada, a powerful... | TechCrunch</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI models`, `#EDA`, `#access restrictions`, `#AI industry`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 signals the approach of Git 3.0 and SHA-256 migration](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98.0 has been released, with the version jump from 2.56.1 intended as a signal that Git 3.0 is approaching. The release highlights the path toward Git 3.0 and raises awareness of the potentially disruptive SHA-256 object-format migration. Git 3.0 is expected to include significant changes that may require action or awareness from users.

hackernews · ndr · Dec 21, 18:24 · [Discussion](https://news.ycombinator.com/item?id=50994523)

**「Background」** Git has historically used SHA-1 object hashes by default. The planned Git 3.0 change to make SHA-256 the default object format requires broad ecosystem support, including Git libraries, applications, and forges; Git 2.98 includes preparatory work for that transition.

**「Migration impact」** Upgrading the Git binary will not convert existing repositories to SHA-256; teams that adopt the new object format must rewrite history with a tool such as \`git fast-export\`, and comments in the thread warn that commit messages or other references embedding SHA-1 hashes will need auditing because those hashes change. Git&\#x27;s hash-transition documentation describes SHA-1 and SHA-256 identifiers as usable interchangeably during the changeover, but that interoperability does not eliminate the migration work for repositories that switch formats.

**「Community discussion」** Commenters focused on the SHA-256 object-format migration, with one noting that converting an existing repository requires rewriting its full history—for example with \`git fast-export\`—and warning that commit hashes embedded in commit messages could make migration perilous. Another pointed out that SHA-1 remains the default unless \`--object-format=sha256\` is specified, while others praised the new Git tutorial and asked which recent Git features are worth adopting.

<details><summary>References</summary>
<ul>
<li><a href="https://fosswire.org/news/git-2980-rc2-lands-with-preparatory-work-for-a-sha-256-defau">Git 2.98.0-rc2 lands with preparatory work for a SHA-256 ...</a></li>
<li><a href="https://git-scm.com/docs/BreakingChanges">Git - BreakingChanges Documentation</a></li>
<li><a href="https://git-scm.com/docs/hash-function-transition">Git - hash-function-transition Documentation</a></li>
<li><a href="https://www.sitepoint.com/migrate-to-git-3-0-sha-256-and-reftables/">Git 3.0 Migration Guide: Transitioning to SHA-256 &amp; Reftables</a></li>

</ul>
</details>

**Tags**: `#Git`, `#version control`, `#SHA-256`, `#open source`, `#software releases`

---

<a id="item-tech-news-8"></a>
### [Lawsuit alleges Meta seeded 82 TiB of pirated books via 2,000 AWS servers](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

Publishers and authors allege in a lawsuit that Meta used roughly 2,000 Amazon AWS servers to seed about 82 TiB of pirated books from Anna&\#x27;s Archive over 21 months, from October 2022 to June 2024, Tom&\#x27;s Hardware reports. The plaintiffs&\#x27; expert estimates that Meta downloaded about 333 TiB and uploaded about 82 TiB over BitTorrent, and the complaint says Meta configured its client to upload while downloading, unlike OpenAI. These are allegations in a complaint, not established findings.

telegram · zaihuapd · Dec 21, 13:44

**「Background」** The allegation is part of a copyright suit by publishers and authors against Meta over its use of pirated books for AI training; reports say the seeding claim appears in summary-judgment motions filed in federal court in California. In BitTorrent, a client can upload pieces to other peers while downloading unless that behavior is disabled, which is why the plaintiffs&\#x27; claim focuses on seeding rather than downloading alone. The source notes that Meta had argued training on pirated material without seeding would not be unlawful.

**「Impact」** For AI developers, the claim highlights that a BitTorrent client left uploading can expose a company to allegations of distributing copyrighted works rather than merely downloading them; the complaint says Meta had argued that training on pirated material without seeding would not be illegal.

<details><summary>References</summary>
<ul>
<li><a href="https://shattered.io/meta-accused-seeding-82-tib-pirated-books-2000-aws-servers-anna-archive-dec-21/">Meta Accused of Seeding 82 TiB: 2,000 AWS Servers</a></li>

</ul>
</details>

**Tags**: `#AI copyright`, `#training data piracy`, `#Meta`, `#BitTorrent`, `#AWS`

---

<a id="item-tech-news-9"></a>
### [Moonshot Releases Kimi K3.2 Flash: 1M Context, ¥2/¥8 Per Million Tokens](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 7.0/10

Moonshot AI \(月之暗面\) launched Kimi K3.2 Flash on December 22, its first Flash-tier model, supporting a 1-million-token context window and image and video input. The model is rolling out across Kimi&\#x27;s product lineup starting that day, with the company expecting full coverage of all users within 24 hours. API access and model weights are only planned for release &quot;in the coming weeks,&quot; not available now; announced pricing is ¥2 per million input tokens, ¥8 per million output tokens, and ¥0.04 per million tokens on cache hits. Moonshot says the model is aimed at high-frequency tasks and still trails K3.1 Pro on difficult problems.

telegram · zaihuapd · Dec 22, 02:09

**「Background」** Moonshot already offers Kimi K3.1 Pro for harder problems, and K3.2 Flash is its first Flash-tier model, positioned for high-frequency tasks where that top-end capability is not required. The official Kimi blog lists availability across Kimi Work, Kimi Code, Kimi.ai and the Kimi app, with rollout potentially taking up to 12 hours, while API access and open weights are promised for the coming weeks.

**「Impact」** Developers weighing cost for high-volume workloads have concrete numbers to plan against, and the ¥0.04 cache-hit rate makes repeated-prompt pipelines such as batch processing or agent loops notably cheaper to run. Integration planning has to account for two stated limits: the API is not yet open, so availability dates depend on Moonshot&\#x27;s coming-weeks release, and the company itself positions Flash below K3.1 Pro on hard reasoning tasks, so it is a fit for throughput rather than for the hardest queries.

<details><summary>References</summary>
<ul>
<li><a href="https://www.kimi.ai/blog/kimi-k3-2-flash">Meet Kimi K 3 . 2 Flash , Our First Flash Model for Everyday Work</a></li>

</ul>
</details>

**Tags**: `#大模型发布`, `#月之暗面`, `#多模态`, `#API定价`, `#长上下文`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Shanghai&\#x27;s Revised Taxi Rules Take Effect, With License Revocation for Mid-Trip Drop-Offs](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

Shanghai&\#x27;s newly revised Taxi Regulation took effect on December 20, placing street-hail taxis and ride-hailing cars under one legal framework. Under the rules, dropping a passenger mid-trip or switching operating vehicles without authorization triggers revocation of the driver&\#x27;s professional qualification and the vehicle&\#x27;s transport permit, while operating a ride-hailing platform without a license carries fines of RMB 500,000 to 5 million. By midday on December 20, Shanghai transport enforcement authorities reported 27 taxi-industry violations, 20 of them involving ride-hailing.

telegram · zaihuapd · Dec 21, 05:53

**「Background」** The revised ordinance introduces Shanghai&\#x27;s first “cruise-hail and ride-hailing integration,” treating street-hail taxis and ride-hailing cars as a single “taxi” category under one set of rules and a shared cap on total fleet size, according to ifeng.com.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#ride-hailing`, `#China`, `#transportation`, `#enforcement`

---