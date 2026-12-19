---
layout: default
title: "Horizon Summary: 2026-12-19 (ZH)"
date: 2026-12-19
lang: zh
---

> 从 56 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Muse Glimmer 1.5 开放权重 30B 稠密视觉模型上线 Hugging Face](#item-tech-news-1) ⭐️ 7.0/10
2. [Google 发布 Gemini Helium：100 万上下文，每百万输出 token 7.5 美元](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 开源研究预览语言 Rattle,主打端到端验证](#item-tech-news-3) ⭐️ 7.0/10
4. [libjpeg-turbo 维护者发文探讨项目未来与可持续性](#item-tech-news-4) ⭐️ 7.0/10
5. [Redis 称 GitHub 账号被劫持，包签名密钥遭暴露](#item-tech-news-5) ⭐️ 6.5/10
6. [OpenAI 发布 GPT-Live-1.2，ChatGPT 语音新增实时视频与屏幕共享](#item-tech-news-6) ⭐️ 6.5/10
7. [LiteRT 新加速器让 Gemma 4 在桌面 NPU/GPU 上运行更快](#item-tech-news-7) ⭐️ 6.5/10
8. [Hamel 博文质疑 AI 基准测试的可靠性](#item-tech-news-8) ⭐️ 6.5/10
9. [Immich 发布 v4.0，但所提供材料未含具体更新内容](#item-tech-news-9) ⭐️ 6.5/10

**财经新闻**
1. [纽约联储主席威廉姆斯:AI 带动需求,利率可能需小幅上调](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Muse Glimmer 1.5 开放权重 30B 稠密视觉模型上线 Hugging Face](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Muse Glimmer 1.5 是一款开放权重的 30B 稠密模型,具备视觉能力,已出现在 Hugging Face 的 meta-models 组织下\(Muse-Glimmer-1.5-30B\)。提供的来源内容只有这个模型链接,没有官方基准或技术细节,因此其性能与规格暂无法从原文核实。Hacker News 上有用户反馈其编码表现不错,相比 1.0 明显进步,但速度较慢,图像转 HTML 的效果也被认为勉强可用。这些均为个人测试,不是系统性评测。

hackernews · giancarlostoro · 12月18日 21:24 · [社区讨论](https://news.ycombinator.com/item?id=50957517)

**「背景」** Muse Glimmer 是 Meta 的开放权重模型系列,1.5 版本是 30B 稠密\(dense\)视觉模型。Meta 页面称其为“迄今最强的本地开源模型”,并称同等规模下编码和智能体表现最佳,但这是厂商自述,并非独立测评结果。社区评论中提到的 1.0 版本,以及 Mistral 5 Nano 等同期开放权重模型,是理解本次对比的参照对象。

**「影响」** 对本地运行模型的用户来说,这是一个可以尝试的 30B 稠密选项,但评论显示它在消费级硬件上比同级别的混合/稀疏模型更慢。有编码或屏幕、文档读取需求的用户,宜先用自己的提示词做小规模测试,再决定是否替换现有模型。

**「社区讨论」** 用户 dofm 称,在用 Swift 写 HN 客户端的测试提示中,它以较少推理给出了自定义上下文菜单方案,而 Qwen 4 35B 需要多次引导才做到,但速度明显更慢。minimaxir 认为其基准与 Mistral 5 Nano 相近,但稠密 30B 在相同硬件上可能更慢;jjcm 的图像转 HTML 评测则认为它比 1.0 进步很大,但仍只能算“勉强可用”。

<details><summary>参考链接</summary>
<ul>
<li>Muse Glimmer 1.5 - Meta AI</li>

</ul>
</details>

**标签**: `#open-weights-llm`, `#muse-glimmer`, `#model-release`, `#local-inference`, `#multimodal`

---

<a id="item-tech-news-2"></a>
### [Google 发布 Gemini Helium：100 万上下文，每百万输出 token 7.5 美元](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google 发布 Gemini Helium，定位于高吞吐量工作负载、并行子智能体和复杂多步骤任务。Helium 支持 100 万 token 上下文窗口，定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，今日起在 Gemini API、Google AI Studio、Google Antigravity、面向企业的 Gemini、Gemini 应用以及 Google AI Pro 与 Ultra 订阅中开放。Google 称，在默认思考设置下，Helium 达到 Hydrogen 的最高智能水平，同时输出 token 减少逾 40%；在内部实时编程测试中，中等思考模式的成本预计降低 20% 至 30%。以上性能和成本数据均为 Google 自述，来源内容中没有独立验证。

hackernews · \_hmj · 12月18日 16:33 · [社区讨论](https://news.ycombinator.com/item?id=50953587)

**「背景：Hydrogen 的后继模型」** Gemini Helium 是 Gemini 4 Hydrogen 的后继模型，Google 把 Hydrogen 当作这次效率对比的基准。Google Cloud 文档称，Helium 在默认思考级别下与 Hydrogen 的最高智能得分持平，输出 token 少 40% 以上。这些数字目前来自 Google 自己的说法和内部测试，尚无独立验证。

**「影响」** 对按 token 计费的 API 用户来说，Google 称输出 token 减少逾 40%，这直接关系到实际成本，但该数字来自内部测试，且来源未说明测试条件，迁移前宜在自己的工作负载上实测。有评论者在 Minecraft 多智能体长周期基准 KradleBench 上发现，Helium 是其测试中表现最好的 Google 模型，速度与智能的组合适合对延迟敏感的任务。这只是单一第三方基准的结果，尚不足以推广到其他场景。

**「社区讨论」** 评论的重点主要不在技术本身：多位用户抱怨 Gemini 模型命名晦涩，难以与其他厂商的模型比较；也有评论认为 Gemini 模型颇具竞争力，却因 Google 搜索和个人助手产品留下的印象而面临品牌问题。另有用户称 Gmail/Docs 中的 Gemini 起草邮件效果很差，这反映的是产品体验，不能说明 Helium 本身的水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://stockanalysis.com/news/google-gemini-helium-model-coding-costs/">Google replaces Gemini Hydrogen with Helium, says new model ...</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#Google`, `#LLM release`, `#model benchmarks`, `#AI naming and branding`

---

<a id="item-tech-news-3"></a>
### [Anthropic 开源研究预览语言 Rattle,主打端到端验证](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic 在 GitHub 开源了 Rattle,这是一门 Rust 风格的依赖类型语言及编译器,目前为研究预览版,采用 Apache 2.0 许可证,项目方称不维护也不接受外部贡献。据项目介绍,Rattle 主打端到端验证,可一直验证到目标处理器上运行的可执行字节。项目还声称目标是调试构建比 Rust 快 10 倍,增量模式下从修改到生成二进制不到 100 毫秒;这些是项目设定的目标,所提供材料中没有独立的实测数据。作者在 HN 上表示,发布是为了分享想法并征求对语言的反馈。

hackernews · guybedo · 12月18日 16:15 · [社区讨论](https://news.ycombinator.com/item?id=50953345)

**「背景」** 依赖类型语言允许在类型中表达程序性质,从而在编译期证明程序满足规约;Rattle 在此基础上主打“端到端验证”,即把验证一直延伸到目标处理器上运行的可执行字节。据项目 README,Rattle 是类 Rust 的依赖类型语言,仍属研究预览,并且未经过安全审计,不应用于部署或验证不可信、恶意代码。

**「影响」** 由于项目明确不维护也不接受贡献,且仍属研究预览,开发者目前更适合把它当作形式化验证与编译器设计的参考实现来阅读和评估,而不宜用于生产。其验证结论的适用范围,还取决于文档对前提假设的说明是否足够清晰。

**「社区讨论」** 评论者 johnbender 认为,编译器文档中关于 refinement theorem 的说明缺少对假设\(例如采用何种公平性\)的清晰描述,只列出了一堆不支持的例子,因此难以判断验证结果的适用范围。另一位评论者 nyc\_pizzadev 则提出,AI 时代的新语言还应考虑“人类可理解性”,以降低接受门槛。还有几位开发者借此介绍了自己的类似语言项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://github.com/anthropics/rattle/blob/main/README.md">rattle/README.md at main · anthropics/rattle · GitHub</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#anthropic`, `#formal-verification`, `#compilers`, `#ai-assisted-coding`

---

<a id="item-tech-news-4"></a>
### [libjpeg-turbo 维护者发文探讨项目未来与可持续性](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

libjpeg-turbo 的维护者在 GitHub 讨论区发布《The Future of Libjpeg-Turbo》一文,讨论该项目的未来走向。由于未提供原文正文,具体选项和结论无法核实;仅能从评论推断,作者提到自己拥有 17 年的代码库经验,呼吁受益于该库的公司决定这些经验是否值得支持,并列出了若干选项,其中“选项 3”被评论者理解为让各个分支\(fork\)相互竞争。上述内容均为转述评论,并非原文确认。

hackernews · Y-bar · 12月18日 14:18 · [社区讨论](https://news.ycombinator.com/item?id=50951802)

**「背景：AI 驱动的漏洞报告激增」** libjpeg-turbo 是被广泛部署的 JPEG 编解码库，社区评论提到浏览器开发者是其安全报告的重要来源。检索到的帖子原文页面显示，维护者称 AI 工具使漏洞报告的速度至少提高了 10 倍，误报率已比以前低，但发现的问题多数过于吹毛求疵，真实应用很少会遇到。这种维护负担，加上企业是否愿意为项目提供支持的问题，是该帖和社区讨论的背景。

**「社区讨论」** 评论者主要围绕开源治理展开:glimshe 预计会出现“单向开源”,即只接受经审核的贡献者,企业用户若想要修复需加入项目并可能付费;fessguid 则提议采用类似 SQLite 的模式,代码免费,测试套件和基准测试收费且不公开,不接受 PR。ballmerpoint 建议维护者在倦怠前尽早选择让分支竞争的方案;StilesCrisis 则对文中“多年未收到浏览器厂商安全报告”的说法提出质疑,称自己在 2024 年提交过报告,修复过程也并不简单,认为事情未必像文中那样清晰。这些均为评论者个人看法,尚未得到验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959">The Future of Libjpeg-Turbo - GitHub</a></li>

</ul>
</details>

**标签**: `#libjpeg-turbo`, `#open-source-sustainability`, `#maintainer-burnout`, `#project-governance`, `#software-supply-chain`

---

<a id="item-tech-news-5"></a>
### [Redis 称 GitHub 账号被劫持，包签名密钥遭暴露](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 6.5/10

据报道，Redis 确认其 GitHub 账号遭到劫持，并导致一个软件包签名密钥暴露。这是一起软件供应链安全事件。但链接来源是 knoxcall.com 的厂商博客，而非 Redis 的一手披露，且未提供正文，因此受影响范围、入侵根因、密钥是否已轮换以及具体补救措施均无法核实。

hackernews · MadrasThorn · 12月18日 20:56 · [社区讨论](https://news.ycombinator.com/item?id=50957204)

**「背景:CI/CD 密钥与包签名」** 包签名密钥用于让用户验证 Linux 软件包确实由项目方发布,而 GitHub Actions 等 CI/CD 工作流在运行时可以读取仓库的密钥,因此攻击者一旦控制有写权限的账号,就可能通过植入工作流窃取这些密钥。据检索到的报道,攻击者利用两名 Redis 工程师被劫持的 GitHub 账号,针对九个仓库中的密钥下手,其中包括 Linux 包签名密钥;KnoxCall 的文章称,工作流由这两个账号植入,且有一个被入侵的构建环境保存着私钥。需要注意,这些细节来自二手报道和厂商博客,本次未提供 Redis 官方披露原文,影响范围与处置措施仍无法核实。

**「影响」** 有评论者称，本周其服务器构建脚本失败，原因是获取 Redis 公钥的 URL 发生了变化，说明依赖该密钥校验软件包的自动化流程可能受到影响。使用 Redis 软件包的用户应以 Redis 官方公告为准，核对当前公钥地址与指纹，并检查构建脚本中硬编码的密钥 URL。这一影响来自单个评论者的自述，尚未得到独立证实。

**「社区讨论」** 评论者 wilkystyle 认为，问题再次出在 CI/CD 的密钥上，涉及发布软件包、部署基础设施等敏感读写操作的密钥，应引入类似“第二因素”的保护；dools 则指出，在 GitHub 上运行工作流和测试是常见的攻击途径。这些都是个人观点，并非已证实的事件原因，且讨论中没有给出具体技术细节。

<details><summary>参考链接</summary>
<ul>
<li>Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing Key</li>
<li>Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key | KnoxCall Blog</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#redis`, `#github-breach`, `#package-signing`, `#ci-cd-secrets`

---

<a id="item-tech-news-6"></a>
### [OpenAI 发布 GPT-Live-1.2，ChatGPT 语音新增实时视频与屏幕共享](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 6.5/10

据转述 OpenAI 公告的消息，OpenAI 发布了语音模型 GPT-Live-1.2。ChatGPT 语音可同时听、说、看，支持摄像头实时视频和手机屏幕共享，其中视频与屏幕共享在 iOS 和 Android 上提供。Plus、Pro、Business 和 Enterprise 用户默认使用该模型，Free 和 Go 用户默认使用 GPT-Live-1.2 Quip；开发者可在 API 中使用该模型及视频功能。ChatGPT 还新增 15 种语音，总数达到 41 种。所提供材料没有给出基准测试、价格、延迟数据或 API 的具体规格。

hackernews · ilkkao · 12月18日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50953208)

**「背景：全双工与实时语音模型」** “全双工”指模型能在说话的同时继续听取并处理对方的输入，因此用户可以随时打断，不必等一轮说完。OpenAI 的 API 文档将 GPT-Live-1.2 描述为“带实时视频输入的全双工语音模型”，可以边说边听，并对用户在摄像头前展示的内容作出回应。这里的“视频”指用户向模型输入画面，并不是模型同时回传视频，这也是评论区质疑“full-duplex video”命名的原因。

**「影响」** 开发者可以通过 API 把实时视频输入接入自己的应用。社区中有用户称，他已把 GPT-Live-1.2 接入自己的 MCP 配置，用它做游戏陪伴助手。不过，价格、延迟和 API 限制在现有材料中均未说明，上线前需要先查阅官方文档并自行测试。

**「社区讨论」** 有评论者称，他把该模型接入自己的 PS5 MCP 后，它成了“真正的游戏伙伴”。也有人认为“全双工视频”的说法有误导性，因为用户并不是在同时发送和接收视频；另有用户反映 OpenAI 近期音频模型的延迟和对话自然度不如早期版本，还有人认为 OpenAI 的产品定位不够清晰。这些都是个人看法或使用体验，并非已验证的结论。

<details><summary>参考链接</summary>
<ul>
<li>GPT-Live-1.2 Model | OpenAI API</li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal AI`, `#real-time voice and video`, `#full-duplex`, `#AI agents`

---

<a id="item-tech-news-7"></a>
### [LiteRT 新加速器让 Gemma 4 在桌面 NPU/GPU 上运行更快](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 6.5/10

谷歌开发者博客宣布为 LiteRT 推出新的加速器,用于在桌面硬件上加速 Gemma 4。据评论者引述博文,在搭载 M4 Pro 的 MacBook Pro 上,用 Apple Neural Engine 运行 Gemma 4 E2B 做文档摘要,比 LiteRT 的 GPU 后端快 1.5 倍,能耗低 13.2 倍。这些数字是厂商自报,未经独立验证;由于未提供博文正文,支持的具体平台、版本和可用性均无法确认。

hackernews · xnx · 12月18日 14:57 · [社区讨论](https://news.ycombinator.com/item?id=50952346)

**「背景」** LiteRT 是 Google AI Edge 的端侧推理运行时，LiteRT-LM 则是其上用于运行大语言模型的编排层，此前已支持多种厂商的 NPU 加速。据 Google 文档，litert-lm 命令行工具可通过苹果的 Core AI 框架，在 Apple silicon Mac 的神经网络引擎（ANE）上运行模型；文中 1.5 倍速度和 13.2 倍能耗优势，是 Google 在 M4 Pro MacBook Pro 上对 Gemma 4 E2B 长上下文摘要任务的自测结果，对比对象是 LiteRT 默认的 GPU 后端。

**「影响」** 若上述结果成立,在 Mac 上用 LiteRT 做长文档摘要等本地推理的开发者,可以评估改用 Neural Engine 来降低功耗。但该结果只针对 E2B 模型、摘要这一场景和 M4 Pro 设备,其他模型、任务和硬件上的表现需要自行测试。

**「社区讨论」** 评论者 herf 指出,将 16k token 摘要为 128 token 的基准主要考察预填充\(prefill\)阶段,这正是 NPU 的强项,而 NPU 的解码性能不如 GPU,并推测在共享内存设备上可让 NPU 负责预处理、GPU 负责解码。dofm 则认为较小的 Gemma 模型因业界偏重编程场景而被低估,E2B 足以胜任此类任务;这些均为个人看法,并非已验证的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://developers.google.com/edge/litert/next/litert_lm_npu">Run LLMs using LiteRT - LM | Google AI Edge | Google for Developers</a></li>
<li><a href="https://github.com/google-ai-edge/LiteRT-LM">GitHub - google-ai-edge/ LiteRT - LM : LiteRT - LM is...</a></li>

</ul>
</details>

**标签**: `#LiteRT`, `#Gemma 4`, `#on-device inference`, `#NPU acceleration`, `#local LLMs`

---

<a id="item-tech-news-8"></a>
### [Hamel 博文质疑 AI 基准测试的可靠性](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 6.5/10

Hamel Husain 的博文《Lies, Damned Lies, and AI Benchmarks》质疑 AI 基准测试的可靠性,在 Hacker News 上引发热烈讨论。由于未提供文章正文,无法核实其具体论据、数据或结论,只能从标题和评论推断主题是基准测试的有效性与评估方法。以下内容均不代表文章本身的论证。

hackernews · matt\_d · 12月18日 08:44 · [社区讨论](https://news.ycombinator.com/item?id=50948647)

**「背景」** AI 基准测试是用固定题集和评分规则给模型打分、以便横向比较的方法，编程类基准通常靠测试用例判断模型生成的代码是否正确。这篇文章的副标题是“不要用别人的分数来选模型”，主张按自己的任务做评估；但本次未取得正文，其具体论据和数据无法核实。评论区有人提到，测试公开时模型可能只是写出刚好通过测试的代码，测试隐藏时又会变成对测试内容的猜测，这只是评论者的看法，并非文章结论。

**「社区讨论」** 评论者 artrockalter 指出,编程基准很难设计:公开测试容易被模型写出“恰好通过”的代码来投机取巧,隐藏测试又会让得分变成对测试内容的猜测,还可能误伤本来正确的解法。另一位评论者 seizethecheese 建议用信噪比识别劣质基准,即比较同一模型在同一题目上的得分波动\(噪声\)与不同模型、不同题目之间的差异\(信号\)。A\_D\_E\_P\_T 则认为前沿模型能力参差不齐,基准已不太有用,需要亲自试用才知道各模型擅长什么;他对具体模型的优劣判断只是个人经验,未经验证。ssivark 批评 AI 研究缺乏成熟实验科学应有的严谨性,应更注意控制变量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>

</ul>
</details>

**标签**: `#ai-benchmarks`, `#llm-evaluation`, `#benchmark-validity`, `#coding-benchmarks`, `#ml-methodology`

---

<a id="item-tech-news-9"></a>
### [Immich 发布 v4.0，但所提供材料未含具体更新内容](https://immich.app/blog/v4.0.0-release) ⭐️ 6.5/10

开源自托管照片和视频管理项目 Immich 发布了 v4.0 版本，相关博客文章链接为 immich.app/blog/v4.0.0-release。不过，所提供的材料中没有正文、发布说明或更新日志，因此无法确认 v4.0 的具体新功能、破坏性变更、升级或迁移要求。目前只能确认这是一次主版本号发布，其余细节需以官方发布说明为准。

hackernews · crtasm · 12月18日 21:51 · [社区讨论](https://news.ycombinator.com/item?id=50957839)

**「背景」** Immich 是一个可自托管的开源照片和视频备份与管理项目,用户通常用 Docker 自行部署。GitHub 发布页显示,v4.0.0 在正式发布前经过了候选版本测试,其中 rc.2 的说明提到包含会破坏 API 兼容性的改动。Immich 升级文档也提醒,升级前应阅读发布说明,并在 .env 中使用 IMMICH\_VERSION 时同步更新版本号。不过本文没有提供 v4.0 正式版的发布说明,具体破坏性变更仍需以官方说明为准。

**「影响」** 现有自托管用户在升级到 v4.0 前，应先阅读官方发布说明，确认是否存在破坏性变更。评论中有用户提到，备份和恢复需要停止容器，并手动备份数据库、媒体文件和其他目录，因此升级前最好先做完整备份。这一建议来自用户描述的备份流程，并非 v4.0 发布内容。

**「社区讨论」** 评论者最关注的是易用性：一位用户认为，Immich 的备份与恢复过于复杂，非技术背景的家人几乎无法在紧急情况下接手，同时也有用户反映通过 Tailscale 远程访问时偶尔会断线。另一位用户选择 Immich 而不是 Ente，理由是 Immich 不自带加密，照片在磁盘上可直接访问，即使安装损坏也能保住照片；这只是个人取舍，并非项目的官方定位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich -app/ immich · GitHub</a></li>
<li><a href="https://docs.immich.app/install/upgrading/">You can see versions that had breaking changes here. | Immich</a></li>

</ul>
</details>

**标签**: `#Immich`, `#self-hosting`, `#open-source`, `#photo-management`, `#release`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [纽约联储主席威廉姆斯:AI 带动需求,利率可能需小幅上调](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

纽约联储主席威廉姆斯 12 月 18 日表示,AI 相关投资和支出正在推高物价,可能需要“somewhat higher”\(小幅走高\)的利率来使需求与供给保持平衡,但他没有给出具体加息幅度。

rss · CNBC Finance · 12月18日 19:54

**「背景」** 美联储约一周多前一致投票将基准利率上调 0.25 个百分点,这是自 9 月以来的第二次加息;11 月 CPI 同比上涨 3.7%,近六个月年化为 1.9%,通胀已连续近六年高于 2%的目标。

**「影响」** 据 CME FedWatch,市场预计 1 月再加息的概率为 85%,若成真,房贷、企业贷款等借款成本可能继续承压;白宫则认为供给冲击正在消退,美联储应放松政策,双方观点存在分歧。

**标签**: `#Federal Reserve`, `#interest rates`, `#AI inflation`, `#monetary policy`, `#John Williams`

---