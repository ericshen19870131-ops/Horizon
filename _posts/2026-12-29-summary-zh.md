---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 42 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7 发布：大量缺陷修复，并开始应对经典密码学风险](#item-tech-news-1) ⭐️ 8.0/10
2. [Lava Security 称 Ansible Galaxy 官方注册表于 12 月 7 日遭入侵](#item-tech-news-2) ⭐️ 8.0/10
3. [《人工智能法（草案）》提请全国人大常委会初次审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 项目据称因资金不足停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 称将移除 Claude Desktop 的反欺诈测试并删除数据](#item-tech-news-5) ⭐️ 7.0/10
6. [1988 年莫里斯蠕虫原始源代码称时隔 38 年被找回](#item-tech-news-6) ⭐️ 7.0/10
7. [FastAPI 文档新增 MCP 支持,底层由 FastMCP 驱动](#item-tech-news-7) ⭐️ 7.0/10
8. [CCC 大会演讲介绍 Starlink 用户终端破解，评论称 SpaceX 当天修复](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 1.2.0–1.2.31 现严重漏洞，特定 nginx 配置下可免登录创建管理员](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 首日支持 482B MoE 视频音频扩散模型 MAGI-2](#item-tech-blog-1) ⭐️ 7.5/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 发布：大量缺陷修复，并开始应对经典密码学风险](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。据项目发布说明（由社区评论转引，原文页面内容未能获取），自 10.6 以来约 2.5 个月内提交的改动比整个 2025 年还多，其中包含一些影响安全的缺陷修复。发布说明还称，这是项目对“经典密码学不确定性”的初步回应，主要涉及有限域密码学和 256 位素域椭圆曲线密码学。由于所得摘录被截断，具体的算法变更、默认设置和兼容性影响尚无法确认，“改动量超过 2025 全年”也只是项目自述，未经独立验证。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** SSH 的密钥交换和签名长期依赖经典公钥密码，包括有限域密码和 256 位素数域上的椭圆曲线密码。按社区引用的发行说明，OpenSSH 10.7 是项目对这类算法“日益增长的不确定性”的初步回应，相关讨论与后量子密码迁移有关。第三方报道称，该版本还预告将默认禁用 SSH 压缩，并逐步淘汰经典密钥交换算法；这些说法只来自二手报道摘要，未在所提供的官方说明节选中得到确认。

**「影响」** OpenSSH 部署极为广泛，运维和安全人员应尽快查阅完整发布说明，确认哪些修复涉及安全、新版本是否改变默认算法，再评估升级和测试计划。在核实细节之前，不宜假定默认配置或与旧客户端、旧服务端的兼容性保持不变。

**「社区讨论」** 评论者 OneManHorde 称赞协议层终于要摆脱压缩，认为这与职责分离原则相符；yayachiken 则担心回到 ECDSA 后是否会再次出现 nonce 重用问题，并询问是否需要 virtio-rng 之类不明显的运维措施，不过该问题在评论中没有得到明确解答。另有评论者提到 Ubuntu 24.04 的后量子密码 PPA 提供基于 10.6p2 的 openssh-pq 包。

<details><summary>参考链接</summary>
<ul>
<li>OpenSSH 10.7 ships unprecedented bug fixes and post-quantum defaults | LavX News</li>
<li>OpenSSH 10.7 Is Out with Security Fixes, Post-Quantum Cryptography Enhancements - 9to5Linux</li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum-cryptography`, `#security`, `#release-notes`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Lava Security 称 Ansible Galaxy 官方注册表于 12 月 7 日遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security 发文称,Ansible 的官方注册表 Ansible Galaxy 在 12 月 7 日遭到严重入侵。文中引用的建议称,自 12 月 7 日起下载过 Galaxy 集合\(collections\)的组织,无论是直接下载,还是经由镜像或缓存下载,都应核查其完整性。目前提供的材料没有正文,攻击方式、受影响的具体包和影响范围均未知,也没有看到 Ansible 官方的确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 的官方公共注册中心,用户通常用 \`ansible-galaxy\` 命令从中安装社区的 collection 和 role。注册中心一旦被攻破,这条受信任的安装渠道就可能分发被篡改的内容,这是供应链攻击的典型风险。Lava 页面摘要称,其在 12 月 26 日发现攻击者利用零日漏洞入侵了 Galaxy 的生产基础设施;评论中转引的公告则称攻击发生在 12 月 7 日。目前提供的材料没有正文,具体攻击细节和受影响的包都尚未得到核实。

**「影响」** 使用 Ansible 的团队如果在 12 月 7 日之后通过 Galaxy 安装或更新过集合或角色,包括经内部镜像或缓存获取的,应尽快核对已安装内容的版本、路径、来源和安装时间,并对照官方后续通告确认是否受影响。评论中有用户称,已在 Ansible 论坛发布了查看这些信息的方法,但具体内容未能在此核实。

**「社区讨论」** 评论者 andreashaerter 提供了在 Ansible 论坛排查已安装集合与角色的方法,这是目前最具操作性的内容。其他评论多为泛泛感慨,例如认为包管理仓库目前风险最高,以及 bognition 主张 AI 让攻击者更容易绕过既有防护;这些都只是个人看法,与本次事件的技术细节无关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible-galaxy`, `#package-registry`, `#security-breach`, `#devops`

---

<a id="item-tech-news-3"></a>
### [《人工智能法（草案）》提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

据新华网报道，《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业的应用发展预留制度空间。草案提出统筹发展和安全，建立人工智能协调机制和覆盖全生命周期的安全风险防治体系，实行分级分类治理和动态适应的监管，并对不履行安全义务、造成安全风险或严重后果的行为明确了法律责任。目前仅为草案初审阶段，来源未披露分级标准、具体义务和处罚细节。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 在此之前，中国尚无统一的人工智能基础性立法，相关规范主要分散在针对特定场景的规定中。此次提请审议的是《人工智能法（草案）》，共 6 章 81 条，12 月 28 日提交十四届全国人大常委会第二十六次会议初次审议；初审只是立法程序的第一步，条文仍可能修改，目前公开信息中没有分级标准、具体义务或处罚幅度等细节。

**「影响」** 在中国开发或提供人工智能产品与服务的企业，需要关注后续公布的草案全文和修改情况，尤其是分级分类的划分标准、安全义务以及法律责任的具体条款，这些内容将决定合规成本和适用范围。目前草案尚未定稿，现有信息不足以判断具体要求或生效时间。

<details><summary>参考链接</summary>
<ul>
<li>人大常委会丨人工智能法草案提请全国人大常委会会议初次审议-新华网</li>

</ul>
</details>

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#AI safety`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 项目据称因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

一则经 LWN 转载的邮件列表帖子称，Linux man-pages 项目因缺乏资金而不再有人维护。提供的材料只有标题和部分评论，没有帖子正文，因此具体由谁停止维护、停止的时间、后续是否有接手者或资金支持，目前都无法确认。评论中有人提到 Michael Kerrisk 在 2004 至 2021 年担任维护者，其继任者后来也退出，但这只是社区成员的说法，尚未核实。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景:man-pages 的维护交接」** Linux man-pages 是 Linux 系统调用、库函数等手册页的上游文档项目。据社区评论,Michael Kerrisk 在 2004 至 2021 年间负责维护。2024 年 9 月 LKML 上出现过一封题为“Re: Linux man-pages project maintenance”的邮件,由 Kerrisk 回复 Alejandro Colomar,可见维护事务当时已在讨论。但本次停止维护的帖子正文未提供,具体经过和后续安排无法据此确认。

**「影响」** man-pages 是 Linux 系统调用和 C 库接口的常用参考文档，如果确实无人维护，新增内核和 glibc 接口的文档可能会滞后，开发者需要同时对照内核源码、上游文档等来源。不过后续是否有人接手尚不明确，在官方说明出现之前，应以项目页面或邮件列表的后续通告为准。

**「社区讨论」** 有评论者认为，AI 对技术文档写作岗位冲击最大，许多从业者被裁员，这让开源文档的人才和资金来源更加堪忧。另一些人则分享了使用 LLM 写文档的经验：Claude 生成的内容良莠不齐，存在过度解释和受众定位不清的问题，需要大量人工引导才能达到可用水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://lkml.org/lkml/2024/9/6/1217">LKML: &quot; Michael Kerrisk (man7.org)&quot;: Re: Linux man - pages project ...</a></li>

</ul>
</details>

**标签**: `#linux-man-pages`, `#open-source-funding`, `#documentation`, `#maintainer-sustainability`, `#linux`

---

<a id="item-tech-news-5"></a>
### [Anthropic 称将移除 Claude Desktop 的反欺诈测试并删除数据](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic 在支持文档中表示，将移除一项在 Claude Desktop 上运行的反欺诈测试。据评论引述，该测试于 12 月 15 日至 27 日期间覆盖不到 10% 的 Free、Pro、Max 和 Ultra 桌面端账户，Anthropic 称正在删除测试期间收集的数据。由于未提供文章全文，具体收集了哪些数据、范围多大，以及用户如何确认自己是否受影响，目前都无法从现有材料中确认。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景:被发现的隐藏设备检查」** 这则公告的背景是,Claude Desktop 内置了一个未向用户披露的设备检查组件,被发现后引发了“间谍软件”的指责。Tom&\#x27;s Hardware 报道称,该组件代号 Umber Finch,可生成包含 136 个字段的报告,标题还提到它能统计按键、检查开放端口并扫描硬件,但这些细节来自媒体报道,本文未能核实支持文章原文。另有报道称,Anthropic 先是将其停用,随后又将其彻底移除。

**「影响」** Claude Desktop 用户目前只能依赖 Anthropic 的单方面说明，无法据此核实自己的账户是否被纳入测试，也无法确认数据是否已被删除。需要严格控制桌面软件权限的用户，可以考虑在隔离环境中运行此类客户端，并关注 Anthropic 是否会发布更详细的数据范围说明。

**「社区讨论」** Hacker News 评论者主要批评该通告缺乏透明度：有人指出文中自问“我的账户是否被纳入”，却没有给出明确答案；也有人认为通告没有道歉，并称其被迫撤回是因为被外界发现。“木马”“恶意软件”等说法属于评论者的个人定性，并未经过证实；另有评论者认为“不到 10%”仍然是很大的比例，并质疑以“防欺诈”为由收集数据的正当性。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Anthropic removes hidden Claude Desktop device check after criticism</li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Desktop`, `#privacy`, `#telemetry`, `#trust`

---

<a id="item-tech-news-6"></a>
### [1988 年莫里斯蠕虫原始源代码称时隔 38 年被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇博客文章称,作者在 38 年后找回了 1988 年莫里斯蠕虫\(Morris Worm\)的原始源代码。据评论中引用的文章内容,作者在研读 1988 年的原始报告和论文后,列出 30 多位参与过蠕虫分析的人并逐一写信联系。有评论者给出了代码在 Internet Archive 上的链接\(morris\_worm\_source\_code\_release\)。由于未能获取文章正文,代码的来源、完整性和真实性均未得到独立验证,以上内容仅为作者自述和评论转述。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫是 1988 年出现的早期互联网蠕虫，以作者罗伯特·T·莫里斯（Robert T. Morris）命名。此前外界主要依据 1988 年当时的分析报告和论文了解它，作者正是按这些资料列出 30 多位参与过分析的人，逐一去信寻找原始代码。检索结果显示，Stratosphere Laboratory 研究员 Sebastian Garcia 称已与相关人员合作，首次公开原始源代码、二进制文件和相关文件，并上传到 Internet Archive 的 malwaremuseum 与 softwarehistory 收藏。但这些材料的具体来源和真实性，目前仍缺少独立核实。

**「影响」** 如果代码经核实确为原始版本,安全研究者和计算机史研究者就有了可直接研究的一手材料,可与 1988 年的分析报告对照。在来源和真实性得到核实之前,引用该代码时应将其视为未经验证的材料。

**「社区讨论」** 评论者主要质疑来源:有人注意到作者联系的名单中没有罗伯特·莫里斯本人,并询问作者是否联系过他;另一人追问提供档案的是谁,以及作者为何称“无权”透露。还有评论者认为文章带有明显的 AI 扩写痕迹,并建议通过信息自由法\(FOIA\)向政府机构申请相关档案。这些都是评论者的看法,尚无证据证实。

<details><summary>参考链接</summary>
<ul>
<li>The recovery of the Morris Worm&#x27;s original source code, after 38 years — Stratosphere Laboratory</li>
<li>Researcher recovers original 1988 Morris Worm source code after 38 years | MLQ.ai</li>
<li>GitHub - dstadulis/morris_worm_source_code_release: Original 1988 Morris Worm source code — historical archival release from 40C3 / Internet Archive · GitHub</li>

</ul>
</details>

**标签**: `#Morris Worm`, `#malware history`, `#security research`, `#source code archive`, `#computing history`

---

<a id="item-tech-news-7"></a>
### [FastAPI 文档新增 MCP 支持,底层由 FastMCP 驱动](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 官方文档新增了 MCP\(Model Context Protocol\)教程页面,称框架现已支持 MCP,并由 FastMCP 提供底层能力,目的是让开发者把现有 API 端点暴露为 AI 代理可调用的 MCP 工具。本次可获得的材料只有标题、文档链接和社区评论,没有教程正文,因此具体的 API 用法、版本要求和配置方式均未得到验证。有评论者查看代码后称,这一支持基本是把 FastMCP 依赖打包进 FastAPI,已在使用两者最新版本的用户无需额外操作,除非希望由 FastAPI 统一管理版本。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景：MCP 与 FastMCP」** MCP（Model Context Protocol）是让 AI 智能体以统一方式调用外部工具和数据的协议。FastMCP 是一个独立的 Python MCP 服务框架，根据 FastAPI 文档的描述，它会用函数的 docstring 和类型注解向客户端说明工具的用途与参数。此前开发者已可通过 FastMCP 或第三方 FastAPI-MCP 包为 FastAPI 应用加 MCP 服务，这次的变化是官方文档把它纳入 FastAPI 的安装与用法中。

**「影响」** 评论中引用的文档说明指出,FastAPI 的依赖\(包括全局依赖\)不会作用于 MCP 工具,例如给 GET /items/\{item\}/stock 加了认证依赖,对应的 get\_stock 工具仍可能对 MCP 客户端开放。此外,只用 Depends\(\) 声明的参数可能被 FastMCP 暴露为客户端可自行传入的参数,比如获取当前用户的依赖。因此,在生产环境启用 MCP 前,开发者需要单独检查认证与授权是否覆盖 MCP 工具,这一点以官方文档原文为准。

**「社区讨论」** 讨论集中在安全问题上:有评论者认为依赖与认证不自动适用于 MCP 工具,容易让人踩坑;另一位建议代理不应持有长期令牌,而应把用户凭证换成短期、范围受限的凭证。也有评论者问这与普通 REST 端点加一份给代理看的 API 文档有何区别,帖中暂无明确回答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/">FastMCP : The framework for MCP</a></li>
<li><a href="https://www.youtube.com/watch?v=1GshZTn_6qE">Add MCP Server to Any FastAPI App in 5 Minutes - YouTube</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#FastMCP`, `#AI agents`, `#API security`

---

<a id="item-tech-news-8"></a>
### [CCC 大会演讲介绍 Starlink 用户终端破解，评论称 SpaceX 当天修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

一场 CCC 大会演讲以“A SpaceX Odyssey: Hacking the Starlink User Terminal”为题，介绍了对 Starlink 用户终端的破解研究。所提供的来源只有活动页面和录像链接，没有正文，因此演讲的技术细节无法从来源本身确认。评论者称，研究者提交报告后，SpaceX 当天就修复了 TFTP 守护进程的问题，并支付了 10 万美元赏金；评论还称其后续与研究者合作，用 PAC、MDWE 和 seccomp 加固其余软件栈。这些说法均来自评论，未经独立核实。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端是 SpaceX 卫星互联网的家用接入设备。据检索到的演讲摘要,研究者先拆解终端,直接从 eMMC 存储中转储固件,再搭建分析环境,并称这是首个只需本地网络访问的针对该终端的远程完整利用链\(full-chain exploit\)。需要说明的是,&quot;当天修复、10 万美元赏金、PAC/MDWE/seccomp 加固&quot;等细节目前只来自评论区,检索结果并未证实。

**「社区讨论」** 评论者 george\_max 和 walrus01 都强调 SpaceX 的响应速度，后者指出视频约 34:30 处提到，报告提交当天 TFTP 守护进程就已修复。george\_max 还拿它与许多物联网和路由器厂商对比，称后者可能要等数月才会回复最初的邮件。这些是评论者的转述和评价，尚未得到独立验证。

<details><summary>参考链接</summary>
<ul>
<li>[40c3] A SpaceX Odyssey: Hacking the Starlink User Terminal</li>
<li>A SpaceX Odyssey: Hacking the Starlink User Terminal - media.ccc.de</li>

</ul>
</details>

**标签**: `#Starlink`, `#hardware security`, `#vulnerability disclosure`, `#embedded systems`, `#CCC`

---

<a id="item-tech-news-9"></a>
### [Cacti 1.2.0–1.2.31 现严重漏洞，特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

网络监控工具 Cacti 被披露一个严重漏洞（跟踪编号 GHSA-qpc4-4j9q-wc9g，CVSS 9.8）。当 nginx 在未先检查文件是否存在的情况下就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告列出受影响版本为 1.2.0 至 1.2.31，目前尚无修复版本，概念验证代码已公开。研究人员在实验室中复现了该问题，并发现有三种配置可以阻止攻击；目前没有确认的在野攻击，也没有 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款网络监控工具,常部署在 nginx 之后,由 nginx 把 PHP 请求转交给 PHP-FPM 处理。据报道,这个绕过只在 nginx 没有先确认所请求文件存在、就直接把请求交给 PHP-FPM 的配置下成立。GitHub 于 2026 年 12 月 27 日发布了编号为 GHSA-qpc4-4j9q-wc9g 的公告。缓解建议中包含 cgi.fix\_pathinfo=0,说明问题可能与 PHP 对请求路径的处理方式有关,但现有来源没有解释具体利用机制。

**「影响」** 使用 nginx + PHP-FPM 部署 Cacti 的运维人员应立即核查配置：限制对 Cacti 的访问，为 PHP location 添加文件存在检查，或设置 cgi.fix\_pathinfo=0。由于 PoC 已公开且暂无补丁，还应审查现有账户以及 SNMP 字符串，排查是否存在异常管理员。以上缓解措施来自该来源的转述，具体效果请以官方公告为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#vulnerability`, `#nginx PHP-FPM`, `#authentication bypass`, `#network monitoring security`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 首日支持 482B MoE 视频音频扩散模型 MAGI-2](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.5/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 开源的 482B 参数扩散 Transformer，能同时生成视频和立体声音频，其中 463.86B 为路由专家参数。一段 10 秒 720p 视频约有 226,800 个视频 token，专家权重在 BF16 下就占 864 GiB，所以内存、专家通信和注意力开销都是难点。

**「方案」** vLLM-Omni 按路由头切分专家：8 路 Ulysses 下每个 worker 持有 2 个头及其 512 个专家。作者的做法是在选专家之前做一次 all-to-all，归约之后再做一次，因此每个 token、每个头在每个方向只传一个 512 维向量，专家选择与加权求和都在本地完成。在 8 张 B300 上，用同一个 10 秒咖啡馆提示词，FlashInfer 路由专家从 BF16 换成 NVFP4，峰值显存由 173.42 GiB 降到 89.41 GiB，耗时为 113.36 秒对 111.58 秒。作者强调每种配置只计时一次，不能据此认定存在可复现的 1.78 秒加速。以 RGB 平均绝对误差衡量，质量代价分别是 MXFP8 为 2.37、NVFP4 为 7.23，音频和口型没有评分。注意力方面，Sol-Attn 在 RTX PRO 6000 上对 93,795 token 的随机输入快 3.55 倍，但这只是算子级结果，B300 视频测试都用稠密注意力。逐层 offload 的实验显示，常驻层数从 8 增加到 22，每步传输量减少 43.6%，但 3 步 trace 无法判断哪种配置整体更快。在 B300 上，优化构建的平均耗时在 8 卡上从 131.12 秒降到 120.57 秒，在 4 卡上从 306.87 秒降到 246.03 秒，但两种布局不同，不能据此推断加倍 GPU 的收益。稠密 BF16 对比的输出逐字节一致。文中还介绍了升腾上的稀疏注意力与融合 MoE。

**「启示」** 作者认为，大型 MoE 扩散模型的服务效率来自专家分片与通信布局，以及对量化、offload 和稀疏注意力取舍的谨慎度量。这些结论大多基于单次运行或局部 trace，应当按作者划定的验证范围来读。

**标签**: `#MoE inference`, `#diffusion transformer serving`, `#vLLM-Omni`, `#quantization NVFP4`, `#expert parallelism`

---