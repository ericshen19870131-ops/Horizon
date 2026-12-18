---
layout: default
title: "Horizon Summary: 2026-12-18 (ZH)"
date: 2026-12-18
lang: zh
---

> 从 47 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Linux kTLS 漏洞“Dirty Wrap”公开利用代码，本地用户可提权至 root](#item-tech-news-1) ⭐️ 7.5/10
2. [Mistral 5 系列发布 Nano 与 Flash,社区称进步明显](#item-tech-news-2) ⭐️ 7.0/10
3. [Terra Security 称 1Password 自动填充会向网页泄露姓名、邮箱和部分卡号](#item-tech-news-3) ⭐️ 7.0/10
4. [Keycloak 曝认证绕过/账户接管漏洞，细节与修复版本待核实](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 推出 Claude Conjectures:AI 生成科学猜想并资助学界验证](#item-tech-news-5) ⭐️ 7.0/10
6. [Go 1.28 发布候选版上线,据评论涉及 vet 与 gofmt 变化](#item-tech-news-6) ⭐️ 7.0/10
7. [PHP 安全公告：旧式字符集可绕过 shell 转义并导致命令注入](#item-tech-news-7) ⭐️ 7.0/10
8. [欧盟依据 DSA 对 TikTok 罚款 19.1 亿欧元，TikTok 将上诉](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [芝加哥联储主席古尔斯比:AI 投资热潮或推高通胀](#item-finance-news-1) ⭐️ 7.0/10
2. [美参议院通过网联汽车法案，拟禁中国等四国车企至 2042 年](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux kTLS 漏洞“Dirty Wrap”公开利用代码，本地用户可提权至 root](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 7.5/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 TLS 子系统（kTLS）漏洞“Dirty Wrap”（CVE-2026-145930）的利用代码。据报道，本地普通用户可借此修改页缓存中的只读文件并提权至 root，并已在 6 个主要发行版系列的默认配置下验证成功。受影响范围为 Linux v4.20 至 v7.4-rc6 的未修复版本以及部分向后移植内核（如 RHEL 8.10），包括 RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10、Debian 12/13 和 Ubuntu 24.04。RHEL/CentOS 6、7 不受影响；Ubuntu 26.04 默认限制加载 tls 模块，通常难以利用。该漏洞无法直接远程利用，需要本机代码执行权限且 tls 模块已加载。

telegram · zaihuapd · 12月17日 03:32

**「背景」** kTLS 是 Linux 内核中让应用程序把 TLS 加解密交给内核处理的子系统，Dirty Wrap 所在的存在缺陷的代码可追溯到 2018 年的 v4.20。页缓存是内核在内存中缓存磁盘文件内容的区域，因此能篡改只读文件的页缓存，就可能影响系统后续读取或执行这些文件。oss-security 的披露称，所有受支持的稳定分支都已在 2026 年 12 月 14 日发布修复，管理员应核对自己发行版的内核更新状态。

**「影响」** 对多用户服务器、共享主机和容器宿主机而言，拥有普通本地权限的攻击者可能升级为 root。若宿主机加载了 tls 模块，还存在从默认 Docker 容器逃逸的风险。管理员应核对内核版本与发行版安全公告，及时安装修复或向后移植补丁；在补丁就绪前，可检查是否确有加载 tls 模块的需要。本文仅为转述，CVE 编号、版本范围和验证结论尚未经独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux &#x27;Dirty Wrap&#x27; Exploit Lets Unprivileged Users Gain ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/16/3">oss-security - CVE-2026-145930 &quot;Dirty Wrap&quot;: Linux privilege ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#privilege escalation`, `#kTLS`, `#CVE-2026-145930`, `#container escape`

---

<a id="item-tech-news-2"></a>
### [Mistral 5 系列发布 Nano 与 Flash,社区称进步明显](https://mistral.ai/news/mistral-5/) ⭐️ 7.0/10

Mistral 发布了 Mistral 5 系列的 Nano 和 Flash 两款模型。但本次未能获取原文内容,因此官方的参数、定价、许可证和基准数据均无法核实。以下内容主要来自 Hacker News 评论者的说法:Nano 在 Artificial Analysis 的网络安全指数上得分 64,与 Kimi K3.1 相当;Flash 在一位评论者自己的数据分析测试中答对 41/43 题。这些都是社区转述的结果,不是独立验证过的结论。

hackernews · terramex · 12月17日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=50940325)

**「背景:此前的 Mistral Large 4」** Mistral 5 之前的上一代旗舰是 Mistral Large 4。搜索结果显示,它在 2026 年 10 月 7 日以“Le Chonk”为昵称发布公开预览,规模为 1 万亿参数、原生多模态,并称开放权重将随后提供;10 月 31 日又有报道称,Mistral 向有能力自行部署的团队开放了这一最大模型,但需要可观的硬件。评论者正是以 Large 4 为参照,认为 Mistral 5 的 Nano 和 Flash 进步明显,例如有人在自己的数据分析测试中给 Large 4 打了 C。不过,本次未提供 Mistral 官方文章正文,Nano 和 Flash 的具体规格与基准成绩目前只能依据评论者的转述。

**「影响」** 据评论者称,Nano 可在 DGX Spark 或 Strix Halo 这类配置不算高的设备上以 5-6 bit 量化运行,并支持较长上下文。若属实,它适合做每次提交都触发的安全扫描或审计,不必依赖昂贵的云端大模型。不过评论者也提到量化可能损失一些智能,实际效果应在自己的代码库上先行测试再决定是否采用。

**「社区讨论」** 多位评论者认为 Mistral 5 相比 Mistral Large 4 进步很大,chriddyp 称 Flash 在其测试中的成绩与同价位模型相当甚至略好。ttul 则提醒,Mistral 在参数效率上虽有突破,但离帕累托前沿仍有距离;按其引用的 Artificial Analysis 数据,另一款模型虽然单价高得多,但因输出 token 更少,完成同一基准的总成本只高出约 22%。bsboxe 也指出,基准结果是否反映真实使用体验还有待观察。

<details><summary>参考链接</summary>
<ul>
<li>Mistral&#x27;s &quot;Le Chonk&quot; Is Here: 1 Trillion Parameters, Open Weights Soon</li>
<li>Mistral opens its biggest AI model to teams ready to run it - JetsonsAge</li>

</ul>
</details>

**标签**: `#Mistral 5`, `#LLM release`, `#small models`, `#benchmarks`, `#local inference`

---

<a id="item-tech-news-3"></a>
### [Terra Security 称 1Password 自动填充会向网页泄露姓名、邮箱和部分卡号](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

安全公司 Terra Security 发布博文,称 1Password 的浏览器自动填充可能向网页泄露用户的姓名、邮箱和部分银行卡号。本条目只提供了标题和社区评论,没有文章正文,因此具体的泄露机制、严重程度、受影响的版本、修复状态都无法核实。评论中提到,Terra 的演示页面注明检测只在 Chromium 内核浏览器\(Chrome、Edge、Brave\)中运行,是否影响其他浏览器尚不清楚。

hackernews · mkmk · 12月17日 17:43 · [社区讨论](https://news.ycombinator.com/item?id=50939439)

**「背景:扩展式自动填充」** 密码管理器的浏览器扩展通常通过在网页中注入脚本、向表单字段填入数据来实现自动填充,因此扩展与不受信任网页之间的边界就成了安全关键点。有评论者称,1Password 因 Chromium 淘汰 Manifest V2,把原先调用本机客户端的方式改成了完全在扩展内运行,但这只是用户说法,未经原文证实。本文原文无法获取,漏洞的具体机制、严重程度和修复状态均未核实,评论中引用的演示页面称其检测仅在 Chromium 内核浏览器上运行。

**「社区讨论」** 多位评论者把问题指向浏览器扩展这种架构:有人主张改用原生自动填充集成,有人称 1Password 为适应 Manifest V2 的弃用而把整个密码管理器搬进扩展,安全性因此变差\(此为评论者个人看法\)。另一位做过密码管理器和表单自动填充的评论者认为,这更像是浏览器安全模型的缺陷,而不是 1Password 独有的问题;还有人提出缩短保险库自动锁定时间、锁定后清空剪贴板等缓解思路,但这些说法均未经文章验证。

**标签**: `#1Password`, `#autofill`, `#browser extensions`, `#password managers`, `#security vulnerability`

---

<a id="item-tech-news-4"></a>
### [Keycloak 曝认证绕过/账户接管漏洞，细节与修复版本待核实](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 7.0/10

Hacker News 上出现一条指向 NVD 条目和 CERT-EU 安全公告的 Keycloak 认证绕过/账户接管漏洞讨论。所提供的原文只有链接，没有技术细节。评论者称，该漏洞允许攻击者切换成其他用户，并涉及 passkey 和联合登录（federated login）流程；有评论提到 9.6 的评分。受影响版本、严重程度和修复状态在此均无法确认，其中一位评论者也表示版本信息很难找到。

hackernews · mahmoudimus · 12月17日 20:44 · [社区讨论](https://news.ycombinator.com/item?id=50942394)

**「背景：Keycloak 的身份代理登录流程」** Keycloak 是常被自托管的开源身份与访问管理系统，其“身份提供商代理（identity brokering）”功能允许用户通过 Google、Apple 等外部身份源登录。据 CERT-EU 通告，CVE-2026-127227（CVSS 9.6）的成因是：Keycloak 在完成代理登录流程时，只在认证会话中记录“流程已完成”，却没有记录是哪个用户完成的。Ostorlab 的分析称，这使持有有效代理账号的用户可在登录中途切换为另一个本地用户，包括管理员，并称该问题已在 26.8.3 修复。这些说法来自第三方安全分析，本文未独立验证。

**「影响」** 自建 Keycloak 的管理员应尽快对照 CERT-EU 公告和官方发布说明，确认自己的版本是否受影响以及修复版本。评论者指出，升级前可考虑清理 EVENT\_ENTITY 表并设置合理的事件过期时间，否则在从较旧版本升级时，该表过大可能导致迁移因添加索引而耗时数小时，并锁住数据库，使 Keycloak 无法使用。这只是单个用户的经验，不是官方的升级说明。

**「社区讨论」** 评论者对风险范围有分歧：dijit 认为若只在内部使用，危害没有最初想象的那么大，但仍很严重；floating-io 则认为，如果通过 Apple、Google 等身份登录的用户都能接管他人账户，评分应远高于 9.6。另一位评论者 K0IN 指出，Keycloak 功能繁多，攻击面也随之扩大，这使其更难向客户推荐。这些都是评论者的看法，并未得到来源核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cert.europa.eu/publications/security-advisories/2026-029/">CERT-EU - Critical Vulnerability in Keycloak</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover (CVE-2026-127227)</a></li>

</ul>
</details>

**标签**: `#keycloak`, `#authentication-bypass`, `#account-takeover`, `#identity-management`, `#security-vulnerability`

---

<a id="item-tech-news-5"></a>
### [Anthropic 推出 Claude Conjectures:AI 生成科学猜想并资助学界验证](https://www.anthropic.com/conjectures) ⭐️ 7.0/10

Anthropic 发布了名为“Claude Conjectures”的页面,似乎展示由 Claude 生成的科学猜想,主要涉及生物学\(包括基因组挖掘\),并配套一项资助学术实验室验证这些猜想的计划。根据评论摘录,每个猜想的资助包括 12 万美元现金和 10 万美元 Claude 额度,总规模约为 1 亿美元。需要注意:本次未获得页面正文,以上细节来自标题和评论引文,属于厂商的说法;这些猜想是否有效、是否新颖,目前没有独立验证。

hackernews · acossta · 12月17日 17:05 · [社区讨论](https://news.ycombinator.com/item?id=50938868)

**「背景：从“AI 提出想法”到“实验验证”」** “猜想”（conjecture）在这里指尚未经实验检验的科学假设。据 Anthropic 页面摘要、《自然》和路透社的报道，Claude Conjectures 是一个公开目录，收录由 Claude 智能体在生物数据中寻找异常模式后提出的数百条生物学研究候选，并提供最高 1 亿美元的资助，供科学家做实验检验。这些猜想是否新颖、是否正确，目前尚未得到独立验证。

**「影响」** 对有意申请的学术实验室来说,关键问题是资助额度能否覆盖实验成本:有评论者认为,每个猜想的现金额度不足以支付湿实验的耗材费用。猜想最终能否被证实,要看后续的实验结果,而不是 Anthropic 的展示。

**「社区讨论」** 评论者 skybrian 认为,这说明“数据中心里的天才”存在局限,因为生物实验需要与外部机构或自动化实验室合作,瓶颈在数据中心之外。6thbit 则质疑动机,认为这笔钱可能是在为模型能产生可操作的新想法“背书”,并可能变成面向大型药企的展示窗口;有长期做湿实验与计算的 rbartelme 认为,每个猜想的资助金额远不够覆盖实验耗材。以上均为评论者的个人看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/conjectures">Introducing Claude Conjectures \ Anthropic</a></li>
<li><a href="https://www.nature.com/articles/d41586-026-04156-y">Anthropic releases hundreds of AI biology ‘conjectures’ — and ...</a></li>
<li><a href="https://www.reuters.com/science/anthropic-offers-scientists-up-100-million-grants-test-biology-conjectures-2026-12-17/">Anthropic offers scientists up to $100 million in grants to ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI for science`, `#biology research`, `#research funding`

---

<a id="item-tech-news-6"></a>
### [Go 1.28 发布候选版上线,据评论涉及 vet 与 gofmt 变化](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 发布候选版\(RC\)已发布,发布说明位于 go.dev/doc/go1.28。提交者称这是一个“大版本”。由于未提供发布说明原文,以下细节只来自评论者的转述:其一是新增 vetfiles,据称可让 Analysis 框架更便于在库中共享;其二是 cmd/gofmt 和 go fmt 不再把文档注释中的 ASCII 引号序列\(&\#x27;&\#x27;、\`\`\)改写为 Unicode 引号;其三是疑似新增的省略类型的复合字面量写法,如 \`var origin Point = \{\}\`、\`var ptr \*Point = \{1, 2\}\`。这些内容均未经发布说明核实,且当前只是候选版,不是正式版,最终内容可能调整。

hackernews · typical182 · 12月17日 17:08 · [社区讨论](https://news.ycombinator.com/item?id=50938897)

**「背景」** Go 的版本发布遵循“先发布候选版（RC）、再发布正式版”的流程，RC 用于在正式发布前收集反馈和发现问题。评论提到的 vet 与 Analysis 框架，是 Go 官方的静态分析工具链：开发者可以基于它编写自定义检查器，但此前通常需要单独构建二进制程序。本次未取得 Go 1.28 官方发布说明正文，上述工具链变化只来自评论者的转述，具体范围尚待核实。

**「社区讨论」** 评论者 Groxx 认为 vetfiles 填补了库可用性方面的空白,可能让库作者更愿意分发小型检查,而不必再让用户多维护一个独立二进制和重复的类型检查步骤。cherryteastain 则对省略类型的复合字面量语法持怀疑态度,认为它有走向 C++ 复杂初始化规则的倾向。这两条都只是个人看法,具体效果有待查看正式文档。

**标签**: `#Go`, `#Go 1.28`, `#release candidate`, `#programming languages`, `#static analysis`

---

<a id="item-tech-news-7"></a>
### [PHP 安全公告：旧式字符集可绕过 shell 转义并导致命令注入](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 7.0/10

php-src 发布了编号为 CVE-2026-128988 的安全公告，称在使用旧式（遗留）字符集时，PHP 的 shell 转义可被绕过，进而导致命令注入。评论中贴出的更新日志把它列为“Critical CVEs”之一，修复似乎已随 PHP 8.2 至 8.6 各分支的更新发布。但本次提供的材料没有公告正文，因此严重程度评分、受影响的具体版本、触发条件和技术细节均无法确认。

hackernews · petecooper · 12月17日 14:22 · [社区讨论](https://news.ycombinator.com/item?id=50936130)

**「背景：PHP 的 shell 转义函数与字符集」** PHP 的 escapeshellarg\(\)、escapeshellcmd\(\) 以及 mail\(\) 第五个参数的转义,用来在调用外部命令时给参数加引号或转义特殊字符,以防命令注入。据 Rapid7 和 OpenCVE 收录的 CVE 描述,这些函数会按 LC\_CTYPE 区域设置识别多字节字符,并直接复制其字节,不再检查其中是否含有 shell 元字符,同时假定 shell 使用同一种字符集。因此在使用旧式多字节字符集\(例如 CJK 的非 UTF-8 区域设置\)时,转义可能被绕过。需要注意,上述机制说明来自第三方漏洞库对 CVE 的描述,本文未能取得官方公告正文,受影响版本和具体利用条件仍未确认。

**「影响」** 使用 PHP 调用外部命令、且系统或应用采用非 UTF-8 旧式字符集（如评论中提到的 CJK 多字节环境）的站点风险最高，应尽快核对所用分支的更新日志并升级。由于公告细节缺失，是否受影响应以官方公告和各分支发布说明为准。

**「社区讨论」** 评论者 numpad0 指出，仍有大量 CJK 环境因依赖非 UTF-8 的旧程序而无法切换到 UTF-8，所以这类字符集相关漏洞在 2026 年依然有现实意义。另一位评论者 knuckleheads 注意到该漏洞有 7 位互不相关的报告者，并猜测是新一代模型的能力提升所致，但这只是未经证实的推测；cpriest 则称自己几分钟就更新了 6 台服务器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-128988/">CVE-2026-128988: PHP Group PHP: Shell escaping bypass with ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-128988">CVE-2026-128988 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**标签**: `#PHP`, `#command-injection`, `#security-advisory`, `#CVE`, `#character-encoding`

---

<a id="item-tech-news-8"></a>
### [欧盟依据 DSA 对 TikTok 罚款 19.1 亿欧元，TikTok 将上诉](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

据 Telegram 频道转述的欧盟委员会消息，欧委会于 12 月 17 日依据《数字服务法案》（DSA）对 TikTok 处以 19.1 亿欧元罚款，称这是该法案生效以来的最高罚款。欧委会认定，TikTok 的无限滚动、自动播放和个性化推荐等“成瘾性设计”对用户（尤其是未成年人）的身心健康构成严重风险，而平台未采取充分的缓解措施。欧委会要求 TikTok 在 2027 年 5 月底前提交整改计划，内容包括禁用成瘾功能、增设休息提醒等。TikTok 发表声明强烈反对，称该决定出于政治原因而非客观证据，并表示将向欧盟法院上诉；上述具体数字和细节目前仅见于该摘要，本文未能独立核实。

telegram · zaihuapd · 12月17日 14:32

**「背景：DSA 对超大型平台的风险管理义务」** 《数字服务法案》（DSA）要求超大型在线平台评估并缓解其服务对用户身心健康（尤其是未成年人）造成的系统性风险。据欧盟委员会通报及 Euronews 报道，此次处罚依据的是 DSA 第 34 条（风险评估）和第 35 条（风险缓解），其中违反第 34 条的罚款为 3.17 亿欧元，违反第 35 条的罚款为 15.9 亿欧元，合计 19.1 亿欧元。

**「影响」** TikTok 需在 2027 年 5 月底前提交整改计划，产品层面可能要调整无限滚动、自动播放等核心功能。在上诉结果出来之前，其他在欧盟运营、使用类似信息流设计的平台也需关注这一执法口径，评估自身的未成年人保护与风险缓解措施。不过原文未说明整改的具体标准，也未说明上诉是否会暂缓执行，这些细节仍需查阅欧委会原始公告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok € 1 . 91 billion for breaching the Digital ...</a></li>
<li><a href="https://www.euronews.com/2026/12/17/eu-fines-tiktok-191-billion-and-orders-overhaul-of-addictive-features">EU fines TikTok € 1 . 91 billion and orders overhaul of addictive features</a></li>

</ul>
</details>

**标签**: `#Digital Services Act`, `#TikTok`, `#EU regulation`, `#addictive design`, `#platform compliance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [芝加哥联储主席古尔斯比:AI 投资热潮或推高通胀](https://www.cnbc.com/2026/12/17/ai-inflation-goolsbee-fed.html) ⭐️ 7.0/10

芝加哥联储主席古尔斯比周四对 CNBC 表示,美国通胀正从能源和关税推动,转向由 AI 数据中心建设带动的需求过热,他认为这类通胀可能更持久,但没有表态下一步利率走向。

rss · CNBC Finance · 12月17日 19:40

**「背景」** 八天前,美联储将基准利率上调 0.25 个百分点至 4%-4.25%,通胀已连续近六年高于 2%的目标;市场普遍预期 1 月会再加息,而古尔斯比 2027 年将成为联邦公开市场委员会\(FOMC\)的投票委员。

**「影响」** 下周公布的 11 月 PCE 物价指数\(美联储偏好的通胀指标\)将提供新数据,经济学家普遍预计核心 PCE 可能升至 3.4%,这将影响市场对美联储后续政策的判断。

**标签**: `#Federal Reserve`, `#inflation`, `#AI data center buildout`, `#interest rates`, `#PCE`

---

<a id="item-finance-news-2"></a>
### [美参议院通过网联汽车法案，拟禁中国等四国车企至 2042 年](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 7.0/10

美国参议院 12 月 16 日一致通过《2026 年网联汽车安全法案》修正版，拟禁止中国、俄罗斯、伊朗、朝鲜车企在美进口、销售或制造整车，期限至少到 2042 年。中国外交部 12 月 17 日回应称，敦促美方停止泛化国家安全概念，并将坚决维护中国企业的合法权益。

telegram · zaihuapd · 12月17日 07:50

**「背景」** 网联汽车是能通过无线网络与外界通信的汽车，美方担心相关软硬件带来国家安全风险。2025 年 1 月，美国商务部下属的工业与安全局已发布最终规则，禁止进口和销售与中国、俄罗斯有关联的网联汽车软硬件及相关系统，这次法案则是在国会层面进一步立法。

**「影响」** 法案还拟对网联汽车通信软硬件分阶段设限，修正版将中资持股门槛定为 2029 年前 25%、2030 年起 20%，若成为法律，将直接约束涉及中国资本的车企及零部件供应链；但法案已退回众议院重新表决，需总统签署后才能生效。

<details><summary>参考链接</summary>
<ul>
<li>U.S. BIS final rule prohibits imports, sales of connected vehicles and ...</li>

</ul>
</details>

**标签**: `#US-China trade`, `#connected vehicles`, `#auto industry regulation`, `#Senate legislation`, `#national security policy`

---