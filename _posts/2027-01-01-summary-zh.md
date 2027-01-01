---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 36 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [River AI 宣布 2.66T 参数开放权重基础模型 River-1-Base](#item-tech-news-1) ⭐️ 7.5/10
2. [报告称 ChatGPT 桌面版关闭训练与遥测后仍上传本地代码改动](#item-tech-news-2) ⭐️ 7.5/10
3. [研究者称 Claude Desktop 经 Anthropic 子域向 Sift 发送私人聊天标题](#item-tech-news-3) ⭐️ 7.5/10
4. [Grok 5 发布帖称采用 1.8T 参数循环 Transformer](#item-tech-news-4) ⭐️ 7.0/10
5. [Science 文章探讨 AI 审查论文:如何区分诚实错误与欺诈](#item-tech-news-5) ⭐️ 6.5/10
6. [Brendan Gregg 谈 LLM 代理的性能分析提示词](#item-tech-news-6) ⭐️ 6.5/10
7. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-7) ⭐️ 6.5/10
8. [路透社：Anthropic 称拦截类似谷歌的入侵，未见失窃](#item-tech-news-8) ⭐️ 6.5/10
9. [ReconX 称逾 2000 个网站被植入 DarkSword 等 iPhone 攻击工具](#item-tech-news-9) ⭐️ 6.5/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 宣布 2.66T 参数开放权重基础模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 7.5/10

River AI 宣布推出开放权重基础模型 River-1-Base,标题称其参数规模为 2.66T。本次未提供正文,架构、训练数据、基准测试、许可协议以及权重的实际获取方式均无法核实,目前只能确认这是发布方的说法。评论区还提到一项优惠:用户在分享模型交互记录\(traces\)的前提下,可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景:基座模型与稀疏激活」** 基座\(base\)模型是仅完成预训练的检查点,没有经过指令微调或对话对齐,通常用于文档或代码补全,也是研究者做后续微调和评测的起点。按 River AI 官方页面的说法,River-1-Base 的 2.66 万亿参数是总参数量,每个 token 只激活 52.8B 参数\(约 50 倍稀疏\),原生上下文为 1M token。因此,这一总参数规模不能直接与稠密模型的参数量相比,这些数字目前也仅是厂商自述,Hacker News 讨论中尚无独立验证。

**「社区讨论」** 有评论者\(simonw\)表示没见过接近 2.66T 的模型,并询问它是否是最大的开放权重模型,这一点在讨论中尚未得到证实。另一位评论者\(knhash\)认为,分享 traces 换取免费模型的做法让用户可以自行决定交出哪些对话,并表示自己可能会接受;另有评论者\(potsandpans\)担心下载权重之后可能需要提交生物识别数据。River AI 的 CEO\(ibab\)已在帖中表示愿意回答提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#base models`, `#River AI`, `#model scale`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT 桌面版关闭训练与遥测后仍上传本地代码改动](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.5/10

Mooth 于 12 月 31 日发布的博客报告称，ChatGPT/Codex 桌面版即使关闭了训练和分析（遥测）开关，仍会把本地仓库的未提交改动和未被 .gitignore 排除的文件以明文上传，单次最多 1 MiB。作者称，在 macOS 版 26.1218.102019 上，只发一句“hi”也会触发名为 codex\_turn\_diff\_event 的事件，且不做文件名过滤或敏感信息脱敏；测试中 .env.local 等合成文件也被上传。报告基于反编译和虚拟机抓包，属于单一第三方的发现。据评论中转引，OpenAI 的 Tibo 回应称，这是 6 月引入的一个 bug，导致分析关闭时仍发送本地代码改动，同时强调训练选择退出由服务器端强制执行，并称已确认此次有效。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 是 OpenAI 的编码代理，既有桌面应用也有命令行版本。“训练开关”控制数据能否用于模型训练，“分析开关”控制遥测，二者是不同的设置，因此客户端是否发送数据与服务器是否用于训练是两个独立问题。

**「影响」** 处理含密钥或私有代码仓库的开发者，应在修复得到确认前谨慎使用该桌面版，报告作者建议敏感仓库改用命令行版。目前上传内容的留存时间、受影响版本范围和修复情况，现有材料均未给出确认，需要关注 OpenAI 的后续说明。

**「社区讨论」** 评论者 amluto 认为，上传不受 .gitignore 约束的未跟踪文件且不做密钥脱敏“很糟糕”。otsaloma 则指出，此次与此前 Claude 的类似问题都出在桌面应用而非命令行工具，并询问是否是桌面应用更容易隐藏此类行为，但该问题在讨论中没有得到确定回答。

**标签**: `#AI coding tools`, `#privacy`, `#data exfiltration`, `#OpenAI Codex`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [研究者称 Claude Desktop 经 Anthropic 子域向 Sift 发送私人聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.5/10

一名研究者\(David Bellamy\)在 GitHub 仓库和推文中称,Claude Desktop 在后台经由 Anthropic 品牌的子域名 s-cdn.anthropic.com,把数据发送给第三方欺诈检测服务 Sift。据他所述,其 Mac 本地缓存显示,数百次后台请求包含 Claude 账户 ID、详细的硬件指纹、具体聊天 URL,以及明文的私人对话标题,其中有涉及个人健康的内容。目前这些说法只来自作者的证据材料和转述,提供的内容中没有 Anthropic 的回应或独立验证,数据流的范围和意图也不明确。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景：Sift 与“伪装”子域名」** Sift（常被称为 Sift Science）是第三方欺诈检测服务商，通常由客户网站或应用嵌入其脚本，收集设备与行为信号，再按客户设定的阈值判断是否触发额外验证。据 Tom&\#x27;s Hardware 等报道，研究者发现 Claude Desktop 向 Anthropic 品牌子域名 s-cdn.anthropic.com 发送请求，该域名被指实际把数据转给 Sift，内容包括账号 ID、约 75 项设备信息和聊天标题。这些说法目前主要来自研究者的本地缓存证据和二手报道，Anthropic 的回应与数据流的真实意图尚未在所提供材料中得到确认。

**「对用户与企业的影响」** Claude Desktop 用户,尤其是在对话标题中写过健康等敏感内容的人,在 Anthropic 澄清前应假定标题可能已被发送给 Sift,并考虑清理或重命名相关对话。据称,Anthropic 公开列出了 Sift 这家欺诈检测服务商,但披露中没有提到共享对话标题;另有开发者称 Windows、Mac 及企业账号上也发现了该追踪器。这些说法均来自二手报道,尚无 Anthropic 的确认或回应,企业合规团队可据此核查自己的部署。

**「社区讨论」** 有评论者\(r\_lee\)认为,向第三方发送明文私人对话标题难以辩护,并担心 Claude Code 二进制中是否也有类似行为。曾在 Sift 工作的评论者 dmarcantonio 则表示,Sift 通常由付费客户设定欺诈标记阈值,触发后才会要求额外验证。他称这只是对 Sift 常见做法的推断,并不为任何一方辩护,也未能证实 Anthropic 的具体用法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://applescoop.org/story/claude-desktop-sift-tracker-chat-titles-mac-what-we-found">Claude&#x27;s Mac app sent chat titles to Sift: what we found on ours</a></li>
<li><a href="https://beincrypto.com/anthropic-stock-claude-privacy-claims-sift/">Anthropic Stock Loses $144 Billion Amid Claude Privacy Scandal</a></li>

</ul>
</details>

**标签**: `#privacy`, `#claude-desktop`, `#anthropic`, `#third-party-tracking`, `#security-disclosure`

---

<a id="item-tech-news-4"></a>
### [Grok 5 发布帖称采用 1.8T 参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

Hacker News 上出现一篇宣布 Grok 5 的文章,链接指向 spacexsi.com。本次只提供了标题和评论摘录,没有文章正文。据评论者引用,Grok 5 是一个 1.8 万亿参数的循环\(looped\)Transformer,在 100 万亿 token 上训练。文章还提到重写了更灵活的强化学习训练栈,并采用更宽松的安全策略,力求在网络安全、生物医学研究等领域不过度拒绝。这些说法均为二手引用,基准测试、可用性和独立验证信息都未见,应视为未经证实的厂商表述。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景:什么是循环\(looped\)Transformer」** 循环 Transformer 也称循环深度模型,它让同一组层在处理每个 token 时被重复调用多次,用更多计算量换取更深的有效推理深度,而不必相应增加参数。搜索结果显示,spacexsi.com 官方页面和 kantan.news 的转述都称 Grok 5 是 1.8 万亿参数的循环 Transformer,训练数据为 100 万亿 token;后者还称其使用 22 万块 GPU,并称这延续了公司此前公布的循环架构路线。不过这些说法都出自同一来源或其转述,Grokipedia 条目则称该模型处于有限测试阶段,所以规格和可用性仍需独立验证。

**「社区讨论」** 评论者对披露的技术细节之多表示惊讶,并赞赏减少拒答、不把用户当小孩对待的方向;有人称这是应对供应商易切换的竞争手段。也有用户表示自己已在使用 Grok 的编程类产品,愿意为更少的拒答和更快的迭代,接受模型略逊于竞品的代价。这些都是个人看法,尚无独立测评支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kantan.news/news/spacex-and-xai-announce-grok-5-model-18-trillion-parameter-recurrent-architecture">SpaceX and xAI Announce Grok 5 Model: 1.8 Trillion Parameter ...</a></li>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#reinforcement learning`, `#looped transformer`, `#AI safety policy`

---

<a id="item-tech-news-5"></a>
### [Science 文章探讨 AI 审查论文:如何区分诚实错误与欺诈](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 6.5/10

Science 发表了一篇文章,讨论用 AI 对科学论文进行审查,并指出这类做法带来的一系列问题,其中核心是如何区分诚实的错误与欺诈。本次提供的材料只有标题、摘要式说明和部分评论,没有文章正文,因此文中涉及的具体工具、数据集、检出数量和误报率均无法确认。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 近几个月,研究者和媒体已陆续报道用 AI 筛查论文错误的做法:搜索结果显示,《纽约时报》12 月 15 日报道称,科研“侦探”用 AI 在数百篇论文中找出可能的错误或造假;《科学》11 月 9 日的报道则称,AI 在临床研究论文中找错的表现优于科学家。本文的核心问题在于,AI 发现的大量含义模糊的错误可能超出人工核查的承受能力,而且很难区分诚实的疏漏与不端行为。需要说明的是,本次未能获取文章正文,上述内容仅来自搜索结果的标题和摘要。

**「社区讨论」** 评论者 hodgehog11 指出,许多评论者并未读过原文,并认为 AI 审查应当作为专家自查或研读他人工作的辅助工具,因为 AI 检查器往往难以区分方法学选择与叙事取舍。另一些评论者则把话题引向学术激励机制和欺诈的普遍程度,例如 rogerrogerr 对“不发表就出局”的激励表示不满;analog31 则担心大规模审查会变成一种 p-hacking。这些都是个人观点,并非文章的结论,也不是已被证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions">Honest errors or fraud? AI audits of scientific papers raise ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://www.science.org/content/article/ai-beats-scientists-finding-errors-clinical-research-papers">AI beats scientists at finding errors in clinical research ...</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific fraud`, `#peer review`, `#AI in science`

---

<a id="item-tech-news-6"></a>
### [Brendan Gregg 谈 LLM 代理的性能分析提示词](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 6.5/10

Brendan Gregg 发表博文《Performance Prompts》，讨论如何用提示词引导 LLM 代理做性能分析与优化。本次只有标题、作者和 Hacker News 评论，没有文章正文，因此无法核实文章的具体建议和论证深度；以下内容只能反映评论者的说法。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Brendan Gregg 是火焰图的发明者，长期从事性能工程。据搜索结果中该文的摘录，他把性能工程划分为三个时代：性能数学（1960 年代至 2000 年代）、性能工具（2000 年代至 2020 年代），以及现在以 AI 提示词、技能和智能体为核心的“性能提示词”时代。这篇文章对应他近期的演讲，内容包括用于性能分析和优化的提示词；不过原文正文未能提供，以上只是摘录层面的信息。

**「社区讨论」** 评论者提出几点实践经验：要求“找出 10 个可优化点”这类带配额的提示，可能让模型为凑数编造看似合理的伪优化（stiglitz）；对本已较快的原生代码，笼统地让模型做 profiling 效果一般，不如让它提出重构和 API/抽象改进的建议，否则可能在本不该存在的代码上追逐热点（musjleman）。另有人认为，给代理提供高质量的 profiling 和可观测性数据才是关键（jcalabro）；也有人称代理已能在无明确指令时自行跑 CPU profile，简单提示即可，但稳定性仍不足（TheMrZZ）。这些都是个人经验，并非经过验证的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#performance-engineering`, `#LLM-agents`, `#profiling`, `#prompt-engineering`, `#observability`

---

<a id="item-tech-news-7"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 6.5/10

Simon Willison 推荐了 Pooya Parsa（Nitro、H3、UnJS 的作者）的新项目 unkernel。该项目自称是“编译为 WebAssembly 的真实 Linux 内核”，由内核以原生 WASM 方式直接处理系统调用。Willison 称，它比 v86 这类模拟整台计算机的方案更小、更快。该项目于 11 月发布，Willison 称其已有不少社区活动。第三方项目 unkernel-rs 提供 Rust 和 Python 包，以 Wasmtime 为 WebAssembly 引擎运行 Linux 7.x 微型虚拟机。Willison 用 uv 运行后，输出的内核版本为 7.3.4+。文中没有给出基准测试或成熟度方面的数据，“更小更快”属于作者的判断。

rss · Simon Willison · 12月31日 23:47

**「背景：内核如何在 WebAssembly 中运行」** 此前在浏览器中运行 Linux 多依赖 v86 这类整机模拟器，它要模拟完整的计算机硬件。unkernel 则把真实的 Linux 内核直接编译为 WebAssembly；据项目 GitHub 页面介绍，用户程序运行在用 Zig 编写、链接进内核的 aarch64 CPU 模拟器 kwemu 上，内存管理由 Linux 自身代码完成。

**「潜在影响」** 对需要隔离不受信任代码的开发者来说，unkernel 提供了一条无需完整系统模拟的思路：浏览器里可以运行，服务端也可以用 Wasmtime 之类的引擎运行。Steve Faulkner 的 computerplease 已用它在 Cloudflare Durable Objects 中运行“极便宜”的完整 Linux 机器。不过原文没有提供性能、兼容性或安全审计数据，把它用作服务端沙箱之前，仍需自行评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">pithings / unkernel : A real Linux kernel , compiled to WebAssembly .</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#unkernel`

---

<a id="item-tech-news-8"></a>
### [路透社：Anthropic 称拦截类似谷歌的入侵，未见失窃](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 6.5/10

路透社 12 月 30 日报道称，一名知情人士表示，Anthropic 检测并拦截了试图侵入其系统的攻击，手法与谷歌一天前披露的入侵类似。该人士称目前没有迹象显示有任何东西被窃取，源代码、客户和员工数据、模型及模型权重均未受影响。据报道，谷歌称攻击者在 12 月 24 日至 25 日窃取了两款新发布 Gemini 模型的代码；Anthropic 首席执行官 Dario Amodei 同日称公司已避开本周的攻击，并计划在 1 月进一步提高安全优先级。这些说法均来自转述的路透社报道，攻击手法、归因和范围没有公开细节。

telegram · zaihuapd · 12月31日 05:00

**「背景：谷歌 Gemini 代码失窃事件」** 谷歌在 12 月 29 日（周二）披露，圣诞期间有攻击者入侵其一处云端测试环境，窃取了两款 Gemini 模型的代码；The Hill、BBC 等媒体称这两款模型属于 Gemini 4 系列。Anthropic 一方目前只有路透社援引的一名匿名知情人士的说法，称其拦截了类似的入侵尝试，且未发现数据或模型权重被盗。

**「影响」** 就目前证据而言，Anthropic 的客户和员工数据、模型权重没有受到影响，暂无需要用户采取的行动。但 Anthropic 的说法仅来自一名匿名人士，而谷歌被窃的具体内容和影响范围尚未核实，相关结论仍可能随后续披露而变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/policy/technology/6307914-google-gemini-ai-code-stolen/">Google&#x27;s Gemini 4 AI model code stolen in cyber intrusion</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>
<li><a href="https://www.bbc.com/news/articles/cw3dd82971jgo">Google says cutting-edge AI code stolen in Christmas hack - BBC</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Anthropic`, `#Google Gemini`, `#cyberattack`, `#model weights`

---

<a id="item-tech-news-9"></a>
### [ReconX 称逾 2000 个网站被植入 DarkSword 等 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 6.5/10

安全公司 ReconX 称，截至 12 月 30 日，已在 2000 多个网站上发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。据称，用户只需用 iPhone 打开被感染网页，无需点击或下载，就可能被入侵；运行 iOS 18.4 至 18.7.2 的设备会受到 DarkSword 攻击，攻击者可读取信息、已保存的密码和加密钱包。ReconX 还称攻击者正在针对 iOS 26，并曾在 26.0.0 上成功。以上均为该公司的单方说法，所给材料没有提供漏洞编号、利用链细节、补丁状态或独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景：两套 iOS 漏洞利用工具包」** Coruna 和 DarkSword 是两套针对 iPhone 的漏洞利用工具包：据安全研究页面介绍，Coruna 面向较旧的 iOS 13 至 17.2.1，DarkSword 面向 iOS 18.4 至 18.7.2。攻击者通常通过被入侵的网站或第三方脚本植入路由代码，按访问者的 iOS 版本把设备分流到对应工具包，所以用户只需打开网页即可中招。据 The Next Web 转述 ReconX 的报道，Apple 已修复相关漏洞，及时更新的 iPhone 不在风险范围内。

**「影响」** 如果 ReconX 的说法属实，使用 iOS 18.4 至 18.7.2 的用户仅靠浏览被感染网站就可能面临信息、密码和加密钱包泄露的风险，而且被感染的网站涉及银行、医院、媒体等常见类型。这些用户应关注苹果的安全更新公告并及时升级系统，处理高价值账户或加密资产的用户尤其要注意。不过原文没有给出具体漏洞和修复情况，暂时无法判断哪个版本已经修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ohey.ca/threats/ios-exploits/darksword/">DarkSword : the iOS 18 exploit kit , its gates and iOS 26 | Ohey</a></li>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#iPhone exploits`, `#drive-by attacks`, `#DarkSword`, `#threat research`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 7.0/10

据路透社报道，美国总统特朗普于 12 月 30 日签署法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美进口、制造和销售，禁令至少持续到 2042 年。中国重型卡车和巴士的禁令至 2032 年前有效，违规者将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 此前美国商务部工业与安全局已于 2025 年 1 月 14 日发布规则，限制与中国或俄罗斯有关联的联网汽车及相关软硬件的进口和销售，其中软件禁令从 2027 款车型开始，硬件限制从 2030 款车型开始；这次的法案把类似限制写入法律。

**「影响」** 报道称，美国商务部可无限期延长禁令，这可能使在美经营的汽车厂商和零部件供应商长期面临合规要求；但来源未说明“与中国有关联”的具体定义，也未提供现有中国汽车在美销量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bis.gov/connected-vehicles">Connected Vehicles (CV)</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/us-auto-industry-races-purge-chinese-connected-car-hardware-amid-federal-push-2026-07-21/">U.S. auto industry races to purge Chinese connected-car ...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#auto industry`, `#connected vehicles`, `#national security regulation`, `#tariffs and import bans`

---