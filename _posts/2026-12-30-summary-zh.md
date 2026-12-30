---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 40 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [存在 26 年的 glibc 漏洞可无密码获取 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 测试环境发生 Gemini 相关代码外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置面临远程内核内存破坏](#item-tech-news-3) ⭐️ 8.0/10
4. [Troomi“军用级安全”宣传遭质疑](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram 开源 TinyASR：75 种语言的端侧语音识别库](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX 申请部署 605 颗 Lunarlink 地月通信卫星](#item-tech-news-6) ⭐️ 7.0/10
7. [英伟达客户考虑替代芯片，谷歌预计 2027 年 TPU 产量追平](#item-tech-news-7) ⭐️ 7.0/10
8. [字节跳动发布 SeedWorld 世界模型预览版](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [2027 年设备更新与以旧换新补贴政策公布，住宅电梯更新、家庭清洁机器人新增纳入](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [存在 26 年的 glibc 漏洞可无密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章披露了 glibc 中一个存在约 26 年的本地权限提升漏洞，本地攻击者可在无需密码的情况下获取 root 权限。文章将问题指向环境变量处理与字符集替换相关的字符串处理缺陷；不过，所给材料未说明受影响的 glibc 版本、CVE 编号、补丁状态或缓解措施。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 这一提权路径依赖 glibc 的字符集转换机制：程序会根据环境变量选择字符集，转换后的字符串若被用作 printf 格式串，其中的指令就可能读写内存。Wakefield 将问题编号为 CVE-2026-136270，并称该缺陷已存在 26 年；关键前提是 glibc 的特权环境变量黑名单未覆盖 OUTPUT\_CHARSET。

**「影响与修复」** 该缺陷（CVE-2026-136270，CVSS 7.8）允许本地用户在 setuid 程序中滥用 OUTPUT\_CHARSET 获取 root，影响 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 等发行版。管理员应尽快安装各发行版的 glibc 安全更新：上游已在 glibc 2.45 通过提交 360590d3b233 修复，Debian 也提供了 trixie 2.41-12+deb13u6 与 bookworm 2.36-9+deb12u15 等回补版本。

**「社区讨论」** 有评论者将问题归因于字符串处理设计，指出特权环境变量黑名单遗漏了 OUTPUT\_CHARSET，且字符集名称可携带可编程替换规则。另有评论者表示文章未提供 exploit.py，因此无法验证漏洞是否在其环境中生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li>glibc OUTPUT_CHARSET injects printf directives into setuid programs | Corgea</li>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li>glibc CVE-2026-136270: Check and Patch Linux | EpiFive</li>

</ul>
</details>

**标签**: `#glibc`, `#privilege escalation`, `#security vulnerability`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google 测试环境发生 Gemini 相关代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 报告称，其一个测试环境发生未经授权的数据外泄，涉及与 Gemini AI 模型相关的代码。根据评论中引述的博客内容，攻击者使用员工凭证获取了两个已广泛提供的 AI 模型版本的代码副本；Google 表示没有迹象显示其他模型被访问，也没有用户数据泄露。事件的具体范围仍不清晰，现有信息不足以说明被获取的是模型权重、推理代码还是其他开发资产。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 模型的训练与推理代码同权重一样，通常被前沿实验室视为核心知识产权；而承载新版本模型的独立云测试环境往往复制生产环境的配置与凭证，隔离级别却低于正式生产系统，历来是攻击者优先侦察的目标。据现有报道，谷歌此次入侵发生在 12 月 24 日至 25 日，攻击者使用员工凭证进入该测试环境。

**「影响」** 对于以专有模型代码为核心资产的 AI 开发者，这一事件表明即使没有用户数据外流，测试环境和员工凭证仍可能成为模型知识产权的外泄入口；相关团队需要将测试环境的访问控制、凭证管理和异常导出监测纳入安全审查。

**「社区讨论」** 评论者质疑 Google 的表述究竟指代码、模型权重还是推理引擎，并有人认为在未影响用户数据的情况下主动公开此事值得注意。也有评论强调，专有模型代码被盗仍是重大损失，并借此讨论前沿模型与开放权重模型之间的安全及访问控制争论。

<details><summary>参考链接</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#data exfiltration`, `#code theft`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置面临远程内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表发布报告，披露名为 ConfusedTCP 的 Linux 内核远程内存破坏漏洞，并称该问题在默认配置下可被触发。现有材料将该漏洞归类为远程内核内存破坏，但未提供受影响内核版本、触发条件、修复提交或独立复现结果，因此尚无法确认具体影响范围和缓解效果。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞已被分配编号 CVE-2026-157840，代号 ConfusedTCP；披露信息称其影响范围覆盖 Linux 内核 v3.6（2012-09-30）至 v7.4。同一披露说明，复现环境为默认配置，仅关闭了 KASLR，并运行一个监听 8080 端口的 Go 服务器。

**「影响与修复」** 影响集中于同时支持 IPv4 和 IPv6 的服务器：据 oss-security 报告，该漏洞有三条远程触发路径，其中一条适用于任意配置，另一条适用于默认配置。管理员应优先升级到已发布修复的稳定内核 7.3.11 或 6.18.71，并核对受影响内核版本；无法立即升级的环境需评估临时缓解措施。

**「社区讨论」** 评论者质疑为何此类漏洞常在补丁发布后才披露，并争论超大型代码库是否还能被有效审计和修补；也有人提到 OpenBSD 曾移除从 IPv6 套接字使用 IPv4 的能力。另有评论者指出，邮件列表归档把建议的 iptables 缓解命令误转成了类似电子邮件地址的文本，并给出了修正后的命令。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote kernel...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#remote exploitation`, `#oss-security`

---

<a id="item-tech-news-4"></a>
### [Troomi“军用级安全”宣传遭质疑](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

一篇针对 Troomi 儿童设备的博客分析质疑其“军用级安全”的宣传，称该产品在实际使用中存在严重的授权和隐私防护弱点。受影响的是为孩子使用该设备的家庭，问题被描述为实际安全防护缺陷，而非单纯的营销夸张。现有材料未展开具体漏洞细节，也未包含厂商回应。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** 这类问题的核心是对象级授权缺失（常被归为 BOLA/IDOR）：API 只确认请求来自已登录用户，却不核对调用者是否有权访问所操作的设备或儿童记录。披露文章称，Troomi 通过家长门户管理搭载 KidSmart OS 的三星手机，并以“军事级安全”和 COPPA 合规为卖点，但其 API 使用可顺序枚举的设备 ID，且未校验设备归属，使任一订阅者可能读写他人孩子的数据。

**「影响」** 对于使用 Troomi 设备的家长，若这些授权与隐私缺陷可被利用，儿童或家庭信息可能面临未授权访问或泄露风险；在厂商作出说明并修复前，应审慎在该设备上存储或共享敏感信息。

**「社区讨论」** 评论者 tptacek 批评 OWASP 用 IDOR、BOLA、BOPLA、BFLA 等新名称描述本质相同的授权失败问题，认为这增加了混乱；malfist 则用游戏中“令牌有效即放行所有请求”的经历说明授权检查缺失的后果。这些是个人观点和经验，不能替代对原文漏洞的核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://zeli.app/story/51108351">Troomi promised military-grade security · Hacker News | Zeli</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#authorization`, `#privacy`, `#security-research`, `#consumer-technology`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR：75 种语言的端侧语音识别库](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 与 Hugging Face 上开源语音识别库 tinyasr，提供 INT4 量化的 Zipformer 模型，单个模型约 30–38 MiB，覆盖 75 种语言，面向希望在本地运行语音转文字的开发者。模型可在手机、电脑和浏览器（WebAssembly）上运行，官方称任何人都可免费用于自己的项目。Telegram 创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是这 75 种语言中最好的端侧语音转文字模型；这些排名与性能说法来自团队自身，尚未经过独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 语音识别模型通常依赖较大的参数量来维持准确率，因此难以直接部署在手机或浏览器中。TinyASR 采用 Zipformer 架构，并将模型量化为 INT4，使单个模型体积降至约 30–38 MiB，从而支持端侧离线运行和 WebAssembly 部署。

**「选型与许可提醒」** 对打算集成 TinyASR 的开发者而言，实际选型时应先核对许可和语言表现：该模型以 GPL-3.0 发布，且第三方报道指出其在 Hugging Face 英文短语音榜单上排名末位；杜罗夫所称“全类别第一”被解释为趋势热度而非准确率榜首。因此英语场景应先做基准测试，并评估 GPL-3.0 对项目分发方式的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush / tinyasr : Lightweight speech recognition library...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>
<li><a href="https://news.sulat.com/2026/12/30/telegram-tinyasr/">Telegram TinyASR: free offline speech to text, tested</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open source`, `#on-device AI`, `#multilingual models`, `#quantization`

---

<a id="item-tech-news-6"></a>
### [SpaceX 申请部署 605 颗 Lunarlink 地月通信卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 月球卫星通信系统申请，拟为月面及往返地月的航天器提供服务。系统规划共 605 颗卫星，其中 288 颗部署在月球轨道以覆盖月面，317 颗部署在地月空间，为星舰等航天器提供通信中继。环月部分计划设置最多 10 个轨道层，高度为 300 至 1800 公里，并在 300 公里以下增设高分辨率月面成像专用层；单颗卫星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并接入星链网络，同时依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。该文件只表明 SpaceX 已提出监管申请，并不表示系统已获准或已经部署。

telegram · zaihuapd · 12月29日 16:39

**「背景」** 星链（Starlink）是 SpaceX 运营的近地轨道宽带星座，通过大量卫星为地球用户提供互联网接入；Lunarlink 则把这一星座思路延伸到月球与地月空间，服务对象变为月面设备和往返航天器。路透社报道称，SpaceX 表示正寻求美国批准 605 颗卫星，用于中继往返月球的通信。

**「对任务规划的影响」** 对于计划开展月面作业或地月往返通信的任务方，这套网络目前仍只是申请中的架构，不能作为已获授权、可用的通信基础设施纳入任务设计；实际服务仍取决于 FCC 批准、星舰发射部署进度以及后续在轨运行情况。

<details><summary>参考链接</summary>
<ul>
<li>SpaceX seeks US approval for Lunarlink satellite network around moon | Reuters</li>

</ul>
</details>

**标签**: `#SpaceX`, `#卫星通信`, `#月球基础设施`, `#FCC`, `#星链`

---

<a id="item-tech-news-7"></a>
### [英伟达客户考虑替代芯片，谷歌预计 2027 年 TPU 产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

据路透社 12 月 29 日援引知情人士报道，英伟达的部分客户正更愿意讨论改用谷歌和 AMD 的 AI 芯片；谷歌预计到 2027 年其芯片产量将追平英伟达。报道同时称，Meta 已同意向谷歌与黑石合资的公司租用 2027 年大部分 TPU 产能，这反映出大客户正在寻求供应来源多元化。英伟达表示芯片仍供不应求，并预计下一财年营收增长 75%，因此这些替代动向短期内带来的财务影响可能有限。微软商业业务 CEO 则表示，公司不想受制于任何一家供应商，将继续自研芯片。

telegram · zaihuapd · 12月30日 02:09

**「背景」** TPU 是谷歌自研的 AI 芯片，属于英伟达 GPU 之外的一条替代算力路线。大型 AI 客户通常在单一供应商产能紧张时评估第二供应来源，而英伟达目前仍称芯片供不应求，并预计下一财年营收增长 75%。

**「影响」** 对采购方而言，最直接的变化是出现了可规模化的第二供应源：据外部报道，Meta 已同意通过黑石与谷歌的合资公司 Crux AI 租用 2027 年大部分 TPU 产能，该合资公司由黑石承诺出资 50 亿美元，目标是 2027 年前上线首批 500MW 算力。不过英伟达称芯片仍供不应求，并预计下一财年营收增长 75%，因此客户当下获得的主要是与供应商议价和进行多源采购的选择权，并非立即切换；微软商业业务 CEO 也表示不愿受制于单一供应商，将继续自研芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.blackstone.com/news/press/blackstone-announces-joint-venture-with-google-to-create-new-tpu-cloud/">Blackstone Announces Joint Venture with Google to Create New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/meta-eyes-massive-google-tpu-202612570.html?fr=sycsrp_catchall">Meta Eyes Massive Google TPU Capacity Through Crux AI And ...</a></li>
<li><a href="https://www.cnbc.com/2026/05/19/blackstone-google-ai-data-center-joint-venture-tpu.html">Blackstone to invest $5 billion in AI infrastructure venture ...</a></li>

</ul>
</details>

**标签**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#半导体供应链`, `#AI基础设施`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布 SeedWorld 世界模型预览版](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，称它可以根据提示词或图片生成可实时交互的虚拟世界。团队表示，1.0 Preview 版在五项公开基准上超过此前最佳成绩，其中物理预测得分为 61.00，第二名为 55.10。用户可分别控制视角、物体运动和事件，既可用键盘、鼠标或文字指挥角色，也可拖动物体为其指定轨迹，声音会同步生成；团队还称，该模型可用于训练机器人并提高真机上的任务成功率。预览版目前仅向受邀企业开放，其他用户可申请进入候补名单。

telegram · zaihuapd · 12月30日 03:04

**「此前进展」** 据公开报道，SeedWorld（官方名 Seed-World 1.0 Preview）已经在 12 月 16 日的火山引擎 FORCE 大会上首次亮相，并被报道将接入 Dreamina 创作套件。此次发布则进一步说明该模型 1.0 Preview 版本在五项公开基准上的表现，并给出仅限受邀企业使用的预览安排。

**「使用与评估影响」** 对希望使用该模型的企业来说，目前可获得的预览仅限受邀企业，其他团队只能先申请候补，因此短期内无法普遍接入。五项基准成绩和机器人训练效果均由字节跳动团队公布，相关公告没有给出可供独立复核的论文或评测细节，因此企业在评估时应将其视为厂商声明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance Seed`, `#robotics`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年设备更新与以旧换新补贴政策公布，住宅电梯更新、家庭清洁机器人新增纳入](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意印发通知，部署 2027 年设备更新和消费品以旧换新政策，对新能源城市公交车及动力电池、新能源乘用车和皮卡车等延续支持，总体延续 2026 年框架；新增的支持范围包括住宅电梯更新和老旧小区加装电梯、住宅二次供水设施改造，以及家庭清洁机器人购置等。通知未公布补贴比例或资金规模。

telegram · zaihuapd · 12月29日 11:22

**「政策背景」** 2027 年政策总体延续 2026 年框架；2026 年的“两新”（大规模设备更新和消费品以旧换新）政策已于 2025 年 12 月 30 日对外发布，明确了支持范围、补贴标准和工作要求。

**「对相关行业和居民的影响」** 国家发展改革委已下达 2027 年首批由超长期特别国债支持的设备更新项目清单，安排约 490 亿元资金。这意味着，新纳入支持范围的住宅电梯、二次供水设施等更新改造项目，以及承接这些项目的设备制造和施工企业，都能获得这笔资金支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/lianbo/202512/content_7053217.htm">优化支持范围！2026年“两新”政策部署来了__中国政府网</a></li>
<li><a href="https://www.ndrc.gov.cn/fggz/202612/t20261230_1410936.html">2027年第一批设备更新项目清单和消费品以旧换新资金已经下达</a></li>

</ul>
</details>

**标签**: `#财政补贴政策`, `#以旧换新`, `#中国经济`, `#新能源与机器人产业`, `#住宅与民生设备更新`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确建设改造地下管网 77 万公里，并部署补强综合交通和停车设施、完善供水供热和无障碍适老化设施、强化燃气排水防涝及道路桥梁安全韧性等任务。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划由住房城乡建设部、国家发展改革委、工业和信息化部、交通运输部、国家广播电视总局、国家能源局六部门联合印发，是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划。此前，该部门系统总结评估了全国城市基础设施建设情况，并在此基础上选择了“十五五”期间的目标任务。

**「影响范围」** 规划部署的地下管网建设改造，将直接影响燃气、排水、供水、供热等市政公用单位以及管材生产和施工企业；国家发展改革委表示，2026 年用于地下管网建设改造的超长期特别国债支持资金为 1600 亿元，比上年增加 250 亿元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261229A0IU4V00">住房城乡建设部等6部门印发实施《全国城市基础设施建设“十五五”规划》...</a></li>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://www1.xinhuanet.com/politics/20260608/39b3899fca6d4289947b583add4ef242/c.html">“十五五”我国将建设改造城市地下管网约77万公里-新华网</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#基建投资`, `#公共政策`

---