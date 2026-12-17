---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 51 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [吉林大学两团队在 La-Sc-H 氢化物中观测到 270K 以上超导转变](#item-tech-news-1) ⭐️ 8.5/10
2. [Linux 内核提权漏洞 DirtyWrap 影响 v4.20 起各版本,尚无修复版本](#item-tech-news-2) ⭐️ 8.0/10
3. [四州总检察长起诉多家中美 AI 公司，要求强制独立安全监管](#item-tech-news-3) ⭐️ 7.5/10
4. [Oracle 12 月补丁修复 XML DB 预认证 RCE 漏洞 Oracle24Shell](#item-tech-news-4) ⭐️ 7.5/10
5. [Google 发布 Gemini Titanium，仅限获批合作伙伴使用](#item-tech-news-5) ⭐️ 7.5/10
6. [加拿大通过 C-22 法案,Windscribe 宣布退出加拿大](#item-tech-news-6) ⭐️ 7.0/10
7. [影子图书馆 Anna&\#x27;s Archive 宣布疑因执法行动关停](#item-tech-news-7) ⭐️ 7.0/10
8. [iOS 相机权限绕过漏洞 CVE-2026-86990:点“不允许”仍可能被访问](#item-tech-news-8) ⭐️ 7.0/10
9. [MIT 页面列出 Alpöge、匿名作者与 Claude 在 41 条之外的更多定理](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1](#item-tech-news-10) ⭐️ 6.5/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [吉林大学两团队在 La-Sc-H 氢化物中观测到 270K 以上超导转变](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.5/10

据新华社报道，吉林大学物理学院刘广韬和黄晓丽两个团队分别独立观测到 270K 及以上的超导转变，刷新此前纪录，两篇论文同期发表于《自然》。刘广韬团队在高压下制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的转变；黄晓丽团队则在立方结构 La-Sc-H 体系中得到同样温度的转变，并通过氢氘同位素替换（转变温度降低约 72K）验证了氢原子振动的关键作用。报道没有给出具体压强数值，也未说明零电阻、迈斯纳效应等测量细节，其他课题组的独立重复验证同样未见提及。

telegram · zaihuapd · 12月17日 00:46

**「背景」** 氢基超导体（富氢化合物）被理论预测可在极高压力下实现很高的超导转变温度。此前已有理论研究预测，笼型氢化物 LaSc₂H₂₄ 在约 167 至 300 GPa 的热力学稳定压力区间内可能实现“热超导”，计算的转变温度在 250 GPa 下可达 331 K，在 167 GPa 下为 316 K。此次两个团队的实验结果与这一预测方向一致，不过实验所用的具体压力值未在新华社简讯中给出。

**「影响」** 这些结果显示，在高压氢化物中，超导转变温度已接近室温，可为后续设计更高温的氢基超导材料提供参考。不过材料需在极端高压下才能合成并保持超导，报道也未提及任何常压下的应用，短期内不具备实际应用条件；相关结论仍有待其他实验室重复验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11214075/">Predicted hot superconductivity in LaSc 2 H 24 under pressure - PMC</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#hydride superconductors`, `#high-pressure physics`, `#Nature publication`, `#materials science`

---

<a id="item-tech-news-2"></a>
### [Linux 内核提权漏洞 DirtyWrap 影响 v4.20 起各版本,尚无修复版本](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 8.0/10

oss-sec 邮件列表披露了一个 Linux 本地提权\(LPE\)漏洞,据称与 kTLS 有关,被称为“DirtyWrap”,影响从 v4.20 起的内核。评论者称其 PoC 开箱即用,但目前尚无包含修复的内核发布版本。由于未能获取公告正文,具体技术细节、CVE 编号和补丁状态均未得到验证,以上信息主要来自标题、分析摘要和评论。

hackernews · MarcScott · 12月17日 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**「背景:kTLS 与页缓存破坏类漏洞」** 页缓存是内核缓存文件内容的内存区域,普通用户本不应能改写只读文件对应的缓存页;kTLS 则是由内核 tls 模块在内核态处理 TLS 数据的机制。评论者和第三方分析\(Corgea 等,未经 oss-sec 原文核实\)称,“Dirty Wrap”正是通过 kTLS 路径覆盖只读文件的页缓存来获取 root,并将其归入近年来一系列页缓存破坏类提权漏洞;另有分析指出,若 tls 模块未加载,攻击路径基本不成立。第三方页面给出的 CVE 编号等细节,本文未能从公告原文确认。

**「影响」** 据评论,Android 通常不启用 kTLS,因此不受影响;BSD 系统的情况尚不清楚。在补丁发布前,运行近期 Linux 内核的多用户服务器、共享主机和容器宿主机应检查是否加载或启用了 kTLS,并关注发行版安全公告。该建议基于评论所述的漏洞成因,缓解措施尚未经公告验证。

**「社区讨论」** 评论者 pkoiralap 认为此类漏洞多出自网络栈,主张将其移出内核空间,并质疑为何 TLS 模块能修改只读页缓存的写权限。section9reader 则认为,这类漏洞说明所谓“无特权用户”账户本身就需要被信任。这些都是个人观点,而非已确认的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/linux-kernel-dirty-wrap-root-access/">Linux kernel flaw Dirty Wrap lets unprivileged users gain ...</a></li>
<li><a href="https://corgea.com/research/dirty-wrap-cve-2026-145930-linux-ktls-page-cache-root-december-2026">Dirty Wrap: Linux kTLS bug gives local users root | Corgea</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#privilege-escalation`, `#security-vulnerability`, `#kTLS`, `#oss-security`

---

<a id="item-tech-news-3"></a>
### [四州总检察长起诉多家中美 AI 公司，要求强制独立安全监管](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 7.5/10

据转述 CNBC 的报道,罗德岛、肯塔基、新墨西哥、新罕布什尔四州的总检察长周三在罗德岛联邦地区法院起诉多家 AI 公司。被告包括 Anthropic、OpenAI、Meta、SpaceX、Alphabet,以及中国的阿里巴巴、DeepSeek、月之暗面和智谱。四州诉求包括:强制独立安全监管、认定公司须为模型造成的损害担责、保护举报人。他们还申请初步禁令,要求在美国公司“证明其系统足够安全”之前,禁止其训练或发布前沿模型。目前这只是原告的诉求和申请,来源是一条简短的转述,未见具体指控、法律依据或法院的回应。

telegram · zaihuapd · 12月16日 15:33

**「背景」** 州总检察长有权依据本州消费者保护等法律对企业提起诉讼，这次四州联合起诉则把这一路径用到了前沿 AI 的安全问题上。新墨西哥州司法部的新闻稿和 CBS、CNBC 的报道都确认，该案由罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长在罗德岛联邦地区法院提起，被告同时包括美国和中国的 AI 公司；这些来源目前没有提供具体的法律依据或指控细节，法院也尚未作出回应。

**「影响」** 若法院批准初步禁令,美国被告公司的前沿模型训练与发布将受到直接限制,这些公司需要为此准备应对。但现有信息只显示禁令属于申请阶段,法院是否受理、是否支持仍不确定,企业目前无法据此判断合规要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nmdoj.gov/press-release/attorney-general-raul-torrez-leads-bipartisan-lawsuit-against-major-ai-companies-seeking-independent-safety-oversight-and-safer-development-practices/">Attorney General Raúl Torrez Leads Bipartisan Lawsuit Against ...</a></li>
<li><a href="https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/">4 states sue Anthropic, OpenAI and others, seeking to halt ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html">Anthropic, OpenAI, Meta, SpaceX sued over safety concerns - CNBC</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#state attorneys general`, `#frontier models`, `#litigation`

---

<a id="item-tech-news-4"></a>
### [Oracle 12 月补丁修复 XML DB 预认证 RCE 漏洞 Oracle24Shell](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 7.5/10

据转载自 The Hacker News 的报道，Oracle 在 12 月关键补丁更新中修复了 Oracle XML DB 的漏洞 CVE-2026-127507（代号 Oracle24Shell），CVSS 为 9.8。该漏洞已存在约 24 年，由解析 HTTP 认证头时的整数下溢导致越界写，攻击者无需登录即可远程执行系统命令。除 Web 接口外，也可通过默认 1521 端口的数据库监听器触发，且不会留下常规登录失败审计记录。受影响版本为 19.3–19.32、21.3–21.24、23.4.0–23.26.3（含 Free 版）；19c 和 23ai 需分别升级到 19.33 和 23.26.4 或更高版本，21c 需安装 12 月补丁。报道称暂无明确的在野利用，但技术分析和第三方利用代码已经流出。已停止支持的旧版本（如 9.2、10.2）同样存在同源底层缺陷，但官方不再提供常规补丁。

telegram · zaihuapd · 12月16日 16:25

**「背景」** Oracle XML DB 是 Oracle 数据库内置的组件，用于通过 HTTP 等接口处理 XML 数据，因此在默认配置下也能经网络触达。Oracle 按季度发布关键补丁更新（CPU），据检索结果，此次漏洞 CVE-2026-127507 在 2026 年 12 月 15 日发布的关键安全补丁公告中修复，Xint 等安全团队已发布技术分析。

**「影响」** 对受影响版本的数据库管理员来说，应尽快安装补丁，并限制 1521 端口和 XML DB 的 HTTP 访问范围；利用代码已流出，拖延会增加风险。仍在使用已停止支持版本的机构得不到官方补丁，只能升级到受支持版本或严格收紧网络访问。由于该漏洞不会留下常规登录失败记录，仅依赖认证失败日志可能无法发现攻击。本文为 Telegram 对原文的简短转载，CVE 编号和版本范围应与 Oracle 官方公告核对。

<details><summary>参考链接</summary>
<ul>
<li>Oracle24Shell: A 24-Year-Old Pre-Authentication RCE in Oracle Database&#x27;s Default Configuration - Xint Blog | Insights from Offensive Security Researchers</li>
<li>Oracle24Shell (CVE-2026-127507): Oracle Database RCE</li>

</ul>
</details>

**标签**: `#Oracle Database`, `#CVE-2026-127507`, `#remote code execution`, `#vulnerability`, `#patch management`

---

<a id="item-tech-news-5"></a>
### [Google 发布 Gemini Titanium，仅限获批合作伙伴使用](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.5/10

Google 发布了面向网络防御的前沿模型 Gemini Titanium，通过 Fairwind Program 新增的 Fairwind Beacon 层级，只向经过额外审查的获批合作伙伴开放，并非公开可用。Google 称该模型已在部分内部团队部署，并与 Wiz、Mandiant 及 Google 安全运营团队等测试。Google 还表示，早期测试中五组安全研究人员在 48 小时内用它发现并报告了 100 多个零日漏洞，相关发现正按负责任披露流程处理。以上“业界领先”的性能和漏洞数量均为 Google 自述，所提供材料没有基准测试、方法、漏洞严重程度或独立验证。

telegram · zaihuapd · 12月17日 01:38

**「背景」** 零日漏洞是指厂商尚未修复、也没有公开补丁的安全缺陷，因此“48 小时发现 100 多个”的说法能否成立，要看这些漏洞经过多少验证、严重程度如何。按负责任披露流程，研究者要先私下通知厂商，等修复后再公开细节。Gemini Titanium 的受限发放方式，就是为了控制这类强攻防能力的滥用风险。目前检索到的报道（如 tool-1-2、tool-1-3）基本复述了 Google 的说法，没有提供独立的漏洞清单或评测方法。

**「影响」** 对多数开发者和中小团队而言，目前无法直接使用 Titanium，只有通过审查的 Fairwind Beacon 合作伙伴才能接触。在访问条件和独立评测公开之前，不宜把“100 多个零日漏洞”视为已验证的能力，也不宜以此为由改变自身的安全审计流程。

**「社区讨论」** Hacker News 上的评论主要围绕访问限制：有人担心网络安全类模型都需要审批，普通开发者和初创公司难以跟上，也有人质疑“可信客户”究竟指谁。另有评论者认为，逆向工程对防御方同样重要，如果营销页把它视为比渗透测试更危险的能力，要么是表述有误，要么是限制过度。

<details><summary>参考链接</summary>
<ul>
<li>Google Debuts Gemini Titanium Cyber Model on Fairwind Beacon | AI Weekly</li>
<li>Google limits its Gemini Titanium hacking model to vetted defenders</li>

</ul>
</details>

**标签**: `#Gemini Titanium`, `#cybersecurity AI`, `#zero-day vulnerabilities`, `#Google`, `#vulnerability discovery`

---

<a id="item-tech-news-6"></a>
### [加拿大通过 C-22 法案,Windscribe 宣布退出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

据加拿大公民自由协会\(CCLA\)的说法,加拿大已通过 C-22 法案:政府可以在无需司法授权的情况下,要求任何数字服务\(包括通讯应用、智能家居设备、笔记本电脑和手机\)在产品中内置监控能力,并可能要求企业追踪用户位置、互动对象和所用应用,最长保留 6 个月,相关义务还可秘密下达。加拿大 VPN 服务商 Windscribe 宣布不会遵守,并将退出加拿大。以上内容主要来自一篇简短的 Hacker News 帖子和 CCLA 的主张,法案原文与适用范围并未在所提供材料中得到独立核实;帖子中提到的政府网络攻击提醒也没有给出来源。

hackernews · slopinthebag · 12月16日 23:44

**「背景」** 加拿大此前已有多项“合法访问”\(lawful access\)立法尝试,要求通信服务商提供用户信息并承担更多数据留存义务;检索到的维基百科条目称,相关法案扩大了第 15 部分,可能加入额外的数据留存要求。法律与隐私研究者此前也已批评 C-22 的“全面元数据留存”机制以及对加密的威胁。需要注意:检索结果只是摘要片段,C-22 的具体条文、适用范围和“无需司法授权”的说法,仍主要来自 CCLA 和 Windscribe 的陈述,未经独立核实。

**「对加拿大服务商和用户的影响」** 对在加拿大设有实体或基础设施的 VPN、通讯和云服务商来说,眼下要决定的是留下并接受可能的强制义务,还是迁出。Windscribe 已选择迁出,并称留下就意味着削弱用户的隐私保护。不过,Windscribe 自己的 warrant canary 页面称,要强制它记录日志,仍需要一项涵盖 VPN 的新法规或针对它的政府命令,所以义务不会随法案通过自动生效。政府则回应说,Signal、Windscribe、NordVPN、Apple 和 Meta 等公司误读了法案,该说法来自 5 月的一篇搜索摘要。具体义务的范围要等法规或命令出台后才能确定,加拿大用户可以先查看自己所用服务商的注册地和透明度声明。

**「社区讨论」** 自称 Windscribe 员工的评论者称,C-22 于今年 3 月提交,经众议院和参议院审议时几乎没有引起媒体和公众关注,这一说法是其个人陈述。其他评论者则提出,强制留后门会扩大攻击面,并以 Salt Typhoon 通过 CALEA 系统入侵 AT&amp;T 和 Verizon 为例;也有人预计,法案中最严重的条款会面临《权利与自由宪章》第 8 条\(禁止不合理搜查和扣押\)下的挑战。

<details><summary>参考链接</summary>
<ul>
<li>Lawful Access Act - Wikipedia</li>
<li>(Un)Forced Errors: Analysis of Proposed Surveillance Law Expansion under Bill</li>
<li>Windscribe Warrant Canary</li>
<li>Windscribe is Leaving Canada - Reddit</li>
<li>Tech Exodus: Why Bill C-22&#x27;s Privacy and Security Risks Will Drive Digital ...</li>

</ul>
</details>

**标签**: `#privacy`, `#surveillance-legislation`, `#Canada-Bill-C-22`, `#VPN`, `#digital-rights`

---

<a id="item-tech-news-7"></a>
### [影子图书馆 Anna&\#x27;s Archive 宣布疑因执法行动关停](https://annas-archive.gl/) ⭐️ 7.0/10

据转引 TorrentFreak 的 Telegram 消息，Anna&\#x27;s Archive 于 2026 年 12 月 16 日发布告别公告，称因疑似执法行动，运营团队已失去对服务器的访问权限，项目可能永久终止。该平台此前因版权问题面临多起诉讼。报道称大部分馆藏数据已有备份，但原网站能否恢复仍不确定。关停原因、范围和具体经过均来自二手转述，尚无其他来源核实。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**「背景：Anna&\#x27;s Archive 的来历」** Anna&\#x27;s Archive 源自匿名项目 Pirate Library Mirror（PiLiMi）。该项目在 2022 年 9 月完成了对 Z-Library 的镜像备份，起初侧重保存数据，而非提供可检索的服务。2022 年 11 月，在美国执法部门对 Z-Library 采取行动数日后，Anna&\#x27;s Archive 出现。TorrentFreak 报道称，运营者此次因疑似执法行动而被锁在服务器和大部分捐款之外，网站可能永久关闭。

**「影响」** 依赖该站检索书籍和论文的研究者与读者将失去主要入口，只能转向 Z-Library、Libgen 等替代站点，或 WeLib 这类据称镜像了其大部分馆藏的站点。数据能否长期保存，取决于有多少人继续做种这些种子；这些替代站点的可用性和合法性，本文来源均未核实。

**「社区讨论」** 评论者普遍把它视为重要资源，但对保存前景看法不一：robtherobber 认为做种者可能不多，种子分类过粗也让他不愿参与；davem8 则称自己花约 1.1 万欧元搭建服务器，下载并做种了 Sci-Hub、Z-Library 和 Libgen 杂志等数据。另有评论者推荐 WeLib、Z-Library 和 Libgen 作为替代，这些均为个人说法，未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://torrentfreak.com/annas-archive-shuts-down-following-apparent-enforcement-action/">Anna&#x27;s Archive Shuts Down Following Apparent Enforcement ...</a></li>

</ul>
</details>

**标签**: `#Anna&\#x27;s Archive`, `#shadow libraries`, `#data preservation`, `#torrent seeding`, `#copyright`

---

<a id="item-tech-news-8"></a>
### [iOS 相机权限绕过漏洞 CVE-2026-86990:点“不允许”仍可能被访问](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 7.0/10

dbg.re 上的一篇文章披露了 iOS 漏洞 CVE-2026-86990:用户在相机权限弹窗中点“不允许”后,应用仍可能访问相机。由于未提供文章正文,具体利用机制、严重程度和影响范围无法核实;从 URL 看,问题可能与 CMCapture 有关,但这只是推测。据评论者 jrmg 引用文章内容,苹果已于 2026 年 10 月 26 日修复:iOS/iPadOS 为 27.2、26.7.2 和 18.7.11,macOS 为 27.2 和 26.7.2,visionOS 为 27.2。

hackernews · MrFinch · 12月16日 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**「背景:漏洞机制」** iOS 应用访问相机前需要用户授权,由系统相机守护进程判断调用方是否有权限。据 dbg.re 文章的摘要,这个漏洞出在权限判断环节:被用户拒绝相机权限的应用,发送了为苹果“测距仪”\(Measure\)应用创建的相机源 sourceToken,守护进程便按 Measure 的权限放行,应用因此拿到实时相机画面。另一篇第三方技术解读称,这类应用无需特殊 entitlement,有时还不会出现绿色指示点,但该说法未经原文或苹果证实。

**「影响」** 如果上述修复版本信息属实,仍在使用受影响系统的用户应升级到对应的已修复版本,尤其是仍停留在 iOS 18.x 或 26.x 旧分支的设备。由于缺少漏洞细节,目前无法判断是否有真实攻击利用,也无法确定哪些设备或应用场景受影响。

**「社区讨论」** 评论者 hnburnsy 对相机指示灯并非由硬件强制驱动感到意外,并引用苹果安全博客称,似乎只有 iPhone 18 和 Duo 强制执行硬件指示。前苹果 FaceTime 团队员工 neuralkoi 则称,按其过往经验,拥有足够特权的进程\(如 FaceTime 进程\)可以访问相机,这有助于理解苹果的特权模型,但他也说明情况可能已经变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/">CVE-2026-86990: A Camera Permission Bypass on iOS - dbg.re</a></li>
<li><a href="https://dev.ponkotsu.dev/entry/ios-cve-2026-86990-cmcapture-camera-permission-bypass-en">iOS CVE-2026-86990 Detailed — CMCapture Camera Permission ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#camera permission bypass`, `#CVE-2026-86990`, `#privacy`, `#Apple`

---

<a id="item-tech-news-9"></a>
### [MIT 页面列出 Alpöge、匿名作者与 Claude 在 41 条之外的更多定理](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) ⭐️ 7.0/10

MIT 数学系网站上的一个页面列出了 Alpöge、一位匿名作者与 Claude 署名的“更多定理”,是此前公布的 41 条定理之后的补充。页面正文没有提供给我们,因此无法核实这些结果的具体内容、证明方式或是否经过独立审查。评论区摘录了一条据称是页面内容的描述:证明了 EllipticTorsionPolyBound,即数域 K 上的椭圆曲线至多有 T\_4\(64^300\)·\[K:ℚ\]^1080 个挠点。这一说法未经页面原文确认,但从其表述看,这些结果似乎是形式化、可机器检查的陈述。

hackernews · throwway262515 · 12月16日 19:15 · [社区讨论](https://news.ycombinator.com/item?id=50924467)

**「背景」** 据《科学美国人》报道,Anthropic 员工 Levent Alpöge 此前在 X 上发帖,称他借助内部版本的 Claude 得到了 41 条新的数学证明。MIT 的 Andrew Sutherland 借助 Claude Code,对 12 月 12 日收到的 15 个 Lean 项目,与 12 月 7 日公布的 41 条命题陈述逐一做了独立核对。该核对页面称,源代码中还证明了不在这 41 条之内的定理,仓库 README 列出了 62 条,但作者并未将它们作为成果宣布。本条目讨论的正是这份“额外定理”清单。

**「社区讨论」** 评论者关注的是 AI 数学工作的性质。有人追问这些系统是在提出新猜想,还是只在解决已有问题;也有人引用陶哲轩的比喻,认为即使拿到答案,理解背后的大量铺垫仍然很难。另一位评论者指出,这类闭环有效是因为计算可以验证定理,另有评论者提到巨大的显式常数在纯数学证明中并不罕见。其中关于模型“预测”了部分定理的说法只是个人截图和转述,不能视为证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/index.html">Verification of the Alpöge–Anonymous–Claude Lean proofs</a></li>
<li><a href="https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html">The further theorems - MIT Mathematics</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropics-game-changing-math-results-verified-by-independent-mathematician/">Anthropic’s game-changing math results verified by ...</a></li>

</ul>
</details>

**标签**: `#AI mathematics`, `#automated theorem proving`, `#Claude`, `#formal verification`, `#number theory`

---

<a id="item-tech-news-10"></a>
### [谷歌发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 6.5/10

谷歌推出两款实时语音模型:面向生产环境语音智能体的 gemini-live-1,以及支持全双工实时对话的 gemini-live-duplex-1。两者均可在 Google AI Studio 和 Gemini API 中使用。开发者可通过 Live Interactions API 以 WebRTC 或 WebSocket 接入 Duplex 模型,并使用异步工具调用和 Google 搜索 grounding。原文内容缺失,目前没有基准测试、架构或定价细节,这些信息仅能从社区引用的公告片段中得知,上述能力均为厂商的官方说法,尚无独立评测。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景:全双工语音与 Live API」** 传统的实时语音 Agent 多按“轮次”处理:先等用户说完,再生成回复,打断和重叠说话往往不自然。据 Google DeepMind 的模型卡介绍,Gemini Live Duplex 1 属于全双工模型,可在说话的同时持续处理输入的音频和视频流,并支持自然重叠、主动倾听提示和随时插话。以上描述来自厂商资料,目前没有独立评测可以佐证。

**「影响」** 已在 Gemini API 上运行语音智能体的开发者,可以评估是否把现有模型升级为 gemini-live-1,并对照官方的模型对比指南和定价文档。需要自然打断、重叠说话等交互的团队可试用 Duplex 模型,但早期用户反馈出现音频滞后和回声,上线前应在真实音频设备与较长对话中充分测试。

**「社区讨论」** 早期试用者报告了一些问题:rahimnathwani 称 Duplex 对话几分钟后音频开始落后,屏幕上的文字记录比听到的内容领先几句,他希望这只是 AI Studio 界面问题而非模型问题;collabs 则复现了不戴耳机时模型听到自己声音、自言自语的回声问题。也有用户\(如 aiiotnoodle\)简单试用后觉得效果不错,不过这只是个别的使用感受。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#voice-AI`, `#full-duplex`, `#Live API`, `#Google`

---