---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 38 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：多硬件支持与 KV 缓存优化](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌称 Debian anacron 包存在可获取 root 权限的后门](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布：Rust 重写的去中心化 P2P 网络](#item-tech-news-3) ⭐️ 7.0/10
4. [《The Grug Brained Developer》重登 Hacker News，社区讨论复杂性](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：多硬件支持与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，发布说明称该版本包含 1,055 个提交、来自 427 名贡献者（含 107 名新贡献者），重点扩大 NVIDIA、AMD ROCm 和 Intel XPU 的模型、多模态与推理优化支持。新增模型包括跨 CUDA、ROCm 和 XPU 的 Qwen4 MoE（含 NVFP4、SlimQuant W8A8 与 DGX Spark 预设）、Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex，以及在 CPU 上运行的 Nemotron 3 Nano Omni。注意力与 KV 缓存方面新增 Hopper SM90 上经 FlashAttention 4 的原生 FP8-KV 注意力、全注意力 NVFP4 KV 缓存与滑动窗口层 FP8 的组合、CAKE 后端，以及 Intel XPU 的 XPU\_ATTN 和可扩展 KV 缓存；Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 等接口。发布说明还列出多项项目自测结果，如 GLM-5.3-Flash 在 Hopper 上采用完整专用解码路径使端到端吞吐提升 11.8%–12.0%，Humming WNA16 线性层带来 1.1–3.4 倍端到端吞吐提升。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源的大语言模型推理与服务框架，主要通过预构建的 Python wheel、Docker 镜像和源码包分发。其版本更新通常同时涉及新模型与多模态支持、注意力与 KV cache 优化、不同硬件后端适配以及 API 前端变更。

**「影响」** 升级部署时需匹配发布产物和接口变化：默认 PyPI 轮子面向 CUDA 13.2，ROCm 10.1 与 XPU 分别使用专用索引，且 Python wheel 采用 \`cp311-abi3\` 标签；同时发布说明称 \`oss-harmony\` 被原生 Harmony 渲染器与统一解析器取代，旧 \`gptq\_gemm\`/\`ExllamaLinearKernel\` 也由 Humming WNA16 线性层替换，依赖这些旧路径的部署应先验证迁移。

**标签**: `#vLLM`, `#LLM inference`, `#release notes`, `#KV cache`, `#speculative decoding`

---

<a id="item-tech-news-2"></a>
### [谷歌称 Debian anacron 包存在可获取 root 权限的后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队声称，在对 Debian 软件包进行审计时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可用其以 root 权限运行一段 4 KB 的载荷。该团队称后门自 2025 年 12 月起存在，并藏在一项错误修复代码中；载荷内容尚不清楚，推测用于加载更多代码。团队表示已在本地验证该后门可用，并于 12 月 23 日通报 Debian，但这一发现目前仍主要来自谷歌单方面的说明。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Debian 等发行版中的定时任务工具，用于补跑系统关机期间错过的周期性作业，并且通常以 root 身份运行。由于它以高权限执行计划任务，软件包一旦被篡改，攻击者便可能借助其调度流程获得完整的 root 权限；据 BleepingComputer 报道，此次问题还波及使用 Debian 软件包的 Ubuntu 和 Kali Linux。

**「影响与处置」** Ubuntu 已在 12 月 25 日的公告中针对 CVE-2026-159651 将 26.10（Stonking）中的 anacron 修复至 2.3-50ubuntu1.1，运行受影响版本 2.3-46 至 2.3-53 的管理员应核对软件包版本并升级；材料未给出 Debian 的修复版本。该后门只允许与特定 SHA-256 哈希匹配的 4 KB 载荷以 root 运行，并非任意代码执行，但相关代码会将该任务从 anacron 日志中隐藏，可能影响常规日志审计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss- security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#Debian`, `#backdoor`, `#root-privilege`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写的去中心化 P2P 网络](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

据 Hacker News 讨论，长期运行的去中心化 P2P 项目 Freenet 已发布 1.0 版本；不过现有材料中没有官方发布说明或具体技术细节，本次 1.0 新增了哪些特性无法确认。评论者 @eps 指出，现在的 Freenet 并非 2000 年代初的原始项目：原项目已更名为 Hyphanet，Freenet 这一名称由后来的项目 Locutus 沿用，两者都与 Ian Clarke 有关，而新版是用 Rust 重写的。社区讨论主要集中在匿名性是否成立，以及安装、停用和卸载流程对系统的侵入程度上。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 如今的 Freenet 并非 1999 年启动的旧项目：2023 年，Freenet Project, Inc. 将 2019 年开始开发的新架构 Locutus 命名为 Freenet，原项目则更名为 Hyphanet。新版 Freenet 将“合约”作为核心抽象，合约是 WebAssembly 模块，用于定义应用状态及副本合并规则，使实时去中心化应用无需服务器或全局共识即可在节点间同步。

**「用户影响」** 有用户报告称，停止为对等节点提供服务并不简单：评论者 @nperez 表示，在执行 \`freenet service uninstall\` 并退出 Mac 应用后，节点仍在运行，最终发现还有 root 所有的符号链接需要手动删除，并据此认为当前版本对系统过于侵入。对于希望退出网络或清理本地部署的用户，这意味着需要检查并手动清除残留组件和提权安装的文件。

**「社区讨论」** 讨论中一个观点认为，如果 Freenet 不能提供强有力的匿名性，它相对其运行于其上的“真正”互联网就几乎没有独特卖点，并主张匿名性同时催生有害内容与言论自由，二者不可分割。另一位开发者 @spankalee 则认可其基于 WebAssembly 的平台思路，但抱怨 Wasm 宿主普遍各自定义 ABI（如 Shopify 的 NaN boxing、Extism、Cloudflare 绑定 JS 等），使工具链难以自动支持新平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://www.hyphanet.org/freenet-renamed-to-hyphanet.html">Freenet renamed to Hyphanet</a></li>
<li><a href="https://freenet.org/pdf/freenet-whitepaper.pdf">Freenet A Peer-to-Peer Platform for Real-Time Decentralized ...</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networks`, `#peer-to-peer`, `#privacy`, `#open source`

---

<a id="item-tech-news-4"></a>
### [《The Grug Brained Developer》重登 Hacker News，社区讨论复杂性](https://grugbrain.dev/) ⭐️ 7.0/10

2026 年 12 月 25 日，2022 年的文章《The Grug Brained Developer》在 Hacker News 上再次出现，获得 585 分和 192 条评论。文章没有提出新工具、版本或实测结果，而是给出一组保持软件简单的经验法则，包括“复杂性非常非常坏”、表达复杂度原则以及承认“grug 脑”的谦逊。讨论集中在这些法则是否足够：有评论者赞同用它们指导初级开发者，也有人指出复杂性同样可能来自抽象和架构不足。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是 2022 年发表的一篇编程随笔，以刻意粗陋的“穴居人英语”口吻，自称“脑子不大的开发者”，把多年写代码的经验浓缩成一组控制软件复杂度的直白准则。原文开篇即自述这是“不怎么聪明、但写了很长时间代码、虽然大多仍然困惑”的开发者的心得，正文中反复出现的核心警句包括“复杂（complexity）非常、非常糟糕”和表达式复杂度原则。它给出的是一套经验法则，并不涉及量化的技术结论或基准测试，因此多年来主要在社区中被反复转载和引用。

**「影响」** 对需要长期维护的团队，这些启发式可以转化为代码评审中的一条具体标准：在不追求毫秒级效率的代码里优先写显式、简单的实现，并假设五年后要由不熟悉上下文的人调试和维护。文章和讨论都没有提供量化的缺陷率或性能数据，因此它更适合作为团队约定，而不是可验证的工程结论。

**「社区讨论」** 评论者 sean\_the\_geek 表示自己长期遵循“复杂性非常非常坏”和表达复杂度两条原则，并要求初级开发者设想五年后由他人调试和维护代码。vnorilo 则提出不同看法，认为他见过的意大利面式代码库更多源于抽象与架构不足，以及太多简单的增量改动；vanyle 认为这篇文章适合作为初级程序员入职时的首要阅读材料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>

</ul>
</details>

**标签**: `#software complexity`, `#software engineering`, `#code maintainability`, `#programming culture`, `#Hacker News discussion`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常并于当天停用相关服务，目前尚未确认发生二次损害。相关服务争取在明年 1 月尽早恢复，上述人数可能随调查进展而变动。

telegram · zaihuapd · 12月25日 09:10

**「背景：Mynaportal 是什么」** Mynaportal 是日本数字厅运营的个人行政手续在线门户，用户需用个人编号卡（My Number 卡）认证后在该平台办理税务申报等官方手续，据媒体报道使用者达数百万。此次同时被停用的法人设立一站式服务与 Mynaportal 同属该厅运营的在线政务系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.japantimes.co.jp/news/2026/12/25/japan/society/mynumber-cyberattack-personal-info/">My Number data from 300 , 000 accounts possibly... - The Japan Times</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/25/japan-says-data-of-300-000-people-exposed-after-cyberattack">Japan says data of 300 , 000 people exposed after cyberattack | FMT</a></li>

</ul>
</details>

**标签**: `#security breach`, `#Japan`, `#digital government`, `#personal data privacy`, `#incident response`

---