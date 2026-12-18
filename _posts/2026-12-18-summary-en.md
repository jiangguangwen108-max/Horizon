---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 42 items, 13 important content pieces were selected

---

**Technology News**
1. [Mistral Announces Mistral 5 Nano and Flash](#item-tech-news-1) ⭐️ 8.0/10
2. [Reported Keycloak authentication bypass enables account takeover](#item-tech-news-2) ⭐️ 8.0/10
3. [Go 1.28 reaches release candidate stage](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux kTLS &\#x27;Dirty Wrap&\#x27; Flaw Lets Local Users Escalate to Root](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenCode v2.6.0 announces Electron-to-Rune desktop and web migration](#item-tech-news-5) ⭐️ 7.0/10
6. [1Password autofill reportedly leaked names, emails, partial card numbers](#item-tech-news-6) ⭐️ 7.0/10
7. [Magnolia Launches Free European Post-Quantum Certificate Authority](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic’s Claude Conjectures Draw Debate on Validation and Grants](#item-tech-news-8) ⭐️ 7.0/10
9. [PHP Patches Legacy-Charset Shell-Escaping Bypass Enabling Command Injection](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [EU fines TikTok €1.91 billion over addictive design](#item-finance-news-1) ⭐️ 9.0/10
2. [美参议院通过法案拟禁中国汽车输美至 2042 年，外交部回应](#item-finance-news-2) ⭐️ 7.0/10
3. [Global Carbon Project forecasts 0.9% fall in China&\#x27;s emissions in 2026](#item-finance-news-3) ⭐️ 7.0/10
4. [快手因平台资质审查失职被罚没4.17亿元，并被暂停新增外卖店铺3个月](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral Announces Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral has announced Mistral 5 Nano and Flash, an incremental model-generation update for AI practitioners evaluating compact and lower-cost models. The supplied source contains no specifications, pricing, or availability details, so the announcement&\#x27;s concrete capabilities cannot be verified here. Community discussion focuses on benchmark competitiveness and parameter efficiency rather than a documented architectural change.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Background」** Mistral 5 Nano is a compact mixture-of-experts reasoning model with 7B active parameters out of 95B total and a 1M-token context window, released on December 17, 2026 alongside Mistral 5 Flash. Mistral developed the pair in close partnership with NVIDIA and the Nemotron Coalition and released Nano under the Mistral 5 Ecosystem Open Weight License, where it scores 36 on Artificial Analysis&\#x27;s Intelligence Index composite benchmark.

**「Deployment considerations」** For teams considering Mistral 5 Flash as an open-weight option, Artificial Analysis lists a 1M-token context window and text-and-image input, but also notes that the model is somewhat verbose; evaluation should therefore compare token usage per completed task rather than per-token pricing alone. Self-hosting Flash also requires accommodating a model with more than 150B parameters, according to Artificial Analysis.

**「Community Discussion」** Commenters report that Nano scores well on cybersecurity benchmarks and could run locally at 5- or 6-bit quantization, while Flash performed at the top of one commenter&\#x27;s data-analytics exam. Others argue the release shows significant parameter-efficiency gains but remains behind the price-performance Pareto frontier, citing higher output-token use by rival models.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5 . Nano and Flash | Mistral</a></li>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-nano">Mistral 5 Nano - Intelligence, Performance &amp; Price ... | Artificial Analysis</a></li>
<li><a href="https://benchable.ai/models/mistralai/mistral-5-nano-20261217">Mistral: Mistral 5 Nano - AI Model Details &amp; Benchmarks</a></li>
<li><a href="https://artificialanalysis.ai/models/mistral-5-0-flash">Mistral 5 Flash: Intelligence, Performance &amp; Price Analysis</a></li>

</ul>
</details>

**Tags**: `#Mistral AI`, `#LLM release`, `#model efficiency`, `#benchmarks`, `#open-weight models`

---

<a id="item-tech-news-2"></a>
### [Reported Keycloak authentication bypass enables account takeover](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A CERT-EU security advisory flagged on Hacker News reports an authentication bypass and account takeover vulnerability in Keycloak, an open-source identity and access management system. The supplied material does not identify affected Keycloak versions, a fixed release, or the precise conditions required for exploitation. Administrators therefore need the linked advisory or vendor guidance to determine exposure and remediation.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak is an identity and access management server whose identity brokering feature lets users authenticate through external identity providers. According to Red Hat’s CVE entry and an Ostorlab write-up, CVE-2026-127227 involves Keycloak completing a broker login flow and recording that the flow finished in the authentication session without tracking which user completed it. That gap is what allows a remote attacker with a valid brokered account to manipulate the active user in the session and log in as another local user, including a realm administrator.

**「Impact」** Deployments that configure external identity brokering are most exposed: Red Hat rates the flaw Critical for Red Hat Build of Keycloak and Red Hat Single Sign-On because an attacker with any valid brokered account can bypass authentication and log in as any local realm user, including administrators, without victim credentials or interaction. Operators running identity brokering should apply the vendor fixes for their release line rather than relying on compensating controls, since the flaw sits in Keycloak&\#x27;s broker login flow itself.

**「Community Discussion」** Commenters described the flaw as a user-switching bug affecting passkeys and federated login, and one asked whether it also applies to non-Red Hat Keycloak deployments and Apple or Google sign-ins; another said internal-only use makes it less severe. A separate commenter warned that upgrading from an old release can stall while Keycloak builds an index on a large EVENT\_ENTITY table, recommending truncating or expiring that data first.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD-CVE-2026-127227</a></li>
<li><a href="https://www.thehackerwire.com/vulnerability/CVE-2026-127227/">CVE-2026-127227: Keycloak Security Vulnerability - Exploit ...</a></li>

</ul>
</details>

**Tags**: `#Keycloak`, `#security vulnerability`, `#authentication bypass`, `#open source`, `#identity management`

---

<a id="item-tech-news-3"></a>
### [Go 1.28 reaches release candidate stage](https://go.dev/doc/go1.28) ⭐️ 8.0/10

The Go team has published the release candidate for Go 1.28, the next major version of the language, according to the release notes page linked from the item. The item carries no accompanying release text, so the specifics below come from readers&\#x27; comments about the notes rather than from the source itself; the candidate is not the final release, and no ship date is given. Commenters describe the release as large, pointing to a new \`vetfiles\` mechanism and changes in \`cmd/gofmt\`/\`go fmt\`, which a commenter says no longer rewrite ASCII quote sequences.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go 1.28 is the next major release after Go 1.27, whose release notes added response-file \(\`@file\`\) parsing to tools including compile, link, asm, cgo, cover, and pack. The Go 1.28 release notes remain marked as work in progress, and the project lists February 2027 as the expected final release date, so the candidate is not yet the final version.

**「Community discussion」** One commenter argued that \`vetfiles\` closes a &quot;massive library-usability gap&quot; by making Go&\#x27;s Analysis framework practical to share, since library authors previously had little incentive to require users to install a separate binary and repeat linting steps. Another commenter compared the newly shown composite-literal forms \(for example \`var origin Point = \{\}\` and \`var ptr \*Point = \{1, 2\}\`\) to C++ initialization rules, suggesting the syntax adds complexity; a long-time Go user instead praised Go&\#x27;s concurrency model and fast build/test cycles. These are reader opinions about the release notes, not independently confirmed facts.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/doc/go1.28">Go 1.28 Release Notes - The Go Programming Language</a></li>
<li><a href="https://go.dev/doc/go1.27">Go 1.27 Release Notes - The Go Programming Language</a></li>

</ul>
</details>

**Tags**: `#Go`, `#programming languages`, `#release engineering`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [Linux kTLS &\#x27;Dirty Wrap&\#x27; Flaw Lets Local Users Escalate to Root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini has released exploit code for CVE-2026-145930, a Linux kernel TLS \(kTLS\) flaw called &quot;Dirty Wrap&quot; that lets local unprivileged users modify read-only files in the page cache and escalate to root. The exploit was reportedly verified under default configurations on six major distribution series. The flaw affects Linux v4.20 through v7.4-rc6 and some backported kernels such as RHEL 8.10, with impacted systems including RHEL, AlmaLinux, Rocky, Oracle, and CloudLinux 8-10, Debian 12/13, and Ubuntu 24.04; RHEL/CentOS 6 and 7 are not affected, and Ubuntu 26.04 is generally difficult to exploit because it limits loading of the tls module by default. Exploitation is not remote: it requires local code execution and a loaded tls module, though a loaded host module creates a potential escape path from a default Docker container.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** kTLS handles TLS record encryption inside the kernel&\#x27;s TLS module, and &quot;Dirty Wrap&quot; abuses that path to write into page-cache pages belonging to files the attacker can only read. Juan Agustin Niccolini&\#x27;s advisory, posted to the oss-security list on December 16, states that the bug affects kernels from v4.20 \(2018\) through v7.4-rc6. AlmaLinux has already published patched kernels for versions 8, 9, and 10 in its production repositories.

**「Impact」** Administrators of affected RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8–10, Debian 12/13, and Ubuntu 24.04 hosts should treat local code execution as potentially root-equivalent, since the exploit can rewrite a read-only page-cache file such as \`su\` and gain root. Because exploitation requires the \`tls\` module to be loaded, restricting kTLS module loading where it is not needed can reduce exposure, and hosts that load it also face possible Docker-to-host escape under certain conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE-2026-145930 &quot;Dirty Wrap&quot;: Linux privilege ...</a></li>
<li><a href="https://almalinux.org/blog/2026-12-17-dirtywrap-cve-2026-145930/">Dirty Wrap (CVE-2026-145930): Patched kernels released</a></li>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27; Dirty Wrap &#x27; Exploit Lets Unprivileged Users Gain Root...</a></li>
<li><a href="https://agus.red/DirtyWrap">Dirty Wrap : any user becomes root through kTLS</a></li>

</ul>
</details>

**Tags**: `#Linux kernel security`, `#privilege escalation`, `#kTLS`, `#CVE-2026-145930`, `#container escape`

---

<a id="item-tech-news-5"></a>
### [OpenCode v2.6.0 announces Electron-to-Rune desktop and web migration](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode&\#x27;s v2.6.0 changelog announces a move from Electron to Rune, a native Rust-based desktop and web stack. A commenter who checked the performance evidence cited Windows warm-start measurements of about 14.6x for first paint \(38.1 ms versus 556 ms\) and 14.9x for input readiness \(40.0 ms versus 597 ms\), well below the 100x speedup they had been looking for.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Background」** OpenCode&\#x27;s desktop app had been built on Electron, with its embedded web UI using SolidJS, according to the project&\#x27;s release notes. In v2.6.0, both the desktop app and embedded web UI are moving to Rune, a Rust-based UI stack, and the project is also introducing opencode-native, a Rust terminal client that uses the same server included in the download.

**「Plugin migration and unverified performance claims」** Existing GUI plugins will need to be ported, since the Rune UI replaces the Electron front end and third-party coverage reports that current GUI plugins are not compatible without migration, even though sessions migrate automatically from v2.5.1. Because the startup and memory figures published with v2.6.0 are vendor claims without a stated benchmark methodology, teams should measure performance on their own workloads rather than assume the headline speedup.

**「Community discussion」** Commenters debated the broader tradeoffs: one argued that rising memory prices are reviving interest in memory-efficient native apps over bundled browser engines, while a Rust developer reported that slow compilation and large disk requirements remain practical drawbacks.

<details><summary>References</summary>
<ul>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron : Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://github.com/anomalyco/opencode/releases">Releases · anomalyco/ opencode · GitHub</a></li>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron : Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://windowsforum.com/news/opencode-2-6-drops-electron-for-rust-plugin-breakage-and-windows-wsl-fixes.457410/">OpenCode 2.6 Drops Electron for Rust: Plugin Breakage and ...</a></li>

</ul>
</details>

**Tags**: `#Electron`, `#Rust`, `#desktop applications`, `#performance`, `#open source`

---

<a id="item-tech-news-6"></a>
### [1Password autofill reportedly leaked names, emails, partial card numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

According to a Terra Security blog post, 1Password&\#x27;s browser autofill leaked names, email addresses, and partial card numbers. The available material does not establish affected versions, browser scope, severity, or whether 1Password has confirmed or fixed the issue.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Context」** Password-manager browser extensions present a menu injected into web pages to fill saved credentials and cards, and 1Password&\#x27;s autofill menu is only active while the vault is unlocked, according to Terra Security&\#x27;s write-up. One commenter who had worked with the extension said 1Password previously invoked the native desktop app for autofill but moved more of the password manager into the browser extension itself as Manifest V2 was deprecated; that is a user&\#x27;s recollection, not a vendor statement. Another commenter recalled a similar concern with Bitwarden when its vault was open, floating short auto-lock timers and clipboard clearing as mitigations.

**「Remaining exposure and remediation」** Users should update to 1Password 8.12.50.20 or later to close the leaks of partial card numbers and names, which were fixed in 8.12.48.25 and 8.12.50.20 respectively. Email addresses still leak under default settings, so updating does not fully eliminate the exposure for users who keep the autofill menu enabled.

**「Community discussion」** Commenters debated where responsibility lies: one argued that browser extensions are an unnecessary liability because they inject the password manager into an untrusted sandbox, while another, citing experience working on autofill forms, called it a failure of the browser security model rather than a 1Password-specific problem. A commenter said they stopped using 1Password&\#x27;s extension after it shifted from invoking native 1Password to running the full manager inside the extension—a change they attributed to Manifest V2 deprecation—and others noted that the demo claims to run its checks only in Chromium browsers while asking whether all browsers are affected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name , Email &amp; Card Digits</a></li>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name, Email &amp; Card Digits</a></li>

</ul>
</details>

**Tags**: `#1Password`, `#password managers`, `#browser extensions`, `#security`, `#autofill`

---

<a id="item-tech-news-7"></a>
### [Magnolia Launches Free European Post-Quantum Certificate Authority](https://blog.magnolia-ca.eu/hello/) ⭐️ 7.0/10

Magnolia has introduced a free, European-operated post-quantum certificate authority. The announcement is drawing interest for its relevance to post-quantum PKI and Merkle Tree Certificate-based issuance. No supported algorithms, validation procedures, or client-compatibility details are provided in the available material.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background」** Merkle Tree Certificates replace individually signed post-quantum certificates with batches committed to a Merkle tree, an approach that matters because post-quantum signatures make conventional certificate chains large—Geomys cites a reduction from roughly 13.3 kB to as little as 2,300 bytes. Geomys is building Magnolia as a public CA for these certificates, issuing them globally through ACME without requiring a separate sign-up.

**「Client and ACME compatibility」** For operators adopting a Merkle Tree Certificate-based CA such as Magnolia, the key compatibility issue is client-side: MTCs replace an individually signed certificate chain with a signed tree head plus an inclusion proof, so browsers and validators must support MTC-aware validation, and revocation and certificate-transparency checks must be adapted to that model. Teams automating issuance through ACME should also confirm how tree batching and tree-head publication affect when a newly issued certificate can be used.

**「Community Discussion」** One commenter argued that “post-quantum” describes the absence of a publicly disclosed classical or quantum attack, not a proof of security, citing a NIST candidate that later fell. Others discussed Merkle Tree Certificates, asking whether batched issuance would require ACME clients to poll until the next tree head and suggesting that ccTLD operators could receive intermediate certificates to distribute load and improve resilience; several also praised the team.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.magnolia-ca.eu/hello/">Magnolia, a free post-quantum CA operated in Europe</a></li>
<li><a href="https://news.lavx.hu/article/geomys-to-launch-magnolia-a-free-european-post-quantum-ca-using-merkle-tree-certificates">Geomys to launch Magnolia, a free European post-quantum CA ...</a></li>
<li><a href="https://nhimg.org/articles/post-quantum-web-authentication-shifts-from-chains-to-merkle-proofs/">Post - quantum web authentication shifts from chains to Merkle proofs</a></li>
<li><a href="https://www.sectigo.com/blog/what-are-merkle-tree-certificates-mtcs">What are Merkle Tree Certificates (MTCs)? | Sectigo® Official</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#public key infrastructure`, `#certificate authorities`, `#Merkle tree certificates`, `#TLS`

---

<a id="item-tech-news-8"></a>
### [Anthropic’s Claude Conjectures Draw Debate on Validation and Grants](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic published “Claude Conjectures,” presenting AI-generated scientific conjectures and, according to commenters quoting the program terms, grants for researchers of $120,000 in cash plus $100,000 in Claude credits per conjecture. The material frames the conjectures as evidence that AI can generate research ideas worth pursuing, but the supplied source includes no experimental validation or independent results.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「How the program works」** Claude Conjectures extends Anthropic’s molecular-biology work with Claude, in which the team used the model to generate tens of thousands of candidate discoveries; the public catalog releases the first several hundred for outside scientists to test. In the underlying workflow, Anthropic says it gives Claude up to 64,000 letters of raw DNA from public databases and asks it to identify noteworthy patterns without specialist software.

**「Impact」** For researchers who take up the awards, validation still requires wet-lab work; commenter rbartelme argues that the $120,000 cash award may not cover the cost of wet-lab consumables.

**「Community discussion」** Commenters debated whether the project shows that AI can propose useful research directions or instead highlights bottlenecks and incentives outside the model. skybrian argues that data centers cannot run biology experiments, while 6thbit warns that the grants risk becoming an “academic-laundered showroom for Big Pharma.”

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.youtube.com/watch?v=1tyywaRhWck">Introducing Claude Conjectures - YouTube</a></li>

</ul>
</details>

**Tags**: `#AI for science`, `#Anthropic Claude`, `#scientific research`, `#AI-generated ideas`, `#research funding`

---

<a id="item-tech-news-9"></a>
### [PHP Patches Legacy-Charset Shell-Escaping Bypass Enabling Command Injection](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

PHP has released a security advisory for CVE-2026-128988, a shell-escaping bypass involving legacy character sets that can lead to command injection. Fixes have been released across PHP 8.2 through 8.6, so users on those branches should update. Community discussion suggests exploitation likely requires a non-UTF-8 locale, which some legacy applications still depend on.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Why legacy charsets matter」** PHP&\#x27;s shell escaping functions are intended to neutralize shell metacharacters before a command is passed to the operating system, but they rely on PHP and the shell agreeing on character boundaries. According to Red Hat&\#x27;s summary, when the process locale uses a multibyte character set such as GBK or GB18030—or when the shell interprets the command line with a different character set than PHP—PHP can fail to escape metacharacters whose byte values are part of a multibyte character. OpenCVE lists CVE-2026-128988 as critical, with a CVSS 4.0 score of 9.2.

**「Exposure and mitigation」** Applications that pass request-controlled data to escapeshellcmd\(\), escapeshellarg\(\), or mail\(\)’s fifth argument while PHP’s LC\_CTYPE locale is a legacy multibyte encoding such as GBK, GB18030, Big5, or Shift\_JIS may allow an unauthenticated attacker to execute arbitrary commands with the PHP process’s privileges. Patching is the direct fix; the advisory notes that systems where both PHP and the shell use C or UTF-8 locales do not have the demonstrated trigger.

**「Community Discussion」** Commenters noted that non-UTF-8 locales remain in use because some legacy CJK applications mangle or crash on UTF-8 input outside ASCII or Latin-1. One reported patching six servers in about five minutes and suggested LLMs are speeding both bug discovery and patching, while another observed that seven independent reporters were credited on this bug and speculated that an AI model may have found it.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-128988">CVE-2026-128988 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-128988">CVE-2026-128988 - Red Hat Customer Portal</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to ...</a></li>
<li><a href="https://cvefeed.io/vuln/detail/CVE-2026-128988">CVE-2026-128988 - Shell escaping bypass with legacy charsets ...</a></li>
<li><a href="https://cybersecuritynews.com/php-releases-security-update/">PHP Releases Security Update for Critical RCE and SQL ...</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#security vulnerability`, `#command injection`, `#character encoding`, `#open source`

---

## Financial News

<a id="item-finance-news-1"></a>
### [EU fines TikTok €1.91 billion over addictive design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 9.0/10

The European Commission fined TikTok €1.91 billion under the Digital Services Act, its largest penalty since the law took effect, finding that infinite scrolling, autoplay and personalized recommendations pose serious risks to users, especially minors, and that TikTok did not adequately mitigate them. The Commission ordered a remediation plan by the end of May 2027, including disabling addictive features and adding rest reminders; TikTok rejected the decision as politically motivated rather than based on objective evidence and said it will appeal to the EU courts.

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act requires very large online platforms such as TikTok to assess the systemic risks their services create and take measures to mitigate them; the Commission found TikTok in breach of both obligations \(Articles 34 and 35\), with the fine split into €317 million and €1.59 billion respectively.

<details><summary>References</summary>
<ul>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>

</ul>
</details>

**Tags**: `#欧盟数字服务法案`, `#TikTok`, `#平台监管`, `#未成年人保护`, `#罚款与上诉`

---

<a id="item-finance-news-2"></a>
### [美参议院通过法案拟禁中国汽车输美至 2042 年，外交部回应](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

The U.S. Senate unanimously passed an amended connected-vehicle security bill that would bar Chinese, Russian, Iranian, and North Korean automakers from the U.S. market until at least 2042, prompting a Chinese Foreign Ministry call for Washington to stop politicizing trade; the bill now returns to the House before any presidential signature.

telegram · zaihuapd · Dec 17, 07:50

**Tags**: `#US-China trade`, `#automotive industry`, `#connected vehicles`, `#regulation`, `#national security policy`

---

<a id="item-finance-news-3"></a>
### [Global Carbon Project forecasts 0.9% fall in China&\#x27;s emissions in 2026](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

The Global Carbon Project forecasts that China&\#x27;s fossil-fuel carbon dioxide emissions will fall 0.9% in 2026 to 12.3 billion tonnes, which would be the first annual decline since 2016.

telegram · zaihuapd · Dec 17, 08:26

**「Background」** The projection cites expansion of wind, solar and electric vehicles and lower oil use, but it still expects coal emissions to rise 0.3% and notes that stimulus and coal-chemicals expansion could reverse the decline.

**Tags**: `#climate policy`, `#China emissions`, `#energy transition`, `#coal and oil demand`, `#forecasts`

---

<a id="item-finance-news-4"></a>
### [快手因平台资质审查失职被罚没4.17亿元，并被暂停新增外卖店铺3个月](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

中国国家市场监督管理总局表示，快手平台未依法对3,740家入网餐饮店铺履行资质审查义务，因此被责令暂停新增网络餐饮外卖店铺业务3个月，并被罚没共计4.17亿元人民币。市场监管总局同时称，平台法定代表人和食品安全总监被罚款合计327.29万元，相关网络餐饮店铺已全部下架。

telegram · zaihuapd · Dec 17, 10:30

**「Background」** “Ghost food delivery” refers to online food-delivery listings that operate without valid licenses or a real, inspected kitchen, so platforms are legally responsible for checking merchants&\#x27; credentials before they go live. Kuaishou&\#x27;s penalty is part of a broader series of cases in which regulators punished seven leading platforms, with combined fines and confiscations of RMB 3.597 billion.

**「Impact」** Kuaishou&\#x27;s RMB 417 million fine is small against the RMB 142.8 billion in revenue it reported for 2025, but the three-month freeze on onboarding new takeaway merchants temporarily halts its local-services expansion, and the regulator&\#x27;s pledge to deepen its food-safety cleanup means rival platforms face the same merchant-vetting scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://m.dzplus.dzng.com/share/general/0/NEWS3310005MQHIFIWYZQKDV">晚AI...</a></li>
<li><a href="https://news.qq.com/rain/a/20260325A05ZPZ00">快手发布2025四季度及全年财报：年营收同比增长12.5%至1428亿元，日活...</a></li>

</ul>
</details>

**Tags**: `#regulation-enforcement`, `#platform-economy`, `#food-delivery`, `#china-tech`, `#corporate-fines`

---