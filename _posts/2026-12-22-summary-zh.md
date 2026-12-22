---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 53 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [JFrog：skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 信息窃取木马](#item-tech-news-1) ⭐️ 7.5/10
2. [Claude 疑似拒绝编写分词器,评论称与 Anthropic 新限制有关](#item-tech-news-2) ⭐️ 7.0/10
3. [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6，同时限制预训练研究用途](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI 通过 Voyager 计划限量提供 GPT-Ada 模型](#item-tech-news-4) ⭐️ 7.0/10
5. [Git 2.98 发布:被称为 Git 3.0 前的信号版本](#item-tech-news-5) ⭐️ 7.0/10
6. [Apple 开源 container 工具:在 macOS 上运行 Linux 容器](#item-tech-news-6) ⭐️ 6.5/10
7. [陶哲轩撰文称不担心数学的未来，评论区争论人类研究价值](#item-tech-news-7) ⭐️ 6.5/10
8. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](#item-tech-news-8) ⭐️ 6.5/10
9. [Anthropic 更新《Claude 宪法》，新增自主与多 AI 场景行为规范](#item-tech-news-9) ⭐️ 6.5/10
10. [Common Traces 发起众筹，征集开发者上传 AI 编程智能体日志](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [JFrog：skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 信息窃取木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 7.5/10

JFrog 研究人员报告称，Vercel 旗下的 Agent 技能注册平台 skills.sh 上出现了一起恶意活动：约 4000 个恶意技能被用来向 Windows 用户投放信息窃取木马。该数字和“Windows 信息窃取木马”的说法来自文章标题，原文正文未提供，恶意软件的具体行为与传播机制在此无法核实。据 skills.sh 的维护者 andrewqu 在评论中称，平台已将 surge.sh 来源从排行榜和搜索中移除并禁止再次索引，GitHub 也已开始下架相关恶意仓库，未经扫描的技能页面现在会显示“未扫描”状态，并且平台正与安全合作伙伴改进扫描覆盖。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景:智能体技能与 skills.sh」** “技能”\(skill\)是给编程智能体安装的扩展,核心是一份 Markdown 说明文件\(如 SKILL.md\),智能体读取后会按其中的指示执行操作,因此安装容易,也容易被过度信任。skills.sh 是一个署名 Vercel 的技能目录,设有排行榜和搜索,JFrog 把这次事件命名为 LeaderboardCoup,说明攻击者借助刷榜来提高恶意技能的曝光度。不同来源给出的恶意技能数量并不一致\(标题约 4,000,报道中另有 4,980 和 8,000 以上的说法\),具体数字应以 JFrog 的原始报告为准。

**「影响」** 曾从 skills.sh 安装过技能、尤其是来自 surge.sh 来源技能的用户，应当检查已装技能并按评论中维护者的提示排查。维护者还指出，扫描通过并不等于安全，因此不能仅凭扫描状态就信任第三方技能；让 Agent 自动安装技能时，也应加入人工确认环节。

**「社区讨论」** 评论者 damowangcy 认为，人类操作者或许能避开可疑技能，但 AI Agent 在收到宽泛的安装指令时可能会直接装上，新手用户也难以判断风险。另一位评论者 socalgal2 则希望通过训练让 LLM 识别技能文件中明显不合理的指令，不过这只是个人设想，并未被证明可行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>

</ul>
</details>

**标签**: `#agent-skills`, `#supply-chain-security`, `#infostealer`, `#AI-agent-security`, `#skills.sh`

---

<a id="item-tech-news-2"></a>
### [Claude 疑似拒绝编写分词器,评论称与 Anthropic 新限制有关](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

一则 Hacker News 帖子分享了一段 Claude 对话,标题称“Opus 5.6 无法编写分词器”。但对话内容无法获取,具体经过和模型的实际回应都无法核实。评论者引用 Anthropic 2026 年 12 月 18 日的一篇公告称:从下一代 Opus 模型起,将在所有模型规模上“阻止”涉及大语言模型预训练数据、分词器、模型架构、优化器和扩展\(scaling\)的工作。这一政策表述目前只来自评论中的转引,尚未经原文确认。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景：Anthropic 扩大 AI 研究防护」** 据 Anthropic 官网文章《Expanding our safeguards on AI research》，该公司表示，从下一代 Opus 模型开始，将在所有模型规模上拦截与 LLM 预训练数据、分词器、模型架构、优化器和扩展（scaling）相关的工作，理由是这些领域风险最大。路透社和 CNBC 也报道了这一政策。分享的 Claude 对话内容无法查看，因此这次拒绝写分词器的具体情形，目前只有评论者的转述可供参考。

**「影响」** 如果该政策属实,使用 Claude 做编程辅助的开发者和团队,在从事模型研发相关任务\(如分词器、训练数据处理\)时可能遭到拒绝或被限制。评论者 TrackerFF 称,其所在机构约 40% 的 Claude 使用涉及直接开发模型,这类团队需要尽早核对政策原文与适用范围,并评估备选工具。

**「社区讨论」** 评论者 victor9000 认为,服务商规定用户能写什么代码本身就不合理,并称做 RAG 应用时也遇到过类似问题;RomanPushkin 则已把订阅从 100 美元档降到 20 美元档,并表示若无道歉会取消。从事分词研究的 cschmidt 指出,多数分词研究并未显著超越通用的 BPE,因此分词并非需要保护的巨大算力倍增器,Claude 自己的分词器则不是 BPE 且较为非标准。以上均为评论者个人观点或自述经历,未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI ...</a></li>

</ul>
</details>

**标签**: `#Anthropic Claude`, `#AI usage policy`, `#tokenizers`, `#AI coding assistants`, `#developer backlash`

---

<a id="item-tech-news-3"></a>
### [Anthropic 发布 Claude Sonnet 5.6 与 Opus 5.6，同时限制预训练研究用途](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 7.0/10

Simon Willison 报道，Anthropic 发布了 Claude Sonnet 5.6 和 Opus 5.6，定价与前代相同。他认为两款模型在能力上似乎有大幅提升，订阅用户在假日期间还获得 2 倍用量上限和一次免费重置。Anthropic 同时宣布，从下一代 Opus 模型起将阻止用于 LLM 预训练的研究，理由是模型越来越擅长发现“算力倍增器”，可能带来风险。Anthropic 称其内部研究模型不受这些限制；基准成绩为 Anthropic 自报，Willison 的测试（SFO 变形机甲动画、耗时 50 分钟的“AI slop”视频、各档推理强度下的骑车鹈鹕 SVG）都是个人演示，不是系统性评测。

rss · Simon Willison · 12月21日 23:47 · [社区讨论](https://news.ycombinator.com/item?id=50999634)

**「背景:Anthropic 的 AI 研究防护扩展」** Anthropic 此前宣布要扩大 Claude 在 AI 研究方面的使用防护:从下一代 Opus 模型起,将阻止用 Claude 开展大语言模型预训练研究\(预训练是构建大语言模型的第一阶段\)。联合创始人 Sam McCandlish 的说法是,模型越来越擅长发现“算力倍增器”\(用同样算力造出更强模型的算法\),他担心这会让风险迅速扩散;Anthropic 自己的内部研究模型则不受这些限制。据 CNBC 报道,该公告发布于 12 月 19 日\(周五\),早于本次 5.6 系列发布。

**「影响」** 从事预训练相关研究的外部研究者，在 Anthropic 下一代 Opus 发布后可能无法再用 Claude 辅助这类工作，需要提前评估替代工具。文中还提到，一个排除 Anthropic 的“MIT + NO CLAUDE”源码可用许可证 MITNC-1.0 已出现在约 11,000 个仓库中，说明部分开发者已在用许可证条款作出回应。该许可证不是开源许可证。

**「社区讨论」** 多数评论围绕演示效果：tristanj 认为 Opus 5.6 在 3D 建模和视频能力上优于 GPT-6.3 Astra，另有人称赞 SFO 机甲很有趣。但 Xcelerate 反映，自己提交的两道数学题都被立即以 \`\[cryptanalysis\]\` 拒绝，认为它不适合数学工作；这只是个人经验，也暗示 Anthropic 的安全过滤可能误伤正常请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Opus 5.6`, `#LLM release`, `#AI usage restrictions`, `#pretraining research`

---

<a id="item-tech-news-4"></a>
### [OpenAI 通过 Voyager 计划限量提供 GPT-Ada 模型](https://openai.com/index/voyager/) ⭐️ 7.0/10

据 Telegram 转述 OpenAI 的说法，OpenAI 通过名为 Voyager 的计划，仅向部分企业和研究机构提供首个模型 GPT-Ada，并未面向公众开放。OpenAI 称，GPT-Ada 在内部安全评估中网络安全达到 Critical 级别，生物/化学和 AI 自我改进达到 High 级别。转述的能力声明包括：根据书面规格设计 64 位乱序执行 RISC-V CPU 核，最高推理强度下九成设计通过全部验证，合格方案平均吞吐量为参考核的 5 倍，并在仿真中启动 Linux；一名工程师借助多智能体协作，两天内完成超 37.5 万行代码的 JavaScript 引擎。以上均为厂商自述，来源页面正文未提供，本文也没有独立基准或第三方验证，申请条件、价格和开放时间亦不明。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景：受限访问的前沿模型」** Voyager 是 OpenAI 面向部分企业和研究机构的准入计划，首个通过该计划提供的模型是公众无法使用的 GPT-Ada（OpenAI 页面、CNBC 和 DataCamp 的报道均有提及）。这种先向经过筛选的合作方开放、而不是直接公开发布的分层访问方式，被 Hacker News 评论者与此前的 “Mythos” 发布方式相比较；不过所提供材料没有说明 Mythos 的具体细节，这一类比只是评论者的看法。

**「对企业与开发者的影响」** Voyager 目前只向部分企业和研究机构开放 GPT-Ada，而未面向公众。想使用这类能力的芯片设计、软件工程等团队，可能需要先申请准入，并通过定制商务谈判获得访问权限，而不是直接订阅。Axios 援引消息人士称，OpenAI 与 Anthropic 都在探讨以数百万美元甚至更高金额出售未发布模型的访问权，部分企业认为这类提议带有胁迫性。因此，相关企业应把“能否拿到前沿模型”和“能否承担其成本”纳入技术选型与预算评估。上述能力描述目前均来自 OpenAI 自述，尚无独立验证。

**「社区讨论」** 评论者 Insensitivity 担心这预示着两级访问体系，类似 Mythos 的发布方式，且限制会随模型变强而更严、更久。paxy 则认为尖端技术向来只对能证明需求并能付费的机构开放，普通用户对 AI 访问的期待并不现实；torginus 则指出模型具备 EDA 能力，而 EDA 工具本身一向高度保密。以上均为评论者观点，不是已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://www.datacamp.com/blog/openai-voyager-and-gpt-ada">OpenAI Voyager and GPT-Ada: Who Is Getting Access - DataCamp</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">Scoop: OpenAI, Anthropic float multimillion-dollar deals for ...</a></li>
<li><a href="https://kelo.com/2026/12/21/openai-anthropic-float-selling-access-to-unreleased-models-in-multi-million-dollar-deals-axios-reports/">OpenAI, Anthropic float selling access to unreleased models ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/openai-anthropic-reportedly-proposed-ai-161511236.html?fr=sycsrp_catchall">OpenAI And Anthropic Reportedly Proposed AI Deals Worth ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#frontier models`, `#restricted access`, `#EDA`, `#AI policy`

---

<a id="item-tech-news-5"></a>
### [Git 2.98 发布:被称为 Git 3.0 前的信号版本](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布,但所提供的原文只有一个 LWN 文章链接,没有具体功能说明。据评论者转引,版本号从 2.56.1 直接跳到 2.98.0,是为了提示 Git 3.0 即将到来,3.0 将包含一些可能需要用户注意或采取行动的重大变更。有评论者演示了 \`git init --bare --object-format=sha256\` 以及 \`git ls-remote --show-object-format\`,显示可创建 SHA-256 对象格式的仓库;另有评论者称新版附带一份新教程。以上内容均来自评论,未经原文或官方发布说明核实,3.0 的具体计划和发布时间也未在所给材料中确认。

hackernews · ndr · 12月21日 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**「背景：为何是 2.98 与 Git 3.0」** Git 3.0 计划在版本边界上集中落地一批不向后兼容的默认值变更,包括以 SHA-256 取代 SHA-1 作为默认对象哈希、将 main 设为默认分支、采用 reftable 作为默认引用存储,并移除部分旧命令。据 Phoronix 报道,2.98 之后将发布 2.99,它是 3.0 的前置版本,2.99.x 的补丁版本会照顾尚未准备好适应新默认值的用户。评论中转述的版本号说明\(从 2.56.1 跳到 2.98.0,是为了提示 3.0 临近\)与此一致,但这一说法仅来自评论,未经官方原文核实。

**「影响」** 对维护长期仓库的团队来说,SHA-256 迁移不是简单切换:有评论者指出,旧仓库需重写整个历史\(例如借助 \`git fast-export\`\),提交哈希会随之改变。如果提交信息等位置引用了旧哈希,这些引用也可能失效,因此在 3.0 发布前应评估迁移成本,并检查是否有依赖旧哈希的流程。这一判断出自评论者,尚未经官方文档验证。

**「社区讨论」** 评论者 asveikau 担心迁移需要重写全部历史,并质疑有多少项目会真正迁移,而不是继续使用 SHA-1,同时指出提交信息中引用的哈希可能带来风险。其他评论多为正面反馈:有人称赞新教程,也有人对 SHA-256 对象格式的支持表示欢迎。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/Git-2.98-Released">Git 2.98 Released In Closing In On Git 3.0 - Phoronix</a></li>
<li><a href="https://www.gitflow.dev/blog/git-3-0-what-is-changing">Git 3.0: what is changing (main, SHA-256, reftable) and what ...</a></li>
<li><a href="https://git-scm.com/docs/BreakingChanges">Git - BreakingChanges Documentation</a></li>

</ul>
</details>

**标签**: `#git`, `#sha256`, `#git-3.0`, `#version-control`, `#open-source`

---

<a id="item-tech-news-6"></a>
### [Apple 开源 container 工具:在 macOS 上运行 Linux 容器](https://github.com/apple/container) ⭐️ 6.5/10

这条内容只是 Apple 开源项目 container 的 GitHub 仓库链接,未提供正文,也不是新发布的公告。根据评论中的链接,该项目已于 2025 年推出,用于让 macOS 用户构建和运行 Linux 容器。以下细节来自社区评论而非官方说明:有用户称它能完成拉取、构建和运行镜像等基本操作,但在镜像管理和内存占用方面仍有 bug。

hackernews · based2 · 12月21日 23:42 · [社区讨论](https://news.ycombinator.com/item?id=50999318)

**「背景：苹果的 Containerization 框架」** Apple 在 WWDC 2025 上发布了开源 Swift 框架 Containerization，用于在 macOS 上以轻量级虚拟机运行 Linux 容器。据 Apple 开发者视频介绍，该框架强调安全、隐私和性能。\`apple/container\` 是基于该框架的命令行工具，可构建并运行 Linux 容器，与 Docker、Podman 等现有工具属于同一类用途。

**「影响」** 对想在 macOS 上替代 Podman 或 Docker 的开发者来说,评论显示它目前更适合简单场景,还不适合作为日常主力工具。有用户反映,在启用网络策略或防火墙的企业环境中,它的 virtio 网络可能表现不佳,甚至无法使用,因此企业用户采用前应先在自己的网络中测试,并查看项目的 issue 列表。

**「社区讨论」** 一位自 container 发布起就拿它替代 Podman 的用户称,基本功能可用、virtio 网络比 Podman/Docker 更好,但存在 bug,且在企业网络环境下可能无法工作。另一位用户把它与 sand 搭配,为 NextJS 应用和 Python 工具做智能体沙箱,认为比 Claude 自带的沙箱好用,但自述只覆盖简单用例。还有评论提到 Lume 等替代方案,这些说法都属于个人经验,不是系统性评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/arshtechpro/wwdc-2025-meet-containerization-eei">WWDC 2025 - Meet Containerization from Apple - DEV Community</a></li>
<li><a href="https://developer.apple.com/videos/play/wwdc2025/346/">Meet Containerization - WWDC 25 - Videos - Apple Developer</a></li>

</ul>
</details>

**标签**: `#apple-container`, `#containers`, `#macos`, `#open-source`, `#agent-sandboxing`

---

<a id="item-tech-news-7"></a>
### [陶哲轩撰文称不担心数学的未来，评论区争论人类研究价值](https://terrytao.wordpress.com/2026/12/20/ai-and-the-infinite-beach-of-mathematics/) ⭐️ 6.5/10

这是一篇发布在陶哲轩（Terry Tao）博客上的反思性文章，标题为《I am not afraid for the future of mathematics》，URL 中带有“AI and the infinite beach of mathematics”字样。由于未提供正文，无法核实其具体论点；从标题、URL 和评论引用的句子看，文章大意是：无论 AI 取得多大进展，人类的好奇心总会找到新的数学领域，数学的“沙滩”是无限的。这是一篇观点文章，没有披露新的技术成果或数据。

hackernews · fcse · 12月21日 12:25 · [社区讨论](https://news.ycombinator.com/item?id=50989626)

**「背景」** 近年来，AI 在数学推理、辅助证明和形式化验证等方面的能力不断提升，引发了数学研究者和学生对研究工作与职业前景的讨论。本文是对这一讨论的回应，但因缺少原文，无法确认文中具体回应了哪些进展。

**「社区讨论」** Hacker News 评论的分歧集中在乐观论调是否过于理想化：一位研究生表示，自己看不到能为 AI 所不能替代的技术价值，认为文章的看法有些天真；sethev 则担心人类探索会沦为类似爱好或宗教仪式的活动。crvdgc 认为，“沙滩无限”并不等于人类还有事可做，因为当理解一项成果所需的学习时间超过人的寿命时，人类的参与就到了极限。这些均为评论者的个人观点，而非已证实的事实。

**标签**: `#AI and mathematics`, `#Terry Tao`, `#future of research`, `#AI impact on academia`, `#opinion`

---

<a id="item-tech-news-8"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 6.5/10

出版商和作者在诉讼中指控，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月里，用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版库 Anna&\#x27;s Archive 做种。原告专家估计，Meta 共下载约 333TiB 数据，上传约 82TiB。诉状还称，Meta 把下载客户端配置为同时上传，而 OpenAI 下载时没有上传；Meta 此前则称，若不做种，用盗版材料训练并不违法。以上均为原告的指控和专家估算，来源为 Tom&\#x27;s Hardware 的转述，尚未经法院认定。

telegram · zaihuapd · 12月21日 13:44

**「背景：做种与盗版训练数据之争」** BitTorrent 的下载者通常会在下载同时把已获得的文件片段上传给他人，这就是“做种”，它使共享行为不止于单纯获取。据检索到的报道，原告近期已就这一剩余争点提交简易判决动议，主张 Meta 向他人分享了来自影子图书馆的盗版书籍。Anna&\#x27;s Archive 是一个影子图书馆；上述 333TiB 下载量、82TiB 上传量和 2000 台 AWS 服务器等数字均来自原告及其专家的主张，尚未经法院认定。

**「影响」** 指控的重点在于“上传”。如果法院认定 Meta 不只是下载，还向他人分发了受版权保护的作品，那么它关于“不做种就不违法”的抗辩就会被削弱。这也意味着，使用 BitTorrent 等 P2P 方式获取训练数据的 AI 公司，需要单独评估分发行为带来的版权风险。

**「社区讨论」** Hacker News 评论者 otterley 指出，原告在其简易判决动议（MSJ）第 15 页明确提出了这一指控，并附上了文件链接。另有评论者表达了不满：m4rtink 讽刺称，个人下载少量内容会被严厉追责，而大公司却不会；j-pb 则带着调侃，支持开放的知识档案。这些都只是个人观点，不是已确认的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thebayareabrief.com/articles/meta-pirated-books-annas-archive-seeding-torrents-82-tib-authors-publishers-summary-judgment-llama-lawsuit-dec-2026">Meta Accused of Sharing Pirated Books for AI Training</a></li>

</ul>
</details>

**标签**: `#Meta`, `#AI training data`, `#copyright lawsuit`, `#BitTorrent`, `#Anna&\#x27;s Archive`

---

<a id="item-tech-news-9"></a>
### [Anthropic 更新《Claude 宪法》，新增自主与多 AI 场景行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 6.5/10

据 Telegram 转述的 Anthropic 公告，Anthropic 更新了《Claude 宪法》，新增面向自主运行和多 AI 协作场景的规范：Claude 应识别其他 AI 发出的可疑指令、报告不当行为，不盲从其他 AI、抵抗同伴压力，并在可能造成破坏的操作前寻求人工确认。无法安全完成任务时，Claude 应停止工作；未经授权也不得擅自揭露问题。Anthropic 还称，已停用一种允许模型在训练中出现异常行为的方法，原因是它没有提升真实场景中的安全性，同时设立了供 Claude 提出关切的内部渠道，并监测训练中可能出现的压力迹象。

telegram · zaihuapd · 12月22日 03:08

**「背景：什么是《Claude 宪法》」** 《Claude 宪法》是 Anthropic 用来描述其训练 Claude 时所追求的性格与行为的文件，源自该公司的“宪法式 AI”（Constitutional AI）训练思路，即用一套明确的原则来引导和约束模型行为。这次更新聚焦于 Claude 作为自主代理、与其他 AI 协作的场景，而不再只是单一的人机对话。需要说明的是，Anthropic 页面摘要只说明了宪法已更新，文中提到的被停用训练方法的具体名称和细节，目前材料中并未给出。

**「影响」** 对基于 Claude 构建智能体或多智能体系统的开发者来说，这意味着模型在遇到高风险操作、来自其他 AI 的可疑指令或无法安全完成的任务时，可能更常暂停并要求人工确认，或直接停止。开发者可能需要在流程中预留人工确认环节，并测试这些行为对自动化流程的影响。不过，现有材料没有说明这些规则的具体实现方式、生效版本或实际效果，也没有指明被停用的训练方法是什么。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.turingpost.com/p/anthropic">The Amodeis &amp; Anthropic : From OpenAI Exodus to Claude</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Constitution`, `#AI safety`, `#AI agents`, `#alignment`

---

<a id="item-tech-news-10"></a>
### [Common Traces 发起众筹，征集开发者上传 AI 编程智能体日志](https://commontraces.org/) ⭐️ 6.0/10

Common Traces（commontraces.org）是一项社区倡议，呼吁开发者上传自己使用 AI 编程智能体时产生的日志（traces），以建立面向开源大模型研究的公开数据集。目前可获得的材料只有标题、链接和部分评论摘录，没有页面正文，因此数据格式、规模、许可协议、脱敏方式和质量控制机制都无法确认。该项目在 Hacker News 上获得 515 分、66 条评论，但这只反映关注度，不代表项目已经具备可验证的成果。

hackernews · MonLiH · 12月21日 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50996047)

**「背景」** 编码智能体\(coding agent\)的会话轨迹\(trace\)记录了开发者与 AI 之间的往返对话,包括提示词、模型回复、工具调用和命令输出,可作为训练和评估开源模型的数据,但这类数据此前大多掌握在闭源厂商手中。据项目网站和 GitHub 页面介绍,commontraces 是一个众包的真实编码智能体轨迹集合,贡献者以 CC0\(公共领域\)协议上传,任何个人或组织都可免费下载使用。网上另有一个名称相近的 Hugging Face 数据集 trace-commons/agent-traces,但现有材料没有说明它与本项目的关系,因此不能据此推断两者相同。

**「影响」** 对考虑上传日志的开发者来说，现阶段的关键问题是隐私与条款：智能体日志可能包含代码、路径、密钥等敏感信息，而评论指出用户协议对“伪造的会话”表述含糊。在项目公开脱敏流程和许可条款之前，应谨慎上传涉及私有代码或凭据的会话。

**「社区讨论」** 评论者主要担心两点：一是敏感信息泄露，specked-citrus 称难以确信自己的敏感信息不会混入；二是数据投毒，stymaar 认为 OpenAI 和 Anthropic 可能设法污染数据，且现有协议只禁止“伪造的会话”，措辞过于模糊。也有人提出建设性想法，如 woctordho 建议保留加密的思考轨迹，因为其长度本身可作为强化学习信号；ks2048 则主张把轨迹附在项目本身上。这些都是评论者的个人看法，并非已验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://commontraces.org/">commontraces: real coding-agent traces in the public domain</a></li>
<li><a href="https://github.com/MonliH/commontraces">GitHub - MonliH/commontraces: Contribute your agent logs to ...</a></li>
<li><a href="https://huggingface.co/datasets/trace-commons/agent-traces">trace-commons/agent-traces · Datasets at Hugging Face</a></li>

</ul>
</details>

**标签**: `#agent-traces`, `#open-source-llm`, `#training-data`, `#data-privacy`, `#crowdsourced-datasets`

---