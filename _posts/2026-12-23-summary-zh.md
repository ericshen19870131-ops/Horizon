---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 44 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [星舰第 16 次试飞：助推器与上面级均被发射塔捕获](#item-tech-news-1) ⭐️ 8.0/10
2. [Samba 发布 4.25.4 等版本，修复可泄露内存的 CVE-2026-125632](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 修复 uhttpd 中存在 13 年的未登录 root 命令执行漏洞](#item-tech-news-3) ⭐️ 7.5/10
4. [SGLang v1.0.1 发布：新增大批模型支持，要求 PyTorch 2.15 与 CUDA 13.4](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Silicon 发布面向 Apple M1–M6 Mac 的 Linux 测试版](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 发布 crypto-notes 仓库：约 221 篇 Claude 密码学下界笔记](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 试点新模型上线后 14 天“等待期”，暂停用于能力研究](#item-tech-news-7) ⭐️ 7.0/10
8. [Git 2.98 发布：推送与 alternates 性能提升，新增 history squash](#item-tech-news-8) ⭐️ 7.0/10
9. [Mistral 发布面向科研的“Mistral Discovery”合作计划](#item-tech-news-9) ⭐️ 6.5/10
10. [MiniMax 联手四家国产 EDA 企业，称 M4 完成百万门级芯片设计](#item-tech-news-10) ⭐️ 6.5/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [星舰第 16 次试飞：助推器与上面级均被发射塔捕获](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 8.0/10

据 Telegram 转述的消息，SpaceX 星舰第 16 次试飞于 12 月 21 日从得克萨斯州 Starbase 的 2 号发射台升空。超级重型助推器由 33 台猛禽发动机推动，完成热分离和返航后被 2 号塔机械臂捕获，称是首枚完成发射与返回的 V3 助推器。星舰在轨部署了 24 颗 Starlink V3 卫星，飞行约 22 小时后点火再入，并在 12 月 22 日同样被塔架机械臂捕获，称是轨道发射系统的首次完整回收。以上细节来自转述和社区评论，所附 Space.com、BBC、CNN 直播链接的正文并未提供，因此具体数据尚未经官方或独立来源在此核实。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**「背景：双捕获目标」** 星舰由超重型助推器和星舰上面级两级组成,第 16 次试飞的计划是让两级都由发射塔机械臂捕获。赛前报道称,这次飞行将持续约 22.5 小时,部署 24 颗 Starlink 卫星;若上面级也被捕获,将是首次在同一次飞行中回收轨道发射系统的两级。目前上面级被捕获的说法来自转载消息和社区评论,所附检索结果只涉及赛前计划和助推器捕获,并未直接证实上面级捕获。

**「影响」** 若助推器和上面级回收属实，星舰就具备了整箭复用的前提，运载成本有望进一步下降。不过实际成本还取决于翻新周转时间、复飞可靠性和地面设施，目前没有证据显示这些已被验证。

**「社区讨论」** Hacker News 评论者普遍将此次回收视为里程碑，ChuckMcM 称其意义堪比莱特兄弟首飞。Diederich 估算单次发射推进剂约 100 万美元、运力约 6 万公斤，仅算燃料约为每公斤 17 美元，但他也强调这只是燃料成本，真正的问题是其余成本能压低多少。这是评论者的估算，不是确认数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-21-2026-starship-launch-double-landing-attempt">SpaceX Starship Flight 16 live updates: Starship Flight 16 ... | Space</a></li>
<li><a href="https://phys.org/news/2026-12-spacex-starship-booster-stage-rocket.html">SpaceX catches Starship booster , setting stage for a rocket milestone</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#reusable rockets`, `#aerospace engineering`, `#launch costs`

---

<a id="item-tech-news-2"></a>
### [Samba 发布 4.25.4 等版本，修复可泄露内存的 CVE-2026-125632](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15，修复编号为 CVE-2026-125632 的漏洞。据报道，该漏洞 CVSS 评分为 9.8，影响自 3.4.0 以来的所有版本。攻击者无需认证，每次请求最多可读取 8 KiB 服务器内存，从而窃取密码哈希，甚至可能接管域控制器。来源是一条简短的转载，没有给出根因、利用状态等技术细节，该 CVE 编号格式也不常见，本文无法独立核实。

telegram · zaihuapd · 12月22日 06:31

**「背景」** Samba 是在 Linux/Unix 上实现 SMB/CIFS 文件共享的开源软件，也可充当 Active Directory 域控制器。据 Samba 官方公告，该漏洞位于 svcctl RPC 服务，属于未经认证的堆内存泄露，匿名客户端每次请求最多可读取 8 KiB 服务器内存，影响自 3.4.0 以来的所有版本。需要注意的是，OpenCVE 页面列出的 CVSS 3.1 评分为 7.5（高危），与转帖及 securityonline 所称的 9.8 不一致；该网站还称已有公开 PoC，但这仅是第三方说法，本文未能独立核实。

**「影响」** 运行 Samba 文件共享或 AD 域控制器的管理员应尽快升级到上述修复版本。更新不会让已泄露的密码失效，怀疑被攻击的环境还需要更换相关密码。将“restrict anonymous = 2”设为临时措施只能阻止匿名方式的攻击，不能完全消除风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-125632">CVE-2026-125632 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://securityonline.info/samba-svcctl-vulnerability-cve-2026-125632-poc/">CVE-2026-125632: Samba Hash Leak PoC Exploit Released</a></li>

</ul>
</details>

**标签**: `#Samba`, `#CVE-2026-125632`, `#security vulnerability`, `#memory disclosure`, `#Active Directory`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 修复 uhttpd 中存在 13 年的未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.5/10

OpenWrt 本周发布 25.12.7，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞。能访问路由器网页界面的人无需登录，即可以 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本都受影响。目前只在一个构建上演示了 root 执行，来源没有提供更多技术细节。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 的 Web 服务器,为 LuCI 管理界面提供服务;uhttpd-mod-ubus 模块让网页通过 /ubus 端点调用系统的 ubus 消息总线。据外部报道,该漏洞是 uhttpd 中的堆内存破坏问题,/ubus 端点的 list 方法无需登录即可访问,报告者据此在一台默认配置的路由器上实现了以 root 身份执行命令。这些细节来自二手报道,尚未经原始安全公告核实。

**「影响」** 使用 OpenWrt 且启用了 uhttpd-mod-ubus 的用户应尽快升级到 25.12.7。默认防火墙不允许从互联网访问该服务，因此主要风险来自能够访问网页界面的局域网或其他内部网络。已停止支持的 24.10 没有专门修复，用户需要升级到受支持版本，或限制对网页界面的访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computingforgeeks.com/openwrt-25-12-7-uhttpd-vulnerability/">OpenWrt 25.12.7 Fixes Critical uhttpd Flaw: Check and Update</a></li>
<li><a href="https://dailysecurityreview.com/resources/openwrt-25-12-7-fixes-cvss-9-8-uhttpd-root-rce-dating-to-2013/">OpenWrt 25.12.7 Fixes CVSS 9.8 uhttpd Root RCE Dating to 2013</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#uhttpd`, `#security vulnerability`, `#router security`, `#remote code execution`

---

<a id="item-tech-news-4"></a>
### [SGLang v1.0.1 发布：新增大批模型支持，要求 PyTorch 2.15 与 CUDA 13.4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

SGLang v1.0.1 发布，据称包含来自 485 位贡献者的 2256 个 PR。新版为 Qwen4-35B-A3B、Mistral-Large-4、Hy4、Amazon Ergo、Step-5-Preview 等二十余个 LLM/VLM、重排、扩散和 VLA 模型提供支持，并附带 Cookbook（MiniCPM5-15B-A2.5B 一行未给出链接）。更新说明还列出多项性能数据，例如 \`--quantization nvfp4\_online\` 可用于稠密模型，Qwen3.6-27B 在单卡 B300 上解码快 1.8 倍、显存占用从 51 GB 降到 19 GB；另有 \`--training-free-loop\` 选项，gpt-oss-20b 在低推理强度下 AIME 2025 提高 7.6 分，但推理 token 增加约 40%。这些数字均来自项目方发布说明，文中未见独立测试，具体测试条件也要查阅对应 PR。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是开源的大模型推理服务框架，新模型发布后需要框架适配，才能在其中高效部署。该项目会为受支持的模型在文档站的 Cookbook 中提供对应的部署说明，本次发布的新模型表格就逐一链接了这些页面。此外，发布说明中的各项性能数字（如吞吐提升、预填充加速）都是项目方在特定硬件和模型上给出的说法，所提供的内容里没有独立复测结果。

**「影响」** 升级前要注意两点：v1.0.1 需要 PyTorch 2.15 与 CUDA 13.4，安装时必须加 \`--extra-index-url https://download.pytorch.org/whl/cu134\`；Docker Hub 仓库布局也已改变，NVIDIA 镜像仍为 \`lmsysorg/sglang\`，AMD 改为 \`lmsysorg/sglang-rocm\`，nightly 构建则拆分到 \`lmsysorg/sglang-nightly\` 和 \`lmsysorg/sglang-rocm-nightly\`。使用旧镜像名、旧 CUDA 或旧 PyTorch 环境的部署需要先调整 CI 与镜像拉取配置。

**标签**: `#SGLang`, `#LLM inference`, `#model serving`, `#open source`, `#release notes`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon 发布面向 Apple M1–M6 Mac 的 Linux 测试版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布推出面向 Apple Silicon Mac\(M1 至 M6\)的 Linux 发行版测试版。所提供的原文只有公告链接,没有附带具体的技术细节、安装方式或兼容性清单,因此硬件支持范围和完成度主要来自评论者的自述。有评论称它基于 Omarchy,并称 M1、M4、M5 Max 和 M6 Mac Mini 等机型已可日常使用,但这些说法均未经独立验证。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 是一个独立的开源项目,为 Apple Silicon Mac 开发 Linux 安装器,并适配内核与驱动,使显示、扬声器和 Wi-Fi 等硬件可用,同时也在开发 Windows 所需的驱动。据 Omarchy 官网新闻,Omacom Foundation 正在为该项目提供赞助,包括硬件、tokens 和直接资助,这与评论中提到它基于 Omarchy 的说法相符。AppleInsider 报道称,公开测试版据称适用于大多数 M1 至 M6 Mac。

**「影响」** 如果评论者的体验属实,想在较新 Apple Silicon Mac\(包括 M5、M6\)上运行 Linux 的用户将多一个可尝试的选择。不过目前仍是测试版,评论者提到 M3 机型的游戏性能一般,也有人称配置过程并不轻松,因此在主力设备上安装前应先确认自己的机型支持情况并做好数据备份。

**「社区讨论」** 测试者 erikwb 称,自己在 M1 Air、M4 Air 和 M5 Max MBP 上用了数月 alpha 版,深度睡眠和续航都正常;zamadatix 在 M6 Mac Mini 上用了 1–2 周,称过程不算顺利,但项目迭代很快。另一些评论则有分歧:frostbyte64 因 Omarchy 基础而不愿尝试,abc42 则认为 Asahi 禁止 LLM 代码的政策会使其落后,这些都只是个人看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://omarchy.org/news/2026/11/omacom-foundation-to-sponsor-aurora-silicon/">Omacom Foundation to sponsor Aurora Silicon - Omarchy News</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#Hardware Support`, `#Open Source`

---

<a id="item-tech-news-6"></a>
### [Anthropic 发布 crypto-notes 仓库：约 221 篇 Claude 密码学下界笔记](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上公开了 crypto-notes 仓库，包含约 221 篇笔记，看起来是 Claude 对密码学复杂度下界的探索记录。仓库本身缺少清晰说明，目前唯一具体的内容来自评论：一条定理称，对某个 c&gt;0 和足够大的 n，存在一种公钥加密方案，使用只需 n 个门，而破解需要超过 n\(log n\)^c 个门。评论者指出，这个差距太小，无法用于实际密码学。这些笔记的正确性、新颖性以及是否经过人工审阅，均无法从现有材料中确认。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景：密码学下界为何重要」** 现有实用公钥密码（如基于整数分解或格问题的方案）的安全性都建立在“某个问题很难”这一未经证明的假设上，原因是计算复杂性领域至今很难证明破解这些方案所需的计算量下界。因此，若能严格证明“使用方案只需约 n 个门、破解则需要明显更多门”，就能在不依赖假设的前提下给出安全性保证。据评论中引用的定理，这批笔记里的结果只证明了 n\(log n\)^c 量级的差距，对实际密码学来说过于微弱，而且笔记的正确性和是否经过评审，目前无法从所提供的材料中确认。

**「社区讨论」** 评论者 samuelknight 认为，这项工作试图为密码函数寻找可验证的下界，因为现有密码学缺少这类下界，只能依赖困难性假设；他同时承认示例中的结果太弱，不能实用。另有评论者提到该方向与带噪学习奇偶性（LPN）相关，但这属于个人看法，作者也自称可能是“民科”。由于仓库自带的索引过于简陋，社区自行制作了可搜索索引和排序摘要，但其质量未经核实。

**标签**: `#Anthropic`, `#cryptography`, `#AI-generated research`, `#complexity lower bounds`, `#Claude`

---

<a id="item-tech-news-7"></a>
### [Anthropic 试点新模型上线后 14 天“等待期”，暂停用于能力研究](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

据 Telegram 转述 Anthropic 的说法，该公司在 12 月 21 日称已完成首个前沿模型的 14 天等待期试点。试点期间，新模型“Model 8”可用于安全工作，但暂停用于能力研究。初步结果显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用头 14 天约为 12%。公司表示，试点旨在为人类监督 AI 自我改进留出时间，规则由其自行制定和解释，未来可能延长等待期。

telegram · zaihuapd · 12月22日 03:43

**「背景：AI 自我改进与“速度限制”」** AI 自我改进指用现有模型协助研发下一代模型，研究加速后人类监督可能跟不上。Anthropic 官方文章称，即使是很短的等待期，也能让团队在用新模型改进下一代之前多一些时间研究它。需要注意的是，该规则由公司自行制定和解释，“Model 8”这一名称和“受限研究”的定义在现有材料中均未得到独立核实。

**「影响」** 这是前沿实验室对“AI 参与 AI 研发”设置内部时间缓冲的一次实践，相关立法仍需明确适用的模型和用途界限。但来源没有说明“受限研究”的定义、统计方法，也没有独立验证，0.3% 与 12% 只是公司给出的初步数字，暂不足以判断该机制的实际约束力。“Model 8”这一名称也仅来自该转述，未获核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self - improvement \ Anthropic</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI safety`, `#AI governance`, `#recursive self-improvement`, `#frontier models`

---

<a id="item-tech-news-8"></a>
### [Git 2.98 发布：推送与 alternates 性能提升，新增 history squash](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

据转述 GitHub Blog 文章的 Telegram 摘要，Git 发布了 2.98 版，包含 707 个非合并提交。新版提升了向大型仓库推送的速度，改善了通过 alternates 共享对象的仓库性能，并为 \`git history\` 新增 \`squash\` 子命令。摘要称版本号从 2.56.1 跳到 2.98，意在提示 Git 3.0 临近；按现有计划，2.99 之后将推出 3.0，新仓库默认使用 SHA-256 和 reftable，从源码构建需要 Rust，但具体时间未定。这里的“2.56.1 跳至 2.98”说法来自二手摘要，未能用所提供材料核实。

telegram · zaihuapd · 12月22日 05:53

**「背景:Git 3.0 的破坏性变更计划」** Git 3.0 是社区长期酝酿的一次不兼容升级,计划让新仓库默认使用 SHA-256 哈希\(取代 SHA-1\)和 reftable 引用存储格式,并把 Rust 变为从源码构建的必需项。第三方文章称,其中多数功能现在已可手动启用,构建流程自 2.55 起默认使用 Rust,3.0 将移除关闭它的开关,另有文章称 3.0 目标在 2026 年底;这些说法未经官方来源核实,本条消息也未给出 3.0 的具体发布时间。

**「影响」** 维护大型仓库或使用 alternates 共享对象的团队，可以在升级后评估推送和仓库性能的变化。依赖源码构建 Git 的发行版维护者和自建环境，以及依赖 SHA-1 或旧引用存储格式的工具，应关注 3.0 的 Rust 构建要求和新仓库默认设置的变化。不过，现有材料没有给出 3.0 的发布时间，也没有说明具体的兼容性影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.imseankim.com/git-3-0-sha-256-reftable-rust-mandatory-build-breaking-changes/">Git 3 . 0 Is Coming Late 2026: SHA - 256 , Reftable , and Mandatory Rust ...</a></li>
<li><a href="https://privatedevops.com/news/git-3-0-sha256-reftable">Git 3 . 0 Takes Shape, and Most of It Already Works Today</a></li>

</ul>
</details>

**标签**: `#Git`, `#Git 3.0`, `#SHA-256`, `#reftable`, `#open source release`

---

<a id="item-tech-news-9"></a>
### [Mistral 发布面向科研的“Mistral Discovery”合作计划](https://mistral.ai/news/mistral-discovery/) ⭐️ 6.5/10

Mistral AI 宣布推出“Mistral Discovery”,旨在把前沿 AI 交到科学家手中。由于未提供原文正文,以下内容仅来自标题和评论区的引文:该计划将与 CNRS、INRIA、多所大学、CERN、ASML 和三星合作,为科学与产业界搭建新的研究工具,并让合作方最难的问题反哺 Mistral 自身的研究。目前没有可核实的技术细节、基准测试、开放范围或时间表,所以它更像一项合作计划的公告,而非已验证的能力成果。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral Discovery 是 Mistral 推出的科学研究团队与合作项目,按搜索结果所述,由领域科学家、AI 研究人员和工程师组成,合作方包括 CNRS、INRIA、CERN、ASML 和三星。CERN 官网 10 月 15 日已发布与 Mistral 合作推进科学 AI 的消息,所以这次更像是把既有合作扩展为统一项目。评论中被拿来对比的 OpenAI Voyager,是一项仅限受邀的计划,向选定的企业和研究机构提供尚未广泛发布的先进 AI 能力。

**「社区讨论」** 有评论者\(bagacrap\)引用两家公司的表述,认为该计划与 OpenAI 的 Voyager 计划很相似,主要差别在于公众观感和信任度,实际成效仍有待观察。另一些用户称赞 Mistral 的开放权重路线,以及它不属于美国或中国阵营的定位,并表示正在试用其新发布的 nano 模型;这些只是个人看法,并非经过验证的评测结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://help.openai.com/en/articles/20001760-requesting-access-to-voyager-for-your-organization">Requesting access to Voyager for your organization | OpenAI ...</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for science`, `#research partnerships`, `#open-weight models`, `#AI industry`

---

<a id="item-tech-news-10"></a>
### [MiniMax 联手四家国产 EDA 企业，称 M4 完成百万门级芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 6.5/10

MiniMax 于 12 月 22 日宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，与芯和半导体探索封装方案。MiniMax 称，其 M4 模型已调用七款国产 EDA 工具，完成一款百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该设计尚未流片，也未完成签核。以上均为公司自述，来源未提供基准测试、人力对比或智能体具体工作内容。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA（电子设计自动化）软件是芯片设计的基础工具，设计流程通常要经过 RTL 代码、综合、布局布线，最终生成可交付制造的物理版图，之后还需流片前签核。国产 EDA 厂商长期在全流程工具链上追赶海外巨头，因此“用国产工具跑通完整流程”是业内关注点；公开报道还提到 MiniMax 同时发布了长程模拟电路评测基准，但目前没有独立验证或技术细节。

**「影响」** 如果该说法属实，国产 EDA 工具链有了与大模型智能体对接的案例，华大九天等厂商也将借此探索芯片设计智能体。但设计尚未流片和签核，55 nm 属成熟工艺，百万门级规模也不大，因此目前只能视为早期演示，不足以证明智能体能胜任先进工艺或大规模量产设计。在公布具体流程、指标和签核结果之前，相关团队不宜据此评估其实际生产力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expreview.com/118182.html">MiniMax与四家EDA企业达成战略合作：芯片设计迈向智能化</a></li>

</ul>
</details>

**标签**: `#EDA`, `#AI chip design`, `#MiniMax`, `#semiconductors`, `#LLM agents`

---