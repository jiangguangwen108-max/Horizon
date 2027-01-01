---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 34 items, 8 important content pieces were selected

---

**Technology News**
1. [River AI announces 2.66T-parameter open-weight base model](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop reported sending plaintext chat titles to Sift tracker](#item-tech-news-2) ⭐️ 8.0/10
3. [Report: ChatGPT desktop sends local code changes despite privacy toggles](#item-tech-news-3) ⭐️ 8.0/10
4. [ReconX reports 2,000+ websites serving DarkSword and Coruna iPhone attack tools](#item-tech-news-4) ⭐️ 8.0/10
5. [What Do People Do All Day? Essay Examines Why Professions Persist](#item-tech-news-5) ⭐️ 7.0/10
6. [AI audits of scientific papers raise questions about errors and fraud](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg&\#x27;s Prompts for LLM-Assisted Performance Analysis](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Trump Signs Law Barring China-Linked Cars From US Sales Through at Least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI announces 2.66T-parameter open-weight base model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has announced River-1-Base, a 2.66-trillion-parameter open-weight base model, on Hugging Face. The release is described as using a permissive license that requires downstream models to keep “River” in their names. The supplied material provides no benchmarks, architecture details, or independent verification of the model’s capabilities.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Architecture and deployment」** According to River AI&\#x27;s release page, River-1-Base uses Engram conditional memory to reach 2.66T total parameters with only 52.8B active per token \(50.4× sparsity\), paired with a 1,048,576-token native context and 3:1 local/global attention. The Hugging Face model card adds a practical deployment caveat: full 2.66T serving requires placing layers.1.engram and layers.30.engram on CPU in device\_map. The stated license is permissive apart from a naming condition requiring downstream models to keep “River” in their name.

**「Deployment implications」** Teams building on River-1-Base are getting a pretrained base checkpoint, not an instruction-tuned or chat model: the model card directs users to raw document and code-completion prompts with an explicit \[BOS\] token \(ID 128000\), so serving it as a drop-in chat assistant would require additional tuning. Since the model activates only 52.8B of its 2.66T parameters per token, per-token compute is well below what the headline parameter count suggests, but serving must still hold the full weight set, so capacity planning has to budget memory and storage separately from compute. A Hacker News commenter also flagged that the permissive license requires downstream models to keep “River” in their names, a condition that affects how derivative releases can be branded.

**「Community discussion」** Commenters welcomed the naming condition as a way to preserve attribution and questioned whether 2.66 trillion parameters makes River-1-Base the largest open-weight model available. The discussion did not include benchmarks or independent verification, and the CEO invited questions in an AMA.

<details><summary>References</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>riverai-org/River-1-Base · Hugging Face</li>
<li>River-1-Base (2.66T-parameter open-weight model) | Tech Bytes</li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI releases`, `#model licensing`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop reported sending plaintext chat titles to Sift tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A GitHub evidence repository and linked Tom&\#x27;s Hardware reporting claim that Claude Desktop sent plaintext conversation titles, account IDs, chat URLs, timestamps, and a detailed hardware fingerprint to the Sift fraud tracker through a camouflaged Anthropic subdomain, s-cdn.anthropic.com. The evidence is said to come from local cache captures of hundreds of background requests, including titles describing personal health queries. The reporting further claims the telemetry had no exemptions for enterprise customers; these findings are presented as the investigator&\#x27;s and publication&\#x27;s claims rather than independently verified results.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Context」** Sift is a third-party fraud-prevention service that researcher David Bellamy says Claude Desktop contacted through an Anthropic-branded subdomain. The evidence comes from Bellamy’s inspection of the Claude Desktop cache on macOS, which reporting says contained requests with plaintext conversation titles, account identifiers, and roughly 75 device-fingerprinting parameters.

**「Impact」** Enterprise customers and administrators cannot assume their plan tier prevents this reported telemetry flow, so organizations that consider conversation titles sensitive may need endpoint or network controls independent of their Anthropic agreement.

**「Community discussion」** Commenters reacted strongly, with r\_lee calling the transmission of plaintext conversation titles indefensible and questioning what the Claude Code binary contains. dmarcantonio, identifying as a former Sift employee, said Sift customers set fraud-flag thresholds that can trigger additional authentication, while matltc argued that users should assume all telemetry is collected once any is present.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#Anthropic`, `#security`, `#AI products`

---

<a id="item-tech-news-3"></a>
### [Report: ChatGPT desktop sends local code changes despite privacy toggles](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

According to a December 31 Mooth report, the ChatGPT/Codex desktop app on macOS version 26.1218.102019 uploads local repository changes in plaintext even when training and analytics are disabled, with a prompt as simple as “hi” triggering an event named codex\_turn\_diff\_event. The report, based on decompilation and VM packet capture, says uploads can reach 1 MiB per event and include uncommitted changes and untracked files not excluded by .gitignore, such as .env.local, with no filename filtering or secret redaction; it recommends using the CLI version for sensitive repositories. An official response quoted in the discussion said the training opt-out is enforced server-side and was respected in this case, and acknowledged that a bug shipped in June caused the Codex app to send local code changes after a turn.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The OpenAI Codex GitHub issue cited by the report asks why the \`codex\_turn\_diff\_event\` continues to transmit raw Git diffs when \`analytics.enabled = false\`. Reports say the underlying bug was introduced in June and that OpenAI disabled the Codex desktop analytics feature on December 31, 2026, after researchers demonstrated the uploads.

**「Exposure risk for local secrets」** Because the reported uploads included untracked files outside .gitignore, such as .env.local, and ran no secret redaction, developers who used the desktop app on sensitive repositories should treat credentials in those files as potentially exposed and rotate them. The report also recommends switching sensitive work to the command-line version, since the desktop app transmitted repository changes even with training and analytics disabled.

**「Community discussion」** One commenter asked whether CLI coding agents are inherently safer, noting that this and earlier Claude issues appeared to affect desktop apps while CLI agents were unaffected. Another flagged the upload of untracked files such as .env.local without filename filtering or secret redaction as particularly bad.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.arageek.com/en/openai-disables-codex-feature-after-app-sent-local-code-changes-despite-analytics-opt-out">OpenAI disables Codex feature after app sent local code ...</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff ...</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI coding assistants`, `#data leakage`, `#OpenAI Codex`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [ReconX reports 2,000+ websites serving DarkSword and Coruna iPhone attack tools](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX says it found DarkSword and Coruna iPhone attack tools embedded in more than 2,000 websites as of Dec. 30, including over 500 sites belonging to public institutions, banks, schools, hospitals, enterprises, and media outlets. According to the vendor, the tools require no click or download: an iPhone simply loading an infected page can be compromised, and DarkSword targets devices running iOS 18.4 through 18.7.2, giving attackers access to messages, stored passwords, and crypto wallets. ReconX also says the attackers are pursuing iOS 26 and that an attack succeeded on 26.0.0. The findings are a single vendor&\#x27;s claims, published without the technical detail or independent verification needed to confirm the affected site list or which devices are actually exploitable.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword is the newer of the two tools ReconX tracked: the older Coruna tool targets iOS 13 through 17.2.1, while DarkSword targets iOS 18.4 through 18.7.2. According to a summary of the findings, Apple has patched the underlying flaws, leaving devices still running unpatched iOS versions as the exposed group, and ReconX said it could not determine whether any device had actually been compromised.

**「Impact」** For iPhone users on iOS 18.4–18.7.2, the claim means ordinary browsing of a compromised site could be enough to expose messages, saved passwords, and wallet data, so treating the listed institutional sites as trustworthy destinations is not a safeguard; the source describes no patch, mitigation, or indicator list that defenders could apply. Organizations named in the 500-plus institutional group would need to check their own sites for injected code, since the report implicates the website operators rather than the iPhone owners alone.

<details><summary>References</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://intelligencereport.org/2026/12/31/darksword-iphone-attack-code/">DarkSword iPhone Attack Code: 2,000 Sites, Who Must Patch</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-click exploit`, `#website compromise`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [What Do People Do All Day? Essay Examines Why Professions Persist](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

The essay “What Do People Do All Day?” examines why certain professions persist even as information technology changes the work they perform. Its main example is the real estate agent: the piece argues that the profession survived after its monopoly over property listings was broken because agents provide trusted human expertise and services beyond access to information. The item is cultural and economic commentary, not a product or policy change, and the supplied excerpts do not include the essay’s full argument or evidence.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Background」** The title refers to Richard Scarry’s children’s book of the same name, which presents a community through stories about specific professions. Cantrill uses that framing to examine why occupations such as real estate agents—whose information monopoly over listings was eroded decades ago—remain despite expectations that information technology would eliminate them.

**「Community discussion」** One commenter praised the post while raising a quibble about its real-estate-agent example, and another argued that the essay poses the question of why jobs persist without answering it. A separate commenter challenged the premise that everyone has one activity filling the day, invoking the Richard Scarry book behind the title.

<details><summary>References</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>
<li><a href="https://x.com/bcantrill">Bryan Cantrill (@bcantrill) / X</a></li>
<li><a href="https://www.nytimes.com/interactive/2023/04/12/magazine/flexible-work-remote-jobs.html">What Do People Do All Day? - The New York Times Richard Scarrys What Do People Do All Day? | Book | Random ... the magazine of the broadSIDe - rosetta.virginiamemory.com Hillsborough Recorder, November 20, 1861 · Orange County Indexed National Artist for Architecture Year – AbeBooks</a></li>

</ul>
</details>

**Tags**: `#future of work`, `#technology and society`, `#labor economics`, `#automation`, `#Hacker News discussion`

---

<a id="item-tech-news-6"></a>
### [AI audits of scientific papers raise questions about errors and fraud](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

A Science article examines the promise and pitfalls of using AI to audit scientific papers for errors or possible fraud, though the available excerpt reports no specific tool, dataset, or measured result. The discussion centers on whether automated checkers can distinguish genuine mistakes and legitimate methodological choices from misconduct, and on how research incentives affect reliability. No new system or policy change is described.

hackernews · EA-3167 · Dec 31, 22:05 · [Discussion](https://news.ycombinator.com/item?id=51139415)

**「How AI error-checking entered research integrity」** The questions raised here follow a year in which AI error-checking moved into research-integrity work. In November 2026, Science reported on work in which AI outperformed scientists at finding errors in clinical research papers, even as many medical journals barred human peer reviewers from using AI. By mid-December 2026, the New York Times reported that fraud detectives had begun deploying AI across large troves of published literature, surfacing evidence of possible errors or fraud in hundreds of studies and prompting concern among researchers about how those findings would be followed up.

**「Human review remains essential」** Authors whose work is flagged by AI audit tools can expect to explain legitimate methodological choices, since commenters note that checkers often cannot distinguish honest storytelling from error and that applying different tests until one produces a hit invites p-hacking. Because journals and publishers are increasingly using AI to screen submissions for misconduct such as plagiarism and image manipulation, automated flags are best treated as triage for expert review rather than proof of misconduct.

**「Community discussion」** One commenter argued that AI audits should be a tool for experts checking their own and others’ work, noting that rigorous checkers often cannot distinguish a methodological decision from storytelling, while another warned that repeatedly applying different audit tests invites p-hacking. Other commenters tied paper reliability to reproducibility and publish-or-perish incentives, with one calling this use of AI among the most positive applications they had seen.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/content/article/ai-beats-scientists-finding-errors-clinical-research-papers">AI beats scientists at finding errors in clinical research papers</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://journals.sagepub.com/doi/10.1177/17470161241254052">Guidance needed for using artificial intelligence to screen ...</a></li>

</ul>
</details>

**Tags**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#peer review`, `#AI applications`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg&\#x27;s Prompts for LLM-Assisted Performance Analysis](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg&\#x27;s write-up offers prompts and guidance for using LLMs and agents in performance analysis, with an emphasis on profiling workflows and practical limitations. The available excerpt does not include the specific prompts or any measured outcomes, so it reads as practical guidance rather than a product or benchmark announcement.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Context」** Brendan Gregg, known for flame graphs, frames LLM-assisted performance work as the third era of performance engineering, after performance math \(1960s–2000s\) and performance tools \(2000s–2020s\). His guidance focuses on using production profiles to identify and prioritize optimization opportunities before having a coding agent make changes.

**「Impact」** One commenter reports that when optimizing already-fast native code, vague profiling requests produce lackluster results; they recommend asking the agent for refactoring and API or abstraction insights and explicitly allowing backward-incompatible changes, since LLMs tend to preserve obsolete code and may chase irrelevant hot spots.

**「Community Discussion」** Commenters focused on two practical failure modes: forced quotas such as “find 10 areas to optimize” can push an agent to invent credible-sounding but invalid targets, and agents perform best when given high-quality profiler data. Another reported that agents can already run CPU profiles without detailed prompt instructions, but that this remains unreliable.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg&#x27;s AI workflow</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#performance engineering`, `#prompt engineering`, `#profiling`, `#developer tools`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law Barring China-Linked Cars From US Sales Through at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on December 30 that bans the import, manufacture, and sale in the US of vehicles linked to China, along with related software and connected-car hardware, through at least 2042, according to a Telegram repost attributed to Reuters. The law, passed by Congress citing national security and jobs, lets the Commerce Department extend the ban indefinitely, sets a 2032 deadline for restrictions on Chinese heavy trucks and buses, and provides for civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** Congress gave final approval to the bill in mid-December, and it also covers vehicles from Russia, Iran and North Korea, not just China. US automakers had lobbied for the ban, warning about Chinese brands&\#x27; market-share gains in Europe, Mexico and other markets.

**「Who is affected」** Chinese automakers and suppliers of China-linked vehicles, software and connected-car hardware are effectively shut out of the US market, and US buyers lose access to the cheaper Chinese models that sponsors and critics alike describe as affordable — critics, including a Republican senator, call that economic rationale protectionism. US users and sellers of China-linked heavy trucks and buses get a separate deadline of 2032 to comply.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill into...</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://thecrosscheck.org/factcheck/2026-12-10-house-chinese-cars-ban-2042-factcheck/">The House passed H.R. 8730, a Chinese car ban , but it is not law and...</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive industry`, `#connected vehicles`, `#import ban`, `#industrial policy`

---