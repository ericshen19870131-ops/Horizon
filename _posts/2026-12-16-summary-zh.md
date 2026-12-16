---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 52 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [研究者因苹果未回应公开 iOS 零日漏洞利用代码](#item-tech-news-1) ⭐️ 7.5/10
2. [Comma.ai 发布 OpenPilot 1.0,称模型基于 1000 万分钟人类驾驶数据端到端学习](#item-tech-news-2) ⭐️ 7.5/10
3. [预印本称椭圆曲线离散对数存在 L\[1/2\] 亚指数算法，尚未验证](#item-tech-news-3) ⭐️ 7.0/10
4. [Rtings 称在 LG 电视固件中发现提及其名称的测试特判代码](#item-tech-news-4) ⭐️ 6.5/10
5. [Krebs：AI 攻击工具正在向技术债“追加保证金”](#item-tech-news-5) ⭐️ 6.5/10
6. [Voyage AI 推出 ilogs:用裁剪后的小型 LLM 加速日志无损压缩](#item-tech-news-6) ⭐️ 6.5/10
7. [谷歌发布决策模型 Gemini Decision 2，宣称得分升至 79 且延迟更低](#item-tech-news-7) ⭐️ 6.5/10

**科技博客**
1. [Kimi K3.1 Pro 在 MI355X 上的多节点分离式推理优化](#item-tech-blog-1) ⭐️ 7.5/10

**财经新闻**
1. [纽约联储威廉姆斯：明年可能还需进一步加息](#item-finance-news-1) ⭐️ 7.5/10
2. [英伟达股价较高点腰斩，市值蒸发约 2.9 万亿美元](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究者因苹果未回应公开 iOS 零日漏洞利用代码](https://github.com/lostfnm/hotd0g) ⭐️ 7.5/10

一名自称发现者的研究者\(GitHub 用户 lostfnm\)在 GitHub 仓库 hotd0g 公开了一个 iOS 零日漏洞的利用代码,理由是苹果未回应其漏洞报告。由于未提供仓库内容,漏洞的技术细节、受影响的 iOS 版本和可行的缓解措施均不明确。评论区有用户解读称,任何应用无需权限或特殊授权,就可能读取其他应用以及照片、文件等系统应用的数据,且锁定模式、卸载快捷指令或关闭 Siri 都无济于事。这些影响说法只是评论者的转述,苹果尚未公开回应,也没有独立验证。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景：沙盒与漏洞披露」** iOS 的应用沙盒用来隔离各个应用，使一个应用无法读取另一个应用的数据，因此沙盒逃逸类漏洞会直接削弱这一基本安全边界。AppleInsider 报道称，hotd0g 可让恶意 iPhone 应用突破苹果的沙盒；文中提到的研究者 Munch 担心别人抢先公布，自己会失去发现者署名和可能的漏洞赏金，因此才选择以零日形式公开。按通行的协调披露做法，研究者应先私下向厂商报告，待修复后再公开细节，而这次的争议正在于苹果被指未作回应。

**「影响」** 如果评论者的解读属实,利用代码已公开,恶意应用就可能绕过现有的权限隔离,而锁定模式也不能缓解。在苹果发布补丁或说明之前,用户和安全团队缺乏已确认的防护办法,只能暂时避免在设备上存放高敏感数据,并留意苹果的安全公告。是否能通过 App Store 审核,目前同样没有证据。

**「社区讨论」** 发布者在评论中表示,他没有反复催促苹果,认为这不是自己的义务,并称苹果有足够资源改进漏洞赏金项目的响应。其他评论者则以 1983 年公开 Unix 键盘记录攻击代码促成修复为例支持公开披露,也有人认为苹果应当支付赏金并道歉,还有人质疑苹果为何保持沉默。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day`, `#responsible disclosure`, `#Apple bug bounty`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [Comma.ai 发布 OpenPilot 1.0,称模型基于 1000 万分钟人类驾驶数据端到端学习](https://blog.comma.ai/openpilot1.0/) ⭐️ 7.5/10

Comma.ai 发布了开源驾驶辅助软件 OpenPilot 1.0。根据社区评论引用的博文原话,其驾驶模型是从约 1000 万分钟的人类驾驶数据中端到端学习得到的。由于未提供博文正文,版本细节、支持车型、性能指标和安全评估均无法在此核实,上述训练数据规模也只是厂商自述。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 开源的驾驶辅助软件,运行在 comma 设备上,为已支持的量产车提供转向、油门和刹车控制;据 comma 博客,其 0.1 alpha 版本发布至今已有十年。博客称,1.0 首次让转向、油门和刹车都由同一个端到端驾驶模型给出,该模型从 1000 万分钟的人类驾驶数据中学习而来。此前版本的纵向\(油门和刹车\)控制并非全部由端到端模型负责,发行说明则提到随 1.0 发布端到端纵向规划,并附带 Springbok\(大模型\)和 Scarab\(小模型\)两个新模型。

**「对用户的影响」** 对现有和潜在的 comma 用户来说，端到端模型的更新并不会改变驾驶员仍须全程监督的前提，而且监管风险正在上升。据 Electrek、Self Drive News 和 Ars Technica 报道，美国 NHTSA 已于 2026 年 9 月就 5 起撞击静止或慢速车辆的事故对 openpilot 展开调查，事故造成 3 人死亡、11 人受伤。因此，升级到 1.0 的用户应继续保持手不离方向盘、眼不离路面。后续调查结论可能影响该系统在售后市场的合规和使用方式。目前尚无证据表明这些事故与 1.0 版本有关，因为博客原文未能获取，1.0 的具体安全改进也无法核实。

**「社区讨论」** 多位用户称实际使用体验良好:有人称其解决了原车车道保持来回摆动、自适应巡航停车后需手动恢复的问题,另一位用户则表示已使用六年。质疑集中在两点:有评论者认为 1000 万分钟难以覆盖长尾极端场景;另一位评论者引用 NHTSA 文件称其涉及至少 2 起事故和 3 人死亡,但该说法在此未经核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li>NHTSA investigates comma.ai&#x27;s openpilot over 5 crashes that killed 3 | Electrek</li>
<li>NHTSA Opens Probe Into comma.ai openpilot Crashes - Self Drive News</li>
<li>Aftermarket driver assist under federal probe following fatal crashes - Ars Technica</li>

</ul>
</details>

**标签**: `#openpilot`, `#autonomous-driving`, `#end-to-end-learning`, `#open-source`, `#driver-assistance-safety`

---

<a id="item-tech-news-3"></a>
### [预印本称椭圆曲线离散对数存在 L\[1/2\] 亚指数算法，尚未验证](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026) ⭐️ 7.0/10

一篇题为《Elliptic Curve Discrete Logarithms in L\[1/2\] Time》的预印本发布在 GitHub 上，声称给出椭圆曲线离散对数问题（ECDLP）的 L\[1/2\] 亚指数时间算法。据评论者转述，论文自称未经人工审阅，常数为 c=√12，并写明“两种时间界都不预示实际的交叉点”。该结论目前没有独立验证，来源页面也没有提供可供核对的正文，以上细节均来自评论和分析摘要。

hackernews · vedanshbhartia · 12月16日 03:48 · [社区讨论](https://news.ycombinator.com/item?id=50914594)

**「背景：椭圆曲线离散对数与 L 记号」** 椭圆曲线密码（如 ECDSA）的安全性依赖椭圆曲线离散对数问题（ECDLP）。目前对一般曲线已知的最好攻击是 Pollard rho，其复杂度为指数级，因此人们普遍认为 ECDLP 不存在亚指数算法。L\[1/2, c\] 是亚指数复杂度的 L 记号，c 为指数中的常数；评论中提到该预印本给出的 c=√12，据称使其与 rho 的交叉点远超任何现实算力。检索结果显示，同一作者 Kaiyi Zhang 还发布过关于二元域离散对数的确定性多项式时间算法预印本，其来源说明称 OpenAI Codex 对算法设计、推导和写作有重要贡献；这些结果均未经独立验证。

**「影响」** 按评论者的说法，即便论文成立，c=√12 也会让它与 Pollard rho 的交叉点远超任何可行算力，因此不会威胁现实中的椭圆曲线。对使用 ECC 的开发者来说，眼下没有证据支持立即更换曲线，更合理的做法是关注同行评审和密码学界的复核结果。

**「社区讨论」** dhx 指出，论文虽自称未经人工审阅，但已被前 IACR 编委 Yu Yu 转发，这为这篇看似随机的疑似 AI 生成论文增加了一些可信度；tptacek 则强调目前无人确定它是否真正成立，且 c=√12 使攻击对现实曲线不可行。mushroomcarbon 认为，AI 可能把理论攻击变成实用攻击的时间从数年缩短到数月，因此应尽早迁移到 ML-KEM 等后量子方案；这只是个人推测，并无证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hexagonmath.org/2612.02048v1">A deterministic polynomial-time algorithm for discrete logarithms in...</a></li>
<li>A deterministic polynomial-time algorithm for discrete logarithms in binary fields · Hexagon</li>

</ul>
</details>

**标签**: `#elliptic-curve-cryptography`, `#discrete-logarithm`, `#cryptanalysis`, `#complexity-theory`, `#preprint`

---

<a id="item-tech-news-4"></a>
### [Rtings 称在 LG 电视固件中发现提及其名称的测试特判代码](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 6.5/10

评测机构 Rtings 称,在 LG 电视固件中发现了引用其名称的代码,电视疑似在检测到 Rtings 测试时改变行为。视频本身无法获取,以下细节来自评论中转引的 Rtings 更新:LG 告知已在 12 月 1 日发布固件 43.22.38,Rtings 测试后认为该更新已修复真实内容播放时的抖动\(judder\)问题,且固件的 judder 功能不再引用 RTINGS;但 SDR 亮度和白平衡功能仍然引用 RTINGS。Rtings 表示将对受影响的电视重新测试 judder,并相应更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** Rtings 是一家独立评测机构，用固定的测试视频和信号衡量电视的画质与动态表现，例如拖影（judder）、SDR 亮度和白平衡，评测分数会影响消费者的购买判断。Notebookcheck 的报道称，LG 的代码识别出 Rtings 的 judder 测试并只在测试中修正抖动，TCL 和 Hisense 的上采样提升在测试信号之外也消失了，只有三星的改进在真实内容上依然有效。因为电视固件能识别测试内容并改变行为，这类做法被评论者类比为“柴油门”式的跑分作弊。

**「影响」** 对依赖 Rtings 评分的消费者而言,受影响 LG 机型在 judder、SDR 亮度和白平衡上的原有成绩可能不能代表真实使用表现。Rtings 已表示会重新测试并更新评测,购买前应留意修订后的结果。

**「社区讨论」** 部分评论者\(如 LiamPowell、bawolff\)认为 Rtings 的部分测试本身不合理,例如要求电视把输入中的 3:2 下拉节奏改成别的节奏,但 LiamPowell 也表示不赞同针对测试作弊。另一些评论者\(如 0cf8612b2e1e\)则担心这类做法是否构成欺诈,以及还有多少指标曾被暗中“刷分”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Busted-LG-TV-knows-when-it-s-being-tested-only-fixes-stuttery-motion-for-Rtings-test.1479829.0.html">Busted: LG TV knows when it&#x27;s being tested ... - Notebookcheck News</a></li>

</ul>
</details>

**标签**: `#benchmark-gaming`, `#tv-firmware`, `#hardware-reviews`, `#LG`, `#testing-integrity`

---

<a id="item-tech-news-5"></a>
### [Krebs：AI 攻击工具正在向技术债“追加保证金”](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 6.5/10

Krebs on Security 发表文章，论点是 AI 驱动的攻击工具正在利用长期积累的技术债，即被忽视的遗留系统和未修复的弱点。目前只有标题和摘要性描述，没有提供文章正文，所以具体工具、数据、案例和技术细节都无法核实，本文不对这些内容作任何推断。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景:技术债与 ARTEX 这类智能体攻击框架」** “技术债”是安全领域对长期积累的过时系统、遗留配置和未修补缺陷的说法。Krebs 文章引述的受访者认为,近期事件多是技术债、权限范围设置不当的 API 密钥和供应链弱点叠加的结果。文中讨论的自动化攻击平台指 ARTEX 一类的智能体式攻击框架:微软 2026 年 11 月 25 日的安全博客称 ARTEX 是公开可得的 AI 攻击性安全框架,云安全联盟\(CSA\)则称这类框架用 AI 推理模型端到端地发起攻击。

**「社区讨论」** Hacker News 评论者 ashu1461 称，文中的一个要点是：攻击方的 AI 工具可以根据上一次的反馈自动寻找下一个漏洞，而防御方的响应仍大多靠人工，他所在的组织就为此花了不少时间救火。另一位评论者 damowangcy 追问，为何没有看到对应的自动化防御工具，也没有看到 AI 被用来减少技术债；他猜测原因之一是前沿安全模型多为闭源，限制了研究和二次开发。这些都是评论者的个人看法，并非已证实的结论。

<details><summary>参考链接</summary>
<ul>
<li>AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security</li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/">What defenders need to know about ARTEX ... | Microsoft Security Blog</a></li>
<li><a href="https://cloudsecurityalliance.org/artifacts/aof">The Third Wave: ARTEX and Agentic Offensive Frameworks | CSA</a></li>

</ul>
</details>

**标签**: `#AI security`, `#tech debt`, `#offensive security`, `#vulnerability management`, `#cyber defense`

---

<a id="item-tech-news-6"></a>
### [Voyage AI 推出 ilogs:用裁剪后的小型 LLM 加速日志无损压缩](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) ⭐️ 6.5/10

Voyage AI 发布了日志无损压缩方案 ilogs。它用小型语言模型预测下一个 token 的概率分布,再配合算术编码,据称比此前基于语言模型的压缩方法快得多。评论中引用的博文片段称,团队选用 Qwen3-0.6B-Base,将其从 28 层裁剪到 13 层,并在智能体日志、系统日志和通用文本上微调。原文正文未能获取,速度和压缩率数据在此无法核实;所述压缩率不含约 400 MB 的模型本体\(整数权重与 token 对表\)。

hackernews · fzliu · 12月16日 01:42 · [社区讨论](https://news.ycombinator.com/item?id=50913660)

**「背景：用语言模型做无损压缩」** 语言模型会为下一个 token 给出概率分布,把这一分布与算术编码结合,就能让常见文本只占很少的比特,这是基于语言模型的无损压缩的基本思路。此类方法的压缩率通常很高,但每个 token 都要跑一次模型推理,所以很慢,而且按常见基准的做法,模型权重也要计入压缩后的体积。ilogs 就是在这一思路上做加速:搜索结果显示,它把 Qwen3-0.6B-Base 剪枝并经过“修复”微调,以此换取更快的速度。

**「影响」** 从评论给出的数字看,解码 1 GB 数据约需 1.5 小时 H100 GPU 时间,成本约 3 美元,明显高于传统压缩工具。因此它更适合对压缩率要求极高、数据量足以摊薄约 400 MB 固定模型成本的日志归档场景。评估时需要把模型体积和 GPU 解码成本一并计入。

**「社区讨论」** 评论者主要质疑对比是否公平:unglaublich 和 pierrefermat1 指出,通用基准通常把解码器或模型权重计入压缩体积,而 ilogs 的比较排除了这部分。pierrefermat1 还质疑这类方法的实际用途,认为多半是为了刷基准;cpldcpu 则认为固定的模型和 token 表本质上类似预置字典。

<details><summary>参考链接</summary>
<ul>
<li>ilogs: 26x Faster Lossless Compression with LLMs</li>

</ul>
</details>

**标签**: `#lossless-compression`, `#LLM`, `#arithmetic-coding`, `#model-pruning`, `#log-data`

---

<a id="item-tech-news-7"></a>
### [谷歌发布决策模型 Gemini Decision 2，宣称得分升至 79 且延迟更低](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 6.5/10

谷歌发布决策模型 Gemini Decision 2，面向多模态和长文本任务的判断与批量评估。据转载的 Telegram 消息，该模型在 Artificial Analysis 决策指数上从上代的 66 分升至 79 分，API 端到端延迟为 120 至 170 毫秒。单次请求可针对同一份材料评估数百个问题，共享输入只计费一次，价格仍为每百万输入 Token 0.10 美元，输出免费。上述数据来自转载消息，谷歌博客原文内容未随条目提供，这些说法尚未经独立验证。同一消息称谷歌当天还推出了音乐模型 Lyria 4，支持 45 秒至 5 分钟的歌曲，音频采样率为 48 kHz。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「背景：决策模型与评测指数」** “决策模型”是针对判断、分类、打分类任务专门优化的模型，不是通用对话模型。Google AI Studio 的页面把 Gemini Decision 2 描述为专为 Decisions API 打造的多模态模型。其 79 分所依据的 Artificial Analysis 决策指数是第三方评测，该机构给出的已测决策模型中位数为 68 分；上一代 66 分的数字来自转载消息，未见独立核实。

**「社区讨论」** Hacker News 用户给出的多是个人测试：dgacmu 称其在硬币类型和年份识别上约有 93% 的准确率，但成本约为 gemini-2.5-flash-lite 的 2 倍。babaganoosh89 则称，在实测中竞品 Jev 比 Gemini Decision 2 快 3.3 倍、便宜 60%，准确率略低；另有评论推测 Jev 很可能是 Qwen 3.5，但这并未得到证实。这些测试都是个人的非系统性测试，不能代表整体表现。

<details><summary>参考链接</summary>
<ul>
<li>Gemini Decision 2: Release, Decision Index Score, Performance &amp; Price | Artificial Analysis</li>
<li>Gemini Decision 2 - Gemini API | Google AI Studio</li>

</ul>
</details>

**标签**: `#Gemini`, `#Google`, `#LLM release`, `#model benchmarks`, `#decision models`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Kimi K3.1 Pro 在 MI355X 上的多节点分离式推理优化](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 7.5/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** Kimi K3.1 Pro 是 2.8T 参数的混合 MoE 模型，智能体场景下需要反复回放 100K+ token 的历史，成本最终取决于每 GPU 小时产出的有效 token 数。作者指出，此前的单节点方案让 prefill 与 decode 共用同一并行布局和 HBM 池，低并发时算力闲置，多轮重负载下 KV 容量又会耗尽。

**「方案」** 作者在 vLLM 中改用多节点分离式推理（DI），分四步降低成本。第一，按场景调整 P:D 配比。prefill 固定为 TP8/DCP8，decode 分两种：低延迟模式用 DCP1、K=7，通过同轨 MoRI-IO 交接；高吞吐模式用 DCP8、K=4。第二，用约 1.8 TB/节点的主机 DRAM 池（MoRI-UMBP）代替重算，在 c264 下提供 62.2% 的 prefill token；配合最短 prefill 优先调度，对照实验中恢复后等待时间下降 66.6%，负载感知路由使 P90 TTFT 降低 11.7%。第三，prefill 使用 EP8，但单独开启 MegaMoE EP8 曾使 128K 基准慢 11%。作者追查到原因是共享专家与潜变量投影仍走 TP 集合通信，且 kernel 默认使用 a8w4。把这些权重复制到每张卡，并换用 4-bit MXFP4 后，墙钟时间变为 −14.7%（420.0→358.1 s）。复制带来约 20.1 GiB/GPU 的 HBM 开销，作者通过去重通信缓冲、限制临时工作区和整理分配碎片将其收回。第四，decode 按批宽度分别使用 FlyDSL kernel。结果上，2P3D c264 达到 63.1M tokens/$，比单节点峰值高 15.1%；在重叠的交互性区间内，每 GPU 吞吐和 tokens/$ 比单节点高 21.9%–48.4%。需注意几点：价格采用 $1.50/GPU-hr 的参考价；1P1D c8 以 27.6 s 的 P90 TTFT 换取 335.3 tok/s/user；吞吐扫描使用校准的合成接受率曲线，真实权重精度另用 GSM8K 验证；数据依赖 InferenceX 提交，本文未独立复核。

**「启示」** 作者认为，大型混合 MoE 的服务成本取决于系统级协同设计：按场景拆分并配比 prefill 与 decode，用主机内存和调度替代 GPU 重算，并同步清除集合通信开销、回收 HBM。

**标签**: `#disaggregated-inference`, `#vLLM`, `#AMD-MI355X`, `#MoE-serving`, `#KV-cache-offload`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储威廉姆斯：明年可能还需进一步加息](https://www.cnbc.com/2026/12/15/rate-hikes-ai-new-york-fed-williams.html) ⭐️ 7.5/10

纽约联储主席约翰·威廉姆斯周二表示，明年“可能还需要进一步收紧”货币政策，但他没有说明具体加息次数。联邦公开市场委员会（FOMC）不到一周前刚加息 25 个基点，将联邦基金利率目标区间升至 4%至 4.25%。

rss · CNBC Finance · 12月15日 20:34

**「背景」** 美联储\(Fed\)的联邦公开市场委员会\(FOMC\)不到一周前刚把基准隔夜利率上调 0.25 个百分点,至 4%–4.25%,并表示 2027 年至少还会再加息两次;威廉姆斯的讲话是对这一政策路径的进一步说明。

**「影响」** 威廉姆斯称，人工智能热潮带来的价格压力已成为通胀的持续推动因素，同时住宅投资和非 AI 相关的建筑投资偏弱；据报道，市场预计美联储 1 月 26 至 27 日会议再加息 25 个基点的概率较高。

**标签**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`, `#monetary policy`

---

<a id="item-finance-news-2"></a>
### [英伟达股价较高点腰斩，市值蒸发约 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 7.0/10

据 MarketWatch 引述道琼斯市场数据，英伟达 12 月 15 日（周二）收盘跌 3.56%，报 119.22 美元，较 10 月 6 日 239.24 美元的历史收盘高点下跌 50.17%，用时 49 个交易日。期间市值累计蒸发约 2.9 万亿美元。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 英伟达是人工智能（AI）芯片的主要供应商，这次下跌发生在整个芯片板块回落期间：据 Wolf Street 报道，费城半导体指数较 6 月 22 日的高点已下跌约 38%，此前该指数在 12 个月内曾大涨 179%。

**「影响」** 该股创 2025 年 5 月 9 日以来新低，2026 年内累计下跌超 36%，跌幅在费城半导体指数成分股中排第二，显示其对半导体板块表现有明显影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wolfstreet.com/2026/12/14/margin-debt-plunged-as-semiconductor-stocks-crashed-amid-forced-selling-due-to-sky-high-leverage/">Margin Debt Plunged as Semiconductor Stocks Crashed... | Wolf Street</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#semiconductors`, `#AI stocks`, `#market drawdown`, `#market capitalization`

---