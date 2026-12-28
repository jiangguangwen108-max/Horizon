---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 31 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 7.4 进展报告：逆向工程与 Apple Silicon 硬件支持](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 控制权集中化之辩：开放模型与访问限制](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU JSON 解析：算法与 pleasant 库](#item-tech-news-4) ⭐️ 7.0/10
5. [SHA-512 碰撞攻击推进至 38 轮，80 轮仍未破解](#item-tech-news-5) ⭐️ 7.0/10
6. [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 称其 AI 证明 BSD 猜想更强形式](#item-tech-news-7) ⭐️ 7.0/10
8. [特朗普拒签《2026 年出口管制现代化法案》但不否决](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 个月工业企业利润同比增长 14.8%，电子设备制造业利润翻倍](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告：逆向工程与 Apple Silicon 硬件支持](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进展报告，内容仍是该项目为在 Apple Silicon 设备上运行 Linux 所做的逆向工程与硬件支持工作。据评论区引述，报告对 Apple 触控板及 Taptic Engine 的工作原理做了相当深入的拆解，并设有“采样率（Sample rate）”等技术小节。多位评论者指出，Touch ID 目前仍未得到支持，且有人担心 M1 Pro 在未来支持列表中的位置。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一项通过逆向工程为 Apple Silicon Mac 提供 Linux 支持的社区项目，其进展报告会定期汇总内核补丁、设备树和硬件适配工作。本次 Linux 7.4 报告涵盖 M3 虚拟机、MSR 视频卸载、触控板修复，以及 M5 系列初始设备树等上游内核工作。

**「影响」** 对依赖 Touch ID 的用户来说，这一版本仍留有实际缺口：一位评论者表示他已习惯设置很长的笔记本密码，因此会等到 Touch ID 支持后再安装。另一位在 M1 Pro 上以 NixOS 使用 Asahi 的评论者表示更偏好该项目，但也希望 M1 Pro 不会从支持列表中被移出。

**「社区讨论」** 评论普遍称赞报告的技术深度，尤其是触控板原理和采样率部分，认为这些逆向工程工作所需的细致程度与知识令人印象深刻。另有评论者提出横向对比问题：其将 Asahi 描述为原创、以人工编写为主、对近三年内硬件的支持有限并存在许可争议，而其他“Linux on Arm Mac”项目据称以大量 AI 生成代码覆盖了更新的机型，但所提供的讨论中无人给出对比结论。

<details><summary>参考链接</summary>
<ul>
<li>Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video offload, and trackpad fixes | LavX News</li>
<li>Asahi Linux Progress Linux 7.4 (asahilinux.org) | Tech Bytes</li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Linux on Apple Silicon`, `#reverse engineering`, `#hardware support`, `#open source`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E，八层 32GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产八层 32GB 版本，该版本由 8 颗 32Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16Gbps，能效较上一代 HBM4 提升逾 20%。SK 海力士已于 6 月开始为 12 层 48GB 版本送样；彭博报道指出，此举正值该公司与三星电子之间的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM 是将多颗 DRAM 裸片垂直堆叠，并通过基底芯片和先进封装连接到 AI 加速器的高带宽内存，HBM4E 是 HBM4 的下一代产品。SK 海力士今年 6 月已开始为 12 层 48 GB 的 HBM4E 送样，此次则率先把八层 32 GB 版本投入量产。

**「供应影响」** 对依赖 HBM 的 AI 加速器厂商而言，提前量产意味着八层 32GB 规格可更早进入供应，但容量更高的 12 层 48GB 版本仍处于送样阶段，尚未宣布量产。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory/DRAM`, `#semiconductor packaging`, `#AI hardware`

---

<a id="item-tech-news-3"></a>
### [AI 控制权集中化之辩：开放模型与访问限制](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange 撰写评论文章，警告对先进 AI 的控制可能集中在少数公司手中，并因此限制公众获取和开展研究。文章将开放模型、技术监管、权力集中与平台独立性列为讨论重点，属于观点性论述，而非技术成果或独立研究。由于现有材料未包含原文正文，具体论据、时间线和政策主张无法核实。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 争论的核心前提是：先进 AI 能力若依赖少数供应商，外部研究者和普通用户能否使用这些能力，就取决于供应商的准入规则和服务条款。该讨论进一步区分了两种应对思路：争取与头部公司平等竞争，还是优先保持可迁移、可替代的独立性。

**「影响」** 对依赖单一模型供应商的研究者和开发者而言，这一讨论指向一个实际动作：在数据、提示词、工作流和接口层面预先保留迁移能力，以便在访问规则收紧时切换到其他模型。评论者认为这种“准备切换”比试图与头部 AI 实验室正面竞争更可行。

**「社区讨论」** 评论区有读者以陶哲轩向开放模型提问的截图表达担忧，认为未来不在少数美国公司特定部门任职的人可能失去开展研究的机会。另一位评论者则不同意把平等作为隐含目标，主张以“独立”为目标，通过随时切换模型来摆脱单一 AI 实验室规则的束缚；作者回应称原文删去了部分论证，并可能另写一篇展开。

**标签**: `#AI access`, `#open models`, `#tech regulation`, `#power concentration`, `#platform independence`

---

<a id="item-tech-news-4"></a>
### [GPU JSON 解析：算法与 pleasant 库](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发布了一篇关于在 GPU 上解析 JSON 的算法文章，并介绍了他的开源库 pleasant。文章围绕如何用并行前缀和（prefix sum）配合状态机来解释解析过程，但没有给出与 simdjson 等 CPU 解析器的基准测试结果。作者在讨论中表示，他正用 graph.profile\(\) 分析 GPU 时间，并在本地尝试让该解析器在原始吞吐量和能效上超过 simdjson；这仍是进行中的优化目标，并非已公布的测量结果。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 在 GPU 上解析 JSON 并非全新方向：cuJSON 是一个面向 GPU 的高并行 JSON 解析器，它基于重新设计的解析算法，并挑战了“解析算法分支密集，因此不适合 GPU”的常见判断。当前这篇文章则转而讲解作者自己的 GPU JSON 解析方法。

**「社区讨论」** 有评论提醒，小文档上的开销可能抵消 GPU 带来的收益，只有把数据传输成本计入统计，并针对大文件或批处理进行测量，才能判断收益阈值；另有评论以提问方式指出，cuJSON 已在 ASPLOS 发表并开源，并质疑新工作是否重复发明。还有评论提到，StringZilla v6 候选版本已提供 SIMD CPU 以及 NVIDIA、AMD、Apple GPU 后端，可作为这一方向的现有实现参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parsing algorithms`, `#performance engineering`, `#open-source libraries`

---

<a id="item-tech-news-5"></a>
### [SHA-512 碰撞攻击推进至 38 轮，80 轮仍未破解](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新预印本报告了对精简轮数 SHA-512 的改进型碰撞攻击，可将攻击推进至 38 轮，并称同样方法适用于 38–39 轮的 SHA-256，且成本较此前明显下降。该结果针对的是减少轮数的版本，标准 SHA-512 的 80 轮并未被攻破，因此目前不构成对已部署完整算法的实际破解。由于来源是预印本且没有提供完整实验内容，相关轮数和成本应视为作者报告，尚待进一步验证。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 属于 NIST SHA-2 哈希家族，使用 64 位字（FIPS PUB 180-4），完整算法运行 80 轮。密码学界通常评估轮数缩减版本在碰撞攻击下的成本，以此估计算法的剩余安全裕度；因此，约化轮数的碰撞结果并不等同于攻破完整 SHA-512。

**「实际影响」** 对使用完整 80 轮 SHA-512 或 SHA-256 的系统而言，这一预印本结果不构成需要立即迁移或更换哈希算法的依据；其直接意义在于显示减少轮数版本的安全余量正受到更低价攻击的压缩，而非完整算法已经失守。

**「社区讨论」** 评论者普遍强调 38 轮仅覆盖 SHA-512 的 80 轮中的一部分，不足以说明完整算法面临实际风险；一位评论者还指出，从 37 轮到 38 轮，碰撞成本约为 2^52.39 至 2^53.58 次压缩且内存从 99 MiB 增至 7.06 GiB，但从 38 轮到 39 轮成本跃升至约 2^93.01 次压缩，显示继续扩展轮数存在陡峭门槛。另有评论者认为近年进展速度值得警惕，并据此主张采用更大的密钥和内部状态，同时将进展归因于 AI 的加速作用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#sha-512`, `#cryptanalysis`, `#collision-attacks`, `#security`

---

<a id="item-tech-news-6"></a>
### [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的数据显示，英伟达 AI 芯片目前占用全球 EUV（极紫外光刻）产能的 6%–9%，高于 2023 年的 1%。现有材料未说明这一估算的测算方法或对应的产能绝对规模，因此只能确认占比变化，不能据此判断实际供应是否吃紧。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是制造先进制程芯片所需的关键曝光工艺，其产能有限，因此 Nvidia AI 芯片占用的 EUV 产能比例可用于衡量 AI 硬件在先进半导体供应链中的分量。Epoch AI 的图表更新于 2026 年 12 月 22 日，其中列出的 2023 年估计区间为 0.6%–1.2%，低于当前的 6%–9%。

**「社区讨论」** 评论区对产能去向存在分歧：一位评论者声称约 50% 的 EUV 产能用于仅面向 AI 数据中心的 HBM，并担忧初创企业更难获得商品化硬件；另一名评论者则质疑除英伟达所用份额外其余 91% 的用途，认为先进制程主要只涉及 CPU、GPU 和比特币矿机。还有评论者指出 EUV 设备依赖单一荷兰厂商，并将其视为供应链脆弱点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#HBM`

---

<a id="item-tech-news-7"></a>
### [OpenAI 称其 AI 证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 声称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想，七大千禧年大奖难题之一）的更强形式，结果已发布在 GitHub 上。这距离该公司 12 月 19 日公布较弱形式的证明仅隔 6 天，而两份证明都仍需独立审查和验证。据该报道，该模型在过程中提出两个新数学理论，其中一个单独横跨 4 篇配套长文；伦敦数学教授 Abhishek Saha 认为，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是数论中连接椭圆曲线有理点群的秩与其 L 函数在 s=1 处零点阶数的核心猜想，属于七大千禧年大奖难题之一。此前，OpenAI 在 12 月 19 日已宣称证明了该猜想的较弱形式；据 IFAI 报道，相关论文由 Sam Altman 在 X 上分享，并附有 Lean 形式化。

**「影响与待办」** 在独立审查完成前，外界只能将这些结果视为未经证实的声明；数学界需要核查 GitHub 上的文稿及相关配套长文，才能判断证明是否成立。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ifai.io/en/news/openai-claims-ai-proves-bsd-conjecture">OpenAI says its AI proved the Millennium BSD conjecture · IFAI</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#OpenAI`, `#mathematical research`, `#verification`

---

<a id="item-tech-news-8"></a>
### [特朗普拒签《2026 年出口管制现代化法案》但不否决](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

根据转述的 AP 报道，特朗普拒绝签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系，并指其“仅仅是为了虚张声势”，但他表示不会行使否决权，因此该法案将按转述说法于 1 月 1 日自动生效。法案拟把对华 AI 芯片限制从行政规则升级为联邦法律，写入总处理性能、DRAM 带宽等门槛并禁止英伟达 Blackwell 级芯片出口，同时要求受控芯片配备位置验证等追踪机制，并对受关注国家通过境外云设施远程访问美制 AI 芯片实施许可管理。它还把管制延伸至 ASML、东京威力科创等盟友设备及已售设备的维护服务，要求盟友在 150 天内（最多延长 90 天）对齐规则，并对三星、SK 海力士在华存储工厂给予需年度申请的特定设备许可豁免。报道中的时间线并不一致：正文称 2027 年 1 月 1 日生效，法案名却为“2026 年”，具体生效日期和条文应以官方文本核实。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片出口限制主要依赖商务部的行政规章，行政部门保留较大的调整空间；据 ZeroHedge 报道，此次的《出口管制现代化法案》打包整合了“AI OVERWATCH”、“芯片安全”（Chip Security）和“MATCH”等多项法案的条款。同一报道称，特朗普在 NBC 采访中表示该法案“会带来很多麻烦”，但已排除行使否决权，因此法案将在 1 月 1 日生效；北京方面则表示将作出回应。

**「影响」** 若法案按转述内容生效，出口受控 AI 芯片的企业需建立芯片位置验证和流向追踪机制、逐笔申请许可，并审查境外云设施对受关注国家的远程访问；代工厂也不能再把原本服务美国客户的产能转用于对华出口，对华及澳门累计出货还受美国境内交付量 50% 的上限约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/shocks-and-chaos-beijing-vows-hit-back-trumps-chip-bill-here-are-4-ways-it-could-and-how-it">&quot;Shocks And Chaos&quot;: Beijing Vows To Hit Back At Trump &#x27;s Chip Bill...</a></li>
<li><a href="https://en.haberler.com/the-nvidia-boss-s-forbidden-love-scandal-became-2363774/">The Nvidia boss&#x27;s forbidden love scandal became law.</a></li>

</ul>
</details>

**标签**: `#semiconductor export controls`, `#AI chips`, `#Nvidia`, `#US-China tech policy`, `#supply chain`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 个月工业企业利润同比增长 14.8%，电子设备制造业利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，累计 7.45 万亿元人民币（约合 1.12 万亿美元）；其中电子设备制造商利润同比增长 103.1%。国家统计局称，人工智能相关设备的持续需求推动了这一增长。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局数据显示，今年 1 至 10 月规模以上工业企业利润同比增长 16.0%，快于前三季度；其中计算机、通信和其他电子设备制造业利润在前五个月已同比增长 103.9%，意味着该行业利润翻倍已延续数月之久。

**「影响」** 电子设备制造业利润增速远高于工业整体，因此本轮工业企业盈利改善并非各行业均衡分布，其中相当一部分来自电子制造产业链上的企业。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.nbd.com.cn/articles/2026-06-28/4439799.html">m.nbd.com.cn/articles/ 2026 -06-28/4439799.html</a></li>
<li><a href="http://ah.news.cn/20261129/92635a6e3ddf4ace8b1d7f2e182a7dc8/c.html">三个维度透视前10个 月 规上 工 业 利 润 走势-新华网</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#electronics manufacturing`, `#AI demand`, `#macroeconomic data`

---