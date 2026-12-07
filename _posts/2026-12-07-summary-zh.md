---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 35 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [匿名 Lean 形式化证明声称解决奇点消解问题,范围待核实](#item-tech-news-1) ⭐️ 8.0/10
2. [天问二号完成小行星 2016HO3 首次采样](#item-tech-news-2) ⭐️ 7.5/10
3. [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](#item-tech-news-3) ⭐️ 7.5/10
4. [路透：NSA 拟限制 AI 密码学研究，三家 AI 实验室已暂停相关工作](#item-tech-news-4) ⭐️ 7.5/10
5. [腾讯发布 Hy4 与 HyProver，称在 140 道数学题基准中解出 65 道](#item-tech-news-5) ⭐️ 7.0/10
6. [ecdlp.live：在玩具椭圆曲线上演示 ECDLP 攻击的互动站点](#item-tech-news-6) ⭐️ 6.0/10
7. [博文称 Qwen3.8-27B 本地模型已足以替代付费 Claude 订阅](#item-tech-news-7) ⭐️ 6.0/10
8. [MT7601U USB WiFi 网卡的开源固件项目发布](#item-tech-news-8) ⭐️ 6.0/10

**财经新闻**
1. [奔驰与劳方达成初步协议：保留德国工厂，员工每周多工作 2.5 小时](#item-finance-news-1) ⭐️ 7.0/10
2. [纳斯达克启动每周 5 天、每天 23 小时交易](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [匿名 Lean 形式化证明声称解决奇点消解问题,范围待核实](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

Hacker News 上出现一个匿名发布的 Lean 形式化证明,声称解决了代数几何中的奇点消解问题,页面托管在 IAS 数学系 Bhatt 的个人网页下。抓取到的页面没有正文,因此定理的具体表述、适用的域特征\(如特征 0 或正特征\)、证明规模和作者身份都无法从现有材料确认。发帖者还提供了一个在 Azure 上实时编译的链接,Lean Zulip 上也已有相关讨论,但目前没有独立的验证结论。关于是否有 AI 参与的说法只是评论者的猜测。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** 奇点解消是代数几何中的核心问题：能否通过一系列变换，把带奇点的代数簇换成光滑的簇。广田洋介\(Hironaka\)因证明特征为 0 情形获得菲尔兹奖，而正特征和混合特征下的一般情形长期悬而未决。据 IAS 页面的概述文档，这个名为 Resolution 的项目是基于 Mathlib 的 Lean 4 开发；据 GitHub 页面转述的公告，其约 450 万行代码在托管方的电脑上编译了数天，对应的结果是正特征和混合特征下的奇点解消与半稳定约化，Bhatt 和 Kollár 称自己对这些数学结果没有贡献。这些信息来自项目方材料和转述，尚未经过独立数学审查。

**「社区讨论」** 评论者 pkoird 不是该领域专家,认为若属实将是代数几何乃至数学界的突破性成果,并提到 Hironaka 因该问题的受限版本获得菲尔兹奖。Aboutplants 则推测这可能是耗资数百万美元推理成本的 AI 产物,并好奇匿名发布者是谁,这一点没有证据支持。另有评论者询问它是否适用于量子引力中的奇点,但讨论中没有给出回答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.math.ias.edu/~bhatt/resolutions/overview.pdf">An overview of the Resolution Lean project: statements and ...</a></li>
<li><a href="https://github.com/CBirkbeck/resolutionOfSingularities">GitHub - CBirkbeck/resolutionOfSingularities</a></li>
<li><a href="https://leanweekly.news/">Lean Weekly</a></li>

</ul>
</details>

**标签**: `#Lean`, `#formal verification`, `#algebraic geometry`, `#resolution of singularities`, `#AI for mathematics`

---

<a id="item-tech-news-2"></a>
### [天问二号完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 7.5/10

据《环球时报》报道,天问二号探测器于周六首次对小行星 2016HO3 实施采样,国家航天局确认已成功获取样本。探测器从距小行星表面 30 米处自主对准采样区,随后垂直下降,于 11 时 59 分触地,采样后顺利升空。报道称 2016HO3 是迄今最小的采样目标天体;天问二号自 2026 年 7 月 1 日与其交会以来已获取高分辨率图像、光谱和热辐射数据,并计划在 2027 年 4 月启程返回地球前继续开展采样和科学探测。上述信息主要来自官方媒体对国家航天局确认结果的转述,文中未见独立第三方验证,也未披露样本量等细节。

telegram · zaihuapd · 12月6日 07:39

**「背景」** 2016HO3 是一颗近地小行星，也是地球的“准卫星”，与地球保持相对稳定的距离关系，因此被选为采样返回任务的目标。国家航天局称，该小行星转动特性复杂，是国际上开展采样的最小天体，采样难度和风险极大，探测器因此需要在距表面 30 米处通过自主导航与控制，匹配小行星的转动速度和姿态，并对准采样区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_05_911212.shtml">天 问 二 号 探测器首次成功开展 小 行 星 采 样</a></li>
<li><a href="https://jandan.net/p/123166">天 问 二 号 探测器飞 行 10亿公里追上 小 行 星 ，即将 采 样 返回 - 煎蛋</a></li>
<li><a href="https://www.cnsa.gov.cn/n6758823/n6758838/c10820602/content.html">天 问 二 号 探测器首次成功开展 小 行 星 采 样</a></li>

</ul>
</details>

**标签**: `#Tianwen-2`, `#asteroid sampling`, `#space exploration`, `#2016HO3`, `#autonomous navigation`

---

<a id="item-tech-news-3"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 7.5/10

谷歌 DeepMind 在 GitHub 开源了 Formal Papers，收录由 AI 自主生成、并经 Lean 4 内核检查的数学与计算机科学论文形式化版本，分布在 43 个仓库中。初始版本涵盖近 2.8 万篇论文，其中 1,109 篇被标注为“关键结论被证伪”。据来源转述，DeepMind 预计这些论文中有错误，但也说明定理表述可能偏离原论文。来源只是一条简短的 Telegram 转述，没有给出方法、错误率或独立验证。

telegram · zaihuapd · 12月7日 00:19

**「背景：什么是论文形式化」** 形式化（autoformalization）是把论文中用自然语言写成的定理和证明翻译成 Lean 4 等证明助手的代码，再由 Lean 内核逐步检查推导是否成立。由于翻译本身由 AI 完成，若定理表述与原文有出入，即便通过内核检查，也只能说明“被形式化的那个命题”成立或不成立，而不一定说明原论文有误，这正是 DeepMind 提醒定理表述可能偏离原文的原因。

**「影响」** 对研究者而言，这批数据可作为自动形式化与论文核查的大规模样本，但 1,109 篇“被证伪”的标注不能直接当作原论文有错的结论。由于形式化的定理表述可能与原文不一致，引用或质疑某篇论文之前，应先人工比对形式化陈述与原始论文。

**标签**: `#Lean 4`, `#formal verification`, `#DeepMind`, `#autoformalization`, `#AI for mathematics`

---

<a id="item-tech-news-4"></a>
### [路透：NSA 拟限制 AI 密码学研究，三家 AI 实验室已暂停相关工作](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.5/10

路透社援引两名匿名知情人士报道称，美国国家安全局（NSA）正在考虑限制 AI 公司的密码学研究。设想中的措施包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 破解密码的重大发现。报道称，谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停此类研究。目前限制仍处于“考虑”阶段，未见官方确认，转载内容也没有给出具体的技术细节。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 现代密码学依赖“某些数学问题在现实时间内难以求解”的假设，如果 AI 在相关数学问题上取得进展，就可能影响加密系统的安全性。1990 年代美国曾对密码技术实施出口管制，这也是报道把此次动向与当年限制相比较的原因。据路透社转述，NSA 此次考虑的限制包括要求研究人员持安全许可，并让 NSA 优先查看重大发现；这些措施目前仍在考虑中。另有检索到的二手报道称，OpenAI 和 Anthropic 在向 NSA 披露进展后，NSA 要求它们暂停相关工作，但这些说法并未被官方证实。

**「潜在影响」** 若安全许可要求最终落地，从事 AI 密码分析的研究人员和机构可能要先取得许可，重大成果也要先经 NSA 审阅，这将成为 1990 年代以来美国最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。目前该措施尚未成为正式规定，相关研究团队暂时只能关注后续官方表态。

**「社区讨论」** Hacker News 上有评论者推测，NSA 此举意味着它认为主流密码方案存在重大的经典密码分析弱点，但这只是个人猜测，并无证据。另有评论者质疑 NSA 限制此类研究的法律依据，还有人担心这会成为政府干预前沿实验室的先例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**标签**: `#NSA`, `#AI cryptography`, `#AI policy`, `#security research restrictions`, `#OpenAI Anthropic Google`

---

<a id="item-tech-news-5"></a>
### [腾讯发布 Hy4 与 HyProver，称在 140 道数学题基准中解出 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 7.0/10

腾讯发布研究文章，介绍如何让开源模型成为数学研究助手，涉及 Hy4 模型和多智能体定理证明系统 HyProver。据评论者转引页面内容，在 140 道基准题中共解出 65 道：Hy4 单独解出 52 道，与 HyProver 配合后又多解出 13 道，评论称这些是“开放数学问题”。由于未提供原文页面，基准的构建方式、这些题目是否确为开放问题以及具体方法均无法核实，以上数字应视为厂商自述并经评论转述。另有评论者称 Hy4 约 800B 参数、50B 激活参数。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：Lean 验证与 Hy4」** Lean 是一种交互式定理证明器，它能机械地检查每一步证明是否正确，因此常被用作 AI 数学系统的验证与试错反馈环。Hy4 是腾讯的开放权重模型，据 Hugging Face 页面，Hy4-preview 的权重已在 Hugging Face、ModelScope 等平台开源；HyProver 则是腾讯描述的多智能体定理证明系统。关于“140 道基准题中解决 65 道”的说法目前只来自评论对页面的转述，原页面未能核实，这些题目是否确属开放问题及基准构建方式尚无法确认。

**「影响」** 对做形式化验证和数学自动化的开发者而言，评论者的测试显示 Hy4-Flash 在 Lean 形式化任务上可能值得评估。该评论者在 AutoFormBench 的 74 题子集上测得 Hy4-Flash 为 32%，高于 GLM5.3 Flash 的 9.5%，但低于 Astra 6.2 的 74%。这是个人自测结果，未经独立验证，采用前应自行复现。

**「社区讨论」** 有评论者认为，这些成果主要得益于 Lean 提供的试错反馈循环，功劳更应归于 Lean 以及投入的时间和算力，而非模型本身的推理能力。另有评论者质疑开源模型的综合智能水平，建议先用更便宜的模型验证；还有人推测配合合适的外部框架，较新的本地 Qwen 模型也能得到类似结果，但这些都属于个人观点，并非已验证的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50784883">Tencent solves 65 unsolved math problems with open -weight models...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#Lean theorem proving`, `#open-source LLMs`, `#Tencent Hunyuan`, `#multi-agent systems`

---

<a id="item-tech-news-6"></a>
### [ecdlp.live：在玩具椭圆曲线上演示 ECDLP 攻击的互动站点](https://ecdlp.live/) ⭐️ 6.0/10

ecdlp.live 是一个在 Hacker News 上获得关注的网站，据标题和评论判断，它让用户在难度递增的玩具/模型椭圆曲线上尝试破解椭圆曲线离散对数问题（ECDLP），并可能提供排行榜。由于未提供页面正文，其具体功能、规则和曲线参数均无法确认，以上只是推断。目前没有已验证的新攻击或破解成果，评论中的讨论多属推测。

hackernews · grittygrease · 12月6日 17:44 · [社区讨论](https://news.ycombinator.com/item?id=50785772)

**「背景：ECDLP 与 BN254 警告」** 椭圆曲线密码学的安全性建立在椭圆曲线离散对数问题\(ECDLP\)之上,其“安全位数”大致对应破解所需工作量的以 2 为底的对数,例如 2^100 的工作量约等于 100 位安全强度。在小参数的玩具曲线上演示攻击,可以观察攻击成本如何随曲线规模增长,而无需直接攻击 P-256 这类实际部署的曲线。与此相关的是,以太坊基金会在 12 月 6 日发布的博客中警告,Tornado Cash 等基于 SNARK 的系统所依赖的 BN254 曲线“现在应被视为不安全,包括针对经典\(非量子\)攻击者”。该页面本身的内容未提供,以上关于网站用途的判断只来自标题和评论。

**「可能的影响」** 评论者 tptacek 推测，这类站点的价值在于：对 P-256 这类真实曲线很难做出公开演示（他估计在 80 位安全强度下，一次演示攻击仍要花费八位数资金，借助 AI 或可降到七位数），但可以在一系列模型曲线上展示攻击所需的算力和成本如何随难度变化。这一说法只是评论者的猜测，并非网站官方表述。对安全从业者而言，这类数据或许可用来参考安全余量，但要等页面内容和实际结果公开后才能验证。

**「社区讨论」** 评论者 NelsonMinar 指出，BN254 在生产中的工作量约为 2^100，而以太坊基金会已发文称其不够安全，并附上了博客链接，这是讨论中较具体的现实参照；该博客内容未在此核实。另一些评论偏向设想，例如 int32\_64 设想有机构出资破解中本聪那把 80 位安全强度的 DSA-1024 PGP 密钥，这纯属假设，并无证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN 254 curve | Ethereum Foundation ...</a></li>

</ul>
</details>

**标签**: `#elliptic-curve-cryptography`, `#ECDLP`, `#cryptanalysis`, `#security-margins`, `#AI-assisted-attacks`

---

<a id="item-tech-news-7"></a>
### [博文称 Qwen3.8-27B 本地模型已足以替代付费 Claude 订阅](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 6.0/10

作者 potluri 在博文中称，自 Qwen3.8-27B 发布后，他停用了付费 Claude 订阅，因为这款开放权重模型在他的工作场景里几乎能解决所有任务。这只是个人的经验之谈：文章正文未能获取，现有信息来自 Hacker News 的评论引用，没有可见的基准测试数据或可复现的评测方法。该帖在 HN 上获得 541 分、428 条评论，评论者主要在争论这种体验是否具有代表性。

hackernews · potluri · 12月6日 12:32 · [社区讨论](https://news.ycombinator.com/item?id=50783316)

**「背景」** 文中提到的 Qwen3.8-27B 是一款开放权重模型:权重可免费下载并在本地或自有基础设施上运行,但训练数据和代码并未完全公开,许可证也可能限制部分商业用途。第三方模型资料页称它支持 262K 上下文,并带有显式推理模式,这能提升复杂问题的表现,但会增加延迟和 token 消耗。这类页面提供的是规格和基准信息,不能证明作者“可替代 Claude 订阅”的个人体验具有普遍性;评论区也有人建议,是否“够用”应由自己的任务和评测来判断。

**「影响」** 对考虑购买硬件在本地运行大模型的工程师来说，这篇文章不宜直接当作采购依据。评论中有人建议先用自己的任务搭建基准或集成测试，只有“模型加运行框架”能稳定通过，才算“足够好”；也有人指出，在当前硬件价格偏高的情况下，若不是出于隐私需求，需要多年高强度使用才可能收回 GPU 成本。

**「社区讨论」** Aurornis 认为作者的体验并不典型，称 Qwen3.8 27B 就其体量而言令人印象深刻，但按他的使用经验，水平与 Haiku 互有胜负；alexhans 则主张按自己的数据隐私、成本和韧性需求自建评测来定义“足够好”。PaulKeeble 指出，当前云端价格在下降而硬件价格在上升，本地部署在经济上还不划算，隐私才是明确的理由；andai 则用 Epoch 的 ECI 分数，把这些本地模型与 Opus 4.5 作对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://benchlm.ai/models/qwen3-8-27b">Qwen3.8-27B Benchmarks &amp; Speed (December 2026) | BenchLM.ai</a></li>
<li><a href="https://aireleasetracker.com/model/qwen/qwen3.8-27b">Qwen3.8-27B — Benchmarks, Specs &amp; Release Date</a></li>

</ul>
</details>

**标签**: `#local-llms`, `#open-weight-models`, `#qwen`, `#ai-coding-assistants`, `#model-evaluation`

---

<a id="item-tech-news-8"></a>
### [MT7601U USB WiFi 网卡的开源固件项目发布](https://github.com/matu6968/open-mt7601u-fw) ⭐️ 6.0/10

GitHub 项目 open-mt7601u-fw 为联发科 MT7601U USB WiFi 网卡提供开源固件，用来替代原厂的专有固件。根据评论，目前似乎只支持 2.4 GHz 频段的 AP（接入点）模式。由于项目的 README 和代码内容未提供，其完整度、稳定性和兼容性尚无法核实。

hackernews · mateusz6768 · 12月6日 21:33 · [社区讨论](https://news.ycombinator.com/item?id=50788025)

**「背景」** MT7601U 是联发科的 2.4 GHz 单流 802.11n USB 无线网卡芯片，速率最高 150 Mbps。Linux 内核自带的 mt7601u 驱动需要在初始化硬件时加载专有的二进制固件。据检索到的项目页面介绍，该项目是可配合内核 mt7601u 驱动使用的开源 RAM 固件，使用 nds32be-elf 交叉编译器构建；其完整程度尚无法从现有资料确认，社区评论称目前只覆盖 2.4 GHz 的 AP 模式。

**「影响」** 对想在这类廉价网卡上做实验的开发者来说，开源固件让他们可以修改网卡固件的行为，例如评论中设想的、只在收到经 HMAC 认证的“敲门”包后才唤醒主机的 wake-on-WLAN 逻辑。不过该设想只是社区提出的构想，并非项目已有功能。在项目补充更多模式之前，日常使用者不宜把它当作原厂固件的完整替代品。

**「社区讨论」** 评论者 gbraad 指出，这款芯片较老，最高只有 150 Mbps，且仓库目前只跑 2.4G 的 AP 模式，但它为这些廉价网卡提供了新用途，并询问是否有 mesh 等计划。另有评论者猜测作者大量借助 AI 做逆向工程，并认为这类方法会减少闭源固件；raybb 则追问该方法能否用于更新的芯片，但讨论中没有给出答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/matu6968/open-mt7601u-fw">matu6968/open-mt7601u-fw: Open RAM firmware for MediaTek ...</a></li>
<li><a href="https://technewsreel.com/software-and-development/open-source-firmware-released-for-mediatek-mt7601u-wifi-adapters">Open-source firmware released for MediaTek MT7601U WiFi ...</a></li>

</ul>
</details>

**标签**: `#open-source-firmware`, `#reverse-engineering`, `#wifi`, `#mediatek`, `#embedded-hardware`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奔驰与劳方达成初步协议：保留德国工厂，员工每周多工作 2.5 小时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 7.0/10

梅赛德斯-奔驰与劳方代表达成初步协议，保留德国全部工厂，员工放弃每周 35 小时工作制，每周多工作 2.5 小时且不加薪。双方联合声明称，公司将向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 此前奔驰曾冻结德国境内的新增投资，并称不排除关闭工厂，随后与工会和职工代表经过数周紧张谈判并出现罢工；这次初步协议正是对这场僵局的回应。

**「影响」** 按声明内容，德国工厂的员工将在不加薪的情况下延长工时，而这些工厂将获得超过 70 亿欧元的投资；不过该协议仍是初步协议，投资期限、涉及人数和节省成本等细节在原文中均未说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://www.dw.com/en/mercedes-benz-germany-investment/a-79934509">Mercedes - Benz halts all new investment at German facilities</a></li>
<li><a href="https://www.ft.com/content/3472604a-9cec-4ad8-88f4-2fc7cb02e45a?syn-25a6b1a6=1">Mercedes workers agree longer hours to avoid closure of German ...</a></li>

</ul>
</details>

**标签**: `#Mercedes-Benz`, `#德国汽车业`, `#劳资协议`, `#制造业投资`, `#工时与成本`

---

<a id="item-finance-news-2"></a>
### [纳斯达克启动每周 5 天、每天 23 小时交易](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

纳斯达克自美国当地时间 2026 年 12 月 6 日起,实行每周 5 天、每天 23 小时的交易模式。按北京时间计算,新增的隔夜交易为 10:00—17:00,常规交易为 22:30—次日 05:00,每天 09:00—10:00 暂停维护。

telegram · zaihuapd · 12月7日 02:41

**「背景」** 此前美股主要在白天交易，另有盘前和盘后的延长时段；据检索结果，美国证券交易委员会（SEC）于 2026 年 4 月 10 日批准了纳斯达克延长交易时间的提案，NYSE Arca 也在推进类似安排。

<details><summary>参考链接</summary>
<ul>
<li>NYSE and Nasdaq Move to 23-Hour Trading Day: Overnight Session Is ...</li>
<li><a href="https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html">U.S. stock exchanges begin 23 / 5 trading , moving ever closer to...</a></li>

</ul>
</details>

**标签**: `#Nasdaq`, `#23/5 trading`, `#market structure`, `#extended trading hours`, `#A-shares`

---