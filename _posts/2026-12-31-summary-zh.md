---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 37 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [NIST 加速后量子密码迁移时间表](#item-tech-news-1) ⭐️ 7.0/10
2. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-2) ⭐️ 7.0/10
3. [Terminal Graphics Kit 支持终端内联渲染图形内容](#item-tech-news-3) ⭐️ 7.0/10
4. [40C3 演讲：转义序列如何泄露终端指纹](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-5) ⭐️ 7.0/10
6. [小米发布 Xiaomi-Robotics-2，称可连续作业 20 小时](#item-tech-news-6) ⭐️ 7.0/10
7. [L2 组合驾驶辅助首个强制性国标 2027 年实施](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX 被指用 Anthropic 模型训练 Grok 遭切断访问](#item-tech-news-8) ⭐️ 7.0/10
9. [开源工具 nv-uefi-unlocker 经 UEFI 临时解锁 RTX 40 系锁核](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [市场监管总局出台外卖补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10
2. [工信部、市场监管总局现场督导车企与电池企业优化供应商账期](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 加速后量子密码迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的“密码算法迁移”项目页面更新了从现行公钥算法迁往后量子密码的弃用与禁用时间表，面向需要为 SSH、JWT、TLS 等长期依赖做安全规划的开发者和运维团队。美国国家安全局等五家机构于 12 月 30 日发表联合声明，呼吁加速后量子迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为现已弃用，并规定在 2027 年 12 月 31 日后禁用。评论者引用页面内容称，RSA 与 P-384 及以上椭圆曲线将在 2028 年 12 月 31 日后弃用，但该页面是迁移路线图，并不代表已经发生算法攻破或后量子方案已经交付。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 此前已在 2026 年 10 月发布《Transition to Post-Quantum Cryptography Standards》（NIST IR 8547），正式给出从抗量子算法过渡的官方路线与时间表，并为联邦机构及制定量子就绪规划的技术提供方给出迁移活动指引。此次 2026 年 12 月 30 日的联合声明则在此基础上明确提出加速迁移，NIST 同步提前了弃用与禁用相关算法的期限。

**「影响」** 对仍在用 P-256 及更小椭圆曲线的组织而言，直接后果是证书、SSH 密钥和 TLS 配置必须按 NIST 的时间表盘点并替换：小于 384 位的曲线已被弃用，并在 2027 年 12 月 31 日后禁止使用，RSA 与 P-384 及以上曲线的椭圆曲线密码则被列为 2028 年 12 月 31 日之后的弃用对象，密钥与证书生命周期管理将被迫提前。需要区分的是，NSA、CISA 与白宫国家网络总监办公室在联合声明中表示，相关进展并未构成即时且广泛分布的威胁，并要求业界加快升级，因此当前公布的仍是合规与规划期限，而非已确认的攻击能力。

**「社区讨论」** 评论者对时间表是否足够激进存在分歧：有人引用 NIST 页面称 P-384 及以上曲线要到 2028 年底才弃用，认为在威胁快速变化的当下这个窗口过长；也有人推测针对 256 位椭圆曲线的进展更可能来自经典攻击，并认为目前细节仍不足以判断五机构声明是否意味着量子计算方面的突破。另有评论者指出，除了期限之外，本次更新最值得注意的变化是要求彻底转往后量子算法，而不仅是换用更大的椭圆曲线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547">Transition to PQC Standards | NIST IR 8547 | CSRC</a></li>
<li><a href="https://pkic.org/2026/12/06/post-quantum-cryptography-is-now-a-board-matter/">Post - Quantum Cryptography Is Now a Board Matter | PKI Consortium</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立浏览器引擎 Ladybird 已发布 Windows alpha 版，Windows 用户现在可以试用这一从零构建、非 Chromium 的引擎。此次发布属于面向新平台的早期 alpha 移植，尚非稳定版；现有信息未披露具体版本号、系统要求或功能范围。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写的独立浏览器引擎，由非营利的 Ladybird Browser Initiative 开发。此前其 alpha 版本已面向 macOS 和 Linux 发布，此次 Windows 构建使该引擎覆盖三大桌面平台。

**「影响」** 对希望避开 Chromium 单一引擎的 Windows 开发者和用户而言，现在可以在该平台评估 Ladybird 的嵌入与渲染表现；其早期 alpha 定位意味着兼容性和稳定性仍需实测。

**「社区讨论」** 有评论者认为 Ladybird 的性能、运行时体积、API 和许可证适合嵌入，并已将其用作终端图形框架的渲染后端；也有人报告在 macOS 上部分 canvas 密集站点和 WASM 乐器延迟高于 Chrome，但强调这是从零实现的早期成果。另有用户给出实测内存占用：启动时约 112MB，打开多个重型站点后约 1.5GB，并称关闭后内存会回落。

<details><summary>参考链接</summary>
<ul>
<li>Ladybird is now available for Windows - Ladybird</li>
<li>Ladybird brings its from-scratch browser engine to Windows in first alpha - SiliconANGLE</li>

</ul>
</details>

**标签**: `#browser-engines`, `#ladybird`, `#open-source`, `#windows`, `#web-platform`

---

<a id="item-tech-news-3"></a>
### [Terminal Graphics Kit 支持终端内联渲染图形内容](https://www.tgk.dev/) ⭐️ 7.0/10

Terminal Graphics Kit（tgk）是面向 TUI 与终端 coding agent 的图形渲染框架，作者在讨论中介绍其可在终端内联呈现全动态图形和混合 UI。项目目前实现了两条管线：Ladybird 负责进程外渲染网页内容、WebGL/WebGPU、图片和视频，wgpu 用于构建高效的终端/UI 混合应用。它可把图形控件与普通终端文本渲染混合，并支持在终端文字下方绘制。该项目仍处于早期阶段，以上能力来自项目方介绍，未见独立评测或版本兼容性说明。

hackernews · Rezo · 12月30日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51123381)

**「项目背景」** 此前的报道已介绍过 Terminal Graphics Kit 的早期形态，即用 Ladybird 渲染网页、图表与 WebGL 内容，或用 wgpu 在 GPU 上绘制，也支持直接推送 RGBA 像素。项目在 GitHub 上已发布 0.2.0，其中 wgpu 被描述为原生运行于 Vulkan、Metal、D3D 与 OpenGL 的跨平台图形 API。此次作者在讨论中进一步说明，当前实现的两条管线分工明确：Ladybird 负责进程外的网页、WebGL/WebGPU、图片与视频渲染，wgpu 则用于构建把图形控件与普通终端文字混合、甚至可以绘制在终端文字下方的混合应用，并面向终端编码代理场景。

**「影响」** 对终端 agent 与 TUI 开发者来说，这类能力可让图形预览、WebGL/WebGPU 内容和控件直接出现在文本工作流中，而不必另开独立 GUI 窗口；但项目尚处早期，采用前仍需确认其成熟度与实际集成方式。

**「社区讨论」** 有评论者质疑必要性，认为普通 GUI 或通过 SSH 端口转发已能解决，何必把非文本内容塞进文本界面；也有人认为图形界面正变得更像终端，因此终端更像 GUI 的探索有价值。另有评论认为终端 coding agent 集成是亮点，并提到面向类似目标的 Pixel 库。

<details><summary>参考链接</summary>
<ul>
<li>tgk: Terminal Graphics Kit</li>
<li>Terminal Graphics Kit | Hacker News</li>
<li>Release tgk 0.2.0 · terminal-graphics/tgk · GitHub</li>

</ul>
</details>

**标签**: `#terminal graphics`, `#TUI`, `#WebGPU`, `#wgpu`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [40C3 演讲：转义序列如何泄露终端指纹](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 的一场演讲探讨了终端模拟器在收到精心构造的转义序列时会泄露多少信息，以及如何利用这些响应识别终端软件。该议题涉及终端模拟器的隐私与安全边界，面向终端用户、开发者及安全研究者。目前公开内容为演讲视频，没有配套文字稿。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端程序通常依赖 TERM 环境变量（如 xterm-256color、screen-256color）声明自身支持的转义序列与色彩能力，例如 tmux 需将默认终端设为 screen-256color 并配合导出 TERM 才能启用 256 色。这意味着终端会响应程序发来的查询序列并回传信息，评论者提到的光标位置报告（CPR）自动回复就属此类，其延迟也可用于推断终端软件。本次 40C3 演讲由 Ryan Castellucci 主讲，正是系统检验终端模拟器在接收大量精心构造的转义序列时会泄露哪些信息。

**「影响」** 对连接不受信任程序或远程主机的用户而言，终端对转义序列的自动回复可能暴露所用模拟器的类型；终端开发者因此需要评估能力查询等自动响应是否可被用于指纹识别，并在兼容性与隐私之间作出取舍。

**「社区讨论」** 有评论者报告，其多年研究通过 Unicode 宽度测量和光标位置报告（CPR）的响应延迟来识别不自报身份的终端，并给出了 ttyscan 等项目地址；也有人认为依赖启发式自动探测 256/24 位 ANSI 能力并不可靠且构成隐私侵犯，更好的做法是展示输出后询问用户。另有评论者提出实用场景：字符画编辑器 Durdraw 若知道用户所用字体，就能更准确地导出 PNG/GIF；还有人询问演讲中的指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#escape-sequences`, `#conference-talk`

---

<a id="item-tech-news-5"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑，面向需要迭代修改图像的开发者和团队。官方称，该模型经过 100 轮以上编辑仍能保持像素级一致，可参考最多 10 张图像，并原生输出 RGBA 透明图像、支持数十种语言文本渲染。公布的按张计费价格为：输入每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。上述能力与一致性表现均来自 Qwen 的发布说明，目前未见基准测试、架构细节或独立验证。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 此前已推出图像生成与编辑模型，本次发布的 Qwen-Image-3.5 属于该产品线的新一代版本。据腾讯新闻报道，官方将其在推理速度、指令理解和一致性保持等方面的表现与上一代作对比；另有报道提到，该模型在 Arena 单图编辑榜单获得 1481 分、位列全球第二。

**「对开发者的影响」** 按张计费的 API 让开发者可按需接入多轮编辑、最多 10 张参考图和 RGBA 透明输出，但第三方资料显示 Qwen-Image-3.5 为闭源模型且暂无独立公开榜单数据，因此官方宣称的速度与视觉一致性提升仍需以自身业务场景实测为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.cloud.tencent.com/article/2826195">阿里千问图像模型 Qwen-Image-3.5 发布：百轮编辑不跑偏，附 API 调用...</a></li>
<li><a href="https://news.qq.com/rain/a/20261230A0DS8L00">单图编辑国模第一！Qwen-Image-3.5来了_腾讯新闻</a></li>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://www.datalearner.com/ai-models/pretrained-models/qwen-image-3-5">Qwen - Image - 3 . 5 价格、Token Plan Credits 与规格</a></li>

</ul>
</details>

**标签**: `#Qwen-Image-3.5`, `#图像生成与编辑`, `#多轮编辑`, `#模型发布`, `#API定价`

---

<a id="item-tech-news-6"></a>
### [小米发布 Xiaomi-Robotics-2，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，并称其是国内首个“真实场景开箱即用”的具身模型。小米称，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂的拆料箱工位，它驱动两台机器人连续 20 小时自主作业，累计折叠 3,294 个料箱。小米还表示，该模型用五分之一微调数据即可达到上一代使用全量数据时的表现，并计划开源模型及提供 API 服务。上述指标和部署均为厂商说法，目前尚未发布模型权重或 API，也没有第三方评测可供验证。

telegram · zaihuapd · 12月30日 11:40

**「背景：具身模型与发布状态」** 具身模型通常把视觉、语言等感知输入与机器人动作控制结合起来，使机器人能在真实物理环境中直接执行任务，而不只处理文本或图像。小米此次以汽车工厂拆料箱工位作为连续作业场景，并称微调数据量降至上一代的五分之一；但模型权重和 API 目前仍是计划开放，相关性能指标也属于厂商自述。

**「影响」** 对计划采用具身模型的开发者而言，小米承诺的开源和 API 服务意味着未来可能无需从头训练即可接入；但模型权重、接口文档和授权条件均未公布，当前无法评估兼容性，也无法复现其数据效率声明。

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#foundation models`, `#open source`

---

<a id="item-tech-news-7"></a>
### [L2 组合驾驶辅助首个强制性国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）这一强制性国家标准将于 2027 年 1 月 1 日起实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，并按功能分为基础单车道、基础多车道和领航驾驶辅助三类。标准还明确了驾驶员状态检测、人机交互和驾驶员与系统的责任边界，并将施工区域识别与响应、环岛通行等国内典型道路场景纳入试验场景，同时规定数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 据此前报道，该标准由工业和信息化部组织制定并归口、经市场监管总局（国家标准化管理委员会）批准发布，当时已明确拟于 2027 年 1 月 1 日起实施；12 月 30 日的公告则正式确认了这一实施日期。标准所称“组合驾驶辅助系统”，指驾驶人在持续观察、接管车辆的前提下由系统承担部分动态驾驶任务的功能。

**「影响」** 提供 L2 组合驾驶辅助功能的汽车企业需在 2027 年 1 月 1 日前调整驾驶员监测、人机交互和数据记录等相关设计，并按三类功能满足标准规定的试验场景要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260701A07LSK00">GB 47955 - 2026 ...</a></li>
<li><a href="https://www.jjckb.cn/20260702/44ab775665554a4eb82576789021591b/c.html">jjckb.cn/20260702/44ab775665554a4eb82576789021591b/c.html</a></li>
<li><a href="https://jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml">jxt.hubei.gov.cn/bmdt/rdjj/202607/t20260713_5975299.shtml</a></li>

</ul>
</details>

**标签**: `#自动驾驶`, `#L2辅助驾驶`, `#智能网联汽车`, `#汽车安全标准`, `#法规政策`

---

<a id="item-tech-news-8"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok 遭切断访问](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士的说法，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok，Anthropic 高管得知后向 SpaceX 提出异议。随后 SpaceX 立即关闭员工对 Anthropic 模型的访问，并叫停涉及数百名员工训练 Grok 的项目，特斯拉工程师的访问也在同期被切断。几天后特斯拉和部分 SpaceX 工程师恢复访问，但参与 Grok 训练者被永久切断访问。上述说法来自未具名知情人士，当前材料仅为对该报道的简短转述，相关指控未获独立证实。

telegram · zaihuapd · 12月30日 15:59

**「背景」** Grok 是马斯克旗下 xAI 的聊天机器人，Claude 则是 Anthropic 的商用大模型。此次报道的关键争议在于，马斯克旗下公司的工程师能否将 Anthropic 的模型用于训练 Grok，而非仅将其作为普通工具使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#Anthropic`, `#Grok/xAI`, `#model licensing`, `#SpaceX/Tesla`

---

<a id="item-tech-news-9"></a>
### [开源工具 nv-uefi-unlocker 经 UEFI 临时解锁 RTX 40 系锁核](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 上的开源工具 nv-uefi-unlocker 通过 UEFI 阶段修改临时寄存器，重新启用多款 RTX 40 系显卡中被软屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。据来源引述的社区实测，RTX 4050 移动版核心数增加 20% 至 3072 个，跑分提升 13%，并接近 RTX 4060 的水平；RTX 4080 可解锁后追平 RTX 4080 Super，RTX 4090 核心数则增至 16896 个。该工具无法绕过物理熔断，显存规格保持不变，使用时还需调整安全启动设置，因此来源仅建议硬核玩家尝鲜。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 显卡“开核”通常依赖刷写 VBIOS 或硬件改造，而 nv-uefi-unlocker 采用另一条路径：在 Windows 引导的 UEFI 阶段、NVIDIA 显卡驱动加载前修改 GPU 行为，无需刷写 VBIOS，断电后即恢复原状。该项目面向 RTX 20 至 40 系，可通过 USB 启动使用，此次 RTX 40 系的解锁即建立在这一预驱动机制之上。

**「实际影响」** 受影响显卡的用户可能在调整安全启动设置后获得额外算力，但上述性能数据来自社区测试而非独立验证，且由于显存规格不变，核心数提升并不等于整体性能按比例增长，断电即失效也意味着该改动不适合长期或生产环境使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU ...</a></li>
<li><a href="https://wccftech.com/new-nvidia-uefi-gpu-unlocker-brings-up-to-75-higher-ai-compute-performance-to-rtx-20-30-40-series-gpus-on-windows/">New NVIDIA UEFI GPU Unlocker Brings Up To 75% Higher AI...</a></li>
<li><a href="https://github.day/resources/nv-uefi-unlocker">nv - uefi - unlocker : UEFI pre-driver NVIDIA GPU unlocker for Windows...</a></li>

</ul>
</details>

**标签**: `#GPU unlocking`, `#RTX 40 series`, `#UEFI`, `#open-source hardware tools`, `#hardware hacking`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局出台外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内经营者参加补贴活动，也不得要求商家或外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局曾于 2026 年 6 月 17 日就《外卖平台补贴行为规范十条（征求意见稿）》公开征求意见，至 7 月 17 日结束；草案已提出禁止平台以长期、大额补贴排除竞争，并要求商家自愿参与、不得被强制承担补贴成本。

**「影响」** 该规范直接约束外卖平台的补贴活动，限制平台以长期、大额补贴排除、限制竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>

</ul>
</details>

**标签**: `#中国监管`, `#外卖平台`, `#平台经济`, `#灵活就业`, `#消费者权益`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局现场督导车企与电池企业优化供应商账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近日组织专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展现场督导调研，检查货款支付方式、管理机制和实际付款周期，并督促落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车和动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，要求大型企业自货物、工程、服务交付之日起 60 日内支付款项；同年 6 月，包括比亚迪、上汽、赛力斯在内的 17 家车企曾公开承诺将供应商账期压缩至 60 天以内。此次现场督导是对这些要求落实情况的检查。

**「影响」** 若督导和公开评估机制落地，汽车与动力电池供应链上的中小供应商的回款透明度和现金流将直接受到影响。

<details><summary>参考链接</summary>
<ul>
<li>修订后的《保障中小企业款项支付条例》6月1日起施行——中小企业“钱袋子”更有保障-政策一点通-深圳市发展和改革委员会网站</li>
<li><a href="https://news.qq.com/rain/a/20250611A068NN00">17家车企给出“60天账期”承诺，内部人士：具体还要看执行细节</a></li>

</ul>
</details>

**标签**: `#China industrial policy`, `#auto industry`, `#supply chain finance`, `#SME payments`, `#regulatory supervision`

---