---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 37 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量修复并初步回应经典密码学风险](#item-tech-news-1) ⭐️ 9.0/10
2. [Ansible Galaxy 注册表据报遭重大入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 移除 Claude Desktop 未披露的反欺诈测试](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请人大常委会初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [莫里斯蠕虫源代码在 38 年后被找回](#item-tech-news-6) ⭐️ 7.0/10
7. [检查 Claude Desktop 隐藏设备检查是否在本机运行](#item-tech-news-7) ⭐️ 7.0/10
8. [40C3 演讲：攻破 Starlink 用户终端](#item-tech-news-8) ⭐️ 7.0/10
9. [中国发现窃取 AI 编程工具凭据的 Windows 木马](#item-tech-news-9) ⭐️ 7.0/10
10. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-10) ⭐️ 7.0/10
11. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI：iPhone 上可用 Codex Cloud 构建并预览 iOS 应用](#item-tech-news-12) ⭐️ 7.0/10
13. [摩尔线程发布夸娥 3.0 十万卡集群，称支持 10 万亿参数训练](#item-tech-news-13) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量修复并初步回应经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已发布，项目发布说明称该版本包含数量空前的错误修复，其中部分具有安全影响，并构成项目对经典密码学不确定性、尤其是有限域和 256 位素数域椭圆曲线密码学的初步回应。说明还称，在 10.6 到 10.7 之间的 2.5 个月里提交的变更数量超过了整个 2025 年。现有材料未列出各项修复的具体影响或升级条件，因此可以确认的是修复规模与密码学方向，而非逐项漏洞细节。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 的密钥交换与认证长期依赖有限域密码和 256 位素数域椭圆曲线等经典公钥算法；随着这些算法的长期安全性出现不确定性，项目需要评估并引入新的密码算法，同时处理实现中的安全欠账。LWN 对 10.7 的概述也指出，该版本在大量修复之外加入了新的密码算法，并整体收紧了安全设置。

**「影响与升级关注点」** 对运维 SSH 服务的基础设施团队来说，10.7 应作为优先安全更新处理：发布说明称 2.5 个月内提交的改动总量超过整个 2025 年，且包含具有安全影响的修复。该版本同时是项目首次回应经典密码学（有限域与 256 位素数域椭圆曲线）不确定性，使用这些算法的部署在升级前应核对配置与互操作性。评论者提到的废弃该层压缩也与既有修复方向一致——外部报道称 2026 年 10 月 6 日发布的 OpenSSH 10.6 已通过关闭 zlib 中的 LZ77 步骤来缓解压缩侧信道风险。

**「社区讨论」** 有评论者表示欢迎 OpenSSH 在这一层放弃压缩，认为这符合关注点分离，并指出压缩此前已带来密码学风险；也有人给出 Ubuntu 24.04 的后量子 PPA 和当时为 10.6p2 的 openssh-pq 包作为部署选择。另有评论者追问，若回到 ECDSA，是否还需关注 nonce 复用、系统启动时随机数初始化以及为虚拟机配置 virtio-rng 等运维事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li>OpenSSH 10.6 Ships a Compression Side-Channel Fix as a Default: Why It Matters - DEV Community</li>
<li>SSH Compression Side Channel Explained: OpenSSH 10.6 Fix | SevyDevy</li>

</ul>
</details>

**标签**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release-notes`, `#ssh`

---

<a id="item-tech-news-2"></a>
### [Ansible Galaxy 注册表据报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 Lava Security 博客报道，Ansible 官方 Galaxy 注册表遭遇重大入侵，Hacker News 上的讨论聚焦由此引发的软件供应链风险。评论中引述的建议称，自 12 月 7 日攻击发生以来，直接或通过镜像、缓存下载过 Galaxy collections 的组织应核验其完整性。目前没有可用的原文正文，受影响 collections 的范围、入侵手法以及是否已有修复或官方公告均不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「事件背景」** Ansible Galaxy 是 Ansible 的官方内容仓库，用户和 CI/CD 流水线会从中下载 collections 与 roles。根据 Lava 的说法，攻击者利用零日漏洞于 2026 年 12 月 7 日入侵该仓库，直到 12 月 26 日才被发现，并取得了管理员凭据；因此，12 月 7 日之后下载的内容都需要纳入排查范围。

**「影响与应对」** 凡在 2026 年 12 月 7 日攻击发生后直接从 Ansible Galaxy 或经镜像、缓存下载过集合的组织，都需要盘点已安装集合的版本、路径、来源和安装日期，并校验其完整性。Ansible 文档说明，\`ansible-galaxy collection verify\` 通过将本地集合与已配置 Galaxy 服务器上的内容比对来验证；但 Galaxy 目前处于离线状态，依赖官方服务器取回校验数据的流程可能受限，团队应准备基于本地可信副本或校验值的替代检查方式。

**「社区讨论」** 有评论认为包管理器仓库当前处于最高风险，并主张减少暴露面、将自托管服务置于 VPN 之后；这类判断属于个人观点，而非已证实结论。另有用户因原讨论中的核查代码片段丢失，在 Ansible 论坛交叉发布了查看已安装 collections 和 roles 的版本、路径、来源与安装日期的方法。

<details><summary>参考链接</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_verifying.html">Verifying collections — Ansible Community Documentation</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#Ansible`, `#open-source`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据 LWN 邮件列表消息，Linux man-pages 项目因缺乏资金支持已不再维护。该项目负责维护大量 Linux 手册页，这些页面被开发者和系统管理员用于查阅系统接口与行为。现有信息没有说明是否会有新的维护者或恢复维护的条件，因此用户需要自行确认手册内容是否仍与当前使用的系统版本一致。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「项目背景」** Linux man-pages 项目提供系统调用、C 库函数和内核接口等手册页，是 \`man 2\`、\`man 3\` 等命令所查文档的重要上游来源。检索到的报道显示，该项目由 Alejandro Colomar 维护，他因资金短缺和企业赞助减少而无限期暂停这项工作。

**「影响」** 依赖 man-pages 查阅系统调用和 C 库接口的开发者与发行版将失去上游同步文档，需要自行提交补丁或寻找替代来源；若继续使用旧版页面，应核对文档与当前内核及 glibc 的差异。

**「社区讨论」** 评论区对 AI 能否替代技术文档写作意见不一：有评论者称文档岗位已因 AI 大量缩减，也有人分享用大模型生成文档时结果良莠不齐、仍需大量人工指导的经历。另有评论者回忆 Michael Kerrisk 在 2004 至 2021 年间维护该项目，并对交接后最终停止维护表示惋惜。

<details><summary>参考链接</summary>
<ul>
<li>Linux man-pages maintenance suspended indefinitely over funding shortfall — TechNewsReel</li>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#funding`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [Anthropic 移除 Claude Desktop 未披露的反欺诈测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 的支持页面宣布，正在从 Claude Desktop 中移除一项此前未披露的反欺诈测试，并删除该测试收集的数据。页面称，该测试在 12 月 15 日至 27 日期间运行，覆盖使用 Claude Desktop 的不到 10% 的 Free、Pro、Max 和 Ultra 账户，并承认实际收集范围超出了原定范围。公告没有说明具体哪些账户被纳入测试，也没有提供逐账户确认方式，社区讨论主要集中在未告知用户、事后删除以及“不到 10%”仍涉及大量账户等问题。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「事件背景」** 这一争议源于 Anthropic 在 Claude Desktop 中运行的一项设备检测式反欺诈测试。据 Anthropic 支持页面及报道，测试于 2026 年 12 月 15 日至 27 日进行，覆盖不到 10% 的 Free、Pro、Max 和 Ultra 个人账户，未涉及 Team 与 Enterprise 账户；随后应用更新移除了相关代码，Anthropic 并表示将删除测试期间收集的数据。

**「影响与应对」** 在 12 月 15 日至 27 日使用过 Claude Desktop 的用户无法从公告确认自己是否属于受测的“少于 10%”账号，因为 Anthropic 只给出总体比例，未提供逐账号查询；企业管理员因此需要把这段时间运行该客户端的终端按可能接受过设备检查处理，并评估是否启动内部安全审查或披露。外部报道显示，该隐藏模块可生成涵盖硬件标识、TPM/Secure Boot 状态和输入统计的 136 字段报告，这使上述自查对受监管或高安全环境尤为必要。

**「社区讨论」** 有评论者批评页面自问“我的账户是否被包含”却只给出总体比例，没有提供逐账户答案；也有人认为此次删除是在测试被发现后才发生、且缺乏道歉，并强调“不到 10%”仍是很大的范围。另有用户表示此事促使自己取消订阅并更多使用本地模型，同时后悔未在虚拟机中运行此类客户端。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>
<li><a href="https://www.binance.com/en/square/post/12-29-2026-anthropic-ends-claude-device-detection-test-says-it-covered-fewer-than-10-of-individual-users-403931443300379">Anthropic Ends Claude Device-Detection Test, Says ... - Binance</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ai-industry`, `#anthropic`, `#claude-desktop`, `#security`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部综合性人工智能法律。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，同时为各行业应用发展预留制度空间。草案要求统筹发展和安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制及动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果的行为明确法律责任。目前草案仅进入初审，公开的条款细节有限，尚未成为最终法律。

telegram · zaihuapd · 12月28日 08:18

**「立法背景」** 新华社报道称，人工智能法是中国人工智能领域的基础性、综合性立法，立足国内治理需求与全球治理能力建设，阐释自主创新、应用牵引、生态协同、开放共赢等取向。此次是该草案初次审议；按全国人大立法程序，草案通常还需经后续审议、必要时公开征求意见，表决通过后方可施行。

**「影响与关注点」** 草案把安全义务与法律责任直接挂钩，并确立分级分类治理与全生命周期风险防治框架，意味着后续企业使用、开发人工智能时，需要按风险等级而非常规统一标准来设计合规与风险管理；官方也将其定位为覆盖自主创新、应用牵引、生态协同的基础性、综合性立法。不过目前仅为初次审议，具体风险分级标准、安全义务清单与生效时间尚未公布，相关组织宜跟踪后续审议文本，暂不宜按草案推测具体合规成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://www3.xinhuanet.com/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html">人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://news.cctv.com/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#risk management`, `#policy`

---

<a id="item-tech-news-6"></a>
### [莫里斯蠕虫源代码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇博文记述了莫里斯蠕虫（Morris Worm）原始源代码在事件发生 38 年后被找回的过程。评论中引述的文章段落称，作者从 1988 年参与蠕虫分析的人员入手，联系了 30 多人，但罗伯特·莫里斯本人没有出现在联系名单中。该文被当作安全史与恶意软件史的资料保存案例，不过现有材料没有说明最终提供档案者是谁，也没有独立确认这些代码是否已公开可用。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年释放，是网络安全史上的标志性事件；在此次恢复之前，外界研究者从未见过其原始源代码，相关分析只能依赖不完整的报告或反编译重建。Stratosphere 实验室的 Sebastian Garcia 称，他是在与罗伯特·莫里斯审判材料一同保存的磁带副本中找到这些代码的。

**「对研究者的影响」** 对安全研究者和计算史研究者来说，可用的源码归档提供了一份可直接对照 1988 年 Morris 蠕虫传播与感染机制的一手材料；但评论对获取渠道和公开授权仍有疑问，引用时应将其视为待核验的历史版本，而非已获独立确认的权威原件。

**「社区讨论：来源与获取方式」** 有评论者追问作者为何没有联系罗伯特·莫里斯，以及是否曾向美国从事国家安全或情报工作的政府机构提交 FOIA 申请；还有人质疑档案持有者身份和作者为何称自己“无权”透露来源。另一位评论者给出了 Internet Archive 上名为 morris\_worm\_source\_code\_release 的条目，并提醒莫里斯后来与保罗·格雷厄姆共同创办了 Viaweb 和 Y Combinator。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Robert_Tappan_Morris">Robert Tappan Morris - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Morris Worm`, `#malware history`, `#source code recovery`, `#security research`, `#archival research`

---

<a id="item-tech-news-7"></a>
### [检查 Claude Desktop 隐藏设备检查是否在本机运行](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上的 Umber-Finch-check 工具可让用户查看 Claude Desktop 据称隐藏的设备检查是否曾在自己的电脑上运行。该工具面向关注隐私、遥测和披露问题的 Claude Desktop 用户，但现有公开信息主要来自工具页面和社区讨论，尚无详细技术分析说明其检测范围或机制。这一检查是否构成隐私违规，或与常规回传遥测有何实质区别，目前仍存争议。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 该检查组件被称为 Umber Finch。据 Tom&\#x27;s Hardware 报道，它被打包在 Claude Desktop 中，可生成包含 136 个字段的报告，涵盖硬件标识符、TPM 与 Secure Boot 状态、代理和端口数据，以及键盘和鼠标输入计数；Anthropic 随后禁用了该组件。据 The Next Web 报道，Anthropic 是在先关闭该检查后又将其移除。

**「可采取的隐私应对」** 对关注该问题的 Claude Desktop 用户而言，Anthropic 文档说明桌面应用默认会向 Anthropic 发送运行遥测（崩溃报告与产品分析），并称其中不含提示词或回复内容；文档还给出 \`disableNonessentialTelemetry\` 开关，设为 \`true\` 后产品分析数据不会离开设备。因此，在运行第三方检查脚本确认本机是否存在该设备检查之前，用户可以先用这个官方设置项限制非必要遥测的外发。

**「社区讨论」** 有评论者认为，若隐私政策从未提及这项检查，相关做法可能违法；也有人反问，这与普通应用的回传遥测或操作系统层面的数据收集有何不同。另有评论者主张，此类检查应直接说明操作步骤和受影响位置，而不是要求用户下载并自行审查脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device -inspection test...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/legal">Legal and compliance - Claude.ai Documentation</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI desktop apps`, `#telemetry`, `#open-source tools`

---

<a id="item-tech-news-8"></a>
### [40C3 演讲：攻破 Starlink 用户终端](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

40C3 的一场演讲介绍针对 Starlink 用户终端的逆向工程与安全攻破研究。该条目仅提供演讲录像链接，未包含漏洞类型、利用链或研究方法等细节；Hacker News 评论称 SpaceX 同日完成修复，但这一说法未获条目独立确认。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 该演讲源自维也纳工业大学（TU Wien）的 Georg Felber 与 Johannes Berndorfer 对 Starlink“Dishy”用户终端的研究。据 pwn.watch 与 heise 报道，他们演示了首个完整的远程利用链：研究结果于 2026 年 3 月报告给 SpaceX，SpaceX 当天修复了相关 TFTP 守护进程；同年 8 月，两人受邀前往 Redmond 向 Starlink 工程师做简报，并获得漏洞赏金和研究者硬件。2026 年 12 月 27 日，他们在汉堡 40C3 上公开讲述了这一过程。

**「对用户与安全研究者的实际影响」** 该漏洞允许攻击者仅通过本地网络连接、无需拆机即可取得 Starlink 终端的完全控制，因此处于同一局域网内的终端用户需要确认固件已更新到修复版本，而不能假设设备只存在物理接触风险。对安全研究者而言，这一案例也表明 Starlink 硬件漏洞的漏洞赏金上限为 10 万美元，且报告可换来当日修复。

**「社区讨论」** 有评论者转述称，SpaceX 当天完成修复、支付 10 万美元，并邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余技术栈；另一名评论者指出，视频约 34:30 处提到 SpaceX 在同一日历日修复了 TFTP 守护进程。这些均为社区评论中的说法，条目的演讲简介未提供细节或独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pwn.watch/i/starlink-dishy-sxtftpd-remote-takeover-dec-2026">Starlink &#x27;Dishy&#x27; user terminal remote full-chain · pwn.watch</a></li>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed ...</a></li>
<li><a href="https://kantan.news/news/spacex-awards-100000-prize-to-two-students-who-hacked-starlink-dish-via-software">SpaceX Awards $100,000 Prize to Two Students Who Hacked ...</a></li>
<li><a href="https://www.notebookcheck.net/Starlink-dish-hacked-by-two-students-over-a-network-cable.1490375.0.html">Starlink dish hacked by two students over a network cable</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#security research`, `#hardware hacking`, `#embedded systems`, `#vulnerability disclosure`

---

<a id="item-tech-news-9"></a>
### [中国发现窃取 AI 编程工具凭据的 Windows 木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日表示，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠和反调试等手段规避检测，可长期驻留后台，运行 7 款挖矿程序、挖掘 30 余个币种，并盗用 CPU 和 GPU 算力。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心是中国负责计算机病毒与网络安全事件监测和应急响应的机构，在境内发现新型恶意程序后会发布预警通报，多家媒体在同日转载了其针对该木马的预警。Claude Code、Cursor IDE 这类 AI 编程助手的登录凭据通常保存在本机配置文件、命令行环境以及浏览器会话中，开发者往往在一台 Windows 机器上同时登录多款此类工具，因此驻留型木马一旦进入开发终端，凭据外泄与算力被滥用的风险会比较集中。

**「潜在影响」** 对在 Windows 上使用 Claude Code、Cursor IDE 等工具并在本机保存登录凭据的开发者而言，相关凭据可能已经暴露；但报道未提供受影响版本、传播途径、感染指标或查杀处置建议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A088C200">国家计算机病毒应急处理中心发布木马病毒预警：利用本机算力恶意“挖矿...</a></li>

</ul>
</details>

**标签**: `#malware`, `#AI developer tools`, `#credential theft`, `#cryptomining`, `#Windows security`

---

<a id="item-tech-news-10"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树宣布已将 Dex5-S 灵巧手的转笔和视觉遥操作两项技能完全开源，代码分别放在两个 GitHub 仓库中，面向希望复用的机器人与具身智能开发者。宇树称这两项技能上手简单、效果不错；按演示画面，视觉遥操作可用摄像头捕捉手部骨架并实时映射到 22 自由度机器手，反馈延迟为 2 至 3 毫秒，还支持校准、暂停、录制和切换摄像头。所给材料仅转述 X 帖，未提供仓库链接、基准测试或硬件兼容性信息。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Dex5-S 是宇树 22 自由度的灵巧手；在 GitHub 上，相关能力以独立仓库发布，其中 \`unitree\_dex5s\_vision\_teleop\` 被描述为面向该手型的单目视觉遥操作项目。另据外部报道，转笔仓库使用强化学习训练 22 关节右手在指间转动 250 毫米长的笔，其训练建立在 Hybrid Robotics 实验室的 SuperMimic 方法之上。

**「对开发者的影响」** 开发者可获取转笔与视觉遥操作的实现代码作为参考或复用起点；但由于材料未说明兼容的 Dex5-S 版本、相机配置和依赖条件，实际采用前需先核实仓库要求，并在目标硬件上复现映射效果与延迟表现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics">Unitree Robotics · GitHub</a></li>
<li><a href="https://www.robotlar.org/en/news/unitree-dex5-s-insansi-robot-eli-kalem-cevirme">Unitree Dex 5 - S Humanoid Robot Hand Pen Spinning Code</a></li>

</ul>
</details>

**标签**: `#robotics`, `#dexterous manipulation`, `#teleoperation`, `#open source`, `#computer vision`

---

<a id="item-tech-news-11"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 1.2.0 至 1.2.31 存在一个严重漏洞：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者可无需登录创建永久管理员账户。该漏洞评分 9.8，尚无修复版本，以 GHSA-qpc4-4j9q-wc9g 跟踪，且概念验证代码已公开；目前没有确认的实际攻击，也没有 CVE 编号。研究人员在实验室中复现了该问题，并指出三种配置可以阻止攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是用 PHP 编写的开源网络与设备监控平台，常部署在 nginx 加 PHP-FPM 的组合之上。若 nginx 在把请求转交 PHP-FPM 前没有先确认所请求的 PHP 文件是否存在，PHP-FPM 对路径信息的解析行为可能使不存在的路径仍被当成已有脚本执行，这一配置条件正是此类免登录访问漏洞的前提；相关报道称该问题以 GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 跟踪。

**「影响与处置」** 运行受影响版本的管理员应检查 nginx 是否在将请求转交 PHP-FPM 前验证文件存在，并可通过限制访问、在 PHP location 中添加文件存在检查或设置 cgi.fix\_pathinfo=0 来缓解；随后还应审查 Cacti 账户及 SNMP 字符串，确认是否已有异常创建或泄露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#unauthenticated access`

---

<a id="item-tech-news-12"></a>
### [OpenAI：iPhone 上可用 Codex Cloud 构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日表示，用户现在可以在 iPhone 上通过 Codex Cloud 构建并实时预览 iOS 应用，无需配置 Xcode。用户可在桌面端或移动端描述应用，在对话旁查看预览并继续修改；演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增可在半空中点按的 Flip 按钮。该说法目前来自其社交平台帖子和厂商演示，未给出技术细节、具体可用条件或独立验证。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统上，构建、编译并运行 iOS 应用需要在 Mac 上安装和配置 Xcode，这也是移动端直接开发 iOS 应用的主要门槛。9to5Mac 的报道指出，Codex Cloud 的预览功能让用户无需先搭好 Xcode 就能在 iPhone 或 iPad 上尝试应用想法，但在某些情况下仍然需要 Mac；OpenAI 社区帖子也说明，预览同时支持 iPhone 和 iPad 应用开发。

**「对开发流程的影响」** 对 iOS 开发者而言，若该能力按演示所述开放，部分“描述需求—修改代码—查看效果”的迭代可直接在手机对话中完成，不再必须依赖桌面端 Xcode 配置；但目前可用范围和限制仍未披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>
<li><a href="https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446">Build and preview iPhone apps from your iPhone - Codex ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#iOS development`, `#OpenAI Codex`, `#cloud dev environments`, `#mobile apps`

---

<a id="item-tech-news-13"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群，称支持 10 万亿参数训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，称其可支持 10 万亿参数以上 AI 训练，AI 算力达 240 EFLOPS，系统内存为 25PB、存储为 350PB。该集群采用十万卡单体液冷超节点设计，官方给出的运行稳定性为 95% 以上，系统功率为 185MW。摩尔线程同时发布 AI 训练套件，其中包括训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax，并称该套件支持强化学习常用框架。上述算力、稳定性和训练能力等指标均为厂商口径，现有信息未提供独立基准测试或实际部署证据。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 十万卡级大模型训练的主要工程瓶颈不只在单卡算力，还在于把大量加速卡组成单一高带宽域时的互连、散热与故障恢复；液冷超节点设计和训练诊断、性能仿真工具通常就是为缓解这些开销。

**「影响」** 对考虑采用该集群的开发者与算力运营方而言，KUAE Insight 和 SimuMax 提供了训练诊断与性能仿真的配套工具，但现有信息未说明其兼容的硬件代际、框架版本或实际部署条件；在依据 95% 稳定性和 10 万亿参数训练能力进行选型前，仍需独立测试验证。

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale training`, `#MUSA`

---