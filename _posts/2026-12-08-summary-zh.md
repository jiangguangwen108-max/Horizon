---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Linux 4.11 起内核存在 TCP 端口劫持漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Zoom 自定义视频编解码器零日 RCE 漏洞剖析](#item-tech-news-2) ⭐️ 8.0/10
3. [Linux Netfilter 曝约 21 年 IPv6 防火墙绕过缺陷](#item-tech-news-3) ⭐️ 8.0/10
4. [TeamViewer 修复客户端 CVSS 10.0 远程代码执行漏洞链](#item-tech-news-4) ⭐️ 8.0/10
5. [微软发布基于千问 3.5 的 Sico-GUI 本地安卓模型](#item-tech-news-5) ⭐️ 8.0/10
6. [现场团队用 AI 氛围编程自建工具](#item-tech-news-6) ⭐️ 7.0/10
7. [用 LoRa 为无网络高山小屋搭建通信链路](#item-tech-news-7) ⭐️ 7.0/10
8. [博客呼吁 GitHub 引入集体审核原语](#item-tech-news-8) ⭐️ 7.0/10
9. [Cohere 发布 Transcribe 2 模型及实时转写应用](#item-tech-news-9) ⭐️ 7.0/10
10. [英伟达、微软、OpenAI 与 Notion 组建“智能体联盟”联盟](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 试验：Claude Code 令社科新项目增 14%，论文产出未增](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [教育部部署 2027 届高校毕业生就业，要求扩大硕士招生](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 4.11 起内核存在 TCP 端口劫持漏洞](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

oss-security 邮件列表公开的一份写文称，Linux 4.11 及之后的内核存在 TCP 端口劫持问题，本地非特权用户在特定条件下可抢占其他服务使用的端口。该问题不能作为远程初始攻击入口；评论指出，若合法服务支持 IPv6，或攻击者因端口低于 1024 等特权检查而无法绑定，利用条件就不成立。已有评论者表示更新到了修复内核，但披露本身未给出具体修复版本或 CVE 编号。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**「背景」** Linux 的 bind\(\) 在端口已被占用时通常返回 EADDRINUSE，但这一冲突检查是按协议族和绑定地址比对的：IPv4 的 0.0.0.0:port 与随后的双栈绑定 \[::\]:port 会被当作不同的套接字，于是攻击者无需释放原端口就能抢先占位，而特权端口（&lt;1024）检查与仅监听 IPv6 的服务则构成例外。Horizon 此前的日报已把同一问题记录为 CVE-2026-143532，指出 v4.11 至 v7.4-rc3 受影响，修复进入 v7.4-rc4 及五个稳定分支。

**「影响」** 对共享主机、跳板机等多用户环境，实际后果集中在攻击者已获得本地 shell 之后：其可抢占合法服务的 TCP 端口，影响依赖该端口的连接。有评论者建议用 auditd 规则检测相关绑定行为，并提出 SELinux 的网络端口标签策略或许能缓解；这些是社区建议，不是披露给出的统一修复方案。

**「社区讨论」** josephcsible 认为实际影响有限，因为合法服务支持 IPv6，或攻击者受低于 1024 端口特权检查阻挡时，就不满足利用条件；gumbo 补充了反向情形：若受害者只监听 IPv6 的 \[::\]:port，攻击者可先使用 AF\_INET 的 0.0.0.0:port，再绑定双栈端口。Bender 则强调共享跳板机在攻击者取得 shell 后的风险，并建议用 auditd 捕获此类操作。

<details><summary>参考链接</summary>
<ul>
<li>TCP port hijack (CVE-2026-143532)</li>
<li>oss-security - CVE-2026-143532: Linux TCP port hijack by unprivileged users (4.11 to 7.4-rc3, any configuration)</li>

</ul>
</details>

**标签**: `#Linux kernel security`, `#TCP port hijacking`, `#vulnerability disclosure`, `#unprivileged local attack`, `#open source security`

---

<a id="item-tech-news-2"></a>
### [Zoom 自定义视频编解码器零日 RCE 漏洞剖析](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一位安全研究者发布文章，详细说明如何在 Zoom 的自定义视频编解码器中发现一个零日远程代码执行漏洞。文章主要讨论漏洞研究与编解码器内部实现，面向需要理解该攻击面的 Zoom 用户、开发者与系统工程师。但现有材料未披露受影响版本、补丁状态或在野利用情况，因此不能据此判断实际风险范围。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**「背景」** 据检索结果摘要，这项研究是对此前一份 AI 辅助漏洞研究的直接回应：作者称他读到某安全团队用 AI 在不到 24 小时内找到 Zoom 零日 RCE 的写事后，决定用人工方式做同样的尝试并计时对比。同一批检索结果显示，该漏洞被描述为 Zoom 自研 H.264 视频解码器中的缓冲区溢出，位于 zlt.dll 及其 Linux、macOS、Android 对应组件，作者称其当时仍未修补。

**「谁受影响」** 由于该漏洞在公开披露时仍未修复，使用 Zoom 自定义 H.264 编解码器的用户与企业在官方补丁发布前没有直接的修复手段；Zoom 回应称，攻击者在编码前会先做净化处理，因此该缓冲区溢出并不可利用，但研究人员对这一说法提出了反驳。受影响组织应关注官方修复进展，并在风险评估中把接收来自外部的视频流视为暴露面。

**「社区讨论」** 一位评论者报告称，自己的电脑仅因一次 Zoom 通话就被安装了每小时检查更新的计划任务，即使用户未登录也会运行，并导致另一账户在进行在线监考考试时被考试软件判定为存在未授权程序。该说法是个人使用经历，未在材料中得到独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh ...</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom&#x27;s custom video codec - daily.dev</a></li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Researcher discloses unpatched zero-day RCE bug in Zoom&#x27;s custom video codec | MLQ.ai</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec — wpnews</li>

</ul>
</details>

**标签**: `#security-research`, `#vulnerability`, `#remote-code-execution`, `#video-codec`, `#zoom`

---

<a id="item-tech-news-3"></a>
### [Linux Netfilter 曝约 21 年 IPv6 防火墙绕过缺陷](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

据 Orca Security 的博客，Linux 内核 Netfilter 连接跟踪中一个已存在约 21 年的缺陷可被特制 IPv6 数据包利用，进而绕过防火墙。问题涉及 IPv6 分片重组；给定材料未提供 CVE 编号、受影响内核版本、补丁或缓解措施，因此实际暴露范围仍需以厂商公告和内核更新说明为准。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**「漏洞背景」** Netfilter 的连接跟踪（conntrack）让有状态防火墙能够记住已建立的连接；对于 IPv6，分片包需要先由 nf\_conntrack\_reasm.c 重组，才能参与后续规则匹配。此次披露的 CVE-2026-139281 正出在这一重组路径上，因此问题在于分片处理可能使防火墙对连接的判断失准，而非某条规则配置错误。

**「影响」** 对依赖 Netfilter 连接跟踪执行 IPv6 防火墙策略的系统，特制分片流量可能不按预期被过滤；管理员需要核对所用内核是否包含修复，因为现有材料没有给出补丁状态。

**「社区讨论」** 评论者把 IPv6 分片重组视为反复出现的网络缺陷来源，有人以嵌入式设备中 IPv4/IPv6 分片引发“死亡数据包”为例，主张干脆取消分片。这些是个人经验和观点，并非对本次漏洞影响范围的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">Linux Kernel CVE -2026-139281: IPv 6 Firewall Bypass | Orca</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21 - Year - Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>
<li><a href="https://sec.okta.com/articles/2026/12/linux-kernel-netfilter-flaw-cve-2026-139281/">Linux Kernel Netfilter Flaw CVE -2026-139281 | Okta Security</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#IPv6`, `#firewall bypass`, `#Netfilter`, `#security vulnerability`

---

<a id="item-tech-news-4"></a>
### [TeamViewer 修复客户端 CVSS 10.0 远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer 公布并修复了客户端中一条可经网络触发远程代码执行的漏洞链，CVSS 3.1 评分为 10.0；桌面版修复版本为 15.84.7，公告称受支持平台已提供修复版本。公司表示目前没有迹象显示该漏洞已被利用，技术细节暂不公布，并强烈建议用户立即更新。作为额外防护，TeamViewer 已在服务器端限制未更新设备只接受此前成功连接过的伙伴，新连接需待设备更新后才能建立，但该措施不能替代安全更新。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**「背景」** CVSS 3.1 采用 0 到 10 分制，10.0 为最高严重度；TeamViewer 在 2026 年 12 月 7 日发布的 TV-2026-1017 公告中，将编号 CVE-2026-125690 的客户端漏洞链评为 10.0，并列出桌面版修复版本 15.84.7。

**「影响」** 对 IT 团队和用户而言，最直接的后果是必须尽快将客户端升级到修复版本；在服务器端防护生效后，未更新设备将无法接受新的伙伴连接，可能中断依赖 TeamViewer 建立的远程支持流程。公告还建议无法立即更新的用户先停止相关应用和服务。

**「社区讨论」** 有评论者建议优先使用浏览器版本而不是安装桌面客户端，认为这虽非万无一失，但风险仍低于安装应用；另一名评论者则希望商业远程桌面软件提供类似 SSH 的“仅客户端”模式，以便只对外提供支持而不允许他人访问本机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://audiotale.net/articles/cve-2026-125690-teamviewer-cvss-10-0-rce-chain-fixed-in-15-84-7">CVE- 2026 -125690: TeamViewer CVSS 10 . 0 RCE chain , fixed in 15.84.7</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#TeamViewer`, `#remote code execution`, `#patching`, `#remote access software`

---

<a id="item-tech-news-5"></a>
### [微软发布基于千问 3.5 的 Sico-GUI 本地安卓模型](https://www.ithome.com/1/038/385.htm) ⭐️ 8.0/10

微软当地时间 12 月 5 日发布本地 AI 模型系列 Sico-GUI，提供 8 亿至 90 亿参数共四种规格，可截屏识别安卓界面并按指令点击、滑动或输入。该系列基于阿里千问 3.5 开发，而非微软自家 Phi 系列。在 AndroidWorld 的 116 项任务中，最大模型完成 61.5%，最小模型仅完成 29%。四款模型以 MIT 协议在 Hugging Face 免费开放下载，但需额外配置才能在真机运行。

telegram · zaihuapd · 12月8日 06:05

**「背景」** GUI 智能体与纯文本助手不同：它以手机屏幕截图作为输入，再输出点击、输入、滚动、跳转等结构化动作，从而端到端完成任务；微软的 Sico-GUI-2B 模型页也将其描述为面向 Android 的多模态 GUI 智能体。微软自家已有 Phi 系列小模型，但这次 Sico-GUI 没有沿用 Phi，而是以阿里千问 3.5 为基座开发。

**「影响」** 对希望把 GUI 自动化放在本地运行的开发者，MIT 许可和公开权重允许直接下载评估，而不必依赖云端模型；但最小模型 29% 的 AndroidWorld 成绩以及真机额外配置要求，意味着在投入生产前仍需按具体设备和任务做适配与验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/microsoft/Sico-GUI-2B">microsoft / Sico - GUI -2B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#GUI agents`, `#on-device AI`, `#Android`, `#open-source models`, `#Qwen`

---

<a id="item-tech-news-6"></a>
### [现场团队用 AI 氛围编程自建工具](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 7.0/10

一篇随笔观察到，非工程师和现场团队正在用 AI 辅助的“氛围编程”搭建自己工作所需的工具，而不是等待正规工程团队排期。Hacker News 讨论补充了内部工具、海上监视和企业平台上的使用案例，并提到有人绕过摩擦较大的官方系统。相关材料多为个人叙述和轶事，未给出采用规模、成功率或独立测量结果。

hackernews · nathanfig · 12月7日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50797510)

**「背景」** 这里的“vibe coding”指用户主要用自然语言描述目标，让 AI 生成或改写代码；它降低了搭建小工具的门槛，但不等于传统工程流程。文章讨论的背景是，这类实践正从专业开发者扩展到一线团队和非工程人员，并由此进入内部工具与“影子 IT”的范畴。

**「影响」** 对内部平台和 IT 治理团队来说，直接后果是官方工具与员工自建工具之间的边界更难管理。评论中的组织一方面有人封禁这类工具以维持现有工具的权力结构，另一方面也有团队降低 API 使用门槛，把自建需求纳入支持范围。

**「社区讨论」** 有评论者把这种变化视为“被压抑的创造力”的释放，认为很多人只是缺少时间或金钱去学习编程等技能。另一些一线叙述则显示，实际采用常由官方工具摩擦和资源限制驱动，但这些仍是个人经验，不能证明整体趋势或效果。

**标签**: `#vibe coding`, `#AI-assisted development`, `#shadow IT`, `#internal tools`, `#field deployment`

---

<a id="item-tech-news-7"></a>
### [用 LoRa 为无网络高山小屋搭建通信链路](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

一篇技术博客介绍了在无网络覆盖的高山小屋使用 LoRa 提供通信的实践：以 ESP32-C3 Super Mini 和小型 OLED 显示屏为基础，系统可在数公里范围内传输数据，并把数据送入 MQTT broker 供仪表盘使用。这是一次具体部署的经验分享，而不是新产品发布。

hackernews · quintussss · 12月7日 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50793627)

**「背景」** LoRaWAN 通过网关接收低功耗节点发出的数据，其覆盖范围高度依赖视距：在开阔平原可超过 15 公里，但山体会阻挡信号并形成盲区。正因如此，在阿尔卑斯山区为离网小屋设计通信链路时，视距和网关位置会成为关键条件。

**「影响」** 对想复制该方案的开发者，可复用的部分是把 LoRa 收发端与 ESP32、OLED 显示和 MQTT 数据管道组合起来；实际部署前仍需确认从高山点位到接收端的视距和网关可达性，才能判断数公里链路是否成立。

**「社区讨论」** 评论中，一位在慕尼黑周边使用 LoRaWAN 和 TTN 的用户报告，部分消息只能经由远处网关收到，显示网关覆盖并不均匀；另一位评论者则质疑，若山顶与山下城镇有视距，蜂窝信号是否同样可用，并分享了自己在偏远地区仍获得满格信号的经历。还有评论提到 Lacuna Space 的卫星 LoRa 开发套件可作为全球范围的低功耗数据链路，但这些均属个人经验或观点，并非对帖子方案的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prism.sustainability-directory.com/learn/what-are-the-range-limitations-of-lorawan-in-mountainous-terrain/">What Are the Range Limitations of LoRaWAN in Mountainous Terrain?</a></li>

</ul>
</details>

**标签**: `#LoRa`, `#off-grid networking`, `#wireless communications`, `#embedded systems`, `#IoT`

---

<a id="item-tech-news-8"></a>
### [博客呼吁 GitHub 引入集体审核原语](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

一篇来自 yossarian.net 的博客文章主张 GitHub 应提供“集体审核原语”，让开源项目能以社区层面的规则应对批量或低质量贡献；这是观点文章，并非 GitHub 已发布的功能。Hacker News 讨论中，开发者报告了 AI/机器人拉取请求垃圾、贡献者提交后失联导致 PR 过期，以及维护者审核负担等问题。评论还提出对未注册机器人限流、对让 PR 过期的贡献者采用 strike 制度，以及项目只接受经事先讨论的 PR 等做法。

hackernews · woodruffw · 12月7日 16:54 · [社区讨论](https://news.ycombinator.com/item?id=50797440)

**「背景」** GitHub 的协作以 pull request 为中心，但审核权限和规则通常按单个仓库配置，而不是跨项目共享。正因如此，HN 讨论中的维护者目前只能各自采取关闭未授权 PR、用机器人自动拦截，或要求先开 issue 讨论等仓库本地办法，来应对 AI/机器人提交和失联贡献者；这些彼此割裂的做法，正是原文主张需要“集体审核原语”的前提。

**「维护者仍需自建门禁」** 对维护者而言，现阶段可用的仍是仓库级门禁，而非跨项目的集体规则：据 2026 年的报道，GitHub 先在 6 月为外部贡献者的开放 PR 数量加上限，9 月又加入完全关闭 PR、仅限协作者提交等选项，这意味着每个项目都要自行设定并持续维护自己的阈值。评论提到的 Lean 项目用机器人自动关闭未获事先批准的新 PR，也说明团队正用准入讨论流程替代逐条审阅；在缺少跨仓库共享的贡献者信誉信号时，这类规则很难在项目之间复用。

**「社区讨论」** Hacker News 评论者把问题具体化为机器人或脚本批量向大量非自有项目提交 PR，以及有人认领任务后失联、留下过期 PR 迫使维护者重新处理。针对这些体验，评论中出现了对未注册机器人限流、建立 strike 制度、要求先开 issue 讨论再提交 PR（如 Lean 项目的自动关闭机制）等建议；也有评论者提醒，集体审核需要先有明确的社区标准，否则可能把某一社区的规则错误地施加到另一社区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/github-restricts-pull-requests-ai-slop/">GitHub gives maintainers new controls as AI-generated pull ...</a></li>
<li><a href="https://www.coderabbit.ai/blog/github-gives-maintainers-a-throttle-for-the-ai-pull-request">GitHub Adds PR Caps to Help Maintainers Combat AI Slop</a></li>

</ul>
</details>

**标签**: `#GitHub`, `#open-source governance`, `#moderation`, `#AI-generated contributions`, `#pull requests`

---

<a id="item-tech-news-9"></a>
### [Cohere 发布 Transcribe 2 模型及实时转写应用](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere 发布了采用 Apache 2.0 许可的 Transcribe 2 语音转文字模型家族，包含完整版和 Nano 版，模型体积分别为 4.32GB 和 933MB，并在 Hugging Face OpenASR 排行榜上得分良好。Simon Willison 用 Claude Opus 5.5 构建并公开了一个 Web 应用，可上传音频、通过麦克风录音，并选择任一模型或同时对比两者。该应用还提供实时转写模式：模型本身不直接支持流式识别，应用通过检测音频中的短停顿、反复处理从起点到停顿的片段（最长 20 秒）来近似实时输出，并在后续音频推翻先前判断时替换已显示的词语。

rss · Simon Willison · 12月7日 21:46

**「背景」** Cohere 的 Transcribe 2 模型本身不直接支持流式转写，输入对象是完整音频片段。这个网页应用因此先检测语音中的短暂停顿，再处理从起点到该停顿的音频，并在片段增长时反复重新转写，单段上限为 20 秒；更长的上下文偶尔会纠正早先的识别结果，例如把 “ocean” 改成 “oceanography”。

**「对本地部署与流式实现的影响」** 两个模型均为 Apache 2.0 许可，Nano 版 933MB、完整版 4.32GB，开发者可以直接自托管运行，而不必依赖商业语音 API——Hugging Face 模型卡称其为 Open ASR Leaderboard 上最准确的开源模型、总榜第三，仅次于两个商业 API。但模型本身不支持流式输出，Willison 的实现在检测到短暂停顿时切分音频，并反复重新处理最长 20 秒的片段，因此已显示的词语会被后续更长的上下文改写（例如「ocean」变为「oceonography」）；任何要做实时字幕的应用都需在 UI 层为这种回溯修正留出处理机制。

<details><summary>参考链接</summary>
<ul>
<li>CohereLabs/cohere-transcribe-2.0 - Hugging Face</li>

</ul>
</details>

**标签**: `#speech-to-text`, `#Cohere`, `#open-source models`, `#live transcription`, `#AI tools`

---

<a id="item-tech-news-10"></a>
### [英伟达、微软、OpenAI 与 Notion 组建“智能体联盟”联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 7.0/10

英伟达、微软、OpenAI 与 Notion 宣布组建智能体联盟，推动跨平台共享数据与上下文并扩展相关标准。

telegram · zaihuapd · 12月8日 02:11

**标签**: `#AI agents`, `#interoperability`, `#standards`, `#MCP`, `#industry alliance`

---

<a id="item-tech-news-11"></a>
### [Anthropic 试验：Claude Code 令社科新项目增 14%，论文产出未增](https://www.anthropic.com/research/social-science-rct) ⭐️ 7.0/10

Anthropic 于 12 月 7 日公布一项随机对照试验：从今年 3 月起，它向 400 名此前未用过编程智能体的社会科学研究者免费提供两个月 Claude Code。六个月后，实验组新启动的实证项目比对照组多 14%，但提交或公开发表的论文数量没有显著增加，论文质量评分与对照组相当。免费期结束后，31% 的受试者付费订阅 Claude Max，对照组为 14%。研究者将数据可得性和写作列为科研产出的主要瓶颈，这暗示该工具主要降低了项目启动门槛，并未解决产出链条上的其余环节。

telegram · zaihuapd · 12月8日 05:07

**「背景」** Claude Code 是 Anthropic 的编程智能体工具。随机对照试验通过随机分组并设置对照组来比较干预效果，从而将工具本身的影响与研究者之间的原有差异区分开。

**「对评估方式的提示」** 对于依据论文产出来判断编程智能体价值的高校和资助机构，这组数据提示应把“新项目启动”和“发表产出”分开衡量，因为两个指标在六个月内出现了明显分化；同时，31% 对 14% 的付费转化率表明，相当一部分使用者在免费期结束后愿意自费继续使用。

**标签**: `#Claude Code`, `#AI 编程智能体`, `#随机对照试验`, `#科研生产力`, `#社会科学研究`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [教育部部署 2027 届高校毕业生就业，要求扩大硕士招生](https://m.bjnews.com.cn/detail/1796627789168006.html) ⭐️ 7.0/10

教育部印发《关于做好 2027 届全国普通高校毕业生就业工作的通知》，要求扩大硕士研究生招生规模，并做好专升本和第二学士学位招录。通知还要求加大人工智能“微专业”和职业能力培训课程布点。

telegram · zaihuapd · 12月7日 14:08

**「背景」** 2027 届高校毕业生指 2027 年毕业的普通高校学生；通知把扩大硕士招生与“专升本”（专科升本科）、第二学士学位（本科毕业后再读一个本科专业）招录一并部署。

**「影响」** 在青年就业市场承压的背景下，2027 届毕业生及其家庭将多一条继续升学、推迟就业的通道——硕士扩招以及专升本、第二学士学位招录；同时人工智能“微专业”和职业能力培训课程布点扩大，相关学生可获得的技能培训选择增加。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/business/2026/jul/13/china-graduate-glut-young-people-job-market-tech-ai">China ’s graduate glut: millions enter a job market with... | The Guardian</a></li>
<li><a href="https://www.nytimes.com/2026/09/06/world/asia/chinas-new-graduates-ai-challenges.html">China ’s New Graduates , Facing a Dire Job Market , Must Also...</a></li>

</ul>
</details>

**标签**: `#education policy`, `#China`, `#graduate admissions`, `#employment`, `#AI workforce`

---