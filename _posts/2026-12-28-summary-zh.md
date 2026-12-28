---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 36 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [IACR 新论文：针对 38 步 SHA-512 的碰撞攻击，完整哈希未受影响](#item-tech-news-1) ⭐️ 7.5/10
2. [SK 海力士宣布提前量产 HBM4E，先投产八层 32 GB 版本](#item-tech-news-2) ⭐️ 7.5/10
3. [Asahi Linux 发布 Linux 7.4 进展报告](#item-tech-news-3) ⭐️ 7.0/10
4. [Epoch AI 估算:英伟达 AI 芯片占全球 EUV 产能 6–9%,2023 年约为 1%](#item-tech-news-4) ⭐️ 7.0/10
5. [特朗普不签也不否决，《2026 年出口管制现代化法案》将自动生效](#item-tech-news-5) ⭐️ 7.0/10
6. [JSON Huang：在 GPU 上解析 JSON 的算法及 pleasant 实现](#item-tech-news-6) ⭐️ 6.5/10
7. [dav1d 1.6.0「Concorde」发布，减少多余的线程唤醒](#item-tech-news-7) ⭐️ 6.5/10
8. [OpenAI 称内部 AI 证明 BSD 猜想更强形式，尚待验证](#item-tech-news-8) ⭐️ 6.0/10
9. [项目页称 M4 Max MacBook 运行 Linux 空闲功耗低于 macOS](#item-tech-news-9) ⭐️ 5.5/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 6.5/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [IACR 新论文：针对 38 步 SHA-512 的碰撞攻击，完整哈希未受影响](https://eprint.iacr.org/2026/3595) ⭐️ 7.5/10

IACR ePrint 上出现一篇论文（2026/3595），报告了针对步数缩减版 SHA-512 的改进碰撞攻击。据评论者转述，攻击已能覆盖 80 步中的 38 步，而 2024 年为 28 步；找到 38 步碰撞的成本从约 2^99 降至约 2^53.58（约 1,479 个 V100 GPU 小时）。完整的 80 步 SHA-512 并未被攻破。需要注意的是，原文无摘要可供核对，以上数字和“方法可能扩展到 38–39 步 SHA-256”的说法均来自评论，尚未经原文验证。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景:步数缩减攻击」** SHA-512 属于 SHA-2 家族,完整流程为 80 步\(常称“轮”\),研究者通常先攻击步数缩减的版本,以此评估完整算法还剩多少安全余量。论文摘要称,此前针对标准初始向量\(IV\)的实用碰撞最多到 36 步,37、38、39 步的攻击仍停留在理论层面,摘要列出的复杂度包括 2^75.2 和 2^99.0。评论中“2024 年只有 28 步”的说法与这份摘要不一致,更早的 28 步实用攻击是另一篇旧论文的结果,引用时应以论文摘要为准。

**「影响」** 按现有证据，使用完整 SHA-512 或 SHA-256 的系统暂无需因此迁移或更换算法，因为攻击仍停留在大幅削弱的缩减步数版本上。评论者还指出，针对多达 57 轮 SHA-512 的攻击早已为人所知，所以这项成果更适合作为研究进展的信号，而不是实际风险的警报。

**「社区讨论」** 多数评论者强调，该攻击只涉及 80 步中的 38 步，标题可能让人误以为基础算法已被攻破，而 MD5 和 SHA-1 的前车之鉴并不能直接类推到 SHA-2。也有评论者认为，攻击在不断进步，应倾向于选择更大的安全余量；这是个人观点，而非论文结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://www.researchgate.net/publication/394893123_New_Collision_Attacks_on_Round-Reduced_SHA-512">New Collision Attacks on Round- Reduced SHA - 512 | Request PDF</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security-research`

---

<a id="item-tech-news-2"></a>
### [SK 海力士宣布提前量产 HBM4E，先投产八层 32 GB 版本](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 7.5/10

SK 海力士于 12 月 27 日宣布完成 HBM4E 开发，并比原计划提前启动量产，首批投产的是由 8 颗 32 Gb DRAM 裸片堆叠而成的八层 32 GB 版本。该产品采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，公司称每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。此外，12 层 48 GB 版本自 6 月起已在送样。以上数据均来自公司公告，转载内容未提供独立测试结果，也未说明能效对比的具体条件和出货时间。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM（高带宽内存）是把多颗 DRAM 裸片垂直堆叠、与 AI 加速器封装在一起的内存，HBM4E 是 HBM4 的增强版。据来源称，SK 海力士 6 月已开始送样 12 层 48 GB 版本，而这次最先量产的是八层 32 GB 版本；有报道称两者相隔约六个月，并称提前量产是为了向多家大客户提供认证样品，但这些说法均出自公司通稿或二手报道，并非独立验证。

**「影响」** 对 AI 加速器厂商和数据中心客户而言，HBM4E 的量产意味着新一代高带宽内存有了实际可用的供货来源，但目前仅有八层 32 GB 版本投产。12 层 48 GB 版本仍处于送样阶段，需要大容量堆叠的客户暂时还需等待，并应在采购和选型时核实实际性能与能效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.prnewswire.com/news-releases/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e-302975041.html">SK hynix Completes Development and Begins Mass Production of ...</a></li>
<li><a href="https://trendandticker.com/news/technology/2026-12-27/sk-hynix-hbm4e-mass-production-8-high-32gb">SK hynix HBM4E enters mass production with 32GB stack</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK hynix`, `#AI memory`, `#DRAM`, `#semiconductors`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux 发布 Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 项目发布了对应 Linux 7.4 的进展报告,内容涉及 Apple Silicon 的逆向工程工作。由于未提供报告正文,具体的功能变更、版本支持范围和可用性均无法核实。从评论看,报告中对苹果触控板与 Taptic Engine 的原理拆解,以及名为“Sample rate shenanigans”的音频采样率处理章节,细节尤其丰富。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是为 Apple Silicon Mac 移植 Linux 的项目,由于苹果不公开硬件文档,团队只能靠逆向工程来编写驱动,并定期发布与 Linux 内核版本对应的进展报告。据搜索结果摘要,这份 Linux 7.4 报告提到苹果触控板内置的 Taptic Engine\(最初为 iPhone 开发、用来取代振动马达的力反馈部件\),另有第三方文章称其涉及 M1 机型 96 kHz 扬声器播放崩溃的修复、触控板防误触改进和 M3 虚拟化支持;这些细节未经原文核实,仅来自二手摘要。

**「社区讨论」** 多位评论者称赞报告的技术深度,kamranjon 认为其对触控板的剖析超过他见过的其他资料,cavoirom 则对音频采样率部分所需的逆向知识印象深刻。也有用户提出实际使用层面的看法:justauserid 表示要等 Touch ID 受支持后才会安装;londons\_explore 则质疑 Asahi 对较新机型的支持有限,并询问其他 Arm Mac 上运行 Linux 的项目是否表现更好,这只是个人看法,评论中并未给出验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://bytesprint.io/blog/asahi-linux-progress-report">Asahi Linux Progress Report: Audio and Trackpad Fixes</a></li>
<li><a href="https://news.lavx.hu/article/asahi-linux-s-linux-7-4-report-spans-m3-vms-msr-video-offload-and-trackpad-fixes">Asahi Linux&#x27;s Linux 7.4 report spans M3 VMs, MSR video ...</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#reverse engineering`, `#Linux kernel`, `#hardware support`

---

<a id="item-tech-news-4"></a>
### [Epoch AI 估算:英伟达 AI 芯片占全球 EUV 产能 6–9%,2023 年约为 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一则数据洞察估算,英伟达的 AI 芯片目前约占全球 EUV\(极紫外\)光刻产能的 6–9%,2023 年这一比例约为 1%。这是 Epoch AI 的估算值,而非实测数据。本次仅获得标题和评论,未提供文章正文,因此其估算方法、数据来源和不确定性范围无法核实。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景:EUV 产能为何成为瓶颈」** EUV\(极紫外\)光刻是制造先进制程逻辑芯片和 DRAM 的关键步骤,全球 EUV 曝光产能有限。Epoch AI 认为,英伟达占用的份额越大,AI 芯片产量就越取决于全球 EUV 产能的扩张速度。据第三方转述,Epoch 的估算还显示,高带宽内存\(HBM\)占这部分用量的 58% 左右。这些数字都是 Epoch 的估算,并非企业披露的数据;由于未能获取原文,具体方法和不确定性范围无法核实。

**「社区讨论」** 评论者 simpaticoder 称,EUV 产能中约 50% 用于 HBM\(高带宽内存\)制造,而 HBM 主要供 AI 数据中心使用。他认为这会让依赖普通商用硬件的创业创新变得更加不对称;这是其个人观点,评论里也没有给出该数字的来源。另有评论者 waynecochran 担忧只有一家荷兰公司\(即 ASML\)能制造 EUV 设备,存在单点脆弱性;londons\_explore 则追问其余约 91% 的产能用在了哪里。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://www.vlsi.kr/en/nvidia-euv-6-9-58-factcheck-en/">NVIDIA AI Chips Use 6% to 9% of World EUV Capacity, HBM 58% ...</a></li>
<li><a href="https://growthengineer.ai/news/nvidia-ai-chips-use-6-to-9-percent-of-world-euv-capacity-epoch-finds">Epoch estimates Nvidia AI chips use 6% to 9% of world EUV ...</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#Nvidia`, `#AI hardware`, `#semiconductor supply chain`, `#HBM`

---

<a id="item-tech-news-5"></a>
### [特朗普不签也不否决，《2026 年出口管制现代化法案》将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

据转引美联社的 Telegram 帖子，特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系，但也不会行使否决权，法案因此将自动成为法律。帖子正文称生效日期为 2027 年 1 月 1 日，标题却写“1 月 1 日”，且法案名称含 2026，日期表述并不一致。帖子称，法案把芯片性能门槛（如 TPP、DRAM 带宽）写入法律，禁止 Blackwell 级别 AI 芯片对华出口；要求商务部 60 天内出台规则，管控远程访问云端受控芯片；对华及澳门的同型号受控芯片累计出货量不得超过美国境内交付量的 50%；并把对 ASML、东京电子等盟友设备的维护与技术服务纳入许可制。此外，民事罚款上限据称由 30 万美元提高到 120 万美元或交易额的 4 倍，同时新增针对“模型蒸馏”的条款。以上法案细节均来自二手转述，未明确对应到法案文本或 AP 原文。

telegram · zaihuapd · 12月28日 01:01

**「背景：不签不否决与此前的行政管制」** 按美国立法程序，总统收到法案后若在 10 天内既不签署也不否决，法案会自动成为法律（CNBC 的报道对此有说明），特朗普选择的正是这条路径。据原文，此前美国对华芯片限制主要依靠商务部的行政规则，行政部门有较大的自由裁量权；该法案把性能门槛等内容写入法律，此后放宽需要国会修法。

**「影响」** 若细节属实，英伟达等芯片厂商和云服务商将面临更严格的逐笔许可与云端访问管理，放宽管制也需国会修法，而非行政部门单方面调整。相关企业应在商务部规则出台前，核对法案正式文本、生效日期和豁免条件，尤其是帖中提到的三星、SK 海力士在华工厂的年度设备许可安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html">Trump to let export-control bill become law without his signature</a></li>

</ul>
</details>

**标签**: `#chip export controls`, `#Nvidia`, `#US-China tech policy`, `#semiconductor supply chain`, `#AI hardware`

---

<a id="item-tech-news-6"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法及 pleasant 实现](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 6.5/10

一篇博客文章介绍了名为 JSON Huang 的 GPU 端 JSON 解析算法，作者在自己的开源项目 \`pleasant\` 中实现了它。由于未提供正文，具体算法细节无法核实；从评论看，文章用并行前缀和（parallel scan）思路来处理解析状态机。作者在评论中表示，他正在本地优化该解析器，目标是在原始吞吐量和能效上超过 simdjson，并用 graph.profile\(\) 查看计算图各阶段的 GPU 耗时，但目前尚未公布与 simdjson 的对比基准，性能优势仍未得到验证。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景:GPU 上的 JSON 解析」** JSON 解析通常是逐字符推进的状态机,难以并行;simdjson 等解析器依靠 CPU 的 SIMD 指令来提速,而 GPU 方案则需要把解析拆成可并行的前缀扫描\(prefix sum\)等步骤。在此之前已有 cuJSON 这类 GPU 解析器,其论文发表于 ASPLOS &\#x27;26,代码在 GitHub 开源,并有 Python 封装包,这也是评论者质疑本文算法新颖性的参照对象。

**「社区讨论」** 有评论者质疑其新颖性，认为它可能重复了已有 ASPLOS 论文和开源代码的 cuJSON；另一位评论者 ashvardanian 则称，StringZilla v6 候选版本的主分支已有 SIMD CPU 以及 NVIDIA、AMD、Apple GPU 后端。还有评论者指出，小文档的数据传输开销可能抵消 GPU 收益，需要在包含传输成本、以及结果是否留在 GPU 上的条件下测出实际阈值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#simdjson`, `#performance engineering`, `#open source`

---

<a id="item-tech-news-7"></a>
### [dav1d 1.6.0「Concorde」发布，减少多余的线程唤醒](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 6.5/10

开源 AV1 解码器 dav1d 发布了 1.6.0 版本，代号「Concorde」。目前能确认的唯一技术细节来自评论者引用的发布说明：1.5.5 中线程每领取一个任务就会唤醒另一个线程，而被唤醒的线程拿到锁、查看队列后，大多数时候发现无事可做，又重新休眠。1.6.0 针对这一问题做了修复。由于未提供发布说明全文和基准测试，修复带来的具体性能提升幅度以及其他改动范围均无法核实。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区开发的开源 AV1 解码器，主打小巧、快速、可移植和正确，FFmpeg 和浏览器等软件都在使用它。1.6.0 是 Concorde 系列的第一个版本，据 Hacker News 上的转述，此前的 1.5.5 已基本用汇编实现，这次的提升主要来自调度器重写。评论中提到的问题是，1.5.5 中线程每领取一个任务就会唤醒另一个线程，而被唤醒的线程多数时候发现无事可做，只能重新休眠。

**「对使用者的影响」** 在多线程模式下使用 dav1d 解码 AV1 的播放器和应用,升级到 1.6.0 后可能减少无谓的线程唤醒和上下文切换。据社区评论引述的发布说明,1.5.5 中每个线程领取任务时都会唤醒另一个线程,而后者多数时候发现队列里没有任务。目前没有提供基准测试或完整更新日志,实际收益取决于线程数和负载,升级前最好在自己的环境中实测。

**「社区讨论」** 评论者 JoelJacobson 指出，这类问题与 PostgreSQL 19 之前 LISTEN/NOTIFY 的情况相似：大量上下文切换用于唤醒其他进程，而它们只是移动队列指针后又去休眠，并附上了相关提交链接。另有评论者询问 dav1d 是否会扩展以支持 AV2，还有人希望改用纯汇编实现，不过这些均为个人看法或提问，帖子中没有给出明确答复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>
<li><a href="https://news.ycombinator.com/item?id=51071146">Dav 1 d 1 . 6 . 0 Concorde | Hacker News</a></li>
<li><a href="https://www.opennet.ru/opennews/art.shtml?num=67023">Выпуск dav 1 d 1.6, декодировщика AV1 от проектов VideoLAN ...</a></li>

</ul>
</details>

**标签**: `#dav1d`, `#AV1`, `#video-codecs`, `#multithreading`, `#open-source`

---

<a id="item-tech-news-8"></a>
### [OpenAI 称内部 AI 证明 BSD 猜想更强形式，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 6.0/10

OpenAI 称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想，千禧年大奖难题之一）的更强形式，证明已发布在 GitHub 上。据称这距 12 月 19 日公布较弱形式的证明仅隔 6 天。这些均是 OpenAI 的自述，两份证明仍需独立审查和验证，来源也没有说明具体证明了什么命题、方法细节或验证过程。报道称模型在过程中提出了两个新的数学理论，其中一个独占 4 篇配套长文；伦敦数学教授 Abhishek Saha 称这显示出类似递归自我改进的迹象，但这只是他个人的评价，并非已证实的结论。

telegram · zaihuapd · 12月27日 13:53

**「背景：BSD 猜想是什么」** BSD 猜想是七大千禧年大奖难题之一，研究椭圆曲线等对象：较强形式包含关于曲线秩的等式，以及对 L 函数首项系数的精确公式（据检索到的二手报道，未经独立核实）。按来源所述，OpenAI 12 月 19 日先提出较弱形式的证明，6 天后又称证明了更强形式；两份证明目前都只是 OpenAI 的声明，仍待独立审查。

**「对读者和研究者的影响」** 目前这仍是 OpenAI 的单方面声明，并非已确认的数学结果。证明已公开在 GitHub 上，数论研究者可以直接审阅，但在独立验证完成前，引用或转述时应写成“OpenAI 称已证明”，而不是“BSD 猜想已被解决”。来源也没有说明所证明命题的确切表述，因此“更强形式”究竟强在哪里，仍需等专业审查来判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton - Dyer ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#BSD conjecture`, `#AI mathematics`, `#Millennium Prize`, `#unverified claims`

---

<a id="item-tech-news-9"></a>
### [项目页称 M4 Max MacBook 运行 Linux 空闲功耗低于 macOS](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 5.5/10

一个项目页称，在 Apple M4 Max MacBook 上运行 Linux，空闲功耗约为 2.56W，而 macOS 为 4.78W，低约 46%。按此换算，空闲续航约为 39 小时对 21 小时，标题称最高可达 2.8 倍。发帖者补充说明，测试在低亮度下进行，每次仅采样 12 秒，并称静态桌面下没有 GPU 唤醒，后台任务运行在能效核心上。本次未能获取页面正文，也没有看到独立复现，因此这只是项目方的初步结果。

hackernews · cwaffles · 12月28日 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**「背景」** 在 Apple Silicon 上运行 Linux 主要依靠 Asahi Linux 的逆向工程和驱动工作。据 Notebookcheck 2024 年 1 月报道，该团队当时已在改进 Asahi Remix 39 的电池续航和图形功能。过去在 Intel 版 MacBook 上，Linux 的空闲功耗通常高于 macOS，所以这次“Linux 比 macOS 更省电”的说法与以往经验相反。本文没有可用的项目页面正文，因此无法确认测试所用的具体内核、发行版或驱动。

**「影响」** 如果结果可复现，在 Apple Silicon 上运行 Linux 的用户可能获得明显更长的轻负载续航。不过样本很短，又只测了低亮度空闲，因此还不能据此推断日常办公、编译或视频播放等负载下的续航，选择系统前应先用自己的工作负载实测。

**「社区讨论」** 评论者 kbuck 认为，如果数据属实，Linux 加 MacBook 硬件会是极具吸引力的开发者组合，并抱怨 macOS 的设计迫使用户安装不少辅助工具。另一位评论者 gholt7 举例说，Hyprland 的一处规则缺陷曾让滚动每帧多达 9 次渲染并额外耗电 1.0W，说明桌面合成器的实现细节会明显影响功耗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://superuser.com/questions/1713899/why-idle-power-usage-is-much-higher-under-linux-than-macos-on-the-same-intel-ba">battery - Why idle power usage is much higher under linux ...</a></li>
<li><a href="https://www.notebookcheck.net/Asahi-Linux-improves-battery-life-and-graphics-features-on-Apple-Silicon-Macs.793258.0.html">Asahi Linux improves battery life and graphics features on ...</a></li>

</ul>
</details>

**标签**: `#linux-on-apple-silicon`, `#battery-life`, `#power-efficiency`, `#m4-max`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 6.5/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国规模以上工业企业利润同比增长 14.8%，利润总额为 7.45 万亿元人民币；其中电子设备制造商利润同比增长 103.1%，11 月当月利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 作为对比，2025 年 1—11 月全国规模以上工业企业利润总额为 66268.6 亿元，同比仅增长 0.1%。

**「影响」** 国家统计局称，人工智能相关设备的持续需求带动了工业利润增长，说明电子设备制造业是这一轮利润增长的重要来源；11 月当月增速低于前 11 个月累计增速。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/lianbo/202512/content_7052914.htm">前11个月全国规模以上工业企业利润增长0.1%__中国政府网</a></li>

</ul>
</details>

**标签**: `#China industrial profits`, `#NBS data`, `#electronics manufacturing`, `#AI demand`, `#macroeconomic data`

---