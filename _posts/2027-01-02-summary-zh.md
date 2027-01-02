---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> 从 24 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [西蒙·威利森年度回顾：2026 年属“循环中的工具”](#item-tech-news-1) ⭐️ 8.0/10
2. [微软公开 TRELLIS.3 3D 生成模型，权重尚未提供](#item-tech-news-2) ⭐️ 7.0/10
3. [OoOpsie：乱序 CPU 流水线交互式模拟器](#item-tech-news-3) ⭐️ 7.0/10
4. [18 KiB C 语言非 AI 语音活动检测器](#item-tech-news-4) ⭐️ 7.0/10
5. [AI 软件供给激增，瓶颈或在需求端](#item-tech-news-5) ⭐️ 7.0/10
6. [特斯拉首次演示第三代 Optimus：自主踢球与抬沙发](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 8.0/10
2. [比亚迪汽车 2026 年销超 460 万辆创新高，海外破 180 万辆同比增长 76.5%](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [西蒙·威利森年度回顾：2026 年属“循环中的工具”](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐️ 8.0/10

Simon Willison 的年度回顾将 2026 年 LLM 的主线概括为“循环中的工具”（tools in a loop）式代理，并称编码代理已进入日常软件工程实践；这是一篇评论性年度综述，而非独立验证。他按能力把前沿模型分成三类：2025 年 11 月的 GPT-5.1 与 Claude Opus 4.5 属“agent-class”，2026 年 6 月的 Claude Fable（及 Mythos）5 以及 Claude Opus 5.5、GPT-6 Astra 属“goal-class”，Gemini 4 Neon（11 月 18 日）、GPT-6.3 Astra（12 月 11 日）与 Claude Opus 5.6（12 月 21 日）则被他称为“imagination-class”，即“只要你能想象出软件且它可被构建，它们就能为你构建”。文章还列举了软件工程被重塑（“95% 代码由 AI 编写”不再令人惊讶）、代理漏洞与失控代理、数学和密码学突破等趋势，但诸如“解决黎曼假设”或“可能已秘密破坏现代密码学”的说法仅为作者在文中的表述，未提供独立核实。他同时指出 SpaceX 的 Grok 5 于 12 月 31 日公布但尚未全面可用，且这些模型的分档仍取决于厂商自报基准能否成立。

rss · Simon Willison · 1月1日 23:58

**「背景」** Simon Willison 每年都会撰写一篇 LLM 年度回顾，这篇 2026 年总结是其第四次。2024 年，他曾抱怨“agent”一词缺乏统一说法；到 2025 年，他则指出“agent 就是以达成目标为目的、循环调用工具的系统”已成为一个可信的界定。本篇回顾正是基于这一风靡全年的实践，评估该模式进一步延伸后产生的影响。

**「影响」** 随着代理式编程让“95% 的代码由 AI 编写”不再稀奇，软件团队面临的主要瓶颈从编写代码转向验证代码：Willison 指出，在循环中运行的工具已经“让世界涌现出大量新的软件漏洞”，并把相关章节命名为“漏洞末日”。因此，工程团队需要针对智能体的产出建立代码审查与安全扫描流程；同时，Can’t self-host? 的开源权重模型据其评估仍落后前沿模型 3–6 个月，自托管方案的选择要以这一时滞为前提。

**标签**: `#LLMs`, `#AI agents`, `#software engineering`, `#AI industry`, `#year-in-review`

---

<a id="item-tech-news-2"></a>
### [微软公开 TRELLIS.3 3D 生成模型，权重尚未提供](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软公开了 3D 生成模型 TRELLIS.3，相关讨论集中在它能否融入实际三维资产制作流程。评论指出，目前尚未提供模型权重，因此外部用户还不能下载或本地运行该版本。多位开发者表示，现有 3D 生成模型在高模和拓扑等问题上仍需后处理，只有配合完整工作流才能得到可用于游戏等场景的资产。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「前代 TRELLIS 的技术基础」** 微软此前的 TRELLIS 项目以统一的 Structured 3D Latents 和 Rectified Flow Transformers 构建原生 3D 生成模型，用于生成高质量 3D 资产，并支持灵活的格式选择与局部编辑，其官方项目页和 GitHub 仓库提供了论文与演示（tool-2-1、tool-2-2）。TRELLIS.3 是这一系列的新一代版本。

**「对开发者的影响」** 由于权重尚未发布，开发团队目前无法在本机部署、微调或将 TRELLIS.3 接入既有资产管线，只能先依据演示效果做评估；已在用 TRELLIS 2 的游戏开发者反馈，其可用性依赖“生成后逐动画处理与骨骼映射”这类自建流程。另有从业者提醒，这类 3D 生成模型直接输出的模型往往面数偏高或细节有偏差，需要重拓扑等后处理才能达到游戏可用标准。

**「社区讨论」** 有评论者称自己已大量使用前代 TRELLIS 2，通过“图像生成模型、渲染多段动画视频、再按视频做骨骼映射”的流程为游戏制作可动画皮肤，但强调这套流程步骤较多。另有开发者认为，这类模型从远处看效果不错，若没有良好工作流，输出往往会偏离要求或面数过高，难以直接成为游戏可用资产；也有人分享了用 AI 生成模型并 3D 打印节日摆件的实际使用体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS: Structured 3D Latents for Scalable and Versatile 3D ...</a></li>
<li><a href="https://github.com/microsoft/TRELLIS">GitHub - microsoft/TRELLIS: Official repo for paper ...</a></li>

</ul>
</details>

**标签**: `#3D generative models`, `#generative AI`, `#Microsoft research`, `#game development`, `#digital content creation`

---

<a id="item-tech-news-3"></a>
### [OoOpsie：乱序 CPU 流水线交互式模拟器](https://ooopsie.dev/) ⭐️ 7.0/10

Matt Godbolt 推出 OoOpsie，这是一个可交互地可视化和模拟乱序执行 CPU 流水线的站点，提供多种 CPU 类型供使用者实验，以便观察指令在不同微架构上的执行过程。站点明确说明其开发获得了大量 AI 协助，相关细节见 Godbolt 的介绍文章。该工具定位于教学与探索，并未宣称提供新的性能测量或硬件验证方法。

hackernews · mattgodbolt · 1月1日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51146566)

**「背景：乱序执行与模型分析」** 乱序执行（out-of-order execution）是指处理器在不违反数据依赖的前提下，改变程序原有的指令顺序来发射和执行，以掩盖延迟并提高执行资源利用率；要解释某款具体 CPU 的行为，需要对应微架构的流水线模型。LLVM 的 llvm-mca 就是这类分析工具之一，它利用 LLVM 中现成的调度模型，静态估算机器码在特定 CPU 上的吞吐量和处理器资源占用。

**「影响」** 对学习乱序执行的人来说，OoOpsie 提供了一个可直接切换多种 CPU 类型、观察指令在流水线中流动的交互式环境，可用于课堂演示和动手实验。

**「社区讨论」** 评论者将 OoOpsie 与 LLVM 的命令行工具 llvm-mca 相比较，指出后者也能输出类似的流水线时间线信息；也有人称 OoOpsie 会是方便的教学工具，但同时认为其界面在手机屏幕上信息过于密集，并建议移除 3D 界面，理由是 3D 对可视化没有明显帮助，反而会让画面模糊、变慢。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prereleases.llvm.org/7.0.0/rc1/docs/CommandGuide/llvm-mca.html">llvm - mca - LLVM Machine Code Analyzer — LLVM 7 documentation</a></li>

</ul>
</details>

**标签**: `#cpu-microarchitecture`, `#out-of-order-execution`, `#simulation`, `#developer-tools`, `#education`

---

<a id="item-tech-news-4"></a>
### [18 KiB C 语言非 AI 语音活动检测器](https://arxiv.org/abs/2612.49265) ⭐️ 7.0/10

一篇 arXiv 论文介绍了一个仅 18 KiB 的 C 语言语音活动检测（VAD）实现，它不依赖 AI 或神经网络，而是通过迭代式启发学习流程打磨显式 DSP 代码。该实现面向嵌入式和 DSP 场景，社区评论给出的开源仓库为 cnbeining/code-vad。它判断音频中是否存在语音活动，并不执行语音转文本。

hackernews · freelaptops · 1月1日 20:54 · [社区讨论](https://news.ycombinator.com/item?id=51152038)

**「背景」** 语音活动检测（VAD）负责在持续音频流中判断某个片段是否含有人声，位于电话通信、实时语音识别与对话轮次切换流水线的前端，通常要在边缘设备和服务器 CPU 上以较小的内存与延迟预算长期运行（tool-1-1）。这类任务传统上依靠手工设计的 DSP 特征完成，而近年常见的实现转向神经网络模型（例如 Silero VAD），代价是需要一并携带推理运行时（tool-1-2）。

**「影响」** 对资源受限设备而言，这提供了一个无需神经网络运行时和模型文件的 VAD 选项，但开发者在采用前应在目标硬件上实测，并留意编译选项和实际性能差异。

**「社区讨论」** dangoodmanUT 报告其基准测试中 Silero VAD 更快，并给出 180 ms 对 150 ms 的耗时，且该 C 代码需要编译调优才能获得约 60% 的提速；这表明该实现并非无条件的速度领先。另有评论者提醒，它做的是语音活动检测而非语音转写，并指出此类“语音检测”在实践中常被理解为判断是否存在非背景噪声。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2612.49265">code-vad: Explainable Pure-Code Streaming Voice Activity ...</a></li>
<li><a href="https://explainx.ai/blog/code-vad-streaming-voice-activity-detection-18-kib-c99-january-2027">code-vad: 18 KiB C VAD vs Silero — No AI Runtime (2027 ...</a></li>

</ul>
</details>

**标签**: `#voice activity detection`, `#DSP`, `#embedded systems`, `#C`, `#open source`

---

<a id="item-tech-news-5"></a>
### [AI 软件供给激增，瓶颈或在需求端](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/) ⭐️ 7.0/10

这篇评论文章提出，AI 让软件生产更充裕之后，真正的瓶颈可能不是供给，而是需求；文章以应用商店和商业软件为例展开论证。其核心观点是，代码产出增加并不自动等于有价值的问题被解决，因此所谓“软件过剩”更多暴露的是需求有限。文章属于观点性分析，并未提供独立研究或可验证数据。

hackernews · lokicik · 1月1日 15:43 · [社区讨论](https://news.ycombinator.com/item?id=51147917)

**「背景」** 长期以来，软件开发的昂贵、缓慢和不确定被视为供给侧瓶颈；主流假设是，只要提高软件生产速度并降低成本，未满足的需求就会吸收新增产能。

**「对开发者的影响」** 对应用开发者而言，这意味着生成速度可能不再是稀缺优势，分发、场景匹配和付费意愿验证会更决定成败；评论中也有人指出，B2B 客户可以用节省成本衡量价值，而消费类应用还要面对手机存储和用户注意力等现实限制。

**「讨论中的分歧」** 有评论者认为，软件一直是在解决问题而非生产代码，应用商店里大量同质应用并不能证明需求不足；simonw 则提到，同事曾因手机存储已满而不愿安装新消费类应用的测试版。另有评论认为，B2B 软件因可量化的效率回报而拥有更持续的需求，而 B2C 更接近零和，并主张开发者应做出真正有特色或针对具体场景定制的应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/">What If The Bottleneck Is Software Demand , Not Supply ?</a></li>

</ul>
</details>

**标签**: `#AI`, `#software industry`, `#market analysis`, `#consumer apps`, `#B2B software`

---

<a id="item-tech-news-6"></a>
### [特斯拉首次演示第三代 Optimus：自主踢球与抬沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉于 12 月 31 日发布视频，首次公开第三代 Optimus 的运行画面，演示其与人对踢足球以及配合抬起三人座沙发。特斯拉称，这些动作全部由机器人依靠机载摄像头和本地 AI 算力自主完成，没有人工远程操控；但该说法目前仅来自这支演示视频，尚无独立验证或详细技术披露。马斯克预计 2027 年底开始向外部企业客户交付，加州弗里蒙特工厂已于 2026 年 10 月启动早期生产，但该版本尚未开放销售，售价也未公布。

telegram · zaihuapd · 1月1日 05:58

**「背景」** Optimus 是特斯拉的人形机器人项目，本次公开的是其第三代版本；据特斯拉披露，加州弗里蒙特工厂已于 2026 年 10 月启动该版本的早期生产，但目前尚未开放销售，也未公布售价，马斯克预计 2027 年底开始向外部企业客户交付。人形机器人演示中是否依赖人工远程操控，一直是外界判断其自主能力的关键分歧点，这也是特斯拉此次强调动作由机载摄像头与本地 AI 算力完成的原因。

**「影响」** 对计划评估人形机器人的企业客户而言，第三代 Optimus 仍处于弗里蒙特工厂早期生产阶段，未开放销售也未公布售价，外部交付预计要到 2027 年底，短期内无法据此制定采购或部署时间表。其“仅靠机载摄像头与本地 AI、无遥操作”的能力目前只有特斯拉单方演示支撑，采购方在独立测试前应将其视为厂商声明而非已证实指标。

**标签**: `#Optimus`, `#人形机器人`, `#具身智能`, `#Tesla`, `#机器人演示`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 8.0/10

据英国《金融时报》报道，OpenAI 第三季度的运营亏损为 135 亿美元，亏损额包含股权激励支出，并超过 Anthropic 自 2021 年成立以来的累计运营亏损；该公司仍计划于 2027 年上半年上市。报道称，同期 Anthropic 的运营亏损为 5.67 亿美元、收入近 170 亿美元，而 OpenAI 同期的收入约为 100 亿美元。这些数据来自媒体报道，OpenAI 尚未上市，相关数据也未经审计文件确认。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 尚未上市，在 2026 年 6 月秘密提交了 IPO 文件，所以这些季度数字只能来自媒体报道，未经审计报表确认。作为对比，竞争对手 Anthropic 已在 2026 年 11 月完成 IPO；公开报道称，Anthropic 在上市时收入领先，亏损也更少。

**「影响」** 如果 OpenAI 按计划上市，这类高额季度亏损将不再只由私募股东承担，公开市场投资者也会参与承担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.coindesk.com/markets/2026/12/01/openai-struggles-to-close-usd20-billion-round-after-cutting-valuation">OpenAI cuts funding target and delays IPO after Anthropic’s debut</a></li>
<li><a href="https://www.wsj.com/tech/ai/anthropic-vs-openai-the-financial-metrics-behind-the-ai-battle-4f5b90c0">Anthropic vs. OpenAI: The Financial Metrics Behind the AI ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#operating loss`, `#IPO`, `#AI industry`, `#financial results`

---

<a id="item-finance-news-2"></a>
### [比亚迪汽车 2026 年销超 460 万辆创新高，海外破 180 万辆同比增长 76.5%](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

BYD reported record 2026 sales of 4,605,774 vehicles, up only 0.073% year on year, while overseas sales jumped 76.5% to 1,852,552 units, exceeding its raised 1.8 million target.

telegram · zaihuapd · 1月1日 11:44

**标签**: `#BYD`, `#electric vehicles`, `#China auto market`, `#vehicle exports`, `#company sales data`

---