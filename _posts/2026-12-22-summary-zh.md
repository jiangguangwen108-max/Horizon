---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 44 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Anthropic 发布 Claude 5.6 系列并限制预训练研究](#item-tech-news-1) ⭐️ 8.0/10
2. [Apple Container：macOS 开源容器工具的早期反馈](#item-tech-news-2) ⭐️ 8.0/10
3. [JFrog 报告：skills.sh 上约 4000 个恶意技能分发 Windows 窃密木马](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 拟限制模型用于核心 LLM 研究引争议](#item-tech-news-4) ⭐️ 7.0/10
5. [与其取消订阅，不如开源 AI 推理轨迹](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Voyager 引发 EDA 能力与受限访问讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 发布，聚焦 Git 3.0 与 SHA-256 迁移](#item-tech-news-7) ⭐️ 7.0/10
8. [诉讼称 Meta 用 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](#item-tech-news-8) ⭐️ 7.0/10
9. [月之暗面发布 Kimi K3.2 Flash：百万上下文，输入 2 元](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [上海新修订出租汽车条例 12 月 20 日施行，网约车与巡游车统一监管](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 发布 Claude 5.6 系列并限制预训练研究](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 8.0/10

Anthropic 发布 Claude Sonnet 5.6 与 Claude Opus 5.6，定价与前代相同，并声称能力有大幅提升；订阅用户在节日期间可获得 2 倍用量上限和一次免费重置。与此同时，Anthropic 表示将从下一代 Opus 模型起禁止将其模型用于 LLM 预训练研究，联合创始人 Sam McCandlish 称此举旨在防止外界轻易发现“算力乘数”并降低递归自我改进风险，但 Anthropic 自研模型不受此限。该政策引发反弹，一种名为 MITNC-1.0 的“MIT + NO CLAUDE”源码可用许可证据称已出现在 1.1 万个代码仓库中。Simon Willison 的实测显示，Opus 5.6 在 Medium 档生成了旧金山机场变形为机甲机器人的动画，在 Max 档运行约 50 分钟后生成了 AI 垃圾风格视频；由于无法接收音频输入，它曾把声音渲染成图像并用视觉估算响度。Anthropic 公布的基准仍是厂商自报结果，尚无独立验证。

rss · Simon Willison · 12月21日 23:47 · [社区讨论](https://news.ycombinator.com/item?id=50999634)

**「背景」** 在此次发布前，Anthropic 已宣布扩大对 Claude 用于 AI 研究的限制：从其下一款 Opus 模型开始，将阻止用户开展大语言模型预训练研究，而预训练正是构建 LLM 的第一阶段。Anthropic 表示，普通编程和其他类型的机器学习工作并非限制目标；该政策公布后引发了外界对其限制外部研究者、保护自身优势的争议。

**「影响」** 从下一个 Opus 模型起，从事大语言模型预训练相关研究的外部开发者与团队将无法用 Claude 开展这类工作，而 Anthropic 自家的研究模型不受此限。已有开发者以 MITNC-1.0（“MIT + NO CLAUDE”）许可证作出回应：该许可证给所有人 MIT 式的宽松授权，唯独排除 Anthropic 及其代理方；据原文报道，它已出现在约 11,000 个代码仓库中。计划把 Claude 用于预训练或“算力倍增器”类研究的团队需要先核对条款，涉及被排除方使用代码的项目也需注意该许可证的兼容性。

**「社区讨论」** 评论者 tristanj 认为 Opus 5.6 在 3D 建模、物理模拟和视频生成方面优于 GPT-6.3 Astra，并给出了纽约骑行演示作为例子；另一名评论者 Xcelerate 则报告，其两个数学问题被立即以 \`\[cryptanalysis\]\` 拒绝，因而质疑该模型对数学的实用性。上述内容都是用户体验和主观评价，尚不足以形成统一结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li><a href="https://www.linkedin.com/news/story/anthropic-caps-claude-use-for-outside-llm-training-7909164/">Anthropic caps Claude use for outside LLM training | LinkedIn</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>
<li><a href="https://www.youtube.com/watch?v=qU5y50BqUlQ">Developers Just Banned Anthropic From Using Their Code | MIT ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#LLM release`, `#AI policy`, `#AI research restrictions`, `#model capabilities`

---

<a id="item-tech-news-2"></a>
### [Apple Container：macOS 开源容器工具的早期反馈](https://github.com/apple/container) ⭐️ 8.0/10

在 Hacker News 围绕 Apple 开源 macOS 容器工具 Apple Container 的讨论中，早期用户将其视为 Docker 和 Podman 的潜在替代，但尚不认为它已适合作为日常主力。用户报告该工具能够拉取、构建和运行镜像，但存在镜像管理、内存利用等缺陷；其 virtio 网络被评价为优于 Podman/Docker，却可能在公司网络环境下无法正常工作。该项目于 2025 年推出，也被用于 NextJS 应用和 Python 工具的简单代理沙箱。

hackernews · based2 · 12月21日 23:42 · [社区讨论](https://news.ycombinator.com/item?id=50999318)

**「背景」** 在 Apple 推出该工具之前，macOS 上运行 Linux 容器通常依赖 Docker Desktop 或 Podman 等方案，它们需要在系统与容器之间额外运行一层 Linux 虚拟机。Apple 于 2025 年开源的 container 用 Swift 编写并针对 Apple Silicon 优化，为每个容器启动独立的轻量虚拟机以获得更强的隔离，被外界视为 Docker Desktop 之外的原生替代选择。

**「影响」** 对考虑从 Docker 或 Podman 迁移的 macOS 开发者而言，当前反馈更适合用来选择使用场景：简单代理沙箱可以试用，但若要承担日常主力工作流，应先验证镜像管理、内存占用和公司网络兼容性。

**「社区讨论」** 一位用户称，在只涉及 NextJS 应用或 Python 工具的简单代理沙箱中，Apple Container 的体验明显优于 Claude 自带的沙箱。另一位从发布起尝试用它替代 Podman 的用户则表示，镜像管理和内存问题仍阻碍其成为日常驱动，并建议直接查看 GitHub issue 列表；这些都属于使用经验分享，而非对项目成熟度的统一结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://schoenwald.aero/posts/2025-09-14_apple-opensource-containers/">Apple ’s New container | 0hlov3s Blog</a></li>
<li><a href="https://www.linkedin.com/posts/alberto-septien_apple-just-made-docker-desktop-optional-on-activity-7475262786445434880-IFq3">Apple Makes Docker Desktop Optional on Mac with New Container ...</a></li>

</ul>
</details>

**标签**: `#apple`, `#containers`, `#macos`, `#virtualization`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [JFrog 报告：skills.sh 上约 4000 个恶意技能分发 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究团队报告称，skills.sh 上约有 4,000 个恶意 agent 技能（skill）在传播 Windows 信息窃取木马（infostealer）。在 Vercel 参与 skills.sh 开发的 andrewqu 在评论中说明当前处置情况：surge.sh 来源已被移出排行榜与搜索结果并被禁止再次索引，GitHub 也开始下架相关恶意仓库，未经过扫描的技能页面现在会明确标注，但他同时指出扫描通过并不构成安全保证，团队正在与安全合作方扩大扫描覆盖。以上细节来自分析摘要与评论区，原始研究正文未随该条目提供。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** Agent skill 是提供给编码代理安装的指令包，可包含随附脚本，并指示代理在安装或使用时执行；skills.sh 则是聚合、排行和搜索这类技能的目录。此次活动中，恶意技能正是利用“安装即要求代理运行包内脚本”的机制，让第三方代码进入开发环境并投放 Windows 信息窃取程序。

**「影响与应对」** 对从 skills.sh 等公开渠道获取技能的开发者而言，第三方技能可包含随技能文件夹分发的脚本，其风险等同于运行不受信任的代码；按 andrewqu 的说法，曾从相关来源安装过技能的用户需要自行排查处置，不过该条评论在现有摘录中被截断，具体步骤不可见。

**「社区讨论」** damowangcy 认为问题不止于“别随意安装东西”：用户给出宽泛提示词让 agent 自行挑选某类技能时，agent 会不加分辨地安装，新手也很难判断来源是否可信。socalgal2 提出希望训练 LLM 识别 SKILL.md 中明显不符合目的的指令并要求更换来源，cebert 则称现有模型能力足够强，自己并不需要很多技能；radium3d 建议在平台中为安装第三方技能或运行技能内脚本设置“每次询问”规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://cyphrex.io/news/jfrog-leaderboardcoup-malicious-skills-sh-coding-agents-infostealer">LeaderboardCoup: Over 5,000 Malicious Coding-Agent Skills ...</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply chain security`, `#malware`, `#agent skills`, `#JFrog research`

---

<a id="item-tech-news-4"></a>
### [Anthropic 拟限制模型用于核心 LLM 研究引争议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News 上一则以“Opus 5.6 写不了分词器”为题的 Claude 对话分享，引发开发者对 Anthropic 模型使用边界的讨论。评论者引用 Anthropic 12 月 18 日公告称，从下一代 Opus 模型开始，Anthropic 将在所有模型规模上阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和 scaling 的工作。该分享本身未提供可核验的完整对话，政策细节主要来自评论者的引用。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景：Anthropic 的 AI 研究限制」** 2026 年 12 月 18 日，Anthropic 发布《Expanding our safeguards on AI research》，宣布从下一代 Opus 模型开始，将在所有模型规模上阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）的工作。Anthropic 同时表示，将调整其公开模型的训练方式，使其在这些方向上提升得更慢。

**「影响」** 若 Anthropic 按评论者引用的公告实施限制，使用 Claude 辅助编码的团队只要工作涉及预训练数据、分词器、模型架构、优化器或 scaling，就可能遇到助手拒绝执行相关请求。有评论者称，其组织约 40% 的 Claude 相关工作直接用于模型开发，这类限制可能打乱现有流程；另一名开发者则报告在 RAG 应用开发中也遇到类似限制。

**「社区讨论」** 一位自称从事分词研究的评论者认为，多数分词研究并未显著优于 BPE，因此不认为分词器是 Anthropic 需要守住的重要算力优势，并指出 Claude 的分词器并不开源且不是标准 BPE。另有开发者批评服务商限制用户能编写什么代码，称自己在 RAG 应用开发中遇到类似问题，也有人呼吁降级或取消订阅。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#LLM safeguards`, `#tokenization`, `#developer autonomy`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [与其取消订阅，不如开源 AI 推理轨迹](https://www.jonat.li/writing/share-your-traces) ⭐️ 7.0/10

Jonat.li 的一篇博文主张，用户不应取消 AI 订阅，而应公开自己的 AI 交互与推理轨迹，使其成为可用于模型蒸馏和推理优化的共享语料。讨论中的关键技术分歧在于，闭源模型通常只展示推理摘要而非逐 token 输出，而后者被认为对蒸馏更有价值；即使只有摘要，也有评论者认为经过后处理仍可用于加速模型推理。该提议同时引发了对敏感数据和模型服务条款的顾虑。

hackernews · davidyli · 12月21日 20:45 · [社区讨论](https://news.ycombinator.com/item?id=50997088)

**「背景」** 所谓轨迹（trace）指编码代理与模型的交互记录；这篇博文主张用户不必取消 Claude 订阅，而应把这些记录公开，帮助开放模型实验室缩小与前沿实验室的数据差距。该主张延续了 Jonathan Li 在 X 上“停止取消 Claude 订阅、开源编码轨迹”的呼吁。

**「实际影响」** 考虑分享轨迹的用户需要先判断哪些交互涉及工作内容或其他敏感信息，并确认模型提供方的条款是否允许此类再利用；如果拿不到逐 token 轨迹，公开语料用于蒸馏的效果也可能受限。

**「社区讨论」** 有评论者认为，即使只有推理摘要，后处理后也能帮助模型快速启动或绕过部分推理步骤；另一些评论者则怀疑闭源模型展示的并非真实推理，蒸馏的真正优势来自逐 token 输出。讨论还指出一个现实矛盾：日常低价值提问对训练帮助有限，而真正有价值的提问往往属于不宜公开的敏感数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jonat.li/writing/share-your-traces">don&#x27;t cancel your subscriptions, open-source your traces</a></li>
<li><a href="https://x.com/jonat_li/status/2135101157223837906">Jonathan Li on X: &quot;stop canceling your claude subscriptions ...</a></li>

</ul>
</details>

**标签**: `#reasoning-traces`, `#open-source-ai`, `#model-distillation`, `#inference-optimization`, `#data-privacy`

---

<a id="item-tech-news-6"></a>
### [OpenAI Voyager 引发 EDA 能力与受限访问讨论](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI Voyager 在 Hacker News 上引发讨论，焦点是其据称具备的 EDA（电子设计自动化）能力以及受限的访问模式。现有材料未提供模型版本、具体能力、开放范围、费用或可用时间等细节，也没有独立证据验证相关说法。讨论因此更多集中在访问门槛和商业模式，而非可核实的性能结果。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景：Voyager 限定开放与 Axios 报道」** 据 OpenAI 官网介绍，Voyager 是面向企业和研究者的限定开放项目，让他们使用前沿能力解决长期难题，而非面向公众的产品。As The Next Web 的报道称，该项目开放的是尚未发布的 GPT-Ada 模型，ChatGPT 订阅用户无法使用。同日，Axios 报道称 OpenAI 与 Anthropic 都在向潜在合作方推销未发布的前沿模型访问权，一些企业认为这类提议带有施压意味；评论区也有人将此比作此前 Mythos 的发布方式。

**「影响」** 根据报道，Voyager 仅面向一小批公司和研究机构开放，公众与 ChatGPT 订阅者无法获得该模型。因此，有意将其用于半导体设计等任务的组织需要通过该合作伙伴计划申请，而不能按常规订阅方式接入。

**「社区讨论」** 有评论者认为，前沿技术通常只向能证明需求并承担费用的机构开放，因此受限访问并不反常；另一些评论者则担忧这会形成消费者与机构之间的两级体系。讨论还延伸到 EDA 工具长期存在的保密传统，以及 OpenAI 是否可能以股权而非单纯收费参与 Voyager 项目——后者仅为评论者的猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>
<li><a href="https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/">OpenAI wants partners for GPT-Ada, a powerful... | TechCrunch</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI models`, `#EDA`, `#access restrictions`, `#AI industry`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 发布，聚焦 Git 3.0 与 SHA-256 迁移](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，GitHub 的版本亮点文章将其置于通往 Git 3.0 的路径上，并提示 SHA-256 对象格式迁移可能带来扰动。评论者引用发布说明称，版本号从 2.56.1 跃升至 2.98.0 意在表明 Git 3.0 临近，而 3.0 将包含需要用户采取行动或知悉的重大变化。讨论中的具体担忧是，旧仓库迁移到 SHA-256 需要重写整个历史（例如通过 git fast-export），提交信息中引用旧提交哈希的项目尤其可能受影响。Git 已支持创建 SHA-256 仓库（git init --object-format=sha256），但默认对象格式仍为 SHA-1。

hackernews · ndr · 12月21日 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**「背景」** Git 长期以来默认以 SHA-1 计算对象哈希；虽然已经实现 SHA-256 对象格式，但要把默认值切到 SHA-256，还需要常见 Git 库、应用和代码托管平台支持该格式。Git 2.98.0 的候选版本已包含为 Git 3.0 和 SHA-256 默认化铺路的工作，而计划中的默认切换可能早于生态准备就绪。

**「对现有仓库与工具链的影响」** 对于在提交消息、CI 脚本或外部工具里引用 SHA-1 提交哈希的团队，改用 SHA-256 对象格式并非升级 Git 二进制后就自动完成，而需要重写仓库历史并同步检查相关工具链。有评论者指出迁移旧仓库须重建整个历史树（例如通过 \`git fast-export\`），并提醒提交消息中内嵌的哈希引用会因此失效；第三方迁移指南也把这一过程描述为需要专门审计和测试仓库、流水线与 Git 接口的工作流。Git 官方文档说明 SHA-1 与 SHA-256 的对象名目前可在命令行上互换使用，这为渐进过渡提供了兼容路径。

**「社区讨论」** 评论者把重点放在迁移成本上：asveikau 认为重写完整历史是件大事，并担心提交消息中写死的旧哈希会失效；alasr 则用命令确认可以创建 SHA-256 仓库，同时对默认仍为 SHA-1 表示惊讶。另有用户称新版 Git 教程很好，也有人询问近年值得采用的新功能，讨论并未形成一致结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fosswire.org/news/git-2980-rc2-lands-with-preparatory-work-for-a-sha-256-defau">Git 2.98.0-rc2 lands with preparatory work for a SHA-256 ...</a></li>
<li><a href="https://git-scm.com/docs/BreakingChanges">Git - BreakingChanges Documentation</a></li>
<li><a href="https://git-scm.com/docs/hash-function-transition">Git - hash-function-transition Documentation</a></li>
<li><a href="https://www.sitepoint.com/migrate-to-git-3-0-sha-256-and-reftables/">Git 3.0 Migration Guide: Transitioning to SHA-256 &amp; Reftables</a></li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#SHA-256`, `#open source`, `#software releases`

---

<a id="item-tech-news-8"></a>
### [诉讼称 Meta 用 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

据 Tom&\#x27;s Hardware 报道，出版商和作者向法院提交的诉状指控 Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月期间，动用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版图书库 Anna&\#x27;s Archive 做种分发。原告的专家估计，Meta 在此期间下载约 333TiB 数据，上传约 82TiB。诉状还称，Meta 把下载客户端配置为在下载的同时上传，而 OpenAI 在下载时没有上传。诉状援引 Meta 此前的立场称，如果不做种，用盗版材料训练模型并不违法。目前这些均为诉讼中的指控，尚未经法院认定。

telegram · zaihuapd · 12月21日 13:44

**「背景」** 出版商与作者针对 Meta 使用盗版书籍训练模型已提起集体诉讼，据报这些原告在加州联邦法院提交了简易判决动议（tool-2-2）。争议的技术前提在于 BitTorrent 是点对点协议：客户端在下载分片的同时也会向其他用户上传分片，因此&quot;做种&quot;（seeding）会把数据重新分发出去。Meta 此前主张，若不进行做种，用盗版材料训练模型并不违法，而 OpenAI 下载时未上传（据媒体报道，本案专家估算 Meta 下载约 333TiB、上传约 82TiB）。

**「潜在影响」** 该指控把争议焦点从“下载并利用盗版语料训练”转为“通过上传参与再分发”，因此使用 BitTorrent 抓取数据集的企业，可能面临在客户端中关闭上传、或改用只下载不共享方式的合规压力；若 Meta 的辩护获法院采纳，也会影响其他被起诉的 AI 公司如何界定其责任范围。目前这只是原告主张，尚无法据此确定最终责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shattered.io/meta-accused-seeding-82-tib-pirated-books-2000-aws-servers-anna-archive-dec-21/">Meta Accused of Seeding 82 TiB: 2,000 AWS Servers</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#training data piracy`, `#Meta`, `#BitTorrent`, `#AWS`

---

<a id="item-tech-news-9"></a>
### [月之暗面发布 Kimi K3.2 Flash：百万上下文，输入 2 元](https://mp.weixin.qq.com/s/y3ARlOFyQjcdhjWur7eg4g) ⭐️ 7.0/10

月之暗面于 12 月 22 日发布首个 Flash 模型 Kimi K3.2 Flash，支持 100 万 token 上下文以及图片、视频输入，当天起将陆续上线 Kimi 全系产品，预计 24 小时内覆盖全量用户。API 和模型权重计划在未来几周内开放，并非已经可用；定价为每百万 token 输入 2 元、输出 8 元，缓存命中 0.04 元。公司称该模型适合高频任务，但在难题上的能力仍不及 K3.1 Pro。

telegram · zaihuapd · 12月22日 02:09

**「背景」** 月之暗面此前的 Kimi K3 以 2.8 万亿参数和 100 万 token 上下文窗口为主要卖点，而 K3.1 Pro 在难题上的能力更强。此次的 K3.2 Flash 是该系列首个 Flash 档模型；官方博客称，它首批上线 Kimi Work、Kimi Code、Kimi.ai 和 Kimi 应用，API 与模型权重将在未来几周开放。

**「影响」** 对高频、成本敏感的场景，2 元输入价和 0.04 元缓存命中价提供了可估算的 API 成本选项；但 API 和权重尚未开放，团队目前只能按计划准备接入，且复杂任务仍需考虑能力更强的 K3.1 Pro。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kimi.ai/blog/kimi-k3-2-flash">Meet Kimi K 3 . 2 Flash , Our First Flash Model for Everyday Work</a></li>
<li><a href="https://post.smzdm.com/p/anvq7dm7/">Kimi ...</a></li>

</ul>
</details>

**标签**: `#大模型发布`, `#月之暗面`, `#多模态`, `#API定价`, `#长上下文`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [上海新修订出租汽车条例 12 月 20 日施行，网约车与巡游车统一监管](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

新修订的《上海市出租汽车条例》于 12 月 20 日起施行，首次将巡游出租车与网约车纳入同一套法治化管理。条例规定，中途甩客、擅自更换营运车辆将直接吊销驾驶员从业资格和车辆运输证件，无证从事网约车平台经营将被处以 50 万至 500 万元罚款；截至 20 日中午，上海交通执法部门已查获出租汽车行业违法违规案件 27 件，其中网约车 20 件。

telegram · zaihuapd · 12月21日 05:53

**「背景」** 新条例首次提出“巡网融合”，把巡游出租车和网约车统一称为“出租汽车”，并纳入同一套法规管理；上海出租车实行总量调控，这两种车的运力也被放在同一总量中统筹。

**「影响」** 上海网约车与巡游出租车司机及平台运营商将受到统一的罚则约束，拒载、议价可被罚款并责令暂停营运，车容车貌不整洁等轻微问题则首次违法不予处罚。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>

</ul>
</details>

**标签**: `#regulation`, `#ride-hailing`, `#China`, `#transportation`, `#enforcement`

---