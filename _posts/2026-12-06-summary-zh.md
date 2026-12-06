---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 41 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Anthropic 与 OpenAI 联合声明：测试模型时发现部分互联网加密存在弱点](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 构造出四维光滑庞加莱猜想反例,预印本待验证](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 将 ssh-keygen 默认密钥类型改为 ECDSA NISTP384](#item-tech-news-3) ⭐️ 7.0/10
4. [密码学圈传闻愈发具体:椭圆曲线离散对数攻击疑有进展](#item-tech-news-4) ⭐️ 7.0/10
5. [NIST 称将发布修订时间表，加快淘汰易受量子攻击的加密标准](#item-tech-news-5) ⭐️ 7.0/10
6. [消费者权益维基汇总 Play Integrity 对第三方安卓系统的限制](#item-tech-news-6) ⭐️ 6.5/10
7. [英特尔确认多代酷睿存在超线程硬件勘误，标记为无修复方案](#item-tech-news-7) ⭐️ 6.5/10
8. [DKIM 与 Debian OpenSSL 弱密钥漏洞:20 年后仍有受影响密钥](#item-tech-news-8) ⭐️ 6.0/10
9. [ESLint 维护者解释为何不用 Rust 重写项目](#item-tech-news-9) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署 BAAJA 法案,加快美国能源项目许可审批](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Anthropic 与 OpenAI 联合声明：测试模型时发现部分互联网加密存在弱点](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic 与 OpenAI 发表联合声明称，两家公司的研究人员在测试未发布模型时，各自发现了保护互联网的部分加密技术存在弱点。声明称，这些弱点存在于底层数学之中，一直都在，不影响 NIST 的后量子标准，对公众也不构成迫在眉睫的威胁，并且与 Anthropic 近期的格密码论文无关。Telegram 转述称，两家公司已向美国政府报告，并把自身系统迁移到后量子密码的时间提前至 2027 年上半年，关键系统更早完成。两家公司不公开发现方法和时间表，具体受影响的算法和攻击细节目前未披露。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 后量子密码（PQC）是基于与 RSA、椭圆曲线不同的数学难题设计的新一代加密标准，声明称其不受这些弱点影响。据 CISA、NSA 等机构发布的联合声明，美国总统今年 6 月已签署第 14412 号行政令《Securing the Nation Against Advanced Cryptographic Attacks》，要求加快向后量子密码过渡，两家公司表示支持政府加速迁移的号召。需要说明的是，所涉弱点究竟针对哪类算法，目前只有社区推测（如椭圆曲线安全强度下降），声明本身并未证实。

**「影响」** 声明明确支持政府加快迁移后量子密码的呼吁，称新标准依赖不同的数学原理，不共享这些弱点。由于受影响的具体算法尚未公布，依赖传统公钥加密的组织目前只能把迁移计划作为应对方向，无法据此评估自身的实际风险。

**「社区讨论」** 评论中流传的猜测认为，这可能是一种把 N 位椭圆曲线密钥安全性从 N/2 位降到 N/3 位的新算法，且 RSA 未受影响，但这只是未经证实的传闻。bawolff 等人质疑保密做法，认为两家公司独立发现了同一问题，别人也可能发现，而防御方需要信息来做风险管理。另一条评论转述 djb 的观点：若攻破的是 NIST 标准椭圆曲线，可以在不披露攻击方法的情况下向科学家证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">Joint Statement on Recent Advances in Cryptographic and ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/">Joint Statement from ONCD, NSA, and CISA on Recent Advances ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI-security`, `#responsible-disclosure`, `#elliptic-curves`, `#Anthropic-OpenAI`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 构造出四维光滑庞加莱猜想反例,预印本待验证](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐️ 8.0/10

OpenAI 称,其内部 AI 模型构造出了四维光滑庞加莱猜想的反例,即所谓“四维怪球”。这些空间在拓扑意义上等同于标准四维球面\(可以连续变形过去\),但在光滑意义上并不等同。论文借助 Khovanov 同调\(一种源自纽结理论的工具\)检测出它们与标准四维球面的差异,并指出每个反例即使挖去一小块,剩余部分仍无法光滑嵌入标准 S^4。该结论出自 OpenAI 在 GitHub 上托管的预印本,尚未经过同行评审或独立验证,消息来源的转述也明确表示仍需证实。

telegram · zaihuapd · 12月5日 05:50

**「背景：光滑四维庞加莱猜想」** 光滑四维庞加莱猜想认为，任何与四维球面 S^4 同伦等价的光滑四维流形，都必定与 S^4 微分同胚。也就是说，只要能在拓扑意义上“揉成”标准球面，就应该也能光滑地变过去。MathOverflow 上的讨论和 alphaXiv 页面都提到 OpenAI 于 12 月 4 日发布了题为《Exotic four-spheres detected by Khovanov homology》的稿件，摘要称其“推翻”了该猜想；不过这些页面只是转述或托管该稿件，不等于同行评审或独立验证。

**「影响」** 目前只有 OpenAI 自行发布的预印本,读者应把它视为待验证的声明,而不是已确立的数学结论。后续需要拓扑学专家检验证明,并明确 AI 模型在其中的实际作用,之后才能判断四维光滑庞加莱猜想是否真的被否定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mathoverflow.net/questions/518459/which-open-problems-are-settled-by-an-exotic-s4">gt.geometric topology - Which open problems are settled by an exotic ...</a></li>
<li><a href="https://www.alphaxiv.org/abs/2612.exotic-four-spheres-khovanov-homology">Exotic four- spheres detected by Khovanov homology | alphaXiv</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI for mathematics`, `#Poincaré conjecture`, `#4-manifold topology`, `#Khovanov homology`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 将 ssh-keygen 默认密钥类型改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH\(portable 仓库\)提交了一项改动,把 ssh-keygen 默认生成的密钥类型切换为 ECDSA NISTP384。紧随其后的另一个提交,按 IETF 草案 draft-ietf-sshm-composite-s… 增加了复合 ML-DSA 87 / ECDSA P-384 签名支持。现有材料只有提交标题和评论摘录,未给出改动的具体理由、所在版本或发布时间,这些仍需以提交说明和发布公告为准。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 此前 ssh-keygen 在未指定 -t 时默认生成 Ed25519 密钥;据外部报道,12 月 3 日的这次提交只改动 ssh-keygen.c 中的两个默认值,把默认类型改为 ECDSA,并把默认 ECDSA 密钥长度从 256 位提高到 384 位\(即 NIST P-384\)。该提交经 OpenBSD 合入上游,-t ed25519 仍可使用。紧随其后的复合 ML-DSA 87 / ECDSA P-384 提交,据评论者称依据的是 IETF 的 composite signature 草案,即把后量子签名与传统椭圆曲线签名组合使用。

**「影响」** 从提交标题看,这一变化针对的是新生成的密钥。有评论者\(Bender\)建议在升级或自行编译前备份现有密钥,把新公钥追加到 authorized\_keys,并在确认所有服务器\(包括最旧的发行版\)都接受新密钥之后,再删除旧条目。至于老旧系统是否支持该密钥类型,现有材料没有给出结论,需要自行测试。

**「社区讨论」** 评论者 cyphar 质疑为何不转向 Curve448:他认为它参数透明、实现不易出错,且安全余量\(224 位对 192 位\)大于 P-384,但承认其标准支持不广。另一些评论转向后量子问题,例如 pippy360 以比特币旧钱包公钥已暴露为例来讨论,这些都属个人观点,并非该提交本身的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pk-sharma.com/briefing/openssh-switches-default-ssh-keygen-key-type-to-ecdsa-p384">OpenSSH commit switches the default ssh-keygen key to ECDSA P ...</a></li>
<li><a href="https://techaiwire.com/articles/openssh-ssh-keygen-default-ecdsa-p384-ed25519/">OpenSSH ssh-keygen default key: Ed25519 to ECDSA P-384</a></li>
<li><a href="https://zeli.app/story/50772977">OpenSSH drops Ed25519 as its default key · 182 HN comments | Zeli</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#ssh-keygen`, `#ECDSA P-384`, `#post-quantum cryptography`, `#ML-DSA`

---

<a id="item-tech-news-4"></a>
### [密码学圈传闻愈发具体:椭圆曲线离散对数攻击疑有进展](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) ⭐️ 7.0/10

John D. Cook 的博客文章称,关于椭圆曲线密码学遭遇离散对数攻击的传闻正变得越来越具体。但文章正文未能提供,现有材料只有标题、链接和 Hacker News 评论,攻击的具体方法、适用范围和效果都无法核实。评论中有人关联到 Anthropic 与 OpenAI 就密码学进展发表的联合声明\(相关讨论串有 587 条评论\),也有人提到比特币密钥安全强度约降至 85 比特,但这些数字仅是评论者的说法或猜测。

hackernews · christophetd · 12月5日 20:59 · [社区讨论](https://news.ycombinator.com/item?id=50777765)

**「背景:椭圆曲线与联合声明」** 比特币、以太坊等钱包使用的椭圆曲线签名,安全性建立在离散对数问题难以求解之上,这与 NIST 的后量子标准所依赖的格数学不同。据 Anthropic 与 OpenAI 的联合声明,两家机构的研究人员在测试未发布模型时,分别发现了互联网所用部分密码学的弱点,这些弱点源于底层数学,并非新近出现;声明称这些发现不影响 NIST 的后量子标准,TechCrunch 则称其不是迫在眉睫的威胁。不过,具体涉及哪些算法、攻击成本多高,所提供的材料并未说明,文中提到的“约 85 位安全强度”仅是评论区的猜测。

**「潜在影响」** 如果椭圆曲线离散对数确实被大幅削弱,受影响最直接的是依赖 ECC 签名和密钥交换的系统,比特币就是评论中讨论的例子。目前证据只是传闻级别,没有可验证的攻击细节,因此不宜据此仓促改动密钥方案;更稳妥的做法是关注官方声明和后续的技术披露。

**「社区讨论」** 评论者 dathinab 猜测,256 位 ECC\(约 128 位安全强度\)可能被降到约 80 位,但可能需要高昂的预计算或庞大的状态存储,因此短期内只有国家级对手才有能力实施。cottonseed 则质疑一位比特币安全研究者“资产低于 1000 万美元无需行动”的说法,认为如果大额钱包不安全,小额钱包也同样不安全。以上均为个人推测,并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/">OpenAI and Anthropic say newfound cryptography ... - TechCrunch</a></li>
<li><a href="https://decrypt.co/384254/anthropic-crypto-breakthrough-real-bitcoin-safe-cryptography">Anthropic’s Rumored Crypto Breakthrough Is Real, But Bitcoin Is Safe ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#elliptic-curve`, `#discrete-log-attack`, `#bitcoin-security`, `#AI-cryptanalysis`

---

<a id="item-tech-news-5"></a>
### [NIST 称将发布修订时间表，加快淘汰易受量子攻击的加密标准](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 7.0/10

据 NIST 声明（来源转述，日期为 2026 年 12 月 3 日），该机构将“很快”发布修订后的时间表，加快淘汰易受量子攻击的现行加密标准，但没有公布具体发布日期。NIST 称，在评估 Anthropic 报告的研究结果后，仍对自己制定的后量子密码标准的安全性有信心。NIST 同时呼吁各机构加快迁移到后量子密码，并优先处理高风险以及关键的应用和系统。目前来源没有说明 Anthropic 研究的具体发现，也没有给出新时间表的具体内容。

telegram · zaihuapd · 12月5日 14:16

**「背景」** 后量子密码是指设计用来抵御量子计算机攻击的公钥算法，用于替代理论上可被足够强大的量子计算机破解的现行公钥加密。据搜索结果摘要，NIST 此前在 10 月的过渡报告中表示，将在 2030 年后弃用易受量子攻击的公钥密码，并最终禁止使用（摘要在此处截断，禁用时间未显示）；此次修订时间表就是针对这一既有安排。原帖没有说明 Anthropic 报告的具体研究内容，因此触发这次表态的原因尚不清楚。

**「影响」** 对依赖现行易受量子攻击算法的机构和系统运维方来说，NIST 的表态意味着迁移压力可能增大。现阶段较稳妥的做法是先梳理高风险和关键系统中的加密使用情况，并留意 NIST 即将发布的修订时间表，再据此确定具体的淘汰节点。

<details><summary>参考链接</summary>
<ul>
<li>NIST Backs Post-Quantum Standards, Urges Faster Shift | Frontier - The Defiant</li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#NIST`, `#cryptography-migration`, `#security-standards`, `#Anthropic`

---

<a id="item-tech-news-6"></a>
### [消费者权益维基汇总 Play Integrity 对第三方安卓系统的限制](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) ⭐️ 6.5/10

消费者权益维基\(consumerrights.wiki\)发布了一篇词条,记录 Google Play Integrity 认证如何让 GrapheneOS 等替代安卓系统无法使用部分银行、政府等应用。本次未提供正文,词条的具体案例、证据和数据无法核实,以下只依据标题、标签和评论。它属于倡导性质的资料汇编,并非新的技术研究或官方公告。

hackernews · DeepLogin · 12月5日 06:44 · [社区讨论](https://news.ycombinator.com/item?id=50770970)

**「背景」** Play Integrity 是 Google 提供给应用开发者的设备完整性验证服务,应用可借此判断自己是否运行在经过认证的设备和系统上。自定义 ROM 通常无法通过相应等级的检测,因此依赖该检测的应用可能拒绝在这些系统上运行。

**「影响」** 想使用 GrapheneOS 等系统的用户,需要先确认自己必需的银行和政府应用是否依赖 Play Integrity。评论中有用户提到,所在国家的政府数字签名使用不依赖 Play Integrity 的硬件认证,因此仍能登录政务和银行服务;这说明可行性因国家和应用而异。

**「社区讨论」** 评论者 bri3d 认为,定制 ROM 存在供应链风险,例如 Triada、Keenadu、BADBOX 等恶意软件可在系统层窃取银行凭据和二次验证信息,因此这种限制是一种艰难的权衡。另一些评论则关注实际出路:Aozora7 期待未来出现预装 GrapheneOS 的 OEM 手机,spawrks 则称自己做出了在保持 Play Integrity 的同时获得 root 能力的方案,不过这只是该评论者的自述,未经验证。

**标签**: `#Play Integrity`, `#GrapheneOS`, `#Android`, `#device attestation`, `#right to repair`

---

<a id="item-tech-news-7"></a>
### [英特尔确认多代酷睿存在超线程硬件勘误，标记为无修复方案](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 6.5/10

英特尔在最新的处理器规格更新勘误文档中确认，多代酷睿处理器存在超线程硬件缺陷，编号为 ADL095、RPL081 和 MTL085。受影响产品包括第 12 代、第 13/14 代酷睿、初代酷睿 Ultra，以及部分酷睿 Ultra 200U 系列。报道称，开启超线程后，在特定微架构条件下，同一物理核心上的一个逻辑线程可能延迟另一个逻辑线程的指令执行。该勘误被标记为“无修复方案”，英特尔只表示主板固件或可提供一定缓解，触发指令和实际性能损耗均未披露。

telegram · zaihuapd · 12月5日 11:23

**「背景：超线程与处理器勘误」** 超线程（Hyper-Threading）让一个物理核心同时运行两个逻辑线程，二者共享执行单元等核心资源，因此一个线程在特定条件下有可能拖慢另一个线程。英特尔会在“规格更新”文档中公开列出处理器勘误，并标注是否有修复方案。据 TechPowerUp 报道，此次问题是在开启超线程时，同一核心上的一个线程执行长延迟指令，可能延迟另一线程的指令执行；ADL095、RPL081、MTL085 分别对应 Alder Lake、Raptor Lake（含 Refresh）和 Meteor Lake。

**「影响」** 由于没有硬件层面的修复，使用上述处理器的用户和系统厂商只能等待主板或 BIOS 固件更新，来判断是否有缓解措施。目前触发条件和性能影响都不明确，实际严重程度无法评估，建议关注主板厂商的固件更新说明和英特尔后续的勘误文档修订。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tr.vgtimes.com/news/176890-intel-marks-hyper-threading-error-as-no-fix-across-core-cpus.html">Intel Acknowledges Hyper - Threading Hardware Bug, Confirms It...</a></li>
<li><a href="https://www.techpowerup.com/355512/intel-confirms-hyper-threading-flaw-across-multiple-cpu-generations-no-fix-planned">Intel Confirms Hyper - Threading Flaw Across Multiple... | TechPowerUp</a></li>

</ul>
</details>

**标签**: `#Intel`, `#Hyper-Threading`, `#CPU errata`, `#hardware bug`, `#microarchitecture`

---

<a id="item-tech-news-8"></a>
### [DKIM 与 Debian OpenSSL 弱密钥漏洞:20 年后仍有受影响密钥](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 6.0/10

一篇博文探讨了 DKIM 的推出时间恰好与 Debian OpenSSL 弱密钥漏洞\(CVE-2008-0166\)重叠,导致部分 DKIM 密钥在二十年后仍然脆弱或已暴露。由于未能获取文章正文,文中的具体论据无法核实。评论中,badkeys 作者 hannob 称,即使在他 2024 年披露之后,仍有相当数量的受影响主机存在,并提到自己的最新扫描结果,但评论内容被截断,具体数字未见。

hackernews · robinpie · 12月5日 19:12 · [社区讨论](https://news.ycombinator.com/item?id=50776787)

**「背景」** 按评论所述,Debian OpenSSL 的缺陷于 2006 年引入,2008 年被发现并修复,而 DKIM 规范在 2007 年以 RFC 4871 发布。这一漏洞使 Debian 系统生成的密钥空间极小,密钥可被穷举,因此在这段时间前后生成的 DKIM 密钥可能一直带有风险。

**「影响」** 运营邮件系统的管理员应检查自己的 DKIM 密钥是否在受影响时期由 Debian 系系统生成,并可用 badkeys 等工具扫描,发现弱密钥就应轮换。评论者 pavinjoseph 还指出,部分免费 DNS 托管商无法接受超过 255 字符的 TXT 记录,这是长期沿用 1024 位密钥的现实原因,也是密钥升级时需要注意的兼容性问题。

**「社区讨论」** hannob 和 AntiRush 提到,hannob 曾在 2024 年的 Debian 会议上讲过破解 DKIM 弱密钥的话题。pavinjoseph 分享了自己 2019 年为兼容 DNS 提供商而选择 1024 位密钥、今年才升级到 2048 位的经历。dwheeeler 则提出,验证方应当忽略已知的弱密钥,并相应更新规范,但这只是个人建议。

**标签**: `#DKIM`, `#CVE-2008-0166`, `#Debian OpenSSL`, `#email security`, `#cryptographic keys`

---

<a id="item-tech-news-9"></a>
### [ESLint 维护者解释为何不用 Rust 重写项目](https://github.com/eslint/eslint/discussions/21626) ⭐️ 6.0/10

ESLint 在 GitHub 上发起了一场讨论,题为“Why not rewrite ESLint in Rust?”,由维护者回应为何不会把项目改用 Rust 重写。根据评论中引用的原文,维护者称过去几年多次被问到这一问题。由于未提供讨论正文,具体的技术理由\(例如插件生态兼容性、团队技能、性能与可维护性的权衡\)无法从现有材料中确认。这是一份立场说明,而不是新版本发布或性能测试结果。

hackernews · ksec · 12月5日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50773224)

**「背景」** ESLint 是用 JavaScript 编写的主流 JavaScript/TypeScript 代码检查工具。社区里常有人要求用 Rust 重写它,理由是性能,讨论中也有用户抱怨它在大型代码库上速度慢、占内存多。与此同时,基于 Oxc 编译器工具链、用 Rust 实现的 Oxlint 等替代品已经出现,所以这场讨论的焦点是:ESLint 是否还有必要自己改用 Rust,还是让这些新项目去满足对速度的需求。

**「社区讨论」** 评论分歧明显:一位自称 Rust 项目成员的用户呼吁不要为“用 Rust 重写”纠缠项目维护者;另一些用户则认为“够快了”不是理由,指出 ESLint 在大型代码库中速度慢、内存占用高,并认为在 CI 中大规模运行时 JavaScript 的低效会更明显。还有评论提到基于 Rust 的 Oxlint\(建立在 Oxc 编译器栈之上\)可作为高性能替代方案。以上均为评论者个人观点,并非经过验证的基准测试结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/eslint/eslint/discussions/21626">Why not rewrite ESLint in Rust ? · eslint eslint · Discussion # 21626</a></li>
<li><a href="https://news.ycombinator.com/item?id=50773224">Why not rewrite ESLint in Rust ? | Hacker News</a></li>

</ul>
</details>

**标签**: `#ESLint`, `#Rust`, `#JavaScript tooling`, `#linters`, `#open source maintenance`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 法案,加快美国能源项目许可审批](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 8.0/10

美国总统特朗普周四签署《两党美国可负担性与就业法案》\(BAAJA\),这是数十年来对联邦项目许可制度最全面的改革,旨在加快环境审查、限制已发许可被撤销,并缩短可提起诉讼的期限。

rss · CNBC Finance · 12月5日 16:58

**「背景」** 许多能源项目因审批流程冗长、时间不确定而被拖延:例如 Mountain Valley 天然气管道原定 2018 年底投运,到 2024 年 6 月才投入使用,成本从 35 亿美元升至 96 亿美元。

**「影响」** 项目开发商可能最先受益,因为延误会推高成本;白宫称家庭电费每年可省 178 至 251 美元,但这只是预测,Rhodium Group 则估计到 2040 年仅能省 50 至 78 美元,而环保团体和部落组织则反对该法案。

**标签**: `#permitting reform`, `#energy policy`, `#BAAJA`, `#data centers and grid`, `#mining and critical minerals`

---