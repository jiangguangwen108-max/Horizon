---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 43 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [SGLang v1.0.1 发布：新增模型支持并升级至 PyTorch 2.15](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral 推出 Discovery 科研合作计划](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Linux 发布 Apple Silicon M1–M6 测试版](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic crypto-notes：密码函数的可验证下界笔记](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 试点新模型 14 天能力研究等待期](#item-tech-news-7) ⭐️ 7.0/10
8. [Meta 推出 Muse Network，AI 智能体可直接协商日程](#item-tech-news-8) ⭐️ 7.0/10
9. [Git 2.98 发布：跳号为 Git 3.0 铺路并提升大仓库性能](#item-tech-news-9) ⭐️ 7.0/10
10. [堪萨斯州失业保险系统遭 AI 攻击，宣布进入紧急状态](#item-tech-news-10) ⭐️ 7.0/10
11. [SpaceX 星舰第 16 次试飞完成两级回收，轨道发射系统首次全回收](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 发布：新增模型支持并升级至 PyTorch 2.15](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，汇总来自 485 名贡献者的 2256 个 PR，新增对 Qwen4-35B-A3B、Mistral-Large-4、Nemotron 3.5 系列以及多款扩散和 VLA 模型的推理支持。该版本迁移至面向 CUDA 13.4 的 PyTorch 2.15，并引入可在不重新训练的情况下重复运行模型中间层的 \`--training-free-loop\`，以及让稠密模型无需预先转换即可使用 \`--quantization nvfp4\_online\`。发行说明还列出了推测解码、NVFP4 MoE CUDA graph，以及 Kimi-K3.1、DeepSeek-V4.1-Flash、GLM-5.3 等模型在特定硬件上的性能改进。平台 Docker 仓库现已拆分，nightly 构建与正式版分开；\`sglang serve &lt;model&gt;\` 仍处于 alpha，可根据硬件从 Cookbook 推荐启动命令。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是由 LMSYS 社区维护的开源大模型推理服务框架，常用于部署 LLM、VLM 以及扩散和 VLA 模型，并内置投机解码、量化、Prefill/Decode 分离等优化。作为 1.0 系列的更新版本，1.0.1 要求搭配 PyTorch 2.15 与 CUDA 13.4，同时调整了 Docker Hub 的仓库布局：各平台分设独立仓库，nightly 构建不再与正式发布版本混用（如 NVIDIA 仍为 \`lmsysorg/sglang\`，AMD 改为 \`lmsysorg/sglang-rocm\`）。

**「影响与升级注意」** 升级时需使用 PyTorch 2.15/CUDA 13.4，并通过指定的 \`cu134\` 索引安装，否则依赖不匹配。Docker 用户还需注意镜像仓库已按平台拆分：NVIDIA 仍使用 \`lmsysorg/sglang\`，AMD 使用 \`lmsysorg/sglang-rocm\`，nightly 构建则位于各平台对应的 \`-nightly\` 仓库。

**标签**: `#SGLang`, `#LLM inference`, `#open source`, `#model support`, `#release`

---

<a id="item-tech-news-2"></a>
### [Samba 修复 CVSS 9.8 匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 版本，修复影响 3.4.0 以来所有版本的漏洞 CVE-2026-125632（CVSS 9.8）。未认证攻击者每次请求最多可读取 8 KiB 服务器内存，可能窃取密码哈希并接管域控制器。已泄露的密码在升级后仍然有效，疑似受到影响的管理员应更换相关密码；设置“restrict anonymous = 2”只能阻止匿名攻击。

telegram · zaihuapd · 12月22日 06:31

**「背景」** 在域控制器角色中，Samba 负责处理账户认证并保存与密码相关的服务器端数据，因此服务器进程内存一旦可被未认证读取，凭据材料就可能随之外泄。公告提到的缓解项“restrict anonymous = 2”只能阻断匿名访问路径，无法覆盖其他攻击方式，也不能替代升级。

**「影响」** 运行受影响版本的文件服务器或域控制器需要升级到上述修复版本，并轮换可能已暴露的密码，因为仅更新软件不会使已泄露的凭据失效；将“restrict anonymous”设为 2 也无法阻止已认证攻击者利用该漏洞。

**标签**: `#Samba`, `#安全漏洞`, `#开源软件`, `#身份认证`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中 CVSS 评分 9.8 的高危漏洞，可让能访问路由器网页界面的未登录用户以 root 身份执行命令。项目称，相关代码可追溯至 2013 年，所有带 uhttpd-mod-ubus 的版本均受影响。默认防火墙不允许从互联网访问该服务，攻击者需处于可访问网页界面的网络，且目前仅在一个构建上演示了 root 执行。24.10 已停止支持，没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景：uhttpd 与 ubus 接口」** uhttpd 是 OpenWrt 默认的 Web 服务器，承载 LuCI 管理界面的后端请求；uhttpd-mod-ubus 则使设备暴露 ubus 的 JSON-RPC 端点 /ubus。OpenWrt 25.12.7 发布说明将该缺陷定位为 /ubus 端点 list 方法中的堆内存破坏（CVSS 9.8），oss-security 公告称同批更新还修复了 dnsmasq、odhcpd、busybox、hostapd、procd 等默认启用组件的漏洞。

**「影响与升级建议」** 该漏洞的实际暴露面取决于谁能访问路由器的网页界面：默认防火墙会阻止来自互联网的直接访问，但内网可达或被额外放开的 uhttpd 管理界面仍会暴露在未登录攻击者的攻击范围内。仍在运行带 uhttpd-mod-ubus 的旧版（尤其是已停止支持且无专门修复的 24.10）应升级到 25.12.7；官方发布说明称，从 24.10 升级到 25.12 在许多情况下受支持，sysupgrade 会尝试保留配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[ OpenWrt Wiki] OpenWrt 25 . 12 . 7 - Service Release - 21. December...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#安全漏洞`, `#uhttpd`, `#路由器固件`, `#远程代码执行`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 科研合作计划](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出 Discovery 计划，通过与 CNRS、INRIA、大学、CERN、ASML 和三星等机构合作，将前沿 AI 引入科学研究与产业应用。该计划还希望让合作伙伴最困难的问题反馈到 Mistral 自身的研究中。现有材料主要停留在项目层面，未披露具体技术突破或量化成果。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** 2026 年 10 月 15 日，CERN 与 Mistral 宣布签署意向书，计划建立长期战略合作，共同开发用于科学发现的基础模型；路透社报道该项目名为 Flare。当时公布的是合作意向和模型方向，而此次 Mistral Discovery 将这类机构合作扩展为一个专门的研究团队，并明确与 CNRS、INRIA、CERN 等伙伴协作。

**「科研机构的选项与待明确的条款」** 对于被列入合作名单的科研与产业机构（据评论中引述的公告，包括 CNRS、INRIA、多所大学、CERN、ASML 和三星），该计划意味着获得一套尚未公开发布的研究工具，并把自身最难的问题反馈进 Mistral 的研究流程；其直接对照是 OpenAI 的 Voyager 计划，后者同样以定向开放下一代模型能力给少数企业与研究机构为主要形式。由于 Mistral 此次公布的是计划层面的合作框架，未给出具体模型版本、能力指标或各机构的使用权限，相关实验室在决定是否投入时仍需等待逐个机构的合作条款与可交付成果说明。

**「社区讨论」** 有评论者指出该计划与 OpenAI 的 Voyager 项目相似，认为主要差别可能在公众认知与信任，实际效果仍需观察。也有用户称赞 Mistral nano 的模型能力，并把 Mistral 视为介于美国与中国阵营之间、具有开放（近似）权重的替代选项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://www.reuters.com/science/cern-mistral-partner-build-ai-foundation-models-physics-2026-10-15/">CERN and Mistral partner to build Flare, a new AI model for ...</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://docs.cubence.com/en/news/2026-12-22/20261222-openai-voyager-gpt-ada">OpenAI launches Voyager to give select partners access to GPT ...</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for science`, `#frontier AI`, `#research partnerships`, `#AI industry`

---

<a id="item-tech-news-5"></a>
### [Aurora Linux 发布 Apple Silicon M1–M6 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Linux 面向 Apple Silicon M1–M6 发布 beta 版；社区评论指出该版本以 Omarchy 为基础，但源帖正文只有公告链接，未提供完整技术规格或官方兼容列表。已运行 alpha 数月的测试者称，在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上各项功能都能工作、速度快、续航好且深度睡眠正常，认为目前已可日常使用。另一位在 M6 Mac Mini 上测试 1–2 周的用户则表示过程并非毫无波折，需要为显示和 GPU 打补丁，但修复推进很快。测试者还提到 M3 机型在游戏方面仍不理想。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景：Apple Silicon 上的 Linux 支持现状」** 在 Aurora 之前，Asahi Linux 是 Apple Silicon 上 Linux 的主要先行项目，但其支持范围目前到 Apple M3 及更早芯片；主线 Linux 内核也仅对 M1/M2 有较好支持。Aurora Silicon 是另一条路线，其公开测试版声称覆盖 M1 至 M6，并延伸到搭载 A18 Pro 的 MacBook Neo，不过各代硬件支持程度并不一致。

**「影响」** 对希望把 Linux 作为 Mac 日常系统的用户，当前 beta 已有按具体机型的使用报告，但兼容性仍不均衡：M3 机型的游戏表现被指不佳，M6 Mac Mini 上仍有人需要显示与 GPU 补丁；考虑采用者应预期按具体机型进行测试。

**「社区讨论」** 评论区的积极体验主要集中在日常可用性；同时，一位用户明确表示不愿使用以 Omarchy 为基础的版本，会等待其他加入 M5 支持的衍生版本。另一场争论围绕 Asahi Linux：有评论者肯定其 ARM Linux 先驱工作，却批评其禁止 LLM 代码的坚持会让项目落后，也有人认为 Omarchy 正在抬高硬件支持门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>
<li><a href="https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/">New Linux Beta Supports MacBook Neo and M6 Macs</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware support`, `#operating systems`

---

<a id="item-tech-news-6"></a>
### [Anthropic crypto-notes：密码函数的可验证下界笔记](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 的 GitHub 仓库 crypto-notes 汇总了关于密码函数可验证下界的研究笔记。有评论引用其中一项定理：存在一种公钥加密方案，其使用需要 n 个门，而破解需要超过 n\(log n\)^c 个门，并称 Claude 正尝试为该类函数寻找可验证下界。评论同时指出，这个示例对实用密码学而言仍然过于微弱；当前价值更在于探索如何摆脱对未证明困难性假设的依赖，而非提供可直接部署的加密方案。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 公开密钥密码系统通常依赖整数分解、格问题等尚未被证明的困难性假设，因此为密码函数建立可验证的下界一直是理论密码学的核心目标之一。Anthropic 的 crypto-notes 仓库被描述为与密码学研究相关的粗略笔记和工作思路汇编，而非经过同行评审的正式论文。

**「实际影响」** 评论者指出，这批笔记目前给出的可验证下界对实用密码学来说过弱，因此不会改变现有系统的安全依据：已部署的公钥加密方案仍需依赖整数分解、格距离问题等未被证明的困难性假设。另外，仓库自带的索引文件内容很少，想要检索这批共 221 篇笔记的读者需要借助社区另行生成的全文搜索索引或摘要目录。

**「社区讨论」** 有评论认为，现有实用公钥系统都建立在整数分解、格距离等未经证明的困难性假设之上，因此可验证下界方向值得研究，但笔记中展示的结果尚不足以支撑实用安全性。另有用户指出仓库自带索引较简略，并自行制作了全文搜索索引及对 221 篇笔记中 187 篇的摘要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics / crypto - notes · GitHub</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-assisted research`, `#provable security`, `#lower bounds`, `#theoretical computer science`

---

<a id="item-tech-news-7"></a>
### [Anthropic 试点新模型 14 天能力研究等待期](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 于 12 月 21 日表示，已完成首个针对前沿模型的 14 天等待期试点：新模型 Model 8 上线后可用于安全工作，但在 14 天内暂停用于能力研究。公司公布的初步数据显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用后的头 14 天约为 12%。该试点旨在为人类监督 AI 自我改进留出时间；Anthropic 称规则由其自行制定和解释，未来可能延长等待期，相关立法对适用模型和用途的界限仍待明确。

telegram · zaihuapd · 12月22日 03:43

**「背景」** 此前，Anthropic 首席执行官 Dario Amodei 提出对递归自我改进（RSI）设“速度限制”，主张新模型不能立即开始开发继任者；公司也曾表示将试验前沿模型上线后的 14 天等待期，并把下一代模型的预训练推迟至少六周，以改进对齐与安全。

**「影响」** 对 Anthropic 的前沿模型部署而言，能力研究在模型发布后的前两周被明确排除在可用用途之外，相关工作需等到等待期结束后才能使用新模型开展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://clashreport.com/world/articles/anthropic-expects-ai-to-build-and-improve-itself-by-next-summer-ft-reports-4wu3f8a3mg7">Anthropic Expects Self-Improving AI by Next Summer, FT Report...</a></li>
<li><a href="https://decrypt.co/384274/anthropic-delays-next-ai-models-training-puts-speed-limit-self-improvin">Anthropic Delays Its Next AI Model ’s Training, Puts Speed Limit on...</a></li>

</ul>
</details>

**标签**: `#AI safety policy`, `#Anthropic`, `#frontier model deployment`, `#AI self-improvement`, `#AI governance`

---

<a id="item-tech-news-8"></a>
### [Meta 推出 Muse Network，AI 智能体可直接协商日程](https://muse.ai/blog/how-we-built-muse-network) ⭐️ 7.0/10

据 Telegram 摘要报道，Meta 于 12 月 21 日发布 Muse Network，允许用户通过 Muse 应用侧边栏，让自家的 AI 智能体 Muse 与亲友、同事的 Muse 直接协调日程、修改行程和跟进事项。该摘要称，对话经加密通道直连而不经过中央服务器；读取消息的智能体无权发送，回复须经过独立审查，任一方都可断开连接。用户可实时查看对话，涉及超出授权范围的信息时会先征求同意；Meta 同时推出可邀请他人协作的共享空间，并表示 WhatsApp 也将支持这一功能。上述信息来自简短的 Telegram 摘要，具体实现与可用范围尚待原始公告核实。

telegram · zaihuapd · 12月22日 04:58

**「背景」** Muse 是 Meta 此前推出的个人 AI 智能体，可代用户发送邮件、预订行程等（tool-1-2）。此次 Muse Network 将这类单用户任务扩展到与其他用户的 Muse 直接协调日程和行程，并由 Meta 将读取消息与发送回复分开以降低被操纵风险（tool-1-1、tool-1-3）。

**「权限边界与隐私风险」** 尽管 Muse Network 强调加密直连、读取权限与发送权限分离以及独立审查，但此前报道对 Muse 的权限处理提出了警示：路透社称 Meta 对用户授予 Muse 的权限解释较为宽泛，Ars Technica 援引内部测试指出 Muse 可能读取用户未预期其查看的加密私信并混淆对话，Cybernews 还称非用户的私人数据可能被暴露。在 Muse 应用侧边栏启用该功能或通过后续的 WhatsApp 入口使用前，用户应核对可共享信息的范围，并注意协作方中未使用 Muse 的亲友也可能受到影响；目前摘要未说明 Network 如何具体约束这些情形。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar/">Have your Muse talk to my Muse , and we&#x27;ll get... | TechCrunch</a></li>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for...</a></li>
<li><a href="https://the-decoder.com/your-meta-muse-ai-agent-can-now-talk-directly-to-your-friends-agents-to-sort-out-plans/">Your Meta Muse AI agent can now talk directly to your friends&#x27; agents ...</a></li>
<li><a href="https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/">As Meta bets big on Muse AI agent, early safety mishaps ...</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/11/muse-privacy-invasions-are-freaking-out-meta-staffers-internal-chats-show/">Muse privacy invasions are freaking out Meta staffers ...</a></li>
<li><a href="https://cybernews.com/ai-news/meta-muse-privacy/">Meta Muse AI agent may expose non-users’ private data | Cybernews</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Meta`, `#agent interoperability`, `#privacy`, `#scheduling`

---

<a id="item-tech-news-9"></a>
### [Git 2.98 发布：跳号为 Git 3.0 铺路并提升大仓库性能](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 发布，包含 707 个非合并提交，并提升了向大型仓库推送以及通过 alternates 共享对象时的性能。git history 新增 squash 子命令。版本号从 2.56.1 直接跳至 2.98；按现有计划，2.99 之后将推出 Git 3.0，新仓库默认改用 SHA-256 和 reftable，从源码构建需要 Rust，但具体时间尚未确定。

telegram · zaihuapd · 12月22日 05:53

**「版本号与 3.0 计划」** Git 当前仍处于 2.x 主版本序列，2.56.1 是其此前的版本号。按照项目计划，2.99 之后的 3.0 将把新仓库默认使用的哈希算法改为 SHA-256、默认引用存储改为 reftable，并要求从源码构建时使用 Rust；因此 2.x 版本号被提前拉高，以提示这一过渡临近。

**「影响」** 计划升级到 Git 3.0 的开发者需要提前评估仓库与 SHA-256、reftable 的兼容性，并为从源码构建准备 Rust 工具链；由于发布时间未定，这些目前仍是既定计划而非已落地的变更。

**标签**: `#Git`, `#版本控制`, `#开源`, `#性能`, `#SHA-256`

---

<a id="item-tech-news-10"></a>
### [堪萨斯州失业保险系统遭 AI 攻击，宣布进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，临时放宽失业金补报期限，以应对迫使州失业保险系统下线的 AI 网络攻击。州劳工部表示，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定；行政令称，30 多个州的失业保险系统受到了此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 据媒体报道，堪萨斯州劳工部的网络安全人员早在 12 月 7 日发现失业保险系统出现异常活动并启动调查。另据 CNBC 报道，当月针对州失业保险系统的网络攻击已导致部分州的失业金申请或发放出现延迟。

**「影响与应对」** 2018 年 7 月 1 日至 2026 年 12 月 9 日期间在堪萨斯州提交失业金申请的申领者，其社会安全号码和银行账户信息可能已经外泄，因此需要防范身份盗用和账户被冒用；此外，失业保险系统尚未完全恢复，全面恢复时间也未确定。行政令临时放宽补报期限，申请者应依据这一期限提交材料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://amg-news.com/america-under-cyberattack-kansas-disaster-ai-attacks-30-states/">BREAKING! AMERICA UNDER CYBERATTACK — Kansas Declares...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/cyberattacks-unemployment-benefits.html">Cyberattacks delay unemployment benefits in some states .</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI`, `#data breach`, `#government systems`, `#critical infrastructure`

---

<a id="item-tech-news-11"></a>
### [SpaceX 星舰第 16 次试飞完成两级回收，轨道发射系统首次全回收](https://www.spacex.com/launches/starship-flight-16) ⭐️ 7.0/10

据该条目介绍，SpaceX 星舰第 16 次试飞于 12 月 21 日从得克萨斯州 Starbase 的 2 号发射台升空，并在 12 月 22 日迎来上面级返回。超级重型助推器由 33 台猛禽发动机推动，完成热分离和返航，被 2 号塔机械臂捕获，成为首枚完成发射与返回的 V3 助推器。星舰上面级在轨部署了 24 颗 Starlink V3 卫星，在太空飞行约 22 小时后点火再入，最终同样被发射塔机械臂捕获，使两级均实现回收。

telegram · zaihuapd · 12月23日 00:58

**「背景」** 星舰是两级运载系统，其可重复使用方案要求超级重型助推器和星舰上面级在完成任务后分别返回发射场，并由发射塔机械臂捕获。只有两级都成功回收，才构成轨道发射系统的“整箭回收”；本次第 16 次试飞正是首次实现这一目标。

**「回收之后」** 若两级回收得到确认，此次试飞将首次把轨道发射系统的助推器和上面级都带回发射场，为后续检查、翻修和复用提供实物硬件；但条目没有说明这两级能否再次飞行，或复用需要多长的周转时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/spacex-catches-the-entire-starship-on-flight-16-sparking-a-new-era-for-spaceflight/">SpaceX catches the entire Starship on Flight 16 ... | Scientific American</a></li>
<li><a href="https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-21-2026-starship-launch-double-landing-attempt">SpaceX Starship Flight 16 live updates: Starship Flight 16 ... | Space</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#reusable launch systems`, `#spaceflight`, `#hardware engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止受美国商品期货交易委员会（CFTC）监管的预测市场——包括 Kalshi、Polymarket 等平台——提供与死亡、暗杀、恐怖主义、战争及美军行动挂钩的合约。新法将此前 CFTC 可依“违背公共利益”叫停相关押注的裁量权，改为直接禁止上述类别合约。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 《死亡押注法案》修订了《商品交易法》，被 CNBC 称为国会通过的首部预测市场法案；此前美国商品期货交易委员会（CFTC）虽有权叫停违背公共利益的合约，但新法将直接把涉及暗杀、恐怖主义、死亡和战争的合约列为禁止，目前仍待总统采取行动。

**「影响」** 对受美国商品期货交易委员会监管的预测市场平台（如 Kalshi、Polymarket）而言，死亡、暗杀、恐怖主义和战争题材的合约将直接下架，此类产品不再有上架余地；此前美国商品期货交易委员会采用逐案审查，判断合约是否违背公共利益，新法将这类题材改为一律禁止。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/markets/options/articles/congress-cracks-down-prediction-markets-181718510.html?fr=sycsrp_catchall">Congress Cracks Down on Prediction Markets That Let People ...</a></li>
<li><a href="https://www.usatoday.com/story/news/politics/2026/12/21/death-bets-bill-passes/93340320007/">Congress passes &#x27;Death Bets Act&#x27; to ban prediction market ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/congress-passes-first-prediction-market-bill.html">Congress passes first bill governing prediction markets - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/cftc-prediction-market-event-contract-rule.html">CFTC finalizes rules for reviewing prediction-market event ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#regulation`, `#CFTC`, `#U.S. Congress`, `#Kalshi`

---