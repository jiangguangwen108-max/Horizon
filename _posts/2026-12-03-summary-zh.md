---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 38 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [开源权重模型落后闭源前沿多少？Raschka 博客分析引发争论](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4 发布 2.74 万亿参数多模态 MoE 技术报告](#item-tech-news-3) ⭐️ 8.0/10
4. [八巨头支持加速后量子密码迁移](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B 以 Apache 2.0 开放训练数据与检查点](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布，社区关注大规模软件包变动](#item-tech-news-6) ⭐️ 7.0/10
7. [Cloudflare 计划 2027 年实现全面后量子](#item-tech-news-7) ⭐️ 7.0/10
8. [Show HN：misa77 宣称解压比 zstd 快 3 倍、压缩率更佳](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-9) ⭐️ 7.0/10
10. [国内首起 AI 涉黄获刑案二审：罪名改为制作、传播淫秽物品牟利，刑期不变](#item-tech-news-10) ⭐️ 7.0/10
11. [工信部拟禁机器人诱导情感依赖](#item-tech-news-11) ⭐️ 7.0/10
12. [深度求索发布模型权重开源风险分级政策摘要](#item-tech-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开源权重模型落后闭源前沿多少？Raschka 博客分析引发争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 的博客发布了一篇技术分析《How Far Behind Are Open-Weight Models?》，讨论开放权重模型相对闭源前沿模型落后多少，并在 Hacker News 上引发关于基准分数该如何解读的争论。提供的材料中没有文章正文，因此文中给出的具体时间差、评测方法与模型清单无法核实，可以确认的只有其主题是比较开放权重与闭源模型的性能差距，以及由此延伸出的实际可用性讨论。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「差距的衡量方式」** “开放权重模型落后多少”这一问题近年多以“追平时间”来量化：Raschka 的文章比较 2024 至 2026 年的开放权重与闭源模型，统计开放权重模型需要多少天才能达到此前前沿模型取得的分数。2023 年时，开放模型常被估计落后 6 至 18 个月；Mozilla 在 9 月 15 日发布的分析则把差距估算为约 4.4 个月，按其框架，最强开放权重发布（即中国开放权重模型中的领先者）大致对应美国闭源前沿模型此前的基准水平。

**「部署与选型影响」** 对于打算自托管模型的组织，实际门槛往往不是与闭源前沿模型相差几个月，而是部署约束：开源模型对比资料显示，Qwen3.8-27B 可装入单块 GPU，更大参数的模型则需要相应硬件，且各模型的许可证条款并不相同。因此，选型时应先按任务需求和硬件预算筛选，再参考基准排名。

**「社区讨论」** 有评论者（shermantanktop）认为“竞赛”框架本身误导，指出在合适的护栏下，两年前的模型对不少任务已经够用，基准分数排名与实际解决问题是两回事；另一位评论者（gpt5）则依据图表估算差距更接近 6–7 个月，并提出自 9 月以来西方实验室的性能曲线呈超指数变化、而中国模型尚未出现同样变化这一文章未涉及的问题。agnosticmantis 主张闭源实验室同样在不成比例地吸收开放模型的创新（如 DeepSeek R1 论文中的 GRPO），syntaxing 则报告称借助美国服务商与缓存命中，使用 DeepSeek Flash 1017 可做到每美元约 1 亿 token、月支出约 7 美元，并称已超过半年没有为前沿模型付费。以上均为评论者个人观点与自述经验，不构成对文章结论的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://pastagi.com/news/open-weights-vs-frontier-models/">Open Weights vs Frontier Models Is a 4.4 Month Call - PastAGI</a></li>
<li><a href="https://gentic.news/article/open-weight-models-trail-frontier">Open - Weight Models Trail Frontier AI by Four… | gentic.news</a></li>
<li><a href="https://computingforgeeks.com/open-source-llm-comparison/">Open Source LLM Comparison Table (2026) - ComputingForGeeks</a></li>
<li><a href="https://www.thundercompute.com/blog/best-open-source-llms">Best Open Source LLMs (December 2026) | Thunder Compute</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM evaluation`, `#AI benchmarks`, `#open source AI`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 引入后量子密钥交换，面向使用其网络连接的用户和组织，在密钥交换环节增加对未来量子计算威胁的防护。现有材料确认了版本与功能方向，但没有给出具体算法、默认启用范围或独立测试结果。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale v1.106 增加的是混合后量子握手：在标准 WireGuard 之上叠加临时的 ML-KEM-768 密钥协商，只有双方设备均运行 1.106 或更高版本时才会启用。该机制针对“先收集、后解密”（HNDL）风险，即攻击者现在录下加密流量，等未来量子计算机成熟后再尝试解密。

**「影响」** 对使用 Tailscale 的组织而言，升级到 v1.106 是获得该保护的直接条件；它可降低“先记录、后解密”针对临时密钥交换的风险，但评论指出认证环节并未随之一并后量子化，因此不能视为完整的端到端后量子安全。

**「社区讨论」** 评论者 tptacek 指出，这项改动提供的是抗量子的临时密钥交换，而不是 WireGuard Noise 握手的全部安全属性；他认为 MITM 不在 HNDL 攻击范围内。thadt 则提到，连 Signal 的 PQXDH 认证仍依赖 X25519，说明无曲线认证的迁移尚未完成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4 发布 2.74 万亿参数多模态 MoE 技术报告](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称其为一款原生多模态 MoE 模型：总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token，但模型权重尚未公布。官方称 M4 在长周期编程和智能体任务上处于开放权重模型前列，并在华为升腾 950DT 上实现单芯片解码 1589 tps、每用户 100 tps；这些数字均为厂商说法，尚待独立复现。社区引述的官方博客还称，在 100 TPS 输出下，M4 在 950DT 上的吞吐是运行于 NVIDIA GB300 的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量和算力分别仅为 GB300 的 50% 和 13%。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** Mixture-of-Experts（MoE）架构在推理时只激活模型的一部分参数：M4 总参数为 2.74 万亿，但每个 token 仅激活 660 亿，这使其能在扩大总容量的同时控制单次推理的算力开销。该模型还采用稀疏注意力和基于 SSD 的 KV-cache 卸载，以支撑 100 万 token 的上下文窗口。

**「影响」** 由于 M4 权重尚未公布，需要自托管或私有化部署的团队短期内只能经由托管 API 调用；社区提到 OpenRouter 在未指定推理档位时默认使用 Max，实际成本可能高于预期。有评论者指出，M2、M3 曾明显针对基准过拟合，在实际编程任务中不如 Kimi K2.7/K3 系列，因此迁移生产负载前应在自有任务上验证，而不是直接采信榜单成绩。官方所称升腾 950DT（144GB HBM、约 1 PFLOPS FP8）上每用户 100 tps、吞吐 3 倍于 GB300 的数据均为厂商自述，且该芯片面向解码与训练场景，采购国产算力前宜等独立复测。

**「社区讨论」** 评论者 ianlevesque 称 M2/M3 曾明显过拟合基准，在实际编程任务中不如 Kimi K2.7 与 K3/3.1，因此对 M4 的基准成绩持谨慎态度；jaen 则称赞该技术报告在广度和细节上突出，尤其覆盖强化学习。simonw 通过 OpenRouter 测试后认为各推理档位表现都不错，但 High 档消耗的推理 token 反而多于 xhigh，且 OpenRouter 未指定档位时会默认使用 Max。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>
<li><a href="https://chinaaiwire.com/news/minimax-m4-open-weight-moe-274t-context">MiniMax Previews Open-Weight M4: 2.74T Parameters, 1M-Token ...</a></li>
<li><a href="https://flopper.io/gpu/huawei-ascend-950dt">Huawei Ascend 950DT Specs: FP4, FP8, 144 GB | Flopper.io</a></li>

</ul>
</details>

**标签**: `#MiniMax-M4`, `#open-weight models`, `#multimodal LLMs`, `#Mixture-of-Experts`, `#Huawei chips`

---

<a id="item-tech-news-4"></a>
### [八巨头支持加速后量子密码迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，支持美国政府推动采用 NIST 后量子密码（PQC）标准的指导意见，并呼吁各组织尽快迁移。美国国家安全局 12 月 1 日的公告则建议国家安全系统运营方立即行动：先清点密码资产，将 TLS 升级至 1.3，并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上把 P-256、Ed25519 等 256 位椭圆曲线排除在目标之外，RSA 3072 和 P-384 只能作为过渡，ML-DSA 与 ML-KEM 才是迁移目标；这属于专家解读，声明本身并未给出具体部署时间表。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 这一声明的政策背景是美国国家安全局 12 月 1 日发布的网络安全公告：公告建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3。密码工程师 Filippo Valsorda 的解读是，P-256、Ed25519 等 256 位椭圆曲线实际被排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

**「迁移清单与采购时限」** 对国家安全系统运营方来说，NSA 12 月 1 日的公告给出了可执行的步骤：先清点密码资产，把 TLS 升级到 1.3，建立支持 PQC 的证书颁发机构，并重签证书与固件；公告还提到的 2027 年 CNSA 2.0 采购强制要求，构成了这些工作的现实时限。对其他组织而言，按密码工程师 Filippo Valsorda 对公告的解读，P-256、Ed25519 等 256 位椭圆曲线被排除在目标之外，RSA 3072 与 P-384 只能作为过渡，现有系统需规划向 ML-KEM、ML-DSA 迁移，而非仅延长旧算法密钥长度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://quantumcomputingreport.com/nsa-advises-immediate-acceleration-of-post-quantum-cryptography-transition-ahead-of-2027-cnsa-2-0-procurement-mandate/">NSA Advises Immediate Acceleration of Post-Quantum ...</a></li>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post-Quantum</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity policy`, `#industry consortium`, `#TLS 1.3`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B 以 Apache 2.0 开放训练数据与检查点](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

欧洲的 Prelude 9B 以 Apache 2.0 发布，公开了基础模型、退火前与退火后检查点（instruct 版本仍待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。该发布强调训练透明度和可复现性，而不只是开放模型权重。社区评论还提到，32B 模型是下一步计划，并可通过 Hugging Face 页面查看其训练进度。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 将 Prelude 定位为实验性的 9B 多语言稠密基座模型，并公开中间检查点等训练资源。其 Hugging Face 模型卡显示，该基座模型使用 10T token 训练，其中 80% 为英语、代码和数学，20% 为多语言。

**「对开发者的直接影响」** 对开发者而言，Apache 2.0 许可连同预退火与后退火检查点的公开，意味着可以从中间检查点直接做领域继续预训练或微调，而不必只依赖最终模型；需要开箱即用对话模型的团队则仍需等待 instruct 版本。OpenEuroLLM 已在 Hugging Face 上提供 32B 基座评测分数和训练进度页面，计划跟进更大版本的团队可据此安排复现与适配。

**「社区讨论」** 多位评论者肯定这是真正开源的发布，认为训练与数据准备代码、完整训练日志的公开可观察性比单纯开放权重更有价值；也有人补充说，Leonardo 和 LUMI 由 EuroHPC JU 支持。与此同时，有评论者质疑这类项目实际影响有限、动机可能指向欧洲资助，但仍希望它能推动“技术主权”，并期待后续出现视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>
<li><a href="https://huggingface.co/openeurollm">openeurollm ( OpenEuroLLM )</a></li>
<li><a href="https://nitter.gq/OpenEuroLLM">OpenEuroLLM (@ OpenEuroLLM ) | teapawt</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#Europe`, `#training transparency`, `#AI sovereignty`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布，社区关注大规模软件包变动](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已发布，这是以声明式配置和可复现构建著称的 Linux 发行版的最新版本，公告页面日期为 2026 年 12 月 3 日。所提供的材料中没有公告正文，因此该版本的具体技术变更（如安装器、模块或工具链调整）无法在此核实。评论区一位用户给出的数字是新增约 8000 个软件包、更新 25000 个、移除 3000 个，但这些数字来自社区发言，未获独立确认。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 建立在 Nix 包管理器之上，Nix 项目将其定位为以可复现、声明式和可靠的方式管理软件包与系统配置的工具（tool-2-1）。与逐条命令改动系统的传统发行版不同，NixOS 的整机状态由配置文件声明生成，每次变更形成独立的 generation，社区评论中提到的内置回滚能力即来自这一模型。版本号 26.11 延续该项目按“年份.月份”命名的发布惯例。

**「社区讨论」** 有评论者认为 NixOS 内置的回滚机制让它成为最“适合 AI”的系统，因为即使自动化操作破坏了环境也能恢复，并称自己不再需要花时间折腾 Linux。另一位长期用户则对如此规模的软件包增删表示疑虑，担心这些包的质量与稳定性，并指出自己日常只使用最常见、最成熟的包；其他评论多为对维护者的致谢和多年使用体验的分享。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/blog/announcements/2026/nixos-2611/">NixOS 26.11 released | Blog | Nix &amp; NixOS</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux distributions`, `#open source`, `#package management`, `#reproducible builds`

---

<a id="item-tech-news-7"></a>
### [Cloudflare 计划 2027 年实现全面后量子](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum），目标是让其互联网安全服务不再依赖易被量子计算机攻破的公钥密码。根据现有信息，这是一项路线图承诺，而非已交付的能力；公开摘要未给出具体算法、协议版本或客户迁移时间表。该计划直接影响使用 Cloudflare 网络与安全服务的站点和开发者。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子迁移的前提是「先截获、后解密」威胁：攻击者可以现在就记录加密流量，等量子计算机成熟后再解密，因此密钥交换与签名算法需要提前更换。Cloudflare 并非从零起步——社区讨论指出 Cloudflare Tunnel 早已使用后量子加密，并且 Cloudflare 也在到源站的链路上提供后量子保护。据 IT Home 与 MacObserver 的报道，Cloudflare 已将全面后量子化的目标从 2029 年提前至 2027 年，这也是本次公告中时间表变化的由来。

**「影响」** 对使用 Cloudflare 代理的站点运营者而言，后量子迁移会涉及 TLS 握手、客户端兼容性和回退策略；在 Cloudflare 公布具体的默认启用范围和启用时间表之前，应把后量子客户端与中间设备的测试纳入升级计划。

**「社区讨论」** 评论中有用户质疑“后量子”这一限定：有人追问，如果主要威胁来自 AI 密码分析而非量子计算机，后量子算法为何能解决问题；也有人引用外部文章，对标准化过程可能被削弱表达不信任。另有评论提醒，不依赖 Cloudflare 的项目也应自行推进迁移，不能把厂商路线图当作整个互联网已安全的证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>
<li><a href="https://trashexpert.ru/news/software-news/cloudflare-post-quantum-transition-2027">Cloudflare планирует завершить переход на постквантовую защиту...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#cryptography standards`

---

<a id="item-tech-news-8"></a>
### [Show HN：misa77 宣称解压比 zstd 快 3 倍、压缩率更佳](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

Show HN 展示了 GitHub 项目 misa77，项目方宣称其解压速度最高比 zstd 快 3 倍，压缩率也更好；这些是项目方给出的指标，讨论中尚未给出可核对的独立复现结果。评论者随即把焦点放在压缩速度上：orlp 称，在 AMD 平台的 lzbench 中，zstd -2 的压缩速度约为 350 MB/s，而 misa77 在相近压缩率下约为 10 MB/s，形成明显的写入侧代价。另有评论指向 TurboBench 多平台基准和 ClickHouse 真实数据集测试，但条目未附结果，因此其声称的优势仍需按具体数据集和压缩级别核对。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景」** misa77 以 zstd 作为解码吞吐和压缩比的参照：其 README 称，在与 LZ4、zstd 对应的压缩比档位上，misa77 的解码速度约为这些对照实现的 2 倍，而项目宣传的上限是 3 倍。已有第三方博文按相同压缩比重算其 lzbench 数据，称 level 13 的解码速度达到 zstd -22 的 3.24 倍；作为量级参照，zstd 最快档 level 1 在现代 CPU 单核上解压约 5 GB/s。

**「社区讨论」** orlp 认为 misa77 的主要短板是压缩速度，并以 lzbench 数据说明其与 zstd 在写入侧相差约一个数量级；他还提到自己正在实现一个解压最高快 6 倍、压缩率和压缩速度接近 zstd 的 Rust 方案。zX41ZdbW 表示已在真实数据集上测试并给出 ClickHouse PR 链接，powturbo 则指向每日更新的 TurboBench 多平台基准，但两者都未在评论中直接给出结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/frankchu/324x-zstd-decode-speed-at-the-same-ratio-misa77-26k1">3.24x zstd decode speed at the same ratio: misa77</a></li>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://www.promptzone.com/meera_mensah/misa77-a-new-compression-tool-promising-3x-faster-decompression-than-zstd-4la8">misa77: A New Compression Tool Promising 3x Faster ...</a></li>

</ul>
</details>

**标签**: `#data compression`, `#zstd`, `#software performance`, `#benchmarking`, `#open source`

---

<a id="item-tech-news-9"></a>
### [Anthropic 经 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 于 12 月 2 日宣布，获批地区的企业可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施。企业通过 Amazon Bedrock 调用 Claude；公告未给出具体地区名单、价格或性能数据。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是部署在客户自有数据中心内的专用、全托管 AI 基础设施，客户通过其中的 Amazon Bedrock 调用模型。此前 Claude 只能经由 AWS 云端区域访问；据 AI Magazine 报道，此次是 Claude 模型推理首次能够直接跑在客户自己的数据中心里。

**「影响」** 对受监管或隐私敏感的企业而言，这提供了把模型输入和输出留在自有设施内的选项；采用条件包括位于获批地区、自备机房与电力冷却设施，并通过 Amazon Bedrock 使用 Claude。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://aimagazine.com/news/anthropic-aws-running-claude-on-aws-ai-factories">Anthropic &amp; AWS: Running Claude on AWS AI Factories</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises AI`, `#data sovereignty`

---

<a id="item-tech-news-10"></a>
### [国内首起 AI 涉黄获刑案二审：罪名改为制作、传播淫秽物品牟利，刑期不变](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判，两名被告人被认定犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。涉案应用 Alien Chat（AC）是一款 AI 伴侣聊天应用，因大量用户与 AI 智能体进行色情对话，其主要开发和运营者被追究刑事责任。2025 年 9 月一审以“制作淫秽物品牟利罪”判处相同刑期，二审将罪名改为“制作、传播淫秽物品牟利罪”，刑期未变。上述“国内首起”的定性来自报道方（新京报）的表述。

telegram · zaihuapd · 12月3日 10:33

**「背景」** Alien Chat 是一款 AI 伴侣聊天应用，用户可与 AI 智能体进行角色扮演式对话；本案因大量用户与智能体产生色情聊天内容而追究开发者刑责。2025 年 9 月的一审以“制作淫秽物品牟利罪”判处两名开发者四年和一年半，二审在刑期不变的情况下将罪名改为“制作、传播淫秽物品牟利罪”。

**「对开发者的影响」** 此案为 AI 伴侣、角色扮演类应用的开发者划出了具体的刑事风险边界：用户与 AI 智能体产生色情内容，责任可能落到服务提供方头上；二审在“制作”之外增加了“传播”，意味着让此类内容在应用中生成并触达用户这一环节本身也被纳入定罪评价。同类产品的运营方需据此评估内容审核与拦截策略，而不能仅以“内容由用户触发”作为免责依据。

**标签**: `#AI regulation`, `#China`, `#legal precedent`, `#AI companion apps`, `#content moderation`

---

<a id="item-tech-news-11"></a>
### [工信部拟禁机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部就一项拟议的人形机器人强制性伦理国家标准公开征求意见，拟禁止机器人诱导用户产生情感依赖，并限制情感陪伴功能。草案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责。具体条款要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式。生物识别数据须加密存储，机器人报废时须不可逆清除全部数据；该方案尚处公众咨询阶段，并未最终生效。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 人形机器人此前已在中国进入公开展示和开发者生态阶段：2024 年 6 月举行的人形机器人开发者大会及相关报道展示了能模仿张嘴眨眼表情、行走跳跃的样机。此次工信部把伦理要求写入强制性国标草案，意味着监管开始覆盖表情交互、情感陪伴等软件与交互层面，而不仅是机械运动能力；该草案仍在公开征求意见，尚未生效。

**「对厂商的实际影响」** 若该标准最终以强制性国标形式落地，在华销售的人形机器人厂商需把“持续自证是机器人”“一键关闭情感模式”“亲密接触需事先明确确认”做成产品默认能力，并在报废环节实现生物识别数据的不可逆清除；不合规将直接构成市场准入障碍。据 BBC 报道，征求意见稿的适用范围并不限于情感陪伴类产品，也覆盖日常服务型人机互动，这意味着养老陪护、医疗辅助、看护儿童等场景的开发者同样要按同一套伦理与数据规则改造产品。由于目前仍处公开征求意见阶段，具体要求与生效时间尚未确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pudong.gov.cn/019010001/20240709/782737.html">pudong.gov.cn/019010001/20240709/782737.html</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions">China proposes ‘ emotions kill switch’ for robot ... | The Guardian</a></li>
<li><a href="https://www.bbc.com/news/articles/ckpdwyxg0nn7o">China seeks to regulate relationships between humans and robots</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI regulation`, `#China`, `#data privacy`, `#technology standards`

---

<a id="item-tech-news-12"></a>
### [深度求索发布模型权重开源风险分级政策摘要](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布了一份 AI 系统性风险管理政策摘要，将模型权重开源与网页、API 服务分别评估，并在四个风险领域按 L1 至 L3 分档。摘要规定，所有拟开源模型都须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型，还须通过红线分析确认剩余风险与红线之间留有充分的安全裕度，并记录依据。目前公开的只是政策摘要，未给出各领域的具体阈值或完整技术细节。

telegram · zaihuapd · 12月3日 14:18

**「背景：为何在权重发布前做风险评估」** 模型权重一旦公开即可被下载和本地部署，发布方通常难以撤回或追加服务端限制，因此治理框架一般要求在发布前而非发布后完成风险评估。深度求索这份摘要的做法是把“权重开源”与“网页、API 在线服务”拆成两条评估路径，并在四个风险领域内分别按 L1 至 L3 分档，其中权重路径要求先关闭服务层防护再评测，以衡量模型本身而非外层过滤后的能力。

**「影响」** 计划开源权重的团队需要把伦理委员会审批（L2 及以上）以及红线分析和安全裕度记录（L3）纳入发布流程，并在关闭服务层防护的配置下完成评测；带防护的在线服务结果不能直接作为权重开源评估依据。

**标签**: `#AI governance`, `#model weights`, `#open source AI`, `#risk management`, `#DeepSeek`

---