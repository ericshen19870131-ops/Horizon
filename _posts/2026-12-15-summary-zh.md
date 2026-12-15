---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 44 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [GPT-6.3 Astra 被曝在视频生成与 3D 建模上表现突出](#item-tech-news-1) ⭐️ 7.0/10
2. [OpenAI 演示 Skydive:语音驱动的免手操作电脑](#item-tech-news-2) ⭐️ 7.0/10
3. [Oxide RFD 0801:LLM 时代的技术评审与代码注释准则](#item-tech-news-3) ⭐️ 7.0/10
4. [调查称美国公司 Kryptos Logic 为 Predator 间谍软件提供漏洞利用代码](#item-tech-news-4) ⭐️ 7.0/10
5. [MIT 页面验证 Claude 参与的 Lean 证明,但源内容缺失](#item-tech-news-5) ⭐️ 7.0/10
6. [谷歌向四国个人账号用户免费推出 Gemini Agent](#item-tech-news-6) ⭐️ 6.5/10
7. [keytremor 项目称可用 MacBook 内置运动传感器推测键盘输入](#item-tech-news-7) ⭐️ 6.5/10
8. [PeachSim：用重新实现的框架在桌面和浏览器中模拟 iOS 与 Android 应用](#item-tech-news-8) ⭐️ 6.5/10

**财经新闻**
1. [中国 11 月经济数据不及预期，投资降幅为 2020 年 4 月以来最大](#item-finance-news-1) ⭐️ 7.0/10
2. [24 个州起诉 CFTC,要求撤销预测市场新规](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra 被曝在视频生成与 3D 建模上表现突出](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 7.0/10

Simon Willison 的文章及 Hacker News 讨论称,GPT-6.3 Astra 在生成视频和 3D 建模任务上表现很强。目前能看到的只有标题和部分评论,原文正文未提供,也没有对照基准测试,所有表现说法都是用户自述、未经独立验证。评论者称,它能在约 3 小时内生成包含素材的大型 3D 网页场景,也能为一段 30 秒视频编写定制的 C++ 动画引擎。

hackernews · bigwheels · 12月15日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50899404)

**「背景:持久模式与代码生成视频」** 据 OpenAI 的介绍,GPT-6.3 Astra 的“持久模式”\(Persistent mode\)允许模型在单个请求上投入比常规更多的时间,即使在最高推理强度下也是如此。它可以独立工作数小时,例如自建动画渲染器,并花数小时微调光照。在 Codex 中,用户需在 ChatGPT 桌面应用里选择 GPT-6.3 Astra,再点击推理选项旁的无限符号\(∞\)开启该模式。Simon Willison 文章的摘录提到,OpenAI 今年早些时候已停用视频生成模型 Sora,因此 Astra 的动画视频靠代码加静态图像生成工具完成:它先用 image\_gen 工具生成若干参考图,再编写代码合成视频。

**「影响」** 有用户称,做同样的 3D 设计工作,Astra 6.3 只消耗此前 Claude Opus 5.5 所需 Token 额度的约 20% 到 30%\(按每月 200 美元套餐计\)。如果这一成本说法属实,做 3D 建模或代码生成式视频的开发者值得用自己的任务实测。不过目前只是个例,不宜据此直接改变选型或预算。

**「社区讨论」** 评论者主要分享个人对比:aenis 用“汽车碰撞模拟引擎”基准,称 Astra 6.3 超过了他原以为已经饱和的 Fable 5.2 和 Astra 6.2 的结果;primitivesuave 说在二战工业设计的 3D 建模上,它明显优于 Claude Opus 5.5,且更省额度。也有人指出生成的场景仍有人眼一看就能发现的错误,并且在某些地方明显变慢。这些都是主观报告,尚无可复现的数据。

<details><summary>参考链接</summary>
<ul>
<li>Introducing GPT‑6.3 Astra - OpenAI</li>
<li>GPT-6.3 Astra - ChatGPT Learn</li>
<li>OpenAI on X: &quot;With Persistent mode, GPT-6.3 Astra can spend more time ...</li>
<li><a href="https://simonwillison.net/2026/Dec/13/astra-is-a-beast/">GPT-6.3 Astra is a beast at video creation and 3 D modeling</a></li>

</ul>
</details>

**标签**: `#GPT-6.3 Astra`, `#generative video`, `#3D modeling`, `#LLM comparison`, `#AI coding agents`

---

<a id="item-tech-news-2"></a>
### [OpenAI 演示 Skydive:语音驱动的免手操作电脑](https://openai.com/index/meet-skydive/) ⭐️ 7.0/10

OpenAI 发布了名为 Skydive 的页面,目前原文内容无法获取。根据评论摘录,它似乎是一款可免手操作电脑的语音驱动工具。有评论引用的文字称,Skydive 会持续传输整个桌面的实时视频,让模型在操作执行期间也能看到屏幕,用户的语音则以音频 token 流直接送入模型,并称图像、视频和音频不会被存储或保留。这些说法均来自评论转引,未经原文核实,其具体功能、可用范围和发布状态尚不明确。

hackernews · amima · 12月14日 19:02 · [社区讨论](https://news.ycombinator.com/item?id=50895017)

**「背景：从截图式电脑操作到实时视频流」** 此前 ChatGPT 的“电脑操作”（computer use）功能需要反复获取屏幕画面，再逐步执行动作。据 OpenAI 页面摘录，Skydive 改为向模型持续发送整个桌面的实时视频流，让模型在动作执行过程中也能看到屏幕，同时把用户语音作为音频 token 流直接输入模型。据媒体转述，OpenAI 称其速度比现有电脑操作快 10 倍以上，该数据属于厂商自述，尚无独立测评佐证。

**「影响」** 若评论转引的描述属实,Skydive 会持续上传整个桌面画面和语音,用户在使用前需要评估屏幕上的敏感信息\(如密码、支付信息\)是否会被传输。官方关于数据不留存的说法,需要对照 OpenAI 原文和隐私条款确认。

**「社区讨论」** 多位评论者质疑语音能否取代键盘和鼠标:一位认为自己用键盘比用语音更精确,另一位认为演示缺少创作过程中的犹豫与试探,而键鼠的物理触感有助于进入心流。还有评论者表示,对着 AI 说话会产生表现焦虑,并使思考变得过于语言化;另一位则明确拒绝把密码和信用卡信息通过实时视频流发给 OpenAI。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.androidauthority.com/openai-skydive-computer-use-3746433/">ChatGPT Skydive can control your Mac while you’re still talking</a></li>
<li><a href="https://www.nacionale.com/en/articles/what-is-openai-skydive-chatgpt-control-mac-by-voice-who-can-use-it">Skydive : ChatGPT now drives your Mac by voice | Nacionale News</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#voice interface`, `#AI agents`, `#human-computer interaction`, `#computer use`

---

<a id="item-tech-news-3"></a>
### [Oxide RFD 0801:LLM 时代的技术评审与代码注释准则](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 7.0/10

Oxide 公开了 RFD 0801《Technical Review at Oxide》,阐述公司在 LLM 辅助编码时代如何开展技术评审。目前只能依据 Hacker News 评论中的摘录,其中第 4.2 节主张不要用 LLM 撰写代码注释,理由是撰写文字本身就是对自己思路的第一道自我评审,而 LLM 生成的文字带有明显、令人反感的痕迹,也会增加他人评审的难度。由于没有获得原文全文,该 RFD 的其他具体规定无法确认。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**「背景：LLM 时代的代码审查之争」** 随着 LLM 辅助编程普及,“代码审查该由谁来做、做到什么程度”成了工程团队的实际分歧。Oxide 的 CTO bcantrill 在评论中说,这份 RFD 源于公司内部善意的意见分歧,也针对网上流行的“从没看过代码”式开发风气。RFD 摘录中的立场是“代码很重要”,并认为用 LLM 写代码注释会让作者失去最基本的一次自我审查。与之相对,评论里有公司已采用 AI 审查,例如 Greptile 评分满分时免人工复核,或由 Claude 评估 PR 风险后决定是否需要人工审查。

**「影响」** 对采用 LLM 编码的团队来说,这份 RFD 提供了一个可以参照的评审原则:即使代码由 LLM 辅助生成,注释和叙述性文字仍应由作者亲自撰写,以保留自我评审环节。不过现有证据只覆盖这一条,团队在照搬前应先阅读完整文档,再判断其余要求是否适用。

**「社区讨论」** 评论者 NobodyNada 认同第 4.2 节关于注释与自我评审的论述。另一些评论者分享了各自公司的做法:Manuel\_D 称其公司让 Greptile 评审 PR,评分 5/5 时无需人工评审,但关键模块仍须由代码所有者人工评审;f3408fh 则称其团队让 Claude 评估每个 PR 的风险,以此决定是否需要额外的人工评审。Oxide CTO bcantrill 表示,这份 RFD 源于公司内部的善意分歧,也源于他对“从未看过代码”这类风气的担忧。

<details><summary>参考链接</summary>
<ul>
<li>RFD 801 Technical Review at Oxide | Oxide</li>
<li>RFD 801 Technical Review at Oxide | Vuink.com</li>

</ul>
</details>

**标签**: `#code-review`, `#LLM-assisted-coding`, `#engineering-culture`, `#Oxide`, `#software-process`

---

<a id="item-tech-news-4"></a>
### [调查称美国公司 Kryptos Logic 为 Predator 间谍软件提供漏洞利用代码](https://www.lighthousereports.com/investigation/hidden-exploits/) ⭐️ 7.0/10

Lighthouse Reports 的一项调查称，美国网络安全公司 Kryptos Logic 向 Intellexa 提供了代码，用于驱动 Predator 间谍软件。由于未能获取报道正文，具体的漏洞编号、时间线、交易金额和证据细节无法核实；目前只能确认这是该调查的核心指控。评论中有用户提到，Amnesty International 发布了一份技术报告，分析了 Kryptos Logic 向 Intellexa 提供的多种漏洞利用，但该报告的内容尚未核对。

hackernews · bhrlady · 12月14日 17:30 · [社区讨论](https://news.ycombinator.com/item?id=50893491)

**「背景」** Predator 是 Intellexa 开发的商业间谍软件,通常依靠零日漏洞利用代码入侵手机。零日漏洞利用代码指针对尚无补丁的漏洞所写的攻击代码,价格高昂,所以谁在供应这类代码一直是外界关注的焦点。Amnesty International 安全实验室发布的技术报告称,Kryptos Logic 至少在 2021 至 2024 年间一直是 Intellexa 的重要供应商;这属于调查方的说法,本文未能核实其细节。

**「影响」** 如果这些指控属实，美国安全厂商与商业间谍软件供应链之间的关系将受到更严格的审视，涉及出口管制合规、供应商责任和客户尽职调查。目前可用材料不足以判断是否会引发监管或法律行动，也无法确认该公司是否对此作出回应。

**「社区讨论」** 评论者 simonreiff 询问美国对出售零日漏洞利用有哪些法律限制、执法力度如何，但评论中没有给出明确答案。joe\_the\_user 认为，软件厂商无需承担责任，加之情报机构希望零日漏洞长期存在，这种共同利益造成了当前局面；这是个人观点，并非已证实的事实。另有评论者提到 Amnesty 的技术报告，并询问 Marcus Hutchins 是否曾在 Kryptos 工作到 2024 年，后者在已提供的材料中无法证实。

<details><summary>参考链接</summary>
<ul>
<li>The Spyware Supply Chain: behind Intellexa&#x27;s zero-day arsenal - Amnesty International Security Lab</li>
<li>Hidden Exploits - Lighthouse Reports</li>

</ul>
</details>

**标签**: `#spyware`, `#zero-day-exploits`, `#Predator`, `#cybersecurity-industry`, `#investigative-journalism`

---

<a id="item-tech-news-5"></a>
### [MIT 页面验证 Claude 参与的 Lean 证明,但源内容缺失](https://math.mit.edu/~drew/alpoge-anon-claude/index.html) ⭐️ 7.0/10

一个托管在 MIT 的页面题为“Alpöge–Anonymous–Claude Lean 证明的验证”,涉及一个名为 AbcInequalityRationals 的 Lean 命题,即有理数上的 ABC 型不等式,证明据称有 Claude 参与。页面正文没有提供,因此证明的具体内容、验证方法和结论都无法从现有材料确认。评论者称证明规模约 1400 万行 Lean 代码,且被系统性地混淆:定理名和变量名都被替换成 w072955、v121985 之类的编号标识符。这些说法只来自评论,没有得到页面或独立来源的证实。

hackernews · slopinthebag · 12月15日 00:05 · [社区讨论](https://news.ycombinator.com/item?id=50899093)

**「背景」** Lean 是一种证明助手,证明是否成立由其内核机械检查,所以这类验证页面核对的是已发布的命题是否真有对应的形式化定理。检索到的摘要显示,MIT 页面把已发布命题 AbcInequalityRationals 对应到项目中的 AbcInequalityRationals.Statement,结果为“pass”。另有二手报道称,41 条已发布命题均有对应定理,Andrew Sutherland 的报告记录了独立检查,Lean 文件则是被有意混淆过的。这些说法仅来自搜索摘要,页面正文未提供,因此验证方法与证明规模还无法单独确认。

**「影响」** 证明经过混淆且体量巨大,外部读者难以靠人工阅读判断其内容,只能依赖 Lean 内核的机器检查,并核对最终命题 AbcInequalityRationals.Statement 是否准确对应数学上的陈述。在页面披露验证流程、命题定义和构建方式之前,这个结果更适合当作待核实的线索,不宜当作已确立的数学结论。

**「社区讨论」** 有评论者追问这 1400 万行是真正复杂的逻辑,还是混入了大量数据表之类的内容,这个问题在现有讨论中没有得到解答。另一位评论者给出了混淆后的定理片段,称这种混淆是系统性的,不只是改了定理名;这些只是评论者的观察,没有得到证实。

<details><summary>参考链接</summary>
<ul>
<li>Verification of the Alpöge–Anonymous–Claude Lean proofs</li>
<li>Verification of the Alpöge–Anonymous–Claude Lean Proofs — wpnews</li>
<li>Anthropic releases intentionally obfuscated Lean proofs | Tech Bytes</li>

</ul>
</details>

**标签**: `#Lean`, `#formal verification`, `#AI for mathematics`, `#Claude`, `#theorem proving`

---

<a id="item-tech-news-6"></a>
### [谷歌向四国个人账号用户免费推出 Gemini Agent](https://gemini.google/overview/agent/) ⭐️ 6.5/10

据评论中引用的官方常见问题页面，谷歌正在向美国、加拿大、澳大利亚和韩国年满 18 岁、使用个人 Google 账号的用户免费推出新的 Gemini Agent，覆盖手机、网页和桌面端。本次未提供可用的原文内容，页面主要是营销性质的概览，因此其具体能力、技术细节和推出时间表均无法从现有材料中核实。评论还提到，不在上述地区的用户访问该链接只会看到通用的 Gemini 介绍页。

hackernews · asdfologist · 12月14日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50893169)

**「背景」** Gemini 智能体是 Gemini 应用中新增的“Agent”标签页，把跨 Google 应用和网页的待办与时效性更新整合进同一段持续对话。据外部报道，Google 于 12 月 14 日开始分阶段推送，面向美国、加拿大、澳大利亚和韩国的成年个人账号用户，免费使用。这些信息来自媒体转述 Google 公告，原页面本身几乎没有技术细节。

**「影响」** 目前只有上述四国的个人账号用户可以使用，Workspace 企业用户和其他地区用户暂时无法使用。评论者指出，页面未提及第三方集成或 MCP 支持，因此依赖这些能力的开发者和团队暂时无法确认其是否适用。

**「社区讨论」** 一位用户称这款 Agent 会主动发来与自己相关的消息，例如提醒附近新开了其曾抱怨买不到的某类食材店，并认为它是面向大众的轻量版自托管 Agent，但这只是个人经历。另一些评论者则质疑其先面向个人账号而非 Workspace、未提及第三方集成或 MCP，并抱怨地区限制和 Gemini 订阅体系令人困惑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/google-begins-free-gemini-agent-rollout-in-four-countries/">Google Begins Free Gemini Agent Rollout in Four Countries</a></li>
<li><a href="https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/">The free Gemini Agent begins rolling out in Gemini app ...</a></li>
<li><a href="https://www.nacionale.com/en/articles/what-is-google-gemini-agent-how-to-get-it-free-agent-tab">Gemini agent: free in US, Canada, Australia, South Korea</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#AI agents`, `#Google`, `#consumer AI`, `#product launch`

---

<a id="item-tech-news-7"></a>
### [keytremor 项目称可用 MacBook 内置运动传感器推测键盘输入](https://github.com/ds-kimi/keytremor) ⭐️ 6.5/10

GitHub 项目 keytremor 声称,可以利用 MacBook 内置的运动传感器读取用户的键盘敲击,并推断所输入的内容。现有材料只有项目标题、仓库链接和 Hacker News 评论,没有源内容,因此准确率、威胁模型、受影响的机型、所需权限,以及苹果是否已作出应对,都无从确认。目前只能把它看作一个有待验证的侧信道研究演示,而不是已被证实的严重漏洞。

hackernews · daRealDodo · 12月14日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=50896804)

**「背景」** 搜索结果显示，Apple Silicon 版 MacBook 内置加速度计和陀螺仪，任何应用都可以读取，且无需权限弹窗；keytremor 项目据称是用这些振动数据训练一个小型神经网络来还原键入内容。这类传感器最初用于保护机械硬盘，如今用于便携设备的“动态提示”辅助功能（来自 HN 评论，未经独立核实）。通过侧信道推断按键并非新思路，声学键盘记录就是已知先例，评论中提到的 acoustic-keylogger 项目即是例子。不过，项目的准确率、测试机型和威胁模型，目前所给材料中均无说明。

**「影响」** 评论者指出,这类传感器数据似乎无需权限提示即可读取,因此可能被用于击键推断、粗略定位和设备指纹识别。不过由于缺乏攻击条件和准确率数据,目前还不能据此判断实际风险。在有进一步评估之前,用户无需据此采取具体行动,但值得留意相关传感器的权限设计。

**「社区讨论」** Cthulhu\_ 疑惑为何访问这些传感器不需要用户授权,认为它们可能被用于键盘记录、定位和指纹识别,但也承认能做到这些的途径本来就很多。teravor 则认为,麦克风的效果要好得多,并提到声学键盘记录这一早已存在的方法,因此运动传感器方案的新意有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/ds-kimi/keytremor">GitHub - ds - kimi / keytremor : Your MacBook can feel what you type...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50896804">MacBooks can feel what you type: read keystrokes ... | Hacker News</a></li>

</ul>
</details>

**标签**: `#side-channel-attack`, `#macbook-sensors`, `#keylogging`, `#hardware-security`, `#privacy`

---

<a id="item-tech-news-8"></a>
### [PeachSim：用重新实现的框架在桌面和浏览器中模拟 iOS 与 Android 应用](https://peachsim.com/why) ⭐️ 6.5/10

PeachSim 声称可以从源码编译未修改的 iOS 和 Android 应用，并针对自行重新实现的平台框架层进行构建，再通过 C++ 渲染引擎绘制界面。该引擎可在 macOS、Linux 和 iOS 上原生运行，也可通过 WebAssembly 和 WebGPU 在浏览器中运行。其目标是为测试和智能体（agent）提供比传统模拟器更轻量的方案。目前只有项目介绍页和少量评论，没有可供核实的源码内容；页面中的性能数据（如点击测试 11 秒对 1.53 秒、快 7 倍）属于厂商宣称，兼容性覆盖范围和还原度也未得到验证。

hackernews · nwienert · 12月14日 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50894740)

**「背景：模拟器与重新实现框架的区别」** 官方 Android 模拟器要虚拟整套系统,iOS Simulator 则依赖装有 Xcode 的 macOS,因此在 CI 或代理\(agent\)自动化测试中成本较高。Peach 的思路不同:据其网站和 TLDR 转述的白皮书,它从源码编译应用,并链接自行\(clean-room\)重新实现的平台框架,不模拟手机硬件。TLDR 称其 iOS 支持与原生界面较为接近,Android 支持成熟度较低,基于 View 的应用尚不能运行;这些说法均来自厂商,尚无独立验证。

**「潜在影响」** 如果它确实能提供足够接近真实的行为，持续集成（CI）和智能体驱动的测试就可能不再依赖 Android 模拟器的虚拟机开销，也不必为运行 iOS 模拟器而租用 Mac 算力。不过，由于框架层是重新实现的，其行为可能与真实系统存在差异，因此在把它用于测试结论之前，团队需要先用自己的应用验证其还原度。

**「社区讨论」** 有评论者表示，自己需要一种让智能体无需虚拟机或 Mac 算力就能测试成果的方式，因此对该项目很感兴趣；也有人指出，首页演示卡顿、帧率低并出现疑似由性能引起的错误，还有人认为这种规模的项目维护起来令人担忧。另一位评论者质疑“快 7 倍”的说法，称自己使用 agent-device 时单次点击并不需要 11 秒；还有人建议增加以 Android 作为 iOS 应用宿主的支持，以便移植 SwiftUI/UIKit 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://peachsim.com/">iOS, React Native, and Android simulators in the browser | Peach</a></li>
<li><a href="https://tldr.tech/story/192c5ee0-731f-41e8-a41c-7fba35623635">Simulating iOS and Android | White paper | Peach | TLDR</a></li>

</ul>
</details>

**标签**: `#mobile-simulation`, `#ios-android`, `#webassembly-webgpu`, `#app-testing`, `#cross-platform`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国 11 月经济数据不及预期，投资降幅为 2020 年 4 月以来最大](https://www.cnbc.com/2026/12/15/china-economy-retail-sales-november.html) ⭐️ 7.0/10

中国 11 月主要经济数据不及预期：前 11 个月固定资产投资同比下降 8.9%，为 2020 年 4 月以来最大降幅，LSEG 调查中经济学家预期为下降 8.3%。11 月社会消费品零售额增长 0.5%（预期 0.7%），工业增加值增长 4.6%（预期 5%）。

rss · CNBC Finance · 12月15日 03:30

**「背景」** 房地产低迷持续拖累中国经济，前 11 个月房地产投资同比下降 22.1%，降幅大于 10 月的 21.6%；出口和新兴技术仍是主要支撑，城镇调查失业率为 5.1%，与上月持平。

**「影响」** 经济学家张志伟预计，出口强劲让政府有耐心，近期政策基调大体不变；但如果外部需求走弱拖累出口，这一判断可能改变（属预测）。

**标签**: `#China economy`, `#fixed-asset investment`, `#retail sales`, `#property slump`, `#macro policy`

---

<a id="item-finance-news-2"></a>
### [24 个州起诉 CFTC,要求撤销预测市场新规](https://www.cnbc.com/2026/12/14/24-states-challenge-cftcs-prediction-market-rule.html) ⭐️ 7.0/10

24 个州组成的两党联盟于周一起诉美国商品期货交易委员会\(CFTC\),要求法院撤销其本月初定稿的预测市场规则。各州称,该规则让 CFTC 越权监管体育赌博,损害州政府的监管权;CFTC 尚未回应置评请求。

rss · CNBC Finance · 12月15日 00:06

**「背景」** 预测市场平台提供体育等“事件合约”（对某一事件是否发生下注），平台和美国商品期货交易委员会（CFTC）称其属于联邦监管的衍生品，多个州则认为这实质上是体育博彩、应受州赌博法管辖；CFTC 于 2026 年 6 月提出新规，并在本月定稿，此前已有下级法院在类似争议中作出相反裁决。

**「影响」** 该规则把体育事件合约认定为互换\(一种金融衍生品\),如果被撤销或受限,Kalshi 等平台提供这类合约将更多受州赌博法约束;同日马萨诸塞州最高法院维持的禁令,也很可能禁止 Kalshi 在该州提供体育合约。

<details><summary>参考链接</summary>
<ul>
<li>Prediction Markets at a Crossroads: The Continued Jurisdictional Battle Over Event Contracts | Insights | Holland &amp; Knight</li>
<li>Federal Appeals Court: CFTC Jurisdiction Over Sports Event Contracts Likely Exclusive | Insights | Holland &amp; Knight</li>
<li>CFTC Issues Proposed Rule Regarding Prediction Markets | Congress.gov | Library of Congress</li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC regulation`, `#state lawsuit`, `#sports event contracts`, `#Kalshi`

---