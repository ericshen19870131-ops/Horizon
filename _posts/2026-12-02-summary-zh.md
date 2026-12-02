---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 46 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [AT Protocol 推出 Spaces 公测：支持私有与选择性共享数据](#item-tech-news-1) ⭐️ 7.5/10
2. [DeepMind 推出基于 Gemma 的 CellGemma，用于预测细胞扰动反应](#item-tech-news-2) ⭐️ 7.0/10
3. [Astral 发布 Python 类型检查器 ty 1.0，称可用于生产环境](#item-tech-news-3) ⭐️ 7.0/10
4. [亚马逊发布首个自研开放权重模型 Ergo，上线 Bedrock](#item-tech-news-4) ⭐️ 7.0/10
5. [NSA 呼吁立即转向后量子密码，但未披露新的技术发现](#item-tech-news-5) ⭐️ 6.5/10
6. [TinyGo 0.45.0 发布，社区反馈集中在 Pico、macOS 与 WASM](#item-tech-news-6) ⭐️ 6.5/10
7. [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](#item-tech-news-7) ⭐️ 6.5/10
8. [Simon Willison：代码生成的 AI 插图比图像模型输出更实用](#item-tech-news-8) ⭐️ 6.0/10

**财经新闻**
1. [沃伦·巴菲特去世,享年 96 岁](#item-finance-news-1) ⭐️ 7.0/10
2. [中国将从 12 月 29 日起限制大型人形机器人及相关技术出口](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [AT Protocol 推出 Spaces 公测：支持私有与选择性共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.5/10

Bluesky 所使用的开放协议 AT Protocol 上线了 Spaces 公测版。此前在该协议上发布的内容全部公开，并在公共网络中被广泛镜像；Spaces 则引入了私有及选择性共享数据的模型。用户可在自己的个人数据服务器（PDS，其中免费的 Bluesky 托管服务 bsky.social 使用最广）上存放挂靠在某个“space”下的私有数据，成为该 space 成员的其他用户便获得从该 PDS 读取这些数据的权限。官方称，space 小到个人日志，大到成千上万乃至数百万人的社区皆可。Simon Willison 指出，这更多是供开发者构建应用的平台能力，而不是面向终端用户的功能。目前仍是公测，加密方式、访问控制和联邦行为等细节，在所提供的摘录中均未说明。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 是 Bluesky 所用的开放协议:用户的数据存放在自己的个人数据服务器\(PDS\)上,其中 Bluesky 托管的 bsky.social 使用最广。到目前为止,发布到该协议上的内容全部公开,并会在公共网络中被大量镜像,因此无法原生支持私密或仅限特定人群的数据。官方博客称,Spaces 此前处于 alpha 阶段,现已升级为公开 beta,并将先在参考 PDS 中推出,同时 Bluesky 会同步更新其 PDS 服务器。

**「影响」** 对 AT Protocol 开发者而言，应用现在可以围绕群组、日志和社区等非公开数据建模，而不必把所有内容公开发布。不过由于尚处公测，且摘录未说明加密与访问控制的具体机制，开发者在处理敏感数据前，应先阅读官方文档与指南核实相关保证。

**「社区讨论」** Hacker News 上，一位用户称自己已用 alpha 版和朋友做了小型应用，相信这会释放协议的潜力；另一位用户则表示，若 tangled.org 能支持私有仓库，将消除其被采用的最后障碍之一。也有评论者提出不同思路：用本地保存密钥的加密盒函数，把加密归档存放到任意位置。这只是个人看法，并非社区共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://atproto.com/blog/getting-ready-for-the-spaces-public-beta">Getting Ready for the Spaces Public Beta - AT Protocol</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#open protocols`

---

<a id="item-tech-news-2"></a>
### [DeepMind 推出基于 Gemma 的 CellGemma，用于预测细胞扰动反应](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

Google DeepMind 在 Gemma 模型页面上介绍了 CellGemma，这是一个基于 Gemma 的模型，目标是通过预测细胞对扰动的反应来加速癌症疗法的发现。从评论看，它可以处理化学、细胞因子、基因和临床等多种输入。所提供的原文内容为空，页面细节、可用性、模型规模和基准数据均无法核实，因此其实际能力仍属未经验证的厂商表述。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景：扰动响应预测与均值基线」** 预测细胞对基因、化学和免疫等扰动的转录组响应,是评估候选药物和靶点的核心任务。据 CellGemma 技术报告所述,许多生物基础模型在这一任务上仍无法超过“细胞群体平均响应”这类经验基线,因此是否优于均值基线成为评判此类模型的关键标准。这也是评论者质疑 CellGemma 对比基线的原因所在。此外,基于 Gemma 的 C2S-Scale 等“细胞句子”方法已尝试用大语言模型处理单细胞数据。

**「影响」** 对计算生物学和药物发现研究者来说，评估这类模型时应重点查看论文中的基线设置，尤其是与“均值偏移”基线的对比。一位读过论文的评论者称，CellGemma 的上下文中提供了不同条件下的平均表达量，而部分对比模型并未获得这一信息，这可能让基准提升显得比实际更大。这一说法来自单条评论，尚未得到独立验证。

**「社区讨论」** 评论中的主要分歧在于方法本身是否可行。一位读过论文的评论者指出，多个对比模型连均值偏移基线都未能超越，而且 CellGemma 的上下文中包含平均表达量，对比并不对等。另一些评论者则质疑高层级的 token 预测能否反映细胞内的真实机制；也有评论者认为，用 AI 建模细胞是正确方向，只是不确定小型网络是否有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf">Predicting Transcriptional Responses to Diverse Perturbations ...</a></li>
<li><a href="https://github.com/vandijklab/cell2sentence">GitHub - vandijklab/ cell 2 sentence : Cell 2 Sentence : Teaching Large...</a></li>
<li><a href="https://huggingface.co/vandijklab/C2S-Scale-Gemma-2-27B">vandijklab/ C 2 S - Scale - Gemma -2-27B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#CellGemma`, `#Gemma`, `#drug discovery`, `#computational biology`, `#LLM fine-tuning`

---

<a id="item-tech-news-3"></a>
### [Astral 发布 Python 类型检查器 ty 1.0，称可用于生产环境](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 7.0/10

Astral 的 Python 类型检查器 ty 发布 1.0 版本，并表示现在“推荐用于生产环境”。Astral 称，ty 已是 OpenAI 的默认且部署最广泛的类型检查器，覆盖数百万行关键 Python 代码；内部迁移到 ty 后，中位速度提升 24 倍，峰值内存占用降低 73%。ty 对 Django 提供内置支持，但前提是同时安装 django-types 包。上述性能数据来自厂商自述，Simon Willison 的这篇链接博客并未做独立测试。

rss · Simon Willison · 12月1日 21:53

**「背景」** 类型检查器会在运行前根据类型标注发现 Python 代码中的类型错误,ty 是 Astral 推出的此类工具,同时也提供语言服务器功能。第三方文章\(DEV Community、gend.co\)称 OpenAI 已收购或计划收购 Astral\(uv、Ruff、ty 的开发方\),但两篇说法不一,本文未能核实收购是否已完成。若收购属实,文中“OpenAI 内部迁移后中位速度提升 24 倍、峰值内存降低 73%”的数据就来自关联方的自测,尚无独立基准验证。

**「影响」** 对正在评估类型检查工具的 Python 团队来说，1.0 和“推荐用于生产”的表态意味着 ty 可以进入正式选型，但 24 倍和 73% 是 OpenAI 内部迁移的结果，应在自己的代码库上实测。使用 Django 的项目需要额外安装 django-types 才能获得对应支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1 . 0 : an extremely fast Python type checker and language server</a></li>
<li><a href="https://dev.to/taskconcierge/openai-just-bought-the-people-who-made-uv-and-ruff-heres-why-thats-a-big-deal-ld7">OpenAI Just Bought the People Who Made uv and... - DEV Community</a></li>
<li><a href="https://www.gend.co/blog/openai-acquires-astral-boosts-python-tools">OpenAI ’s Astral Acquisition : What It Means for Python</a></li>

</ul>
</details>

**标签**: `#ty`, `#python`, `#type-checking`, `#astral`, `#developer-tools`

---

<a id="item-tech-news-4"></a>
### [亚马逊发布首个自研开放权重模型 Ergo，上线 Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

据转述自第三方博客的 Telegram 帖子，亚马逊于 12 月 1 日在 re:Invent 大会上发布了首个自研开放权重模型 Ergo。该模型总参数 1.1 万亿，采用 MoE 架构，每个 token 激活 550 亿参数，已上线 Amazon Bedrock，定价为每百万 token 输入 1 美元、输出 3 美元。亚马逊自称其跑分在开放权重模型中排第一或第二，仅次于月之暗面的 Kimi，仍落后于 OpenAI 和 Anthropic 的闭源模型，并称跑代码的成本只有 Claude Opus 5.5 的十分之一、比 Kimi K3.1 Pro 低 10%。以上排名和成本对比均为亚马逊的自我声明，来源未给出评测方法，也未说明许可证、权重下载方式或更多架构细节。

telegram · zaihuapd · 12月2日 02:00

**「背景:开放权重与 MoE」** 开放权重模型会公开训练好的参数,用户可以自行部署、微调,不必只通过厂商 API 调用;MoE\(混合专家\)架构则让每个 token 只激活部分参数,Ergo 的 1.1 万亿总参数中每次只用 550 亿,以此控制推理成本。此前开放权重阵营的领先者多来自中国,例如文中作为对照的月之暗面 Kimi,这也是 Ergo 被称作“美国替代”的原因。二手报道称 Ergo 可微调、可用于商业产品,也能在自有硬件或 Bedrock 上运行,但原文未说明许可条款,仍需以亚马逊官方说明为准。

**「影响」** 对已在使用 Bedrock、又希望避免依赖中国开放模型的企业来说，Ergo 提供了一个美国厂商的候选项，可直接按上述价格调用。但在评估前应先确认权重的实际开放程度和许可条款，并用自己的代码任务验证成本与质量，不宜直接采信厂商给出的排名与十分之一成本的说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model">Amazon &#x27;s open - weight 1 . 1 T Ergo model beats GPT-5.5 by 18% in...</a></li>

</ul>
</details>

**标签**: `#Amazon Ergo`, `#open-weights models`, `#Mixture of Experts`, `#AWS Bedrock`, `#LLM pricing`

---

<a id="item-tech-news-5"></a>
### [NSA 呼吁立即转向后量子密码，但未披露新的技术发现](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 6.5/10

美国国家安全局（NSA）发布新闻稿，建议各组织优先迁移到后量子密码（PQC）。主要理由是“先收集、后解密”风险：对手现在就在收集加密数据，等能力成熟后再解密。由于未能获取新闻稿正文，以上内容主要依据分析摘要和评论转述。评论称，同日另一份声明表示，近期进展“不会对现有密码构成迫切且广泛的威胁”。目前没有证据表明 RSA 或 ECDSA 已被攻破。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景：为何现在谈迁移」** “先收集、后解密”（harvest-now-decrypt-later）指对手现在就截获并存储加密数据，等未来具备足够算力或破解手段后再解密，因此长期敏感数据在算法被实际攻破之前就已面临风险。NSA 在 2022 年发布的 CNSA 2.0 算法套件已为国家安全系统设定 2030 年前完成大部分软件和 IT 产品向后量子算法迁移的期限，此次表态是在此基础上再次强调优先推进。同日，ONCD、NSA 和 CISA 的联合声明称，近期有美国企业披露了影响部分现用密码学安全性的发现，但经评估，这些进展目前并不构成“即时且广泛的威胁”。

**「影响」** 对安全工程和基础设施团队来说，这是推动 PQC 迁移排期的政策信号，而不是出现了紧急漏洞。需要长期保密的数据尤其值得优先处理。评论还提到，NSA 推广的 CNSA 2.0 对国家安全系统只保留 AES-256、SHA-384 和 SHA-512 等经典算法，这一点可作为迁移规划的参考。该说法来自评论者，需对照规范核实。

**「社区讨论」** 多位评论者认为，新闻稿措辞是“转型”和“优先实施”，而非要求立即停用现有算法，也没有技术细节，因此并不意味着 RSA/ECDSA 已被破解。他们认为其主要依据是先收集后解密的风险。评论者 6thbit 还预期，NSA 的表态会加快企业服务商的采用进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qsentinel.com/knowledge-base/post-quantum/harvest-now-decrypt-later-the-quantum-threat-you-face-today/">Harvest Now Decrypt Later: The Quantum Threat You Face Today</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/">Joint Statement from ONCD, NSA, and CISA on Recent Advances ...</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#NSA`, `#cybersecurity`, `#harvest-now-decrypt-later`, `#cryptography-policy`

---

<a id="item-tech-news-6"></a>
### [TinyGo 0.45.0 发布，社区反馈集中在 Pico、macOS 与 WASM](https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0) ⭐️ 6.5/10

TinyGo 发布了 0.45.0 版本。TinyGo 是面向微控制器和 WebAssembly 的替代 Go 编译器。所提供的来源没有包含发布说明，因此具体的新特性、改动和性能数据无法核实。评论中有人贴出了一篇标题为“TinyGo 0.45: reflect on this”的博客链接，暗示本版本可能与 reflect 相关，但该文章内容并未提供。

hackernews · iaaan · 12月2日 03:49 · [社区讨论](https://news.ycombinator.com/item?id=50724771)

**「背景」** TinyGo 是基于 LLVM 的另一套 Go 编译器,面向微控制器\(如 Raspberry Pi Pico\)和 WebAssembly 等资源受限场景,目标并非编译所有 Go 程序,也不追求与官方 gc 编译器同等的速度。检索到的发布页面称,0.45.0 自 0.44.0 以来有 560 多次提交,要求 Go 1.26 或更高版本,并大幅完善了 reflect 包;这些说法来自发布页摘要,具体改动尚需对照完整发布说明。

**「影响」** 按评论者 shit\_game 的反馈，在 Raspberry Pi Pico 上使用 TinyGo 时，map 速度很慢，几乎无法使用，需要用其他数据结构绕开，代价是性能。该问题是否在 0.45.0 中改善，来源中没有说明，因此依赖 map 的项目升级前应自行测试。

**「社区讨论」** 评论者 neomantra 称自己今年夏天为 TinyGo 贡献了 macOS 和 JS/WASM 支持，并让 BubbleTea 能够运行，相关改动据称昨天刚合并；donatj 和 shit\_game 则称赞 TinyGo 在 Pi Pico 上比 C 更省心。也有意见指出不足：donatj 希望能更清晰地区分 Go 与 TinyGo 项目，onlyrealcuzzo 则认为 README 的“非目标”表述过于宽泛，难以判断它具体支持哪些 Go 程序。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0">Release 0 . 45 . 0 · tinygo -org/ tinygo · GitHub</a></li>

</ul>
</details>

**标签**: `#TinyGo`, `#Go`, `#embedded systems`, `#WebAssembly`, `#compiler release`

---

<a id="item-tech-news-7"></a>
### [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 6.5/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，把多视角生成与编辑统一在同一个模型中，支持迁移、替换、添加、移除、移动五类操作。小米称，在其自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分均最高。小米还称，每项任务仅用 1—8 小时真实示范，再加入编辑后的数据训练 Xiaomi-Robotics-1，未见环境中五项任务的平均成功率从 11.1% 升至 82.2%。以上数据均为小米自述，来源中未提供论文、对比基线、任务细节或第三方验证。

telegram · zaihuapd · 12月2日 11:42

**「背景：用生成式编辑扩充机器人训练数据」** 机器人策略模型依赖真实示范数据，采集成本高，换到新环境后又容易失效，因此业界开始尝试用生成模型对已有的多视角画面做编辑和扩充。检索到的资料显示，小米此前已有同系列的 Xiaomi-Robotics-U0，一篇 arXiv 论文称它支持跨多种机器人本体的多视角场景生成，以及保持多视角一致性的可控“具身迁移”编辑；另有一个第三方站点称其为 380 亿参数模型，发布于 2026 年 7 月 15 日，但该站点是否为官方渠道未经核实。本次来源未说明 U1 与 U0 的具体关系，也未给出论文或基线细节，因此二者的继承关系只能视为推测。

**「影响」** 如果这一结果能够复现，机器人团队或许能用少量真实示范加编辑生成的数据，提升策略在新环境中的泛化能力，从而降低采集数据的成本。但目前评测集、任务设置和对比基线均未公开，关注者应等待论文或开源材料，再判断该方法是否适用于自己的场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2607.11643">Xiaomi - Robotics - U 0: Unified Embodied Synthesiswith World...</a></li>
<li><a href="https://www.xiaomi-mimo-ai.com/blog/xiaomi-robotics-u0.html">Xiaomi - Robotics - U 0: 38B Embodied Foundation Model for Robot...</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#multi-view-generation`, `#data-augmentation`, `#Xiaomi`

---

<a id="item-tech-news-8"></a>
### [Simon Willison：代码生成的 AI 插图比图像模型输出更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 6.0/10

Simon Willison 在文章中认为，让大语言模型通过代码（如 SVG 等）生成插图，往往比图像模型直接输出的位图更实用，主要原因是结果可编辑。他还指出，Anthropic 至今没有提供文生图模型，但这并未妨碍其业务，因为普通 Claude 已能用代码生成商业客户所需的视觉设计素材。需要说明的是，本次可获得的材料只有文章的论点框架和部分评论节选，没有正文，因此其中的具体技术细节、示例和测试方法无法确认；这更像是一篇观点性文章，而非技术发布。

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**「背景：位图生成与代码绘图」** 主流 AI 绘图工具\(如 Stable Diffusion、DALL-E、Midjourney\)由模型直接输出位图,近 15 个月来出现了 Google Nano Banana、OpenAI ChatGPT Images 等由 LLM 驱动的变体。与之相对,“代码驱动”的做法是让 LLM 编写 SVG 等代码来生成插图,产物可以直接修改参数和细节;Simon Willison 的文章由此展开,并提到 Anthropic 至今没有推出文生图模型。需要说明的是,本文未获取到原文全文,上述背景主要依据搜索结果中的摘录。

**「社区讨论」** 曾离开 Figma、现做基于图像模型的 UI 设计工具的 jjcm 承认自己立场有偏，他认可代码产出可编辑，但质疑成品质量，并认为 LLM 缺少可验证的目标时表现容易变差。bambax 同样认为示例结果带有明显的“LLM 图像”风格，但肯定用 LLM 生成 Blender、FreeCAD 的 Python 代码并调整参数这类场景；jillesvangurp 则分享了让 ChatGPT 操控 Darktable 修图的体验，认为这种方式相当有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code - driven AI illustrations are more useful than images from...</a></li>

</ul>
</details>

**标签**: `#code-generation`, `#image-models`, `#LLM-agents`, `#Anthropic`, `#AI-design-tools`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [沃伦·巴菲特去世,享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 7.0/10

伯克希尔·哈撒韦宣布,前董事长兼首席执行官沃伦·巴菲特于周二去世,享年 96 岁。据 CNBC 报道,伯克希尔当日收盘市值为 1.2 万亿美元。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特已于 2025 年底卸任首席执行官,由格雷格·阿贝尔接任;今年 9 月他又卸任董事长,由儿子霍华德·巴菲特接任,他本人转任名誉董事长并留在董事会。

**「影响」** 报道称,他已承诺把全部伯克希尔财富在 2034 年前捐给四个与家族相关的基金会,并在今年感恩节前后将年度捐赠增至 55 亿美元,这将影响相关慈善基金会的资金来源。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#CEO succession`, `#philanthropy`, `#investing legacy`

---

<a id="item-finance-news-2"></a>
### [中国将从 12 月 29 日起限制大型人形机器人及相关技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署联合公告称，自 12 月 29 日起，以国家安全为由，对大型、高性能人形机器人及相关软件和技术实行出口许可。带电池重量至少 80 公斤（不带电池至少 65 公斤），或在极端温度、速度等方面达到规定条件的机器人均在管制范围内。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 此次管制针对的是“军民两用”物项，即既可民用、也可能被他国军方使用的产品，企业出口需向商务部申请许可；今年 7 月，美国联邦通信委员会也以网络安全为由宣布限制进口外国制造的人形机器人等“先进机器人设备”。

**「影响」** 中国人形机器人企业出口受管制产品需向商务部申请许可，Counterpoint 分析师预计合规成本上升、供应链多元化可能加快（属预测）；不过这并非全面禁令，合规申请仍会获批，宇树 R1 等不足 30 公斤的轻型机型似乎不在重量门槛内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.therobotreport.com/industry-reacts-fcc-ban-u-s-imports-new-humanoid-quadruped-robots/">Experts react to FCC limits on U.S. imports of ... - The Robot Report</a></li>

</ul>
</details>

**标签**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#tech trade policy`, `#Unitree`

---