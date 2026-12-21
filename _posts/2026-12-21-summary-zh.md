---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

> 从 28 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SemiAnalysis：内蒙古承诺数据中心容量约 34GW，已交付仅约 4GW](#item-tech-news-1) ⭐️ 7.5/10
2. [研究者称曾获取 Gemini 用户聊天标题实时流](#item-tech-news-2) ⭐️ 7.0/10
3. [Colin McDonnell 文章称 TypeScript 新增 Content Mapper API，细节待证实](#item-tech-news-3) ⭐️ 7.0/10
4. [Emby Server 字幕转换接口曝未授权参数注入漏洞，可致远程代码执行](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepSeek 开源分布式文件系统 3FS 再度受到关注](#item-tech-news-5) ⭐️ 6.5/10
6. [macOS 存在 17 年的 HFS 压缩文件缺陷:评论指向 install\(1\)清除压缩标志](#item-tech-news-6) ⭐️ 6.5/10
7. [国安部称 Optimizely 漏洞致 178 家机构官网被注入恶意脚本](#item-tech-news-7) ⭐️ 6.5/10
8. [OpenAI 研究：研究员对自己的 Codex 会话近半不清楚](#item-tech-news-8) ⭐️ 6.5/10
9. [Luxir：Solr 原作者推出的开源 C++ 搜索引擎](#item-tech-news-9) ⭐️ 6.0/10

**财经新闻**
1. [高通确认缩减全球员工规模](#item-finance-news-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SemiAnalysis：内蒙古承诺数据中心容量约 34GW，已交付仅约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.5/10

SemiAnalysis 在实地走访乌兰察布和呼和浩特和林格尔两大数据中心集群后表示，其 China Datacenter Model 估算内蒙古已承诺的数据中心容量约为 34GW，其中乌兰察布约 25GW。此前被广泛引用的数字是截至 6 月乌兰察布 12.5GW。该机构称，34GW 中约 4GW 已交付，约 4GW 在建，约 7GW 有公布的建设时间表，其余处于土地或电力指标的早期审批阶段；预计 2026 至 2028 年在线容量将增至三倍。这些均为该机构自建模型的估算，来源文章（摘录被截断）未提供可独立核实的数据，且“承诺容量”不等于实际可用容量。

rss · Semianalysis · 12月20日 05:34

**「背景」** 此前被广泛引用的数字是,乌兰察布一地的数据中心承诺容量约为 12.5GW,外部资料称其分布在近 100 个企业数据中心。这类“承诺容量”指已立项、已规划或已申请土地与电力指标的容量,并非已交付或已投运的容量,SemiAnalysis 的新估算也据此区分了交付、在建和早期阶段。

**「影响」** 按 SemiAnalysis 的判断，电力正成为瓶颈：内蒙古正在建设配套可再生能源的专用输电设施，规划支撑 7.6GW 数据中心负荷，远低于 34GW 的承诺规模，并预计 2027 年供电偏紧。因此，关注中国算力供给的人不宜直接按 34GW 推算可用算力，而应分别跟踪实际交付容量和电力配套进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.llms.blog/posts/inside-ulanqab-how-inner-mongolia-became-the-12-5gw-epicenter-of-chinas-ai-data-center-boom">Ulanqab: China&#x27;s 12.5GW AI Data Center Hub | LLMs Blog</a></li>
<li><a href="https://datacentersx.com/deployment-china-ulanqab.html">Ulanqab and China&#x27;s AI Data Center Hubs | DatacentersX</a></li>

</ul>
</details>

**标签**: `#China datacenters`, `#AI infrastructure`, `#Inner Mongolia`, `#datacenter capacity`, `#SemiAnalysis`

---

<a id="item-tech-news-2"></a>
### [研究者称曾获取 Gemini 用户聊天标题实时流](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 7.0/10

一篇安全研究博文称,作者发现了 Google Gemini 的一个漏洞,可以拿到其他用户聊天标题的实时流。由于未提供原文,具体的技术机制、影响范围和受影响的账户类型均无法核实。据评论区转述,该漏洞约在 70 天后修复,Google 支付了 31,337 美元赏金;这些细节只是评论者的说法,并非来自原文。

hackernews · sdko · 12月20日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50980867)

**「背景」** Gemini 会为每个对话自动生成标题,并通过订阅式的数据流把标题更新推送给客户端。据研究者文章的摘要,只要 Gemini 通过这条数据流发送了某个对话的标题更新,他的浏览器就能收到,且不需要用户 ID、对话链接,甚至不需要 Google 账号。第三方报道称,Google 已修复该问题并支付了 31,337 美元赏金;复测显示数据流不再返回对话内容,但订阅通道本身仍可打开。由于原文正文未能获取,具体漏洞机制和影响范围仍有待核实。

**「影响」** 聊天标题可能暴露用户的提问主题,因此这类泄露对隐私很敏感。在原文明确受影响范围之前,企业用户无法确认自己的账户是否被波及,评论区中已有用户打算就此向 Google 客户经理询问。

**「社区讨论」** 评论者主要关注两点:一是漏洞是否只影响个人 Gmail 账户,还是也涉及企业云账户\(ninefathom 表示会向 Google 询问\);二是修复耗时和赏金是否合理,modelwarden 认为 70 天过长,Shank 认为 31,337 美元相对于事件潜在后果偏低,而 wolvoleo 则认为这是一笔可观的奖励。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles | Paul ...</a></li>
<li><a href="https://aigovernance.com/news/gemini-chat-titles-were-publicly-streamed-without-authentication">Gemini Chat Titles Were Publicly Streamed Without…</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#security vulnerability`, `#AI privacy`, `#bug bounty`, `#Google`

---

<a id="item-tech-news-3"></a>
### [Colin McDonnell 文章称 TypeScript 新增 Content Mapper API，细节待证实](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

Hacker News 上一篇文章（标题为《TypeScript 的新 Content Mapper API 意义重大》）称，TypeScript 新增了 Content Mapper API。从评论推断，它可以把 SQL 等非 TypeScript 内容映射为类型安全的代码。但本条目没有提供文章正文，版本号、发布状态、稳定性和具体用法都无法从现有材料确认，以下内容主要来自评论的转述，并非已验证的功能说明。

hackernews · colinmcd · 12月20日 07:48 · [社区讨论](https://news.ycombinator.com/item?id=50974454)

**「背景」** 此前,TypeScript 编译器本身无法直接为 SQL、CSS Modules、Vue 等非 TS 文件提供类型,开发者通常依赖代码生成工具\(如 pgTyped 会从 SQL 查询生成类型\),或依赖包装 tsc 的专用工具来检查 Vue、Svelte 等文件。搜索摘要显示,Content Mappers 是 TypeScript 7.1 加入的、内置于 tsc 的官方插件机制,用于为这类非 TS 文件提供类型;由于本文正文未能获取,这些细节来自搜索摘要而非原文。

**「潜在影响」** 如果评论的理解属实，使用原生 SQL 的 TypeScript 项目可能不必再依赖 ORM 来获得类型检查，ORM 本身也可能得以简化。不过该 API 的成熟度和兼容性尚未证实，开发者应先阅读原文及 TypeScript 官方文档，再决定是否调整技术栈。

**「社区讨论」** 评论者 wg0 认为有了 SQL 映射器，许多 ORM 就不再必要；owlstuffing 则指出 Java 的 Manifold 项目已提供类似能力，内置 SQL、GraphQL、JSON、XML 等支持。另有评论者持不同看法：slifin 引用 Rich Hickey 的观点，认为全局共享类型在上下文不一致时是反模式；abuob 则期待 TypeScript 借此成为 AI 时代的主流语言。这些都是个人观点，而非已证实的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>
<li><a href="https://computingforgeeks.com/typescript-content-mappers/">TypeScript Content Mappers Tested: CSS Modules and TOML ...</a></li>
<li><a href="https://github.com/adelsz/pgtyped">GitHub - adelsz/pgtyped: pgTyped - Typesafe SQL in TypeScript</a></li>

</ul>
</details>

**标签**: `#TypeScript`, `#Content Mapper API`, `#type safety`, `#ORMs`, `#developer tooling`

---

<a id="item-tech-news-4"></a>
### [Emby Server 字幕转换接口曝未授权参数注入漏洞，可致远程代码执行](http://4.10.2.0/) ⭐️ 7.0/10

据转述的 GitHub 安全通告，Emby Server 的未授权字幕转换接口存在参数注入漏洞，攻击者可通过特制请求向 ffmpeg 注入参数，进而触发内置 AC-4 解码器的堆越界写，实现任意文件写入或控制流劫持。通告称已在 Emby Server 4.10.2.0 上验证了无需凭据的确定性利用链：可创建或截断服务用户可写路径下的文件，通过重置配置进入启动向导并获取管理员权限，最终以服务用户身份执行代码。任何可访问 HTTP 端口的部署均在受影响范围内。该消息来自 Telegram 转载，未提供 CVE 编号、修复版本或补丁状态，原始通告也无法从所给链接（仅为版本号）确认。

telegram · zaihuapd · 12月20日 11:18

**「背景知识」** Emby Server 是自托管媒体服务器，会调用 ffmpeg 处理媒体和字幕转换。参数注入指外部输入未经严格过滤就被拼进命令行，攻击者因此可以给 ffmpeg 附加本不该出现的选项。本次通告称，这一步可进一步触达 Emby 内置的 AC-4 解码器（AC-4 是一种音频编码格式）并引发堆越界写，随后升级为任意文件写入和代码执行。目前提供的材料没有给出 CVE 编号、修复版本或补丁状态，原始通告也无法从所给链接核实。

**「影响」** 自建 Emby 的用户应尽快核实自己运行的版本，并避免将 HTTP 端口直接暴露到公网，例如改为仅内网访问或通过 VPN、带认证的反向代理访问。由于目前未见修复版本信息，应关注 Emby 官方和原始 GitHub 通告以确认补丁；同时以最小权限运行服务用户，可限制被利用时的文件写入与代码执行范围。

**标签**: `#Emby`, `#remote code execution`, `#ffmpeg argument injection`, `#vulnerability disclosure`, `#self-hosted media server`

---

<a id="item-tech-news-5"></a>
### [DeepSeek 开源分布式文件系统 3FS 再度受到关注](https://github.com/deepseek-ai/3fs) ⭐️ 6.5/10

DeepSeek 的开源高性能分布式文件系统 3FS 再次出现在 Hacker News 上。据评论者介绍,该项目使用 FoundationDB 存储分布式元数据,面向高吞吐的 AI 工作负载。本条目没有提供仓库正文,因此缺少基准测试、版本号、部署条件等细节。评论者还指出,该项目约两年前就已发布,这并非新进展,且仓库的提交历史已被清空。

hackernews · anigbrowl · 12月20日 18:22 · [社区讨论](https://news.ycombinator.com/item?id=50979897)

**「背景」** 3FS 全称 Fire-Flyer File System,是 DeepSeek 为 AI 训练和推理负载设计的并行分布式文件系统,依托现代 SSD 和 RDMA 网络提供共享存储层。外部报道显示,它于 2025 年 2 月底随 DeepSeek 的开源周与 Smallpond 数据处理框架一同开源,因此这次在 Hacker News 上的讨论是旧项目重新浮现,而非新发布。

**「社区讨论」** 评论者 londons\_explore 质疑 3FS 的性能,认为与底层存储的理论总吞吐量相比,其表现看起来偏低,但这只是目测判断,并无测试数据支持。另一位评论者 nyc\_pizzadev 指出,分布式文件系统复杂且运维成本高,大规模运行有时需要专门团队;他还介绍了自己基于 S3 开发的 FiberFS,作为另一种设计思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">Fire-Flyer File System (3FS) - GitHub</a></li>
<li><a href="https://www.tomshardware.com/pc-components/storage/deepseek-releases-powerful-new-parallel-file-system-fire-flyer-fire-system-made-open-source">DeepSeek brings disruption to AI-optimized parallel file ...</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/02/deepseek-3fs-and-smallpond-framework/">DeepSeek Releases 3FS &amp; Smallpond Framework - Analytics Vidhya</a></li>

</ul>
</details>

**标签**: `#distributed-filesystem`, `#DeepSeek`, `#FoundationDB`, `#AI-infrastructure`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [macOS 存在 17 年的 HFS 压缩文件缺陷:评论指向 install\(1\)清除压缩标志](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 6.5/10

一篇博客文章追溯了 macOS 中一个存在约 17 年的缺陷,据评论推断与 HFS 压缩文件和“compressed”标志有关。评论者称,install\(1\) 在处理未修改的文件时会清除该标志,可能使文件变成空文件或损坏。由于未提供文章正文,具体触发条件、影响的 macOS 版本以及是否已修复,均无法核实。

hackernews · todsacerdoti · 12月20日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50979750)

**「背景：HFS 透明压缩与文件标志」** macOS 的透明文件压缩\(HFS+ 时代引入,APFS 通过 DECMPFS 框架沿用\)会把压缩后的数据存放在文件的资源叉等位置,并用 UF\_COMPRESSED 标志告知系统如何解读;应用程序读到的仍是正常内容。博文称,install -C 或 chflags\(2\)、fchflags\(2\) 这类接口一旦清除该标志,原本已压缩的文件就会显示为空,但文件实际内容并未丢失。以上技术细节来自博文摘要与相关检索结果,正文全文未能获取,修复情况也未经核实。

**「影响」** 评论者 jonhohle 称,他曾遇到类似问题,并被告知只要修改标志,就必须以兼容的方式进行。这说明,对 HFS 压缩文件调用部分 POSIX 文件 API 或工具时,不一定像透明压缩那样安全。处理这类文件的开发者和运维人员应谨慎修改文件标志,并为相关路径补充测试。这一建议仅依据评论,未经原文或其他来源证实。

**「社区讨论」** 评论者对责任归属有分歧:lysium 认为问题主要在文件系统,因为它允许在不解压文件的情况下清除“compressed”标志,而不只是 install\(1\) 的问题。另一些人讨论设计取舍:dutchvanderlind 批评 Apple 在迁移到 APFS 时保留了基于资源分支的 HFS 压缩;kccqzy 则认为,当初复用资源分支可能是为了避免完全破坏与 Leopard 的兼容性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug</a></li>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug</a></li>
<li><a href="https://jtsylve.blog/post/2026/06/08/APFS-DECMPFS">Transparent Compression ( DECMPFS ) – Joe T. Sylve, Ph.D. – Digital...</a></li>

</ul>
</details>

**标签**: `#macOS`, `#filesystem`, `#HFS compression`, `#APFS`, `#bug analysis`

---

<a id="item-tech-news-7"></a>
### [国安部称 Optimizely 漏洞致 178 家机构官网被注入恶意脚本](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 6.5/10

据中国国家安全部披露，攻击者利用网站优化平台 Optimizely 的漏洞，向 BBC、CNN、汇丰银行、Zoom、宜家等 178 个机构的官网注入恶意代码。国安部称受害网站服务器本身未被攻破，恶意脚本是经平台官方 CDN 随正常资源下发的，事发当日恶意载荷被改写 26 次。链上记录显示攻击者钱包已收到多笔加密货币，但究竟有多少银行卡号和登录凭据流向攻击者服务器仍不清楚。以上内容均来自国安部的说法，转载文章未给出 CVE 编号、漏洞机理、具体时间线，也未见 Optimizely 的回应或独立安全机构的验证。

telegram · zaihuapd · 12月20日 03:02

**「背景:第三方脚本供应链」** Optimizely 是企业用来做网站改版测试和个性化展示的平台,客户网站会直接加载其托管的脚本,因此脚本一旦被篡改,所有引用它的站点都会受影响,网站自身服务器无需被攻破。Cybernews 在 11 月 17 日的报道称,该攻击于 11 月 16 日被发现,攻击者向 Optimizely 托管的脚本注入了恶意 JavaScript。Bitdefender 称受影响机构为 178 家,访问者面临银行卡窃取、加密货币盗窃和 iOS 漏洞利用等风险,Bitsight 则将此事关联到 CVE-2026-132224。这说明国安部的说法并非唯一信源,但上述摘要并未交代具体漏洞机制,国安部提到的 26 次载荷改写和链上钱包收款也未得到独立核实。

**「影响」** 如果该说法属实，使用 Optimizely 脚本的网站即使自身服务器安全，也可能经第三方 CDN 向访客下发恶意代码。相关站点运营方宜核查页面加载的 Optimizely 资源，并关注 Optimizely 官方通告。在缺乏厂商确认和独立验证之前，对具体受害范围与数据泄露规模应持谨慎态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/178-company-websites-infected-malware/">Optimizely script attack hit 178 major websites | Cybernews</a></li>
<li><a href="https://www.bitsight.com/blog/cve-2026-132224-optimizely-third-party-supply-chain-attack">Optimizely CVE-2026-132224: Details, Impact, and Response</a></li>
<li><a href="https://www.bitdefender.com/en-us/blog/hotforsecurity/optimizely-hack-malware-178-organizations">Optimizely hack exposed users to malware on major sites</a></li>

</ul>
</details>

**标签**: `#supply-chain-attack`, `#Optimizely`, `#web-security`, `#CDN`, `#credential-theft`

---

<a id="item-tech-news-8"></a>
### [OpenAI 研究：研究员对自己的 Codex 会话近半不清楚](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 6.5/10

OpenAI 发布研究《Staying in the loop》，用测验检验其内部研究人员对自己近期 Codex 会话的了解程度。94 名研究员共回答 540 道选择题，43% 的情况下回答“不知道”，在尝试作答的题目中正确率为 45%。研究分析了 4 月至 11 月的 15 万个内部上下文窗口，发现 Codex 在最终回答中只提及不到一半的设计决策。以上数据来自 OpenAI 对自家产品的内部研究，经 The Next Web 报道、Telegram 转述，目前未见方法细节或独立复现。

telegram · zaihuapd · 12月20日 16:56

**「背景：智能体介导的研究与人工监督」** Codex 是 OpenAI 的编码智能体，在内部研究中可自主完成编写代码、设计并运行实验等多步骤工作，因此人类研究员能否看清并理解它做出的设计决策，就成了“人在回路中”监督的核心问题。OpenAI 官网上该研究的标题为《Staying in the loop: Measuring human oversight of agent-mediated AI research》，从检索摘要看，其做法是追踪 Codex 在设计实验时做出的决策，并衡量研究员能否识别这些决策。

**「影响」** 对使用编码智能体的团队而言，这说明仅凭智能体的最终回答，可能无法掌握其中的设计决策，不能默认人类审查者已经了解全部改动。涉及重要结果时，可考虑增加独立检查。OpenAI 也表示，许多实验风险较低，重要结果会有额外检查，因此这些数据不应直接推断为高风险场景中的实际失控率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/human-oversight-of-ai-research/">Staying in the loop : Measuring human oversight of... | OpenAI</a></li>
<li><a href="https://hoton.ai/tr/news/staying-in-the-loop-measuring-human-oversight-of-agent-media-183rwwh">Staying in the loop : Measuring human oversight of... | HotON.ai</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Codex`, `#human oversight`, `#OpenAI research`, `#coding agents`

---

<a id="item-tech-news-9"></a>
### [Luxir：Solr 原作者推出的开源 C++ 搜索引擎](https://luxir.org/) ⭐️ 6.0/10

Luxir 是一个新发布的开源搜索引擎，用 C++ 编写，把全文检索、向量检索、分面搜索和分析引擎合在一起。据评论者引用的 GitHub README，它出自 Apache Solr 原作者、Lucene/Solr 长期提交者 Yonik Seeley 之手。落地页宣称其目标是“每核、每 GB、每美元提供最多的搜索能力”，但目前没有公开的基准测试或与同类产品的对比，这一效率说法尚未得到验证。本文所依据的材料只有落地页标题和社区评论，细节有限。

hackernews · kordlessagain · 12月20日 17:54 · [社区讨论](https://news.ycombinator.com/item?id=50979538)

**「背景:Solr 作者与搜索引擎赛道」** Luxir 的作者 Yonik Seeley 是 Apache Solr 的原作者,也是 Lucene/Solr 的长期提交者。GitHub 项目页称其为原生代码实现,主打高吞吐、高效内存利用以及并行索引、合并和搜索。这一领域已有 Manticore、Typesense 等 C++ 搜索引擎,以及 turbopuffer、LanceDB 等向量检索产品,因此评论者关心的是 Luxir 与它们的差异,目前尚无公开基准测试可供比较。

**「影响」** 对正在选型的团队来说，Luxir 目前更适合作为观察对象，而不是生产方案：缺少基准测试、功能对比和稳定性证据，评论中也有人指出 Manticore 等同类产品已可用于生产。若要评估，应先自行测试其在目标数据规模下的资源占用与查询性能，并与现有方案对比。

**「社区讨论」** 评论者主要关心差异化：harshreality 认为 Luxir 与同为 C++ 编写、功能目标相近且已稳定可用的 Manticore 重叠，还额外引入了新的查询协议；esafak、skadamat 和 agosta 则追问它与 LanceDB、turbopuffer、Typesense、Algolia 的区别，并要求提供功能对比和基准测试。也有评论者（rancar2）认为作者在 Solr/Lucene 上的经验是可信度来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/luxir-search/luxir">GitHub - luxir - search / luxir : search at the speed of light · GitHub</a></li>
<li><a href="https://yonik.com/about/">Yonik Seeley | Solr &#x27;n Stuff</a></li>

</ul>
</details>

**标签**: `#search-engine`, `#open-source`, `#vector-search`, `#full-text-search`, `#Solr-Lucene`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [高通确认缩减全球员工规模](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 6.0/10

高通于 12 月 18 日确认正在缩减全球员工规模，但未公布裁员人数和涉及部门；知情人士称，调整将持续到 2027 年 2 月，涉及约 7%的员工。

telegram · zaihuapd · 12月20日 09:08

**「背景」** 高通最大的业务是手机芯片，上一季度（截至 9 月的财年第四季度）这项收入同比下降 26%至 51.37 亿美元；公司管理层称，内存相关的疲软拖累了手机业务，同时苹果产品收入持续下滑。

**「影响」** 此前有美国媒体披露高通将在加州削减 517 个岗位；高通上季手机芯片收入同比下降 26%至 51.37 亿美元，但来源并未说明这是裁员的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marketbeat.com/earnings/reports/2026-11-4-qualcomm-incorporated-stock/">Qualcomm (QCOM) Q4 2026 Earnings Results &amp; Call Transcript</a></li>
<li><a href="https://www.fool.com/earnings/call-transcripts/2026/11/05/qualcomm-qcom-q4-2026-earnings-call-transcript/">QUALCOMM (QCOM) Q4 2026 Earnings Call Transcript</a></li>
<li><a href="https://www.cnbc.com/2026/11/04/qualcomm-qcom-earnings-report-q4-2026.html">Qualcomm (QCOM) earnings report Q4 2026 - CNBC</a></li>

</ul>
</details>

**标签**: `#Qualcomm`, `#layoffs`, `#semiconductors`, `#restructuring`, `#smartphone chips`

---