---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 45 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [Raschka 分析：开放权重模型落后多少](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 宣布 2027 年实现全面后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [Qwen4-35B-A3B 发布：基准 25 分，本地推理受关注](#item-tech-news-4) ⭐️ 8.0/10
5. [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE](#item-tech-news-5) ⭐️ 8.0/10
6. [Noema 谈生成式 AI 的“智识债”：编码可外包，判断不可](#item-tech-news-6) ⭐️ 7.0/10
7. [单张 RTX 4090 上运行 748B DeepSeek-v4.1-Flash 的演示](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-8) ⭐️ 7.0/10
9. [Prelude 9B 以 Apache 2.0 开放完整训练链路](#item-tech-news-9) ⭐️ 7.0/10
10. [How to hard-fork to save most funds in a quantum emergency \(2024\)](#item-tech-news-10) ⭐️ 7.0/10
11. [用走子时间指纹识别国际象棋棋手](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案放宽美国电力设施审批](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队宣布，计划从 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）密钥的 CA；证书链挂在这类 CA 下的网站需要更换证书，否则 Chrome 会显示全屏警告页。该措施目前是已公布的计划，并非已经生效的能力。Mozilla 同日发布对应的 Firefox 后量子迁移计划，称在美国国安局建议立即迁移后量子密码后，将在无法使用混合后量子方案时优先 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** Web PKI 依靠浏览器内置的信任库决定哪些 CA 可以签发 HTTPS 证书，CA 密钥所用的签名算法因此直接影响证书链能否通过验证。ECDSA P-256（secp256r1）是一种椭圆曲线签名算法；Chrome 已表示，从 2027 年 3 月 15 日起将不再信任使用该算法密钥的 CA。

**「影响」** Chrome 计划从 2027 年 3 月 15 日起停止信任使用 ECDSA P-256 的 CA 密钥；证书链依赖这类 CA 的网站需要在此前完成证书更换，否则访问时会看到全屏信任警告。

**「社区讨论」** Hacker News 讨论中，有人把这项政策解读为 P-256 已被攻破的证据，并引用 Bruce Schneier “听说 P-256 被攻破”的说法，但相关细节未公开，应视为猜测；也有评论追问 secp256k1 是否同样受影响。另有评论质疑浏览器为何选择 X25519MLKEM768，而不是 NSA 推荐的 P-384 与 MLKEM-1024 组合，并把 MTU 等工程限制列为可能原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://news.ycombinator.com/item?id=50756729">Keeping HTTPS Connections Safe in Chrome | Hacker News</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://securityarsenal.com/blog/chrome-to-distrust-ecdsa-p-256-ca-keys-in-march-2027-pki-inventory-and-migration-guide-for-defenders">Chrome to Distrust ECDSA P-256 CA Keys in March 2027: PKI ...</a></li>
<li><a href="https://www.techflowpost.com/en-US/newsletter/148246/google-chrome-stop-trusting-ecdsa-p256-ca-2027">Google: Chrome to Stop Trusting ECDSA P-256 Certificate ...</a></li>

</ul>
</details>

**标签**: `#HTTPS`, `#post-quantum cryptography`, `#Chrome`, `#PKI`, `#ECDSA`

---

<a id="item-tech-news-2"></a>
### [Raschka 分析：开放权重模型落后多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表文章，比较开放权重模型与闭源前沿模型的性能差距，但现有材料没有给出具体模型版本、基准名称或量化结论。Hacker News 上的讨论因此集中在基准分数能否代表实际能力、开放与闭源实验室之间的算力和信息不对称，以及蒸馏、GRPO 等技术的双向流动。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指参数权重可公开下载、允许本地部署和微调的模型，与只能通过 API 访问的闭源模型相对；因此两者的能力差距通常只能借助基准测试间接比较。一个常被引用的参照点是 2025 年 1 月发布的 DeepSeek-R1：公开资料称其以远低于前沿模型的成本训练，并采用 GRPO 强化学习方法，此后常被用来讨论开放模型能否追赶闭源前沿。

**「对采用与选型的影响」** 对计划采用开放权重模型的企业而言，一项行业统计称开放权重模型与闭源模型的发布滞后已从 2023 年的约 24 个月缩短到 6–12 个月，这意味着部署规划可以按“一年内可用”来安排，而不必默认等待闭源前沿模型。该统计来自行业文章，且不同来源给出的性能差距数字并不一致（3.3% 与 1.7%），因此选型仍应以自有任务评测为准，而不能只依赖榜单分数。

**「社区讨论」** 评论者对基准分数的有效性分歧明显：DCKing 认为模型会“benchmax”、基准几乎无用，shermantanktop 也认为“竞赛”心态遮蔽了旧模型在合适护栏下已够用的事实；agnosticmantis 则强调开放模型在算力和信息劣势下仍接近闭源，并称闭源实验室也受益于 GRPO 等开放侧创新。gpt5 根据图表估计差距约 6—7 个月，syntaxing 报告用 Deepseek Flash 1017 加缓存命中把成本降到每美元 1 亿 token，这些均为个人说法而非文章结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2502.02523v2">Brief analysis of DeepSeek R1 and its implications for ...</a></li>
<li><a href="https://futureagi.com/blog/how-grpo-trains-deepseek-reasoning-llms-2026/">How DeepSeek-R1 Was Trained: The GRPO Recipe</a></li>
<li><a href="https://news.treeofalpha.com/news/why-open-weights-decide-who-owns-ai-infrastructure-muy2qi4on3">Why Open Weights Decide Who Owns AI Infrastructure - Tree News</a></li>
<li><a href="https://theeventwithin.com/payment-technology-and-innovations/single-digits-the-april-that-closed-the-open-weight-gap/">Single Digits: The April That Closed the Open - Weight Gap</a></li>
<li><a href="https://www.tarikdavis.co.uk/blog/open-source-ai-is-catching-up-why-smaller-models-are-winning/">Open Source AI Is Catching Up: Why Smaller Models Are... | Tarik Davis</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI industry`, `#model distillation`, `#open source AI`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 宣布 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum）加密，范围涵盖其广泛使用的 TLS/Web 安全基础设施。这是一份公开的路线图承诺，并非已经交付或经独立测量的能力：现有材料只给出目标年份，未见具体算法选型、默认启用的产品范围或对客户的配合要求。对于把 TLS 终止放在 Cloudflare 边缘的站点，这意味着密钥交换与证书体系需要在期限前完成切换；不经过其网络的流量不受这一承诺约束。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 目前互联网 TLS 加密主要依赖 RSA 与椭圆曲线算法，而 Shor 算法理论上能在足够大的量子计算机上破解这两类算法；后量子密码学指的就是专门设计用来抵御此类量子算法攻击的算法族。Cloudflare 把这次全面迁移命名为 Project Quantum Leap，其工程师 JP Aumasson 表示，把所有系统升级到后量子密码学是一项规模巨大的工程。

**「影响」** 迁移的主要工作量落在边缘侧，但算法协商仍取决于浏览器、密码库和源站是否支持相应的后量子方案，因此使用 Cloudflare 的站点需要确认自身技术栈在 2027 年前不会成为瓶颈。把安全责任完全交给单一 CDN 也无法覆盖不经过该网络的流量，自建或其他托管方式的站点必须自行规划迁移路径。

**「社区讨论」** 评论中的怀疑主要针对问题的表述方式：有评论者指出目前没有实用的量子计算机，并援引 Anthropic 的研究称部分后量子算法比此前认为的更弱；也有人追问，如果威胁来自 AI 的密码分析而非 Shor 算法，后量子方案究竟能解决什么问题。另有评论提醒，Cloudflare 的进展不应让其他人放松警惕，不使用其服务的项目需要自行推进迁移，并援引 Cloudflare CEO 的说法称，凡使用 RSA 或椭圆曲线加密的东西都应视为已经失守。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#cryptography migration`

---

<a id="item-tech-news-4"></a>
### [Qwen4-35B-A3B 发布：基准 25 分，本地推理受关注](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen4-35B-A3B 的 Hugging Face 模型页已上线，Hacker News 讨论随即集中在其基准成绩、量化后的本地推理和图像转 HTML 实测。讨论中引用的 Artificial Analysis 页面显示，该模型在 AA Intelligence Index v5.0.2 上得 25 分，低于评论提及的 Mistral Large 4（26 分）和 Qwen3.8-Flash-Next（28 分）。有用户称，在 RTX 6000 MaxQ 96GB 上以 NVFP4 加 DFlash2 达到 438 token/s，以 FP8 加 DFlash2 达到 359 token/s，并称 NVFP4 的精度损失在测量误差内；这些均为社区自测，而非独立验证。Unsloth 已提供 GGUF 量化权重和量化分析页面，供本地部署者选择版本。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen4-35B-A3B 是 Qwen 系列的新发布模型；名称中的“35B”指模型总参数规模，“A3B”沿用混合专家模型标注激活参数量的命名方式，这类稀疏设计通常用于在保留较大总参数的同时降低单次推理成本。社区讨论直接把它与 Qwen3.8-Flash-Next、Qwen3.8-27B 等较早或同系列模型对照，并提到 Qwen3.8-27B 曾形成围绕微调的生态，这为理解本次发布的定位提供了参照。

**「影响」** 对希望本地运行的开发者和团队，最直接的动作是依据 Unsloth 的 GGUF 量化权重与量化分析，选择精度和显存占用之间的权衡版本；社区测试把 RTX 6000 级 96GB 显存视为可达到数百 token/s 的硬件档位，但实际吞吐会随量化格式、并发和上下文长度变化。图像转 HTML 的对比测试也提供了一个可供参考的实用评估入口。

**「社区讨论」** 评论者对这一定位并不一致：gmerc 称其编码“还不错”，但在复杂任务的提示遵循上明显不如自己常用的 Qwen3.8-Flash-Next；jjcm 则对本地模型完成图像转 HTML 的效果“印象很深”。vopi 强调，25 分的 AA 指数意味着它仍低于 Mistral Large 4 和 Qwen3.8-Flash-Next，但认为这一尺寸可能像 Qwen3.8-27B 一样形成微调生态；上述均为个人体验。

**标签**: `#Qwen4-35B-A3B`, `#LLM release`, `#AI benchmarks`, `#local inference`, `#image-to-HTML`

---

<a id="item-tech-news-5"></a>
### [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布原生多模态 MoE 模型 M4，评论中引用的发布信息称其总参数为 2.74 万亿、每 token 激活 660 亿、上下文窗口为 100 万 token；但同一信息又称模型权重尚未公布，这与帖子标题中的“开放权重”表述存在出入。评论引用官方博客称，M4 在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，并在 100 TPS 输出下达到运行于 NVIDIA GB300 的 Kimi K3.1 的 3 倍吞吐；这些均为厂商说法，尚未见独立验证。当前提供的项目页没有可直接核对的技术内容，因此上述规格、硬件对比和性能定位都应视为待确认信息。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax 此前已有 M2、M3 两代模型，M4 是同一系列的后续版本；官方称其是公司迄今训练过的最智能模型。M4 采用混合专家（MoE）稀疏结构：总参数 2.74 万亿，但每个 token 仅激活约 660 亿参数，这也是其宣称能在单芯片上实现高解码吞吐的结构性前提。

**「部署影响」** 对计划自托管或做国产算力适配的团队来说，当前最实际的限制是 M4 只发布了技术报告，权重尚未公布，因此无法在华为升腾 950DT、T-Head 振武 M890 或 NVIDIA GB300 上复现官方所称的单芯片 1589 tps 解码、每用户 100 tps 的吞吐。选型时应把升腾 950DT 与 GB300 的吞吐对比视为厂商声明，等待权重开放和独立基准后再决定是否投入适配。

**「社区讨论」** 有评论者对华为芯片上的服务成本效率表示惊讶，认为这可能印证对 NVIDIA 的竞争担忧；也有人提醒 M2、M3 曾过度拟合基准，实际编程表现不如 Kimi K2.7/K3，建议对 M4 的基准成绩保持谨慎。另有用户通过 OpenRouter 测试了不同推理档位的“鹈鹕”生成，称各档位表现尚可，但高推理档反而比 xhigh 使用了更多 token。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**标签**: `#MiniMax-M4`, `#open-weight models`, `#multimodal LLM`, `#Mixture-of-Experts`, `#AI hardware`

---

<a id="item-tech-news-6"></a>
### [Noema 谈生成式 AI 的“智识债”：编码可外包，判断不可](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志刊出文章《Intellectual Debt After Generative AI》，其核心论点是：生成式 AI 带来的风险不止于代码质量，还在于“智识债”——开发者可能把思考本身、而不只是具体实现交给模型，从而削弱自身的技术理解与决策能力。由于原文正文未能获取，本文只能依据编辑摘要与该文在 Hacker News 上的讨论还原其论点，文中未见具体案例、数据或可验证的实测结果，应视作评论性文章而非技术突破或事件报道。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「概念背景」** “智力债务”在生成式 AI 兴起前就被用来描述一种情形：人们依赖自动系统给出的结论，却没有建立理解其依据的能力。Noema 的这篇文章把这一概念从医院、信用机构等自动化决策场景延伸到生成式 AI 支持的知识工作，认为日常依赖模型输出正在让这种债务变得普遍。

**「对开发团队的影响」** 讨论中的实践者把这一论点落到了代码评审上：pif 称自己近日拒绝了第一个由 AI 撰写的 PR，理由是不介意作者用什么工具写代码，但作者必须理解这段代码并能在 PR 中概述它，因为团队和作者本人都要长期维护该部分，而该 PR 触及的代码可能成为后续功能或缺陷的基础。Overdrivr 则主张可以委托编码、不能委托技术决策，并称即便在 LLM 之前，他常花数周定义功能该做什么，实现只需几天，因为技术思考已经足够清晰。据此，可操作的做法是把“作者能解释并维护”作为接受 AI 辅助代码的前提条件。

**「讨论中的分歧」** 多数评论认同这一担忧：vanelsas 认为模型很容易让人“把大脑外包出去”，抵抗这种诱惑是有益的，同时强调模型在很多方面确实有用；janpeuker 则引用 Joan Didion 关于“写作是为了弄清自己在想什么”的说法，认为写作能让人发现一个想法的边界。反面的经验来自 kaon\_2，他称自己所在公司几乎没有技术债，AI 代理反而加快了 CI/CD、改进了监控与调试，并追问是否已进入“技术红利”时代——这与“智识债”的担忧构成直接分歧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>
<li><a href="https://shortsingh.com/article/essay-examines-intellectual-debt-as-generative-ai-spreads">Essay Examines &#x27;Intellectual Debt&#x27; as Generative AI Spreads</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#software engineering`, `#intellectual debt`, `#AI-assisted coding`, `#developer responsibility`

---

<a id="item-tech-news-7"></a>
### [单张 RTX 4090 上运行 748B DeepSeek-v4.1-Flash 的演示](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

AXEL Labs 发布研究文章，声称在单张 RTX 4090 上以未修改（未量化裁剪）的形式运行了 748B 参数的 DeepSeek-v4.1-Flash。由于该页面正文未被抓取，目前能确认的只有这一主张本身：没有吞吐量（token/s）、上下文长度、精度损失或复现步骤等可核实数据。Hacker News 评论者普遍把这一做法理解为把 CPU 内存卸载（offloading）推到极限——有人估算需要约 500GB 内存，并按当前价格折算约 2 万美元，指出真正的成本瓶颈在主机内存而非消费级显卡。因此这更像一个“可行性演示”，而非已被独立验证的实用部署方案。

hackernews · bobbitybobob · 12月3日 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**「背景」** 748B 参数模型若以原始精度加载，官方权重约 510 GB，远超单张 RTX 4090 的 24 GB 显存，因此必须采用“卸载”方案：权重常驻主机内存，解码时按需经总线搬入 GPU 计算，瓶颈也从算力转为内存容量与带宽。Axel 称这是其 Axel Engine 的首次公开演示，运行环境为一颗 AMD EPYC 9534 与 468.1 GiB 主机内存；这些配置与吞吐数字均来自 Axel 自述。

**「实际影响」** 对本地推理的开发者而言，这条路线把约束从显存容量转移到了系统内存容量与带宽：想复现的人需要准备数百 GB 内存的主机平台，其开销远超一张 RTX 4090。在缺少实测解码速度与质量对比的情况下，尚无法判断该推理引擎相对常规卸载方案是否有实质收益，评估时应先索取可复现的吞吐与精度数据。

**「社区讨论」** 评论者分歧集中在“这是优化还是堆内存”：proxysna 认为这不过是 500GB 内存撑起来的极限卸载，更希望看到针对 NVMe 卸载的认真优化，并称自己用一套 4 卡传统配置跑 DeepSeek 4.1 可达约 300 tok/s；PcChip 则表示自己用 32 核 Epyc、512GB DDR4 加两张 3090 和两张 4090 跑量化版模型，解码只有 40 tok/s，因此对这款推理引擎很感兴趣。127 提出，若能只靠 128GB 内存就在 4090 上达到完整质量才算真正突破。以上均为个人经验与期望，非独立测量结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090 · Axel Labs</a></li>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>

</ul>
</details>

**标签**: `#large language models`, `#inference optimization`, `#RAM offloading`, `#consumer GPUs`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 引入后量子密钥交换，面向其基于 WireGuard 的网状 VPN 用户。根据社区对实现的讨论，这提供的是 Noise 握手中的抗量子临时密钥交换，并不等于 WireGuard 的全部安全属性都具备量子抗性。该交换理论上仍可能遭中间人攻击，而中间人攻击不在“先收集、后解密”（HNDL）威胁的防护范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** 所谓“先收集、后解密”（harvest-now-decrypt-later）是指攻击者先录下加密流量，等未来量子计算机足够强时再解密；因此即使当前没有可用的量子计算机，长期敏感数据也需要提前采用抗量子的密钥交换。Tailscale 2025 年 5 月的文档曾把量子威胁指向握手阶段，并提到 WireGuard 创建者建议用可选的预共享密钥（PSK）作为缓解手段；v1.106 则在标准 WireGuard 的 X25519 交换之上叠加临时的 ML-KEM-768，两台设备都运行 1.106 及以上时自动协商。

**「影响」** 对于通过 Tailscale 隧道连接尚未支持后量子加密的应用或基础设施的用户，社区评论认为这可在隧道内缓解 HNDL 风险；但隧道之外的链路和静态数据仍需单独保护。

**「社区讨论」** 评论者 tptacek 指出，这一实现只覆盖抗量子的临时密钥交换，不会让 WireGuard/Noise 握手的全部安全属性具备量子抗性，其目标是 HNDL 而非中间人攻击。另有用户认为，其价值不限于 Tailscale 自身，还可用隧道为未支持 PQC 的应用和基础设施提供过渡性保护，同时提醒隧道外与静态数据仍是缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=hfYAFE28Npo">Tailscale v1.106: Hybrid Post-Quantum Key Exchange, No Setup Post-quantum cryptography · Tailscale Docs Post-quantum key exchange in Tailscale v1.106 - daily.dev Post-quantum key exchange in Tailscale v1.106 | Hacker News Tailscale v1.106 ships post-quantum key exchange — AICrier Post-quantum guide still describes hybrid WireGuard ... - GitHub</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#networking`

---

<a id="item-tech-news-9"></a>
### [Prelude 9B 以 Apache 2.0 开放完整训练链路](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM 的 Prelude 9B 已以 Apache 2.0 发布，定位为面向欧洲的完全开放大语言模型。发布材料涵盖基础模型、退火前与退火后的检查点（指令版仍待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评估结果。对希望复现训练或审计数据与流程的研究者和开发者而言，这次发布可供检查完整训练链路；不过 9B 的规模意味着其能力上限仍需独立评测确认。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个欧洲大模型联盟，Prelude 9B 是该联盟发布的首个正式模型。这个 9B 稠密基础模型在 CINECA 的 Leonardo 超算上训练，可直接用于 transformers、vLLM 和 SGLang。

**「影响」** 对研究者和开发者而言，在 Apache 2.0 许可下可获取训练数据、代码、训练日志以及退火前、退火后和中间检查点，意味着他们能复现训练过程、审计数据，或基于基础模型继续微调。但指令微调版本仍待发布，想直接部署对话助手的团队需要等待，或自行完成指令微调。

**「社区讨论」** 多位评论者肯定其 Apache 2.0 全开放和训练过程可公开观察，并提到 32B 是下一步、训练进度可跟踪；也有评论认为这类项目的实际影响可能有限、对资金动机存疑，另有人强调信号意义大于当下结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#training transparency`, `#European AI`, `#HPC`

---

<a id="item-tech-news-10"></a>
### [How to hard-fork to save most funds in a quantum emergency \(2024\)](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch proposal and Hacker News discussion examine how Ethereum could hard-fork to preserve most user funds in a quantum-computing emergency.

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**标签**: `#quantum computing`, `#cryptography`, `#Ethereum`, `#blockchain security`, `#hard forks`

---

<a id="item-tech-news-11"></a>
### [用走子时间指纹识别国际象棋棋手](https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings) ⭐️ 7.0/10

博主 healeycodes 发布一篇技术文章，演示仅凭国际象棋走子之间的时间间隔模式，就能以作者所称的“相当准确”的程度识别出具体棋手。文章给出的是个人复现性演示，而非经同行评审或独立验证的测量结果，也未在可用材料中给出准确率数值与样本规模。其意义在于把行为生物识别从键盘节奏、鼠标轨迹等领域延伸到棋类对局：棋手在每一步之间思考多久，本身就构成可被比对的签名。

hackernews · healeycodes · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747426)

**「背景：行为指纹如何工作」** 行为指纹识别不靠密码或账号，而靠个人在重复操作中形成的稳定习惯。该文在 Chess.com 的 1,490 名 GM、IM 等标题棋手上做测试，模型对未参与训练的棋手仅凭走棋时间即可达到 34.1% 的指认率；作者把这一流程类比为 Face ID：先在他人数据上学习，再与已登记的样本比对。

**「影响」** 对国际象棋平台与使用小号或匿名账号的棋手而言，这意味着即使隐藏用户名，平台侧记录的时间戳元数据仍可能把两个账号关联到同一人。任何依赖时间戳做匿名化的场景都需要考虑在公开数据中加入时间抖动或对时间序列做粗化处理。

**「社区讨论」** 评论者 Lapra 表示，在《星际争霸》中人们仅凭控制组（control-group）使用习惯就能认出用小号对局的知名选手；pavel\_lishin 则把它类比为二战时期通过报务员发报的“手法”（fist）识别其身份。totetsu 提出，同样的思路或许可用于追踪访客在网页上的滚动或选中文本行为，不过这属于推测性的延伸。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://healeycodes.com/fingerprinting-chess-players-by-their-move-timings">Fingerprinting Chess Players by Their Move Timings</a></li>
<li><a href="https://proglib.io/p/kak-transformer-uznaet-shahmatista-po-taymingam-hodov-razbor-opyta-2026-12-04">Поведенческий отпечаток шахматиста: трансформер по таймингам...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#fingerprinting`, `#chess`, `#timing-analysis`, `#behavioral-biometrics`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案放宽美国电力设施审批](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

美国总统特朗普签署「两党减负与就业法案」，放宽发电站、输电网和管道建设的审批与环境审查，并规定数据中心运营商承担全部输电费用。特朗普称此举将让美国赶上中国；环保组织批评这是约 60 年来最大的环境监管倒退。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 美国电力项目通常需经过联邦环境审查和许可，相关诉讼还可能长期拖延项目建设；这项两党法案为联邦许可决定设定可执行时限，并改革司法审查，以减少项目被无限期耽搁。

**「影响」** 新法要求数据中心运营商承担全部输电费用，即为这些设施供电所需的电网投资将由企业而非普通用户分摊；发电、输电和管道项目的开发商则因环境审查与许可程序缩短而有望加快项目开工。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.energy.senate.gov/press/rep/trump-signs-lees-landmark-bipartisan-affordability-and-jobs-act-into-law/">Trump Signs Lee’s Landmark Bipartisan Affordability and Jobs ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/senate-vote-bill-speed-permitting-020439514.html">Senate approves bill to speed up permitting reviews, force data ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/01/climate/house-pass-baaja-permitting-energy.html">House Passes BAAJA Permitting Bill, Sending to Trump to Sign</a></li>

</ul>
</details>

**标签**: `#US energy permitting`, `#electricity infrastructure`, `#data centers`, `#environmental regulation`, `#Trump policy`

---