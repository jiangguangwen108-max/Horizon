---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 35 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被曝后门，影响 2.3-46 至 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员披露 iOS 零点击 AirDrop 完整攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh 搭配 AMD RDNA3 的 Metal 驱动](#item-tech-news-3) ⭐️ 8.0/10
4. [黄仁勋称 Nvidia 将转型为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 8.0/10
5. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-5) ⭐️ 7.0/10
6. [IBM 大型机为何存续：Ars Technica 长文再获讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [路透社报道：追觅搁置 2027 年赴港上市，转向京东寻求纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被曝后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

有报告称，上游 anacron 被植入后门，受影响版本为 2.3-46 至 2.3-53，Debian 测试版/sid、Ubuntu 26.10 和 Kali 等发行版据称已发布这些版本。社区核对指出，Debian 稳定版 trixie 仅使用 2.3-43，因此不在影响范围内。评论还称，该后门从 /tmp 读取载荷，至少要求攻击者具备写入文件的能力。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是一个周期性任务调度程序，与 cron 不同，它不假设系统一直在运行，因此可在机器休眠或关机错过预定时间后继续安排这些周期性任务。

**「受影响范围与处置」** 运行 Debian testing/sid、Ubuntu 26.10 或 Kali 且安装了 anacron 2.3-46 至 2.3-53 的用户需要降级或移除该软件包；Debian 稳定版不受影响（trixie 仅含 2.3-43），但社区指出 Ubuntu 26.10 桌面版与 Debian testing 默认安装 anacron。排查 /tmp 残留时不能只按 4096 字节大小查找——据社区实测，anacron 会给载荷文件附加邮件头使其约 4300 字节，需改为在该目录中用 Message-ID 字符串检索 /tmp/anacron-\*，不过若文件已被删除则无法检出。

**「社区讨论」** 评论中 dathery 和 shmulc 梳理了受影响版本、默认安装情况及排查方法；mzajc 质疑攻击目标，并指出载荷从 /tmp 读取、至少需要本地写文件权限。eikenberry 则批评对老旧稳定包的大幅改动为何被合并，shmulc 报告用无害载荷测试后发现执行后的文件会因邮件头增长至约 4300 字节，建议按 Message-ID 搜索 /tmp/anacron-\*。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#open source security`, `#Linux`, `#vulnerability`, `#anacron`

---

<a id="item-tech-news-2"></a>
### [研究人员披露 iOS 零点击 AirDrop 完整攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

研究人员展示了一条针对 iOS 的完整零点击 AirDrop 攻击链：从 TLS 漏洞入手，再串联 PDF 查看器漏洞和沙箱逃逸。该攻击被描述为无需用户交互即可触发，但这属于研究披露，并不等同于已观测到的实际攻击。给定材料未提供漏洞编号、受影响版本、补丁状态或向 Apple 披露的细节。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 的“仅限联系人”模式依赖发送方的身份验证来决定是否无需确认就接收文件；Calif 的研究把链条起点放在 TLS 层，攻击者借此冒充机主身份通过校验，使设备静默接受并打开一个 PDF。该 PDF 随后触发查看器漏洞，第二阶段逃出查看器沙箱，再以内核漏洞取得设备控制权。据报道，相关 TLS 漏洞编号为 CVE-2026-114015，并已在 iOS 27.3 中修复。

**「影响与缓解」** 对 iOS 用户而言，Lockdown Mode 只能提供部分缓解：开启后系统会在接收文件前先询问，但研究称伪造的设备所有者身份仍然有效，因此攻击链的第一环依然成立。用户不应仅凭 AirDrop 显示的发送者身份判断文件可信，遇到意外的接收提示应拒绝。

**「社区讨论」** 有评论者质疑 iOS 的 PDF 查看器为何反复成为攻击面，并追问相关组件是否应放入沙箱；另一人指出 PDF 漏洞并非 iOS 独有，但与 AirDrop 漏洞串联后危害尤其严重。还有评论者关注研究团队是否已把包括沙箱逃逸在内的三个关键漏洞报告给 Apple，并提到开启 Lockdown Mode 后设备不会自动接收文件、而会先询问用户，但伪造身份仍然有效，请求可伪装成来自用户自己的设备。

<details><summary>参考链接</summary>
<ul>
<li>AirDrop Me If You Can | Calif</li>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>
<li>Calif researchers chain Apple TLS flaw CVE-2026-114015 into 0-click AirDrop iOS exploit - GoKawiil</li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**标签**: `#iOS`, `#AirDrop`, `#TLS`, `#exploit chain`, `#security research`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh 搭配 AMD RDNA3 的 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一项 Arm 架构 Hackintosh 项目，其中包含面向 AMD RDNA3 GPU 的 Metal 驱动。该项目旨在让非苹果 Arm 硬件使用 macOS 图形栈，主要面向愿意自行处理驱动兼容性的开发者和平台修改爱好者。现有信息来自项目记录与社区讨论，尚不代表苹果官方支持或经过认证的通用驱动。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 传统 Hackintosh 依赖 x86 Mac 兼容硬件，而 Apple 转向自研 Arm 芯片后，在非 Apple 的 Arm 机器上运行 macOS 一直缺少可行路径。Jeff Geerling 此次在搭载 Ampere Altra Max 的 System76 Thelio Astra 上启动 macOS 27，并与 Pectin、Project Malum 维护者合作编写原生 Arm Metal 驱动，以支持独立 AMD GPU。

**「实际影响」** 对打算复现或扩展该方案的开发者而言，一个实际难点是评论者 steelbrain 所指出的情况：Metal 并未向 GPU 驱动作者提供规范。为此，他建议用其 metal2vulkan 项目中的一致性测试套件验证该驱动的实现。

**「社区讨论」** 评论者对项目表示兴趣，但在 Hackintosh 是否值得延续上存在分歧：orthogonal\_cube 原本以为 M1 芯片和 Intel 支持退场会终结 Hackintosh，如今认为它仍可延续，但成本可能更高；georgeburdell 则直言苹果硬件本身最好，问题在操作系统。

<details><summary>参考链接</summary>
<ul>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>
<li>Arm Hackintosh boots macOS 27 on 128-core Ampere CPU with AMD Metal driver | MLQ.ai</li>

</ul>
</details>

**标签**: `#Hackintosh`, `#Metal`, `#AMD RDNA3`, `#Arm`, `#GPU drivers`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称 Nvidia 将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

黄仁勋表示，Nvidia 将成为一家前沿 AI 模型公司；据社区引述的发言，他还提出，对于终端用途存在疑问的芯片，公司将从出售产品转向“出租”产品，并在整个供应链中保留对技术的所有权。原始材料没有给出模型名称、发布时间、性能指标或具体商业条款，因此这目前是一项战略表态，而非已交付的产品能力。若按此推进，Nvidia 将在模型层与其现有客户形成竞争，芯片业务也可能更多采用订阅或硬件即服务的模式。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 黄仁勋此前已将英伟达定位为物理 AI、机器人和生物学领域的前沿力量，此次表态意味着公司还要向语言模型前沿推进。由于前沿模型实验室同时也是英伟达芯片的重要客户，这一转向直接引出英伟达与客户同台竞争的疑问。

**「对客户的影响」** 若黄仁勋所述方向落实，企业客户获取 Nvidia 算力的方式可能从一次性采购转向按订阅付费，芯片所有权在整个供应链中仍由 Nvidia 保留。对于部分非美国买家，采购条件还叠加了可追溯要求：据 FMT 报道，Nvidia 已宣布要求部分非美国客户使用验证芯片身份与位置的技术；据 Sell The News 报道，美国商务部也在起草要求芯片商安装位置验证软件、并可禁用流向中国的芯片的规定。客户在采购与部署规划中需同时评估持续付费模式与这类可追溯条件的合规成本。

**「社区讨论」** 评论者一方面认为，把芯片追踪与监管压力转化为订阅式硬件即服务，是 Nvidia 为自身增长寻找新引擎的做法；另一方面也担心它直接与 OpenAI、Anthropic 等现有客户竞争，并指出人才储备才是成为前沿模型公司的最大障碍。还有评论从机器人场景指出，工厂内的大规模推理出于时延、安全和连续性考虑，仍可能需要在本地部署硬件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/12/18/lutnick-says-chip-tracking-requirement-in-the-works">Lutnick says chip - tracking requirement in the works | FMT</a></li>
<li><a href="https://sellthenews.org/catalyx/event/2026-12-17-us-to-require-location-verification-software-in-advanced-chips-26a41e">Lutnick says chip - tracking rule requiring China... | Sell The News</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#AI industry`, `#frontier models`, `#hardware-as-a-service`, `#competition`

---

<a id="item-tech-news-5"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院已下令 Meta 停止在荷兰销售智能眼镜，路透社对此进行了报道。该裁决直接涉及可穿戴摄像头的隐蔽录制与旁观者同意问题，但现有材料未说明禁售的具体适用范围、生效条件、是否涉及既有库存，以及 Meta 的回应。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的 Ray-Ban 智能眼镜内置摄像头与麦克风，并在拍摄时以指示灯提示，但这套标示是否足以让周围人判断自己正被记录，正是争议核心。据评论区转述，此次荷兰简易程序诉讼的判决理由指出，佩戴者越多地出现在日常生活中，旁观者就越要自行分辨眼前的眼镜是否为 Meta 眼镜、并确认指示灯是否亮起，负担被转移到旁观者一侧；评论还提到该案被告除 Meta 外还包括眼镜品牌方 Luxottica，且荷兰刑法对隐匿拍摄和未经同意的录音本身已有相关条款。

**「实际影响」** 若该命令维持，Meta 在荷兰的智能眼镜销售将面临直接不确定性，其他带摄像头可穿戴设备厂商也需要重新评估录制提示、旁观者知情机制和销售合规安排。

**「社区讨论」** 评论区对裁决理由和适用范围存在分歧：有评论者引述法官意见称，若人们日常佩戴 Meta 眼镜，旁观者将不得不辨别普通眼镜与 Meta 眼镜并查看是否有指示灯；另有评论者质疑，商店和口袋中的手机也在拍摄，为何单独针对这类眼镜，并追问执法是否一致。还有评论者称，荷兰刑法对隐蔽拍摄和录音已有规定，并提到 Luxottica 与 Ray-Ban 品牌也出现在诉讼中。

**标签**: `#smart glasses`, `#privacy`, `#regulation`, `#Meta`, `#wearable cameras`

---

<a id="item-tech-news-6"></a>
### [IBM 大型机为何存续：Ars Technica 长文再获讨论](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐️ 7.0/10

这则 Hacker News 投稿重新引发了人们对 Ars Technica 2023 年一篇长文的讨论，该文介绍 IBM 大型机如何运行以及为何存续；它并非新产品或新公告。文章的核心是解释大型机架构在企业计算中为何仍具适用性，评论者则把其可靠性和设计思路与现代云基础设施作比较。现有材料没有提供文章原文，因此无法核实具体技术指标和版本细节。

hackernews · abixb · 12月24日 03:58 · [社区讨论](https://news.ycombinator.com/item?id=51032936)

**「背景」** IBM 的大型机产品线现以 IBM Z 为名，其中 LinuxONE 是面向 Linux 工作负载的同类机型；据 IBM 介绍，现行旗舰 z16 采用 Telum 处理器，集成片上 AI 推理加速与量子安全技术。Ars Technica 这篇解释性长文最初发表于 2023 年 7 月，Hacker News 上当时已有过一轮讨论，此次为再次提交。

**「人员接续与培训门槛」** 对仍依赖大型机的企业而言，人员接续是具体风险：一位评论者称相关认证课程费用高、主要面向公司而非个人，个人投入后也未必能获得岗位；与此同时，z17 周期带动 System z 收入在 2025 年第四季度同比增长 67%，显示平台仍有强劲商业表现，组织在规划运维队伍时需考虑内部培养与认证通道。

**「社区讨论」** 评论者 hinkley 认为，Kubernetes 实质上是在机架服务器上试图重新发明大型机式计算；maxwelljoslyn 转述其公司一位 Power 专家的话称，高端 Power 服务器也能承受时钟、服务处理器乃至整个 CPU 核心失效并继续运行，同时提醒这并非自己的专业领域。lizknope 询问大型机是否也用于金融之外的科研或工程计算，torcete 则指出，个人学习大型机认证的课程价格高昂、更面向公司，而且无法保证投入后能找到工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/IBM_Z">IBM Z - Wikipedia</a></li>
<li><a href="https://www.ibm.com/products/z">IBM Z Mainframe Servers and Software</a></li>
<li>IBM SWOT Analysis 2026: z17 Mainframe +67% and HashiCorp&#x27;s Record Bookings</li>

</ul>
</details>

**标签**: `#IBM mainframe`, `#systems architecture`, `#enterprise computing`, `#high availability`, `#Linux`

---

<a id="item-tech-news-7"></a>
### [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

12 月 24 日，腾讯混元发布并开源 Hy4.1 flash。该模型采用 MoE 架构，总参数 2200 亿、每个 token 激活 120 亿，支持图文输入和 100 万 token 上下文；官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点。官方公布的调用定价与 Hy4 flash 持平，旗舰 Hy4 同步更新以减少过度思考、节省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4 flash 是腾讯混元 Hy 系列中主打性价比的上一代型号，Hy4.1 flash 延续这一命名和定位，并保持定价不变。官方以 OSWorld 2.1 任务成功率作为电脑操作能力的对比指标，报告其较 Hy4 flash 提升 6.8 个百分点，同时更新旗舰 Hy4 以减少过度思考、节省 token；由于目前只有厂商自报数据，上述提升尚无独立评测佐证。

**「影响与使用提示」** 开放权重让开发者可以自行部署并评测这款电脑操作模型；但 74.9%的成功率来自腾讯自测，尚无独立评测，实际选型前应在自有办公或浏览器任务上复测，并核对 API 与旗舰 Hy4 更新后的具体行为差异。

**标签**: `#open-source models`, `#LLM`, `#mixture-of-experts`, `#computer-use agents`, `#Tencent Hunyuan`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社报道：追觅搁置 2027 年赴港上市，转向京东寻求纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士报道，追觅已搁置 2027 年赴港上市计划（前轮估值约 700 亿元），并转向京东寻求纾困。报道称，其旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元；今年 6 月地方基金审批收紧后，追觅的资金支持受阻，其内部软件显示员工人数在四个月内从约 2.3 万人减至 1.3 万人。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅以扫地机器人、吸尘器等家用电器起家，2025 年宣布进军造车。其快速扩张依赖地方政府引导基金：这类基金由地方财政出资，以换取产业项目落地；追觅旗下 Sky Factory 关联的 29 只基金中，23 只获地方政府参投，这些基金的累计承诺出资额达到 142 亿元。今年 6 月，地方基金审批收紧后，追觅的资金来源受阻。

**「影响」** 直接受影响的是参投追觅旗下基金的数十家地方国资出资方（累计承诺出资 142 亿元），以及四个月内离职的约 1 万名员工；据媒体报道，追觅部分业务曾接近停摆两个月，员工按时到岗却无工作可做，并有地方资金或参与协调复工的传闻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/%E8%BF%BD%E8%A7%85%E7%A7%91%E6%8A%80">追觅 科技 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.qq.com/rain/a/20261201A09G7C00">传 追觅 业务停摆近2个月，不少员工按时到岗却无工作可做，售后回应</a></li>

</ul>
</details>

**标签**: `#追觅`, `#地方国资基金`, `#港股IPO`, `#裁员`, `#京东纾困`

---