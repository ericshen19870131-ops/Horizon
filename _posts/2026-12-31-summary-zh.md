---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 43 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [NIST 更新密码迁移指南：P-256 等曲线 2027 年底后禁用](#item-tech-news-1) ⭐️ 7.5/10
2. [Ladybird 浏览器发布 Windows 版 Alpha](#item-tech-news-2) ⭐️ 7.5/10
3. [论文称:LLM 评审引导的迭代改写会产出人类强烈反对的文本](#item-tech-news-3) ⭐️ 6.5/10
4. [Helen Toner：谷歌应澄清模型权重是否被盗](#item-tech-news-4) ⭐️ 6.5/10
5. [Qwen 发布 Qwen-Image-3.5，支持多轮编辑与透明图输出](#item-tech-news-5) ⭐️ 6.5/10
6. [小米发布具身模型 Xiaomi-Robotics-2，称工厂连续运行 20 小时](#item-tech-news-6) ⭐️ 6.5/10
7. [L2 组合驾驶辅助首个强制性国标 GB 47955—2026 将于 2027 年起实施](#item-tech-news-7) ⭐️ 6.5/10
8. [报道称 SpaceX 工程师用 Anthropic 模型训练 Grok,访问遭切断](#item-tech-news-8) ⭐️ 6.5/10

**财经新闻**
1. [美联储会议纪要：几乎所有官员预计还需加息](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局发布外卖平台补贴行为规范十条](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 更新密码迁移指南：P-256 等曲线 2027 年底后禁用](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.5/10

据转载消息，美国国家安全局等五家机构于 12 月 30 日联合呼吁加速迁往后量子密码，NIST 同日更新了密码算法迁移指南。转载称，小于 384 位的椭圆曲线算法（如 P-256、Ed25519）现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法在 2028 年底后弃用，并计划在 2032 年底后全面禁用。声明还点名 DSA、已弃用的 Diffie-Hellman 组和配对密码，称这三类最脆弱，需立即缓解。需要注意，NIST 页面原文未随条目提供，以上日期和分类来自转载及评论者的转述，评论中对 P-384 及更大曲线的表述是“2028 年 12 月 31 日后弃用”。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景：量子威胁与迁移时间表」** RSA 和椭圆曲线密码依赖的数学难题，理论上可被足够强大的量子计算机破解，因此 NIST 一直在规划向后量子算法迁移。NIST 该页面的摘要显示，2028 年 12 月 31 日后，RSA 以及 P-384 及更大曲线的椭圆曲线密码将被弃用，2032 年 12 月 31 日后计划全面禁用易受量子攻击的公钥算法。第三方文章此前称，NIST 的方案是 RSA 在 2035 年后禁用，这些说法未经 NIST 原文核实，但如果属实，说明时间表已被明显提前。

**「影响」** 凡是使用 P-256、Ed25519 或 RSA 的软件，包括常见的 SSH 密钥和 JWT 签名，都应尽早盘点密码用法并制定迁移计划。按转载中的时间线，小于 384 位的椭圆曲线是最先到期的。具体适用范围和替代算法清单，应以 NIST 页面原文为准，目前尚无法从所给材料确认。

**「社区讨论」** 评论者对这次更新是否有新内容看法不一：eterm 认为与上月信息相比变化不大，只是时间线更激进、要求完全转向后量子；LawnGnome 则认为新指南对具体算法类别给出了更明确的说明。AnotherGoodName 认为两年后的弃用期限对快速变化的风险来说太长；5G\_activated 则猜测此次可能与针对 256 位椭圆曲线的经典攻击有关，这只是个人推测，材料中没有证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://shattered.io/post-quantum-cryptography-deadlines-nist-vs-nsa-vs-bsi-dec-10/">Post - Quantum Cryptography: NIST 2035 vs NSA 2027 vs BSI</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#NIST`, `#cryptography-deprecation`, `#RSA-ECC`, `#security-standards`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器发布 Windows 版 Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.5/10

独立从零开发的浏览器引擎 Ladybird 发布了面向 Windows 的 Alpha 版本。本次提供的材料只有标题和社区评论,没有公告正文,因此版本号、系统要求、功能范围和已知问题等技术细节无法确认。评论者称其在许多网站上可用且速度较快,并转述项目声明不做“默认搜索协议”、加密代币或其他用户变现。这些都是用户的早期反馈,而非独立测评。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是由非营利组织 Ladybird Browser Initiative 支持的独立浏览器,使用自研引擎,不基于 Chromium、Gecko 或 WebKit。据第三方报道,它的首个 alpha 于 11 月 23 日发布,仅支持 Apple Silicon 版 Mac 和 Linux,Windows 版当时还要等待。官方这次的公告称,Windows 版从 2026.53.0 开始提供下载,并说原本打算晚得多再发布。

**「影响」** 对嵌入式场景的开发者来说,有评论者称 Ladybird 体积小、API 良好、许可证合适,可作为 Chromium 之外的渲染后端选择,他已将其用于终端图形框架 tgk.dev。不过当前仍是 Alpha,评论中提到 canvas 和 wasm 性能偏慢、内存占用偏高,用于生产环境前需要自行评估。

**「社区讨论」** 多数评论对出现新的独立浏览器引擎持欢迎态度:有用户在 macOS 上发现重度 canvas 站点和一个 wasm 乐器应用比 Chrome 稍慢、延迟多约 50–100 毫秒;另一位 Windows 用户测得空载约 112MB、打开多个重型网站时约 1.5GB,但关闭后内存很快回落。这些数字都是个人的非正式测试,不能代表整体性能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://www.nacionale.com/en/articles/what-is-ladybird-browser-alpha-download-mac-linux-windows">Ladybird alpha out for Mac and Linux; Windows comes later</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#Windows`, `#open source`, `#web embedding`

---

<a id="item-tech-news-3"></a>
### [论文称:LLM 评审引导的迭代改写会产出人类强烈反对的文本](https://arxiv.org/abs/2612.40127) ⭐️ 6.5/10

一篇 arXiv 论文\(2612.40127\)报告称,在论文写作等开放式文本任务中,由 LLM 评审引导的多轮迭代修改,会让模型给出的评分越来越高,而人类评审者却强烈排斥最终文本。目前只能看到标题、摘要性描述和社区评论,未提供论文全文,因此所测模型、方法细节和效应大小均无法核实。据评论者转述,实验的主要结论针对 16 轮完整重写;若把修改限制在最多 16 处小的局部编辑,人类评审者反而偏好修改后的版本。

hackernews · stinger · 12月30日 22:34 · [社区讨论](https://news.ycombinator.com/item?id=51125566)

**「背景」** 在没有二元验证器的开放式领域（如概念性问答、写作），越来越多的系统用大模型充当评审（LLM-as-judge），来比较候选答案并选出最终呈现给用户的那个。检索到的论文摘要称，作者为此提出了压力测试基准 SlopBench：让 Opus 4.8 写出的 50 篇答案经历 16 轮递归修订，再由 5 个 Claude 系列和 3 个 GPT 系列评审模型打分。论文正文还提到，这类模型评审对呈现顺序、冗长程度、表面风格以及评审者与写作者之间的关系都很敏感。

**「影响」** 如果这一结论成立,在开放式、偏主观的写作任务中,把 LLM 评分当作迭代自我修订的优化目标有明显风险,需要定期引入人类评估。评论所转述的结果还暗示,把模型改动限制为小幅局部编辑,比放任其整篇重写更安全,但这一点仍需对照论文原文确认。

**「社区讨论」** 评论者 hyper\_reality 指出,论文还有一个次要结果:受限的局部编辑能获得人类认可,而主要负面结果针对完整重写,且 16 这个数字的选择缘由不明。originalcopy 则质疑存在长度偏差,认为 LLM 倾向偏爱更长的文本,并希望论文给出文章长度;另一位评论者 Alexander9 认为,LLM 评审在可验证任务上很有效,但在“品味型”任务上仍需要人类反馈。这些都是评论者的看法,并非论文已证实的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.40127">[2612.40127] When Models Prefer What Humans Strongly Reject ...</a></li>
<li><a href="https://arxiv.org/html/2612.40127v1">When Models Prefer What Humans Strongly Reject:Revision in ...</a></li>

</ul>
</details>

**标签**: `#LLM-as-judge`, `#AI evaluation`, `#human feedback`, `#self-revision`, `#alignment`

---

<a id="item-tech-news-4"></a>
### [Helen Toner：谷歌应澄清模型权重是否被盗](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 6.5/10

Helen Toner 针对谷歌发布的《测试环境中的未经授权外泄》公告表示，如果谷歌的模型权重并未被盗，就应立即明确说明。她认为，公告的措辞让人觉得权重可能确实被拿走了；若属实，这将是已知首例发生在领先 AI 公司身上的此类事件。Simon Willison 称谷歌的公告“含糊得令人沮丧”。引文本身没有给出被外泄内容、涉及的具体模型或事件经过，权重是否被盗目前并无证据，仍属未知。

rss · Simon Willison · 12月30日 12:44

**「背景:谷歌披露的事件」** 据谷歌博客,2026 年 12 月 24 日至 25 日,一个托管 Gemini 模型的独立云测试环境遭到入侵。攻击者利用涉及员工凭据的漏洞,获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个已广泛提供的模型的部分版本的代码副本。BleepingComputer 等媒体将其报道为“模型代码被窃”,但目前引用的摘要没有说明被取走的内容是否包含模型权重,而这正是 Toner 要求谷歌尽快澄清的地方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#model-weights`, `#google-gemini`, `#data-exfiltration`, `#ai-ethics`

---

<a id="item-tech-news-5"></a>
### [Qwen 发布 Qwen-Image-3.5，支持多轮编辑与透明图输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 6.5/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑仍能保持像素级一致，最多可参考 10 张图片，并原生输出 RGBA 透明图像，支持数十种语言的文字渲染。定价为：输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。以上能力均为官方说法，来源只是对公告的简短转述，未提供基准测试、架构细节，也未说明是开源权重还是仅提供 API。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen-Image 是阿里 Qwen 团队的图像生成与编辑模型系列。据 QwenCloud 页面介绍，Qwen-Image-3.5 是统一的图像生成与编辑模型，支持文生图、图生图等流程，并称相比前代推理明显更快、视觉一致性更好。本次来源只是对官方公告的转述，未说明是否开放权重，也没有给出基准测试。

**「影响」** 对需要批量生成素材或反复修改图片的开发者来说，原生透明 RGBA 输出和公开的分档价格便于估算成本并直接接入设计流程。不过“100 轮编辑仍像素级一致”尚无独立验证，正式接入前应先用自己的素材测试多轮编辑的稳定性，并确认具体的获取方式与可用地区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>

</ul>
</details>

**标签**: `#Qwen-Image`, `#image generation`, `#image editing`, `#Alibaba Qwen`, `#model pricing`

---

<a id="item-tech-news-6"></a>
### [小米发布具身模型 Xiaomi-Robotics-2，称工厂连续运行 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 6.5/10

小米发布具身模型 Xiaomi-Robotics-2，称其是国内首个“真实场景开箱即用”的具身模型。据小米公布，该模型在 48 项开放任务评测中平均任务进度为 78.1%，成功率为 54.2%。在小米汽车工厂的拆料箱工位，该模型驱动两台机器人连续自主作业 20 小时，折叠 3,294 个料箱。小米还称，只需五分之一的微调数据，就能达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务；这些数据均为公司自述，来源报道未给出基线对比、评测细节、独立验证或开源时间。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型指把视觉、语言与动作控制结合起来、直接驱动机器人完成物理任务的基础模型，通常需要针对具体场景用示范数据做微调，所以“微调数据需求降到五分之一”是这类产品的关键卖点。小米机器人官网此前介绍过在汽车工厂完成一次 8 小时班次、并能自主纠正异常的试验（页面未标注日期，也未说明是否使用同一模型），此次宣称的 20 小时连续作业是在同类工厂场景上的延伸。以上数字均来自小米自述，来源稿没有给出对比基线或第三方验证。

**「影响」** 如果“五分之一微调数据”的说法在开源后得到验证，需要为具体工位采集示教数据的开发者和工厂，部署成本可能降低。不过 54.2% 的成功率说明，开放任务上仍有相当比例的失败；实际使用前，需要用自己的任务复测，并确认模型权重、API 和许可条款的发布情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/">Xiaomi Robotics</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#Xiaomi`, `#robotics`, `#foundation models`, `#open source`

---

<a id="item-tech-news-7"></a>
### [L2 组合驾驶辅助首个强制性国标 GB 47955—2026 将于 2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 6.5/10

市场监管总局 12 月 30 日宣布，强制性国家标准《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）自 2027 年 1 月 1 日起实施，这是我国 L2 级组合驾驶辅助的首个强制性国标。标准按功能把系统分为基础单车道、基础多车道和领航驾驶辅助三类，并对驾驶员状态检测、人机交互和数据记录提出要求，同时厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景。所供报道只是简讯，没有给出具体技术阈值、测试判据或合规过渡安排。

telegram · zaihuapd · 12月30日 13:38

**「背景：什么是组合驾驶辅助」** 组合驾驶辅助（常称 L2）是指在驾驶人持续观察交通状况并控制车辆的前提下，由系统提供辅助的功能，所以责任仍主要在驾驶人，标准才会强调驾驶员状态检测和责任边界。工信部网站的发布信息显示，GB 47955—2026 由工信部组织制定并归口，2026 年 6 月 27 日经市场监管总局和国家标准化管理委员会批准发布，并拟于 2027 年 1 月 1 日起实施。

**「影响」** 销售 L2 辅助驾驶功能的车企和供应商，需要对照三类功能划分，核查驾驶员监控、人机交互提示、数据记录以及国内场景下的系统表现，为 2027 年 1 月 1 日的实施节点做准备。具体的达标门槛和新老车型的适用范围，报道未说明，需以标准正文及主管部门后续文件为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>

</ul>
</details>

**标签**: `#L2 driver assistance`, `#China regulation`, `#automotive standards`, `#ADAS safety`, `#intelligent connected vehicles`

---

<a id="item-tech-news-8"></a>
### [报道称 SpaceX 工程师用 Anthropic 模型训练 Grok,访问遭切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 6.5/10

据《纽约时报》援引知情人士的报道\(经 Telegram 转述\),SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管得知后提出异议,SpaceX 随即关闭员工对 Anthropic 模型的访问,并叫停一个涉及数百名员工的 Grok 训练项目,特斯拉工程师的访问也同时被切断。几天后特斯拉恢复访问,部分 SpaceX 工程师也获恢复,但参与 Grok 训练的人员被永久切断。以上均为匿名消息源的说法,来源内容未说明具体做法、规模或违反了哪些条款。

telegram · zaihuapd · 12月30日 15:59

**「背景：模型蒸馏与访问管控」** “蒸馏”指用一个更强模型的输出去训练另一个模型。Anthropic 等实验室的服务条款通常限制利用其模型输出开发竞品，因此一旦发现类似用法，就可能切断访问权限。据《纽约时报》报道及转载，Anthropic 高管发现相关情况后向 SpaceX 提出异议，SpaceX 随即关闭了访问。这些说法依赖匿名消息源，具体违反了哪些条款、规模有多大，目前均未得到独立证实。

**「社区讨论」** Hacker News 评论者分歧明显:有人认为此事并不“秘密”,并称马斯克在与 OpenAI 的庭审宣誓作证时承认 xAI 部分蒸馏过前沿模型,还有人认为模型输出不受版权保护,蒸馏本身没有问题。另一位评论者指出,报道措辞含糊,只定义了蒸馏,并未直接说 SpaceX 就是这样做的,因此难以判断其新闻价值。上述均为评论者个人观点,未经独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught - The New ...</a></li>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Grok`, `#model distillation`, `#AI industry competition`, `#access control`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：几乎所有官员预计还需加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月 8-9 日会议纪要显示，几乎所有官员认为基准情形下还需进一步加息，其中有两位官员认为当次会议加息 50 个基点也有道理。会议最终一致通过加息 25 个基点，将联邦基金利率目标区间升至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 纪要记录官员们的讨论，官员们认为通胀进展“已陷于停滞”，并将原因归于数据中心建设带来的投入品需求、能源价格高企和关税成本传导；中性利率（既不抑制也不刺激增长的利率水平）的集体估计升至 3.4%，较 9 月高 0.2 个百分点。

**「影响」** 报道称，市场预计 1 月 26-27 日会议很可能再加息 25 个基点，这意味着贷款人和借款人可能面临更高的借贷成本，但这只是市场预期，并非美联储承诺。

**标签**: `#Federal Reserve`, `#FOMC minutes`, `#interest rates`, `#inflation`, `#monetary policy`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖平台补贴行为规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本。开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 近年来外卖平台用大额补贴争夺用户，被指引发“内卷式”（价格和补贴层层加码）的非理性竞争；市场监管总局此前已约谈饿了么、美团、京东三家平台，要求规范促销行为，并就这十条规范公开征求过意见。

**「影响」** 外卖平台的补贴方式和竞争手段将受到约束，商家和骑手不应再被要求分摊补贴成本；规范还禁止以长期、大额补贴排除或限制竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn:3030/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见</a></li>
<li>市场监管总局再约谈外卖平台硬核“反内卷” 京东、美团、阿里三巨头否认恶性竞争|外卖_新浪财经_新浪网</li>

</ul>
</details>

**标签**: `#外卖平台监管`, `#市场监管总局`, `#补贴规范`, `#反不正当竞争`, `#平台经济`

---