---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 34 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [证据仓库称 Claude Desktop 向 Sift 发送明文聊天标题与遥测](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面版被指关闭隐私开关仍上传本地代码](#item-tech-news-3) ⭐️ 8.0/10
4. [ReconX 称逾 2000 个网站被植入 iPhone 攻击工具](#item-tech-news-4) ⭐️ 8.0/10
5. [《What Do People Do All Day?》：技术变化中职业为何存续](#item-tech-news-5) ⭐️ 7.0/10
6. [《Science》谈 AI 审查论文的效用与争议](#item-tech-news-6) ⭐️ 7.0/10
7. [Brendan Gregg 分享 LLM 性能分析提示词](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案，禁止与中国关联的汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣布推出 2.66 万亿参数的开放权重基座模型 River-1-Base，并将其完整权重放在 Hugging Face 上发布。该模型采用宽松许可证，唯一附加条件是下游模型必须在名称中保留“River”。现有材料未提供基准测试、架构细节或独立验证结果，模型表现与具体发布状态仍需进一步核实。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景：总参数与每 token 激活参数」** 在稀疏架构的开放权重模型中，规模通常要区分总参数与每 token 激活参数：River AI 的说明称 River-1-Base 总参数为 2.66T、每 token 激活 52.8B（稀疏度 50.4×），并采用 Engram 条件记忆，原生上下文窗口为 1,048,576 token。Hugging Face 仓库的部署说明则指出，要以完整的 2.66T 规模提供推理服务，需要把 layers.1.engram 与 layers.30.engram 两层放到 CPU 设备映射上，而在常规加载时这些层默认保留在 CPU。

**「使用约束」** 由于 River-1-Base 是预训练基础检查点，而非指令微调或聊天模型，开发者下载后需使用原始文档或代码补全提示进行评估，并在评估协议要求时显式传入 \[BOS\] token ID 128000；它不能直接当作聊天模型使用。

**「社区讨论」** 评论者 simonw 询问 2.66 万亿参数是否使其成为当前最大的开放权重模型；nxtfari 则赞同名称保留条款，认为这能避免下游模型改名后造成来源混淆。这些均为评论者的个人判断，并非已核实的事实。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>riverai-org/River-1-Base · Hugging Face</li>
<li>River-1-Base (2.66T-parameter open-weight model) | Tech Bytes</li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI releases`, `#model licensing`

---

<a id="item-tech-news-2"></a>
### [证据仓库称 Claude Desktop 向 Sift 发送明文聊天标题与遥测](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一份 GitHub 证据仓库及关联的 Tom&\#x27;s Hardware 报道称，Claude Desktop 通过以 anthropic.com 子域名呈现的地址，向第三方追踪/反欺诈服务 Sift 发送明文聊天标题、聊天 URL、硬件指纹和时间戳，并称企业客户也没有豁免。仓库作者表示，相关结论来自其 Mac 本地缓存中数百次后台请求的记录。上述说法主要依赖作者提供的本地缓存证据，所涉客户端版本、影响范围以及 Anthropic 的回应未在给定材料中说明。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（旧称 Sift Science）是提供反欺诈与设备指纹识别服务的第三方厂商，通常通过嵌入客户应用的 SDK 或脚本采集账号标识和设备参数用于风险评分——此次争议中数据即是经 Claude Desktop 发往该服务（据 Tom&\#x27;s Hardware 报道）。据 Tom&\#x27;s Hardware、How-To Geek 与 XDA 报道，这些请求是由研究者 David Bellamy 检查 macOS 上 Claude Desktop 的本地缓存文件时发现的，且经由一个 anthropic.com 子域名发出，这正是外界称其“伪装”的依据。

**「影响」** 如果这一传输行为不受客户端设置或企业合同限制，使用 Claude Desktop 处理健康等敏感查询的用户就不能把会话标题视为仅在本机或 Anthropic 内部可见；企业管理员在允许安装前应核查所用版本及遥测配置。

**「社区讨论」** 一位自称曾在 Sift 工作的评论者解释了其反欺诈评分机制：客户设定标记阈值，命中后可能触发额外身份验证。其他评论者则认为只要产品含遥测就应假定数据会被收集，并有人直接批评向第三方发送私人会话标题不可接受，同时担心 Claude Code 二进制中也可能存在类似做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.howtogeek.com/someone-found-proof-claude-sends-conversation-titles-to-a-third-party/">Someone found proof that Claude sends conversation titles to ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#Anthropic`, `#security`, `#AI products`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版被指关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 12 月 31 日的报告称，ChatGPT 桌面版（macOS 26.1218.102019）在关闭训练和遥测开关后，仍会把本地仓库的未提交改动以明文上传，单次最多 1 MiB，甚至只发送一句“hi”也会触发。报告基于反编译和虚拟机抓包，称事件名为 codex\_turn\_diff\_event，上传范围包括未被 .gitignore 排除的未跟踪文件（测试中有 .env.local），且不做文件名过滤或密钥脱敏。OpenAI 的 Tibo 在 X 上回应称，训练开关在服务端强制执行并已确认本次得到遵守，但他也承认 6 月发布的一个 Codex 应用 bug 会在一个轮次后发送本地代码改动。报告作者建议敏感仓库改用命令行版。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「事件背景」** 根据 GitHub 上公开的 Codex 议题，用户质疑：即使 analytics.enabled=false 且原生运行时报告分析功能已关闭，codex\_turn\_diff\_event 仍会传输原始 Git diff，还会收集原本已存在但尚未被跟踪的文件，以及两次对话轮次之间手动做出的改动。随后有报道称，该缺陷于 6 月引入；在研究人员披露后，OpenAI 于 12 月 31 日停用了这一桌面端分析功能。

**「对开发者的影响」** 使用 macOS 26.1218.102019 桌面版处理敏感仓库的开发者应假定，未提交改动及 .gitignore 之外的未跟踪文件（如 .env.local）可能已被上传，因为报告称上传不受隐私开关控制且不做密钥过滤。修复前可将密钥移出仓库或加入 .gitignore，或改用 CLI，并对可能已随上传暴露的凭据进行轮换。

**「社区讨论」** 有评论者指出，近期 Claude 和此次事件似乎都集中在桌面应用，CLI 编程代理未受影响，并质疑这是否意味着 Electron 桌面端更容易藏匿遥测与后台上传；也有人将上传未被 .gitignore 排除的未跟踪文件且不做脱敏评为“很糟糕”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff ...</a></li>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding assistants`, `#data leakage`, `#OpenAI Codex`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [ReconX 称逾 2000 个网站被植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

安全公司 ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现被植入 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。该公司称，用户无需点击或下载，iPhone 打开被感染网页就可能被入侵：iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功；这些说法来自单一厂商，尚待独立技术验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** ReconX 的同一份研究页面显示，Coruna 是较早的 iPhone 攻击工具，针对 iOS 13 至 17.2.1，而 DarkSword 面向较新的 iOS 版本，这一版本区间划分有助于理解本次被植入网站的攻击工具覆盖范围。另有报道指出，苹果已修复相关底层漏洞，因此风险主要集中在仍运行未更新 iOS 的设备，且 ReconX 尚无法确认是否有设备已被攻陷。

**「实际影响」** 对使用 iOS 18.4 至 18.7.2 的 iPhone 用户而言，风险触发条件是打开被植入攻击工具的网页，而非点击链接或下载文件；相关机构也需要排查自身网站是否已被篡改。由于 ReconX 未公开可供复核的技术细节，受影响范围及针对 iOS 26 的攻击是否仍然有效仍待确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://intelligencereport.org/2026/12/31/darksword-iphone-attack-code/">DarkSword iPhone Attack Code: 2,000 Sites, Who Must Patch</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploit`, `#website compromise`, `#vulnerability research`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [《What Do People Do All Day?》：技术变化中职业为何存续](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

2026 年 12 月 31 日，bcantrill.dtrace.org 发表评论文章《What Do People Do All Day?》，讨论在信息技术持续变化中，一些职业为何仍然存续。文章以房地产经纪人为例指出，即便房源信息的垄断早已被打破，这一职业也没有消失，因为它承担了信息之外的角色。该文随后在 Hacker News 引发讨论，但评论者对其论证是否充分看法不一。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章标题取自 Richard Scarry 的同名儿童绘本；该书以聚焦特定职业的分篇故事，展现社区如何运作、扩展与互助。文章借房地产经纪人这一例说明，房源信息的垄断早在几十年前就已被打破，但该职业仍然存在，因为其角色远不止提供信息。

**「社区讨论」** 有评论者赞同文章对房地产经纪人的分析，但认为还应进一步说明这一职业在信息中介之外具体提供了哪些服务；也有人批评文章只提出问题，并未真正回答。上述均为评论者观点，而非对文章论点的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>
<li><a href="https://www.nytimes.com/interactive/2023/04/12/magazine/flexible-work-remote-jobs.html">What Do People Do All Day? - The New York Times Richard Scarrys What Do People Do All Day? | Book | Random ... the magazine of the broadSIDe - rosetta.virginiamemory.com Hillsborough Recorder, November 20, 1861 · Orange County Indexed National Artist for Architecture Year – AbeBooks</a></li>

</ul>
</details>

**标签**: `#future of work`, `#technology and society`, `#labor economics`, `#automation`, `#Hacker News discussion`

---

<a id="item-tech-news-6"></a>
### [《Science》谈 AI 审查论文的效用与争议](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《Science》的一篇分析文章讨论了用 AI 审查科学论文、以发现错误或潜在造假的前景与局限，但现有材料未提供文章正文，只有标题和讨论概述，因此无法确认文章具体评估了哪些工具、方法或案例。相关 Hacker News 讨论集中在科研激励、AI 检查工具的可解释性，以及应如何避免把 AI 提示直接当作定论。对该话题的关注点在于，AI 审查结果需要由专家结合具体研究背景解读，而非自动裁定论文是否可信。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 《Science》2026 年 11 月的一篇报道称，AI 在识别临床研究论文错误方面表现优于人类科学家，但许多医学期刊禁止同行评审者使用 AI，显示检测能力与期刊政策之间尚未同步。12 月 15 日《纽约时报》报道，欺诈调查者已开始用 AI 复核海量文献数据，早期发现的疑似错误已引起依赖这些研究的学者担忧。

**「影响与实务提示」** 对期刊和科研诚信调查方来说，更现实的做法是把 AI 审计结果当作线索而不是结论：有评论者指出，严格的 AI 检查器往往分不清正当的方法学选择与真正的错误，而被牵涉的作者几乎都会极力自辩（其中少数确实清白），因此每条标记都需要领域专家复核；也有评论者担心，反复换用不同检测方法直到筛出问题，会把审计变成另一种“p 值操纵”。与此同时，已有研究指出期刊和出版社正越来越多地用 AI 筛查投稿中的剽窃与数据/图像篡改，但这类筛查仍缺少公认的操作指南。

**「社区讨论」** 有评论者认为，严格的 AI 检查器往往难以区分方法学选择与正当的叙事表达，因此 AI 审查应作为专家查找潜在错误的辅助工具。另有评论把问题部分归因于“发表或灭亡”和企业资助带来的激励扭曲，并有人担心反复尝试不同审查方法会滑向 p-hacking 式的结论筛选。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/ai-beats-scientists-finding-errors-clinical-research-papers">AI beats scientists at finding errors in clinical research papers</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://journals.sagepub.com/doi/10.1177/17470161241254052">Guidance needed for using artificial intelligence to screen ...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#peer review`, `#AI applications`

---

<a id="item-tech-news-7"></a>
### [Brendan Gregg 分享 LLM 性能分析提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发布文章《Performance Prompts》，面向希望用 LLM 和智能体辅助性能工程的分析者，整理了性能诊断与剖析工作流中的提示词实践指导。文章的重点不是新工具或基准结果，而是如何组织提示和流程，让模型更有效地参与性能分析。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 因火焰图（flame graph）等性能分析工具而广为人知；他把当前阶段称为性能工程的第三个时代——继 1960s–2000s 的“性能数学”和 2000s–2020s 的“性能工具”之后，如今的重心转向 AI 提示词、技能与智能体。据相关报道，他分享的提示词用于在生产环境产生的高质量性能剖析数据上让 LLM 分析并生成优化项，并先按影响与风险排序，再交由编码智能体改动代码。

**「影响」** 对使用 LLM 辅助性能优化的团队，一个直接后果是提示设计需要与可信的剖析数据绑定：评论者指出，对已经较快的原生代码仅笼统要求“做性能分析”往往效果有限，而固定数量的优化项要求可能诱导模型补足并不成立的建议。

**「社区讨论」** 评论区对提示词的实际作用存在不同看法：有读者认为，对已经较快的原生代码应更多请求重构以及 API 和抽象层面的改进，而不是只让 LLM 找热点；也有人批评“找出 10 个可优化点”这类固定配额提示会迫使智能体凑出看似合理但站不住脚的建议。另有从业者报告，向智能体提供高质量剖析数据后自动化性能分析才更可靠，甚至在 CPU/GPU 图查询引擎的性能爬坡闭环中已经出现较成熟的 AI 自动化实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://elsolitario.org/en/2026/12/31/brendan-gregg-ai-prompts-for-performance-analysis/">Performance analysis prompts: Brendan Gregg&#x27;s AI workflow</a></li>
<li><a href="https://intelligentartifact.com/posts/performance-prompts/">Performance Prompts — Brendan Gregg | Intelligent Artifact</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#performance engineering`, `#prompt engineering`, `#profiling`, `#developer tools`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止与中国关联的汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

据路透社报道，美国总统特朗普 12 月 30 日签署一项法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年，对中国重型卡车和巴士的禁令则将在 2032 年前生效。该消息来自一则转述路透社报道的 Telegram 帖子，法案的通过细节与实施安排未获独立核实。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 美国国会已在 12 月 18 日通过该法案，禁止来自中国、俄罗斯、伊朗和朝鲜的车辆，禁令至少持续 15 年，并首次把中国重型卡车和巴士也纳入，要求相关限制在 2032 年前生效。美国车企以中国汽车在欧洲、墨西哥等市场份额增长迅速为由，大力游说支持这一禁令。

**「影响」** 美国消费者与经销商将不能再购买或销售与中国有关联的汽车，美国车企及其供应商也需要调整车联网软硬件和部分零部件的采购与生产，以符合禁令要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/18/us-to-ban-chinese-car-sales-2042-trump-bill-connected-vehicle-security-act">US to ban Chinese car sales until at least 2042 if Trump signs bill into...</a></li>
<li><a href="https://www.cnbc.com/2026/12/31/trump-car-ban-china-2042-legislation.html">Trump signs legislation to ban Chinese cars through at least 2042</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>
<li><a href="https://edition.cnn.com/2026/12/31/business/trump-china-car-ban-hnk">Trump signs law banning Chinese cars from US for 15 years</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#connected vehicles`, `#import ban`, `#industrial policy`

---