---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 49 items, 14 important content pieces were selected

---

**Technology News**
1. [Linux kTLS privilege escalation affects kernels from v4.20 onward](#item-tech-news-1) ⭐️ 9.0/10
2. [CVE-2026-86990: iOS camera permission bypass fixed in OS updates](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Announces Gemini Live 1 and Live Duplex 1 Voice Models](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Announces Gemini Titanium, a Cybersecurity-Focused Gemini Model](#item-tech-news-4) ⭐️ 8.0/10
5. [Four State Attorneys General Sue U.S. and Chinese AI Firms](#item-tech-news-5) ⭐️ 8.0/10
6. [Oracle24Shell: 24-year-old Oracle XML DB flaw allows unauth RCE](#item-tech-news-6) ⭐️ 8.0/10
7. [Chinese teams report 270 K superconductivity in high-pressure hydrides](#item-tech-news-7) ⭐️ 8.0/10
8. [Canada Passes Bill C-22; VPN Provider Windscribe Says It Will Leave](#item-tech-news-8) ⭐️ 7.0/10
9. [Anna’s Archive reportedly ends, raising preservation questions](#item-tech-news-9) ⭐️ 7.0/10
10. [PHP Prepares Critical Security Release, Details Still Unclear](#item-tech-news-10) ⭐️ 7.0/10
11. [fast.ai Essay and Hacker News Debate on AI and Problem Finding](#item-tech-news-11) ⭐️ 7.0/10
12. [MIT page lists further theorems beyond Alpöge–Anon–Claude set](#item-tech-news-12) ⭐️ 7.0/10
13. [Allstate reports sustained AI-driven attacks on its systems](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [苹果与美光达成85亿美元协议，将在美生产未来调制解调器内存](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux kTLS privilege escalation affects kernels from v4.20 onward](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 9.0/10

A newly reported Linux kernel local privilege-escalation vulnerability in the kTLS/network stack is said to affect kernels from v4.20 onward. A working public proof of concept is available, and no fixed kernel release had been announced at the time of the report. Commenters noted that Android is generally not exposed because it typically does not enable kTLS, while no information on BSD systems was available yet.

hackernews · MarcScott · Dec 17, 00:04 · [Discussion](https://news.ycombinator.com/item?id=50928210)

**「Background」** kTLS is the Linux kernel&\#x27;s mechanism for performing TLS record encryption and decryption inside kernel space rather than in user space, and it is commonly enabled by servers and libraries seeking to offload TLS processing. External writeups identify the reported flaw as CVE-2026-145930, dubbed &quot;Dirty Wrap,&quot; and describe it as allowing an unprivileged local user to overwrite the in-memory page cache of any file the user can read, which they say can yield root and, in some configurations, container escape.

**「Mitigation urgency」** Tracked as CVE-2026-145930 \(&quot;Dirty Wrap&quot;\), the public exploit lets a local user gain root, and one analysis says it can also be used to escape containers, making multi-tenant hosts especially exposed. Where kTLS is not required, threatdefence describes disabling the tls module as an interim workaround while administrators check their distributions&\#x27; fix status.

**「Community discussion」** Commenters said the proof of concept works out of the box and that the disclosure credit timeline looked odd. One argued that repeated network-stack exploits raise the question of why kTLS can change write permissions on a read-only page cache, rather than keeping that functionality out of kernel space.

<details><summary>References</summary>
<ul>
<li><a href="https://threatlandscape.io/blog/dirty-wrap-cve-2026-145930-linux-ktls-privilege-escalation">CVE-2026-145930: Dirty Wrap Linux kTLS Root Exploit</a></li>
<li><a href="https://cryptobriefing.com/linux-kernel-dirty-wrap-root-access/">Linux kernel flaw Dirty Wrap lets unprivileged users gain ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Patching and Hunting ...</a></li>
<li><a href="https://blog.redsidesecurity.com/post/dirty-wrap-new-linux-ktls-flaw-lets-unprivileged-users-gain-root-and-escape-containers">Dirty Wrap CVE-2026-145930: Linux kTLS Root Escalation ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#privilege escalation`, `#security vulnerability`, `#kTLS`, `#exploit`

---

<a id="item-tech-news-2"></a>
### [CVE-2026-86990: iOS camera permission bypass fixed in OS updates](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A security write-up describes CVE-2026-86990, an iOS camera-permission bypass in which tapping &quot;Don&\#x27;t Allow&quot; did not stop an app from accessing the camera. According to a comment quoting the article, Apple fixed the flaw on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2, and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** On iOS, apps are normally required to obtain explicit user permission before accessing the camera, and the system shows a green indicator while capture is active. CVE-2026-86990 was a CoreMedia flaw that could let a malicious app access the camera without that permission, according to vulnerability summaries indexed in October 2026.

**「Impact」** On vulnerable builds, denying camera access is not a sufficient control, so updating to the listed releases is the practical mitigation for users who rely on that prompt.

**「Community discussion」** Commenters questioned the reliability of the green camera indicator: one who said they worked on Apple&\#x27;s FaceTime team reported that it was controlled by the privileged app or process using the camera, while another cited Apple&\#x27;s secure-enclave material in saying hardware enforcement appears only on iPhone 18 and Duo. Others reported permission-adjacent surprises—apps that appeared to know a traveler&\#x27;s location without location access and a link that opened Amazon despite &quot;Don&\#x27;t Allow&quot;—though these anecdotes were not shown to involve CVE-2026-86990.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidpure.com/iphone-xs-xr-ios-18-7-11-security-fix/">iPhone XS and XR Finally Get the Exploited Flaw Fix in iOS 18 . 7 . 11 ...</a></li>
<li><a href="https://watchstack.io/intel/cve/CVE-2026-86990">CVE - 2026 - 86990 - Malicious app accesses camera ... | WatchStack.io</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#camera permissions`, `#CVE`, `#Apple`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [Google Announces Gemini Live 1 and Live Duplex 1 Voice Models](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

Google announced Gemini Live 1 and Gemini Live Duplex 1 for real-time voice agents, with access through Google AI Studio and developer APIs. Gemini Live 1 is aimed at production voice agents in AI Studio and the Gemini API, while Gemini Live Duplex 1 can be tested in AI Studio or built with over WebRTC and WebSocket via the Live Interactions API \(gemini-live-duplex-1\), with async tool calling and Google Search grounding. The announcement describes availability and capabilities but does not report independent benchmarks or measured latency.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Earlier Gemini Live stack」** Gemini Live 1 can run on the new Live Interactions API over WebRTC or WebSocket, while the existing Live API over WebSocket remains available so current partner integrations keep working. Google also describes Gemini Live Duplex 1 as its first full-duplex model, able to see, listen, and talk at the same time.

**「Impact」** For developers, the two models are reached through different routes: Gemini Live 1 through AI Studio and the Gemini API, and Gemini Live Duplex 1 through the Live Interactions API with WebRTC or WebSocket transport; teams upgrading existing voice agents therefore need to confirm which model and API their integration targets.

**「Community Discussion」** Early testers in AI Studio reported usability issues: one said audio from gemini-live-duplex-1 began lagging after a couple of minutes, with the on-screen transcript running sentences ahead of the audio, and another said gemini-live-1 with a microphone and speakers at maximum volume talked to itself and could not isolate its own voice. A third tester said a brief trial of gemini-live-1 &\#x27;seemed good&\#x27;; these are individual reports, not a consensus or independent evaluation.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1</a></li>
<li><a href="https://theresanaiforthat.com/model/gemini-live-1/">Gemini Live 1 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#voice AI`, `#developer APIs`, `#real-time agents`, `#WebRTC`

---

<a id="item-tech-news-4"></a>
### [Google Announces Gemini Titanium, a Cybersecurity-Focused Gemini Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google announced Gemini Titanium, a Gemini model focused on frontier cybersecurity. The supplied announcement provides limited technical detail, and community discussion centers on gated access and whether the model is relevant to smaller developers. The material does not establish broad availability or independently measured performance.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Gemini Titanium is a cybersecurity-focused Gemini model from Google DeepMind built for vulnerability discovery, exploit testing, patching, and red teaming, which Google frames as a defense against growing AI-driven cyberattacks. Access is restricted to a small group of partners, with the capabilities offered to other customers through Wiz, the cybersecurity firm Google acquired.

**「Access concern」** Smaller developers may not be able to use Gemini Titanium directly: commenters describe cybersecurity-focused models as requiring applications and vetting, and the supplied material gives no general-availability details.

**「Community debate」** Commenters questioned why reverse engineering would be considered riskier than penetration testing, arguing that decoding malicious scripts and executables is important for defenders. Others said gated access and vetting make cybersecurity models difficult for small startups and non-enterprise developers to evaluate or use.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#cybersecurity`, `#Google Gemini`, `#frontier AI`, `#gated access`

---

<a id="item-tech-news-5"></a>
### [Four State Attorneys General Sue U.S. and Chinese AI Firms](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire sued Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu in Rhode Island federal court, alleging that they raced to build more advanced models without adequately addressing known safety problems. The states are seeking court-ordered independent safety oversight, liability for harm caused by models, and whistleblower protections. They also applied for a preliminary injunction barring U.S. companies from training or releasing frontier models until they can show their systems are safe enough; the source does not indicate that the court has granted that request.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** The attorneys general’s case rests on the claim that frontier AI developers effectively audit themselves, deciding whether their systems are safe enough to train or release. The complaint asks a federal court to replace that self-policing with independent oversight and to hold companies liable for model-caused harms, while adding whistleblower protections.

**「Litigation Exposure and Potential Training Freeze」** If the court grants the requested preliminary injunction, the named U.S. developers—Anthropic, OpenAI, Meta, SpaceX and Alphabet—would have to pause frontier-model training and releases until they demonstrate their systems are safe, with independent safety monitors and mandatory incident disclosure attached to the order. Because the filing is only a request, the immediate consequence is litigation risk: these companies must now defend their frontier training decisions and alleged harms in federal court while the injunction is pending.

<details><summary>References</summary>
<ul>
<li><a href="https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/">Attorney General Raúl Torrez Leads Bipartisan Lawsuit Against ...</a></li>
<li><a href="https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent">Attorney General Neronha, bipartisan coalition sue AI ...</a></li>
<li><a href="https://www.unite.ai/four-state-attorneys-general-seek-halt-to-frontier-ai-model-training/">Four State Attorneys General Seek Halt to Frontier AI Model ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#tech policy`

---

<a id="item-tech-news-6"></a>
### [Oracle24Shell: 24-year-old Oracle XML DB flaw allows unauth RCE](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507 \(Oracle24Shell\), a CVSS 9.8 XML DB flaw that lets an unauthenticated attacker execute system commands over the network. The roughly 24-year-old defect is an integer underflow during HTTP authentication-header parsing that leads to an out-of-bounds write; it can be triggered through the XML DB web interface or the default port 1521 database listener and does not produce the usual failed-login audit entries. Affected releases are 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3, including Free; Oracle says 19c and 23ai should upgrade to 19.33 and 23.26.4 respectively, while 21c requires the December patch. No confirmed in-the-wild exploitation has been reported, but technical analyses and third-party exploit code are circulating.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is Oracle Database&\#x27;s built-in XML storage and HTTP access layer, reachable through web interfaces and the database listener on port 1521. The flaw was fixed in Oracle&\#x27;s December 2026 Critical Security Patch Update, released December 15, 2026, according to a technical write-up; a public proof-of-concept targets Oracle Database Free 23.26.3 and describes a 16-bit length underflow in the \`aws\` Authorization parser \(\`qmhParseAuth\`\) that produces a single-byte NUL out-of-bounds write.

**「Impact」** Administrators should patch supported databases promptly or restrict access to port 1521 and the XML DB web interface; unsupported releases such as 9.2 and 10.2 share the same underlying defect without regular fixes, so the source recommends upgrading to a supported version or strictly tightening network access.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24 Shell : A 24-Year-Old Pre-Authentication RCE in Oracle ...</a></li>

</ul>
</details>

**Tags**: `#Oracle`, `#critical vulnerability`, `#remote code execution`, `#database security`, `#patching`

---

<a id="item-tech-news-7"></a>
### [Chinese teams report 270 K superconductivity in high-pressure hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University have reported superconducting transitions at or above 270 K in high-pressure, hydrogen-rich lanthanum-scandium hydrides, with the papers published together in Nature. The team led by Liu Guangtao observed the transition in more than ten samples of the cage-like compound LaSc₂H₂₄, while Huang Xiaoli&\#x27;s team confirmed a transition at 270 K or above in a cubic La-Sc-H system. Huang&\#x27;s team also replaced hydrogen with deuterium, lowering the transition temperature by about 72 K, which the researchers say supports the role of hydrogen-atom vibrations. The reports describe a new record for the field, but the material requires high pressure, and the source does not give the pressure values or other experimental details.

telegram · zaihuapd · Dec 17, 00:46

**「背景」** 富氢化合物被视为通往更高温度超导的重要方向，因为氢原子振动被认为在其中起关键作用，但这类材料通常需要在高压下制备和测量。吉林大学这两项研究建立在马琰铭的设计思路和刘寒雨的理论预测之上；同步辐射 X 射线衍射证实，合成的 LaSc₂H₂₄ 呈六方晶体结构，与理论预测高度吻合。

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1115914353_114760">观测到270K及以上温度超导转变，我国科研团队实现氢基超导新突破_材料...</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#research`, `#Nature`

---

<a id="item-tech-news-8"></a>
### [Canada Passes Bill C-22; VPN Provider Windscribe Says It Will Leave](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

Canada has passed Bill C-22, according to a Hacker News post that relies on a Canadian Civil Liberties Association alert describing the law as letting the government order any digital service — messaging apps, smart-home devices, laptops, or phones — to build in surveillance capabilities without judicial authorization. The post says such obligations can be imposed in secret and could require companies to track location, contacts, and app usage and retain the data for up to six months, and that all opposition parties voted against the bill. Canadian VPN provider Windscribe responded by announcing it will not comply and is leaving Canada. The specifics of the powers described come from the CCLA&\#x27;s advocacy framing rather than the bill text, and the submission is a secondary summary rather than primary reporting.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Bill C-22 was introduced in the House of Commons in March 2026 and had reached third reading by June 2026. Its Part 2 enacts the Supporting Authorized Access to Information Act, which establishes a framework to ensure electronic service providers can facilitate authorized access to information under the Criminal Code or the Canadian Security Intelligence Service Act.

**「Windscribe exits Canada」** Windscribe, the Canadian VPN provider that said it would not comply with Bill C-22, is moving its headquarters out of Canada while expecting its VPN service and no-logs policy to remain unchanged. Customers will therefore be dealing with a provider under a different legal jurisdiction and should confirm where the company is based and which law governs its data once the move is complete.

**「Community Discussion」** Commenters argued that mandated access is itself an attack surface, with one citing reports that Salt Typhoon reached AT&amp;T and Verizon through CALEA wiretap systems, and another predicting that the bill&\#x27;s harshest provisions will face challenges under Section 8 of the Charter of Rights and Freedoms. Yegor of Windscribe wrote that C-22 was tabled in March and moved through the House and Senate with little media or public attention, urging people to follow legislation early; a separate commenter asked, without a clear answer, whether the bill could compel a Canada-based entity such as Tailscale to hand over data from users abroad.

<details><summary>References</summary>
<ul>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/third-reading">Government Bill (House of Commons) C-22 (45-1) - Third ...</a></li>
<li><a href="https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/first-reading">Government Bill (House of Commons) C-22 (45-1) - First ...</a></li>
<li><a href="https://windscribe.com/blog/windscribe-is-leaving-canada/">Windscribe is Leaving Canada</a></li>
<li><a href="https://www.iphoneincanada.ca/2026/12/16/windscribe-vpn-leaving-canada-bill-c22/">Windscribe VPN Is Leaving Canada Over Carney’s Spy Bill</a></li>
<li><a href="https://www.ctvnews.ca/world/article/canadian-tech-company-leaving-country-over-liberal-lawful-access-bill/">Canadian tech company leaving country over Liberal &#x27;lawful ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#policy`, `#security`, `#Canada`

---

<a id="item-tech-news-9"></a>
### [Anna’s Archive reportedly ends, raising preservation questions](https://annas-archive.gl/) ⭐️ 7.0/10

A Hacker News submission titled “The end of Anna’s Archive” reports that the shadow library has shut down, but the supplied item contains no primary source, shutdown date, or operator statement. The reported loss affects researchers and general readers who used the archive to locate books and academic papers. Commenters describe it as a widely valued resource and debate what its disappearance means for access and preservation.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**「Background」** Anna&\#x27;s Archive launched in 2022 as a search engine for shadow libraries, indexing records from Z-Library, Sci-Hub, and Library Genesis and linking users to third-party sources. It had faced legal action and blocking measures over alleged copyright infringement before the reported December 16, 2026 shutdown; the operators said they were locked out of their servers and most donations in what they characterized as an apparent enforcement action.

**「Impact」** People who relied on Anna’s Archive as a single search point will need to use separate services; commenters name Z-Library, Libgen, and WeLib as partial alternatives. Preservation of the material is not assured by the reported shutdown, because continued access depends on whether copies held on private servers and torrents keep being seeded.

**「Community discussion」** One commenter invoked David Graeber’s argument that informal and sometimes illegal systems arise when formal institutions underserve people, framing the archive’s loss as a blow to such access. A contributor reported spending about €11,000 on server hardware and roughly €100 a month on electricity to store and seed archive material, while another said poor torrent categorization had discouraged participation.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/">Anna&#x27;s Archive Shuts Down Following Apparent Enforcement ...</a></li>

</ul>
</details>

**Tags**: `#digital preservation`, `#shadow libraries`, `#copyright`, `#torrents`, `#open access`

---

<a id="item-tech-news-10"></a>
### [PHP Prepares Critical Security Release, Details Still Unclear](https://www.php.net/archive/2026.php) ⭐️ 7.0/10

The PHP project has an upcoming critical security release, according to the PHP.net archive entry, but the supplied item provides no affected versions, vulnerability descriptions, or release date. The fix is not yet described as available, so administrators cannot yet determine their exposure. Operators running PHP will need to watch for the advisory and assess whether their deployments are affected once details are published.

hackernews · xd · Dec 16, 19:56 · [Discussion](https://news.ycombinator.com/item?id=50925121)

**「Background」** The prior PHP security round in November 2026 fixed seven critical vulnerabilities across session handling, the engine, the date extension and PHP-FPM; researchers highlighted a PHP-FPM request-smuggling bug as the most direct route to code execution. The PHP project has slated the next critical release for 17 December 2026, between 14:00 and 14:30 UTC, for issues affecting every supported version.

**「Impact」** PHP operators should inventory their deployed runtime versions and monitor PHP.net security announcements, because the supplied notice does not identify which versions are affected or whether default configurations are exposed.

**「Community Discussion」** Commenters focus on patching fatigue: one says recurring critical PHP releases make self-hosting unsustainable, citing slow Ubuntu updates and unclear timing for the official Nextcloud Docker image. Another comment notes that issues rated critical require either a non-default configuration or uncommon setups.

<details><summary>References</summary>
<ul>
<li><a href="https://www.updatephp.com/php-security-release-17-december-2026">PHP Security Release 17 December 2026: Versions, Fixes and ...</a></li>
<li><a href="https://www.upwind.io/blog/php-critical-vulnerabilities-affected-versions-and-mitigations">PHP Critical Vulnerabilities: Affected Versions and ...</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#security`, `#vulnerability`, `#open source`, `#software releases`

---

<a id="item-tech-news-11"></a>
### [fast.ai Essay and Hacker News Debate on AI and Problem Finding](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

fast.ai published an essay arguing that current AI may undermine decades of research on effective problem solving, particularly the human work of identifying which problems to solve. On Hacker News, commenters questioned that framing and conclusion: one argued the essay actually shows AI neglecting that research rather than eroding it, while others said AI remains a useful collaborator when a person supplies direction and iterates on hypotheses. The item is contested commentary, not a product release or independently measured result.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Background」** The essay, published December 9, 2026 by fast.ai&\#x27;s Rachel Thomas, draws on problem-solving research from biology, art, and industrial design, and argues that this research contradicts the current direction of AI development. As commenters summarize the piece, that tradition emphasizes time spent exploring and reframing a problem before committing to a solution, whereas current AI models are built to take a well-defined problem with clear constraints and output an answer.

**「Practical consequence」** For teams using AI coding assistants, the practical takeaway from the debate is that problem framing remains a human responsibility: commenters argue current models are built to produce solutions for well-defined problems with clear constraints, so users who skip the work of identifying the right problem are unlikely to get good results. Those willing to guide the process report that frontier models&\#x27; broad background knowledge makes them effective collaborators for exploring and checking candidate hypotheses.

**「Community Discussion」** Several commenters argued that AI still needs human guidance to identify the right problem, with one describing productive back-and-forth with models as resembling collaboration with colleagues. Others disputed the essay&\#x27;s framing: one said the title reverses its argument and that the essay instead exposes a flaw in how AI is built, while another said models can be effective problem-finding collaborators and the issue is not &quot;AI per se.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#problem solving`, `#software engineering`, `#education`, `#Hacker News`

---

<a id="item-tech-news-12"></a>
### [MIT page lists further theorems beyond Alpöge–Anon–Claude set](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) ⭐️ 7.0/10

A supplementary MIT-hosted page lists further theorems beyond the set of 41 attributed to Alpöge–Anon–Claude. The supplied material contains only the theorem list and gives no methodology, verification, or peer-review details, so the page does not by itself establish how the additional results were produced or checked.

hackernews · throwway262515 · Dec 16, 19:15 · [Discussion](https://news.ycombinator.com/item?id=50924467)

**「Background」** The supplementary page extends an earlier set of 41 Lean proofs attributed to Alpöge, “Anon,” and Claude for the abc and Vojta conjectures. MIT mathematician Andrew Sutherland’s verification page reports that all checks finished, with each project built in a sandbox, its theorems compared against the published statements, and the results rechecked by several independent proof checkers.

**「Community discussion」** Commenters debated what machine-produced results mean for mathematics: gavinray claimed that Neon \(xhigh\) had predicted several of the theorems and shared a generated list of extrapolations, while synthiacipher invoked Terence Tao&\#x27;s comparison of machine-produced punchlines that still require hundreds of pages of setup to be understood. Others asked whether such systems generate new conjectures and noted that very large numeric bounds appear in pure-mathematics proofs even before recent AI work.

<details><summary>References</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge – Anonymous – Claude Lean proofs</a></li>
<li><a href="https://sysnote.net/news/alpoge-s-abc-and-vojta-lean-proofs-pass-sutherland-s-checks-for-all-41-statement">Alpöge &#x27;s abc and Vojta Lean proofs pass... — sysnote</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#automated theorem proving`, `#LLM research`, `#number theory`, `#Hacker News`

---

<a id="item-tech-news-13"></a>
### [Allstate reports sustained AI-driven attacks on its systems](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate&\#x27;s service update discloses that the insurer has faced almost continuous automated and AI-driven attacks against its systems. The notice says Allstate reversed late fees and reinstated policies that had expired so customers would not be financially harmed or left unprotected, and that it will remediate further losses if customers were impacted. The source is a service notice with limited technical detail and does not identify the attackers, affected systems, or attack volume.

hackernews · deroe · Dec 16, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50921788)

**「Background」** Internet-exposed corporate systems have long been probed continuously by automated scanners and credential-stuffing bots, and AI tooling is increasingly part of that traffic. Anthropic&\#x27;s September 2026 threat-intelligence report, describing actors disrupted between December 2025 and August 2026, documented AI integration across the attack lifecycle and noted that most of the intrusions it studied began with compromised credentials.

**「Customer remedies and defense implications」** Allstate says it reversed late fees, reinstated policies that had expired, and pledged to remediate further losses for customers impacted by the attack, extending remedies even to those whose issues were unrelated to operational disruption. In the discussion, practitioners reported that persistent bots are increasingly getting past enterprise edge firewalls such as Cloudflare&\#x27;s and that vulnerability discovery and exploitation are becoming more automated, suggesting edge filtering alone may not be a sufficient control.

**「Community Discussion」** Commenters working with both small retailers and large enterprises said bots are persistent, increasingly able to get past Cloudflare&\#x27;s enterprise edge defenses in many cases, and are being used to discover and exploit vulnerabilities dynamically; one predicted a shift toward runtime AI defense in 2027. Another commenter argued that public-facing systems have been attacked continuously for decades, questioning whether AI changes the underlying security situation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/threat-intelligence-report-september-2026">Countering misuse of AI : September 2026 / Anthropic \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-driven attacks`, `#bot traffic`, `#enterprise security`, `#incident disclosure`

---

## Financial News

<a id="item-finance-news-1"></a>
### [苹果与美光达成85亿美元协议，将在美生产未来调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 8.0/10

苹果与美光宣布达成一项价值85亿美元的协议，美光将从2028年起在弗吉尼亚州马纳萨斯（Manassas）工厂为苹果生产用于其自研5G调制解调器的LPDDR5X内存，生产预计持续至下个十年。美光还将额外投资至少10亿美元扩建该工厂，使其在弗吉尼亚州的投资总额超过35亿美元；该项目预计可支持逾3100个岗位。

telegram · zaihuapd · Dec 16, 15:15

**「背景」** Apple 正在开发自己的 5G 蜂窝调制解调器——连接设备与移动网络的芯片——作为构建端到端美国国内半导体供应链努力的一部分。

**「Impact」** The agreement gives Micron&\#x27;s Manassas plant a long-term anchor customer extending into the next decade, underpinning more than 3,100 manufacturing and community jobs in Virginia.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fool.com/investing/2026/12/16/why-apples-8-5-billion-deal-matters-for-micron/">Why Apple &#x27;s $ 8 . 5 Billion Deal Matters for Micron | The Motley Fool</a></li>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron and Apple Expand Partnership with American-made Memory</a></li>
<li><a href="https://investors.micron.com/news/press-release/2026/Micron-and-Apple-Expand-Partnership-with-American-made-Memory/default.aspx">Micron Technology, Inc. - Micron and Apple Expand Partnership ...</a></li>

</ul>
</details>

**Tags**: `#Apple`, `#Micron`, `#semiconductor manufacturing`, `#U.S. supply chain`, `#5G modems`

---