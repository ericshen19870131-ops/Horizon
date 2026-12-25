---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 37 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Calif 披露由 TLS 漏洞触发的 AirDrop 零点击攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 被曝自 2025 年 12 月起含后门](#item-tech-news-2) ⭐️ 8.0/10
3. [黄仁勋称英伟达将成为前沿 AI 模型公司，并考虑出租芯片](#item-tech-news-3) ⭐️ 7.0/10
4. [荷兰法院 reportedly 责令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-4) ⭐️ 7.0/10
5. [Fermion Research 称 Neutrino-2 可将 26B 推理模型压缩至 4.8 GB](#item-tech-news-5) ⭐️ 6.5/10
6. [Jeff Geerling 在 Arm 工作站上运行 macOS,并配 AMD RDNA3 的 Metal 驱动](#item-tech-news-6) ⭐️ 6.5/10
7. [OpenAI 为 ChatGPT 和 Codex 上线文字生成声音功能](#item-tech-news-7) ⭐️ 6.5/10
8. [腾讯混元开源 Hy4.1 flash：220B MoE，主打办公与电脑操作](#item-tech-news-8) ⭐️ 6.5/10
9. [微软计划把原生 NVMe 驱动带到 Windows 11，服务器测试读取提升约 34%](#item-tech-news-9) ⭐️ 6.5/10
10. [Fireworks AI：DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra，成本约 1/44](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Calif 披露由 TLS 漏洞触发的 AirDrop 零点击攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全团队 Calif 发布研究,称可从 AirDrop 身份处理中的一个 TLS 漏洞出发,结合伪造身份和 PDF 查看器漏洞,构造出针对 iOS 的完整零点击攻击链。文章正文未能获取,补丁状态、受影响的 iOS 版本、Apple 的回应以及技术细节均无法核实,以下内容主要来自标题、分析摘要和评论转述。评论引用的原文称,开启锁定模式后手机不会自动接收文件,而是先询问用户,但伪造的身份依然有效,请求可能看起来来自用户自己的设备或联系人。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景:AirDrop 身份校验与攻击链」** AirDrop 是否接收文件取决于对发送方身份的判断,因此身份被伪造就会成为攻击入口。据 Calif 研究页面的摘要,这条攻击链共五步,从 AirDrop 冒充一直到内核代码执行;其中 TLS 漏洞让攻击者的笔记本冒充手机主人,AirDrop 因而接受并打开 PDF。目前提供的材料没有正文,补丁状态和 Apple 的回应无法确认。

**「影响」** 按评论转述的原文,即使开启锁定模式,伪造身份仍可让传入请求显得可信,用户可能因此误点接受。在缺少补丁信息的情况下,较稳妥的做法是不接受来源不明的 AirDrop 请求,即使请求看似来自自己的设备或联系人,也应保持警惕,并关注 Apple 的安全更新。

**「社区讨论」** 评论者 cromka 质疑,PDF 查看器类漏洞为何如此频繁出现,并问为何不将该组件放入沙箱;neverrroot 则指出这类 PDF 漏洞并非 iOS 独有,但认为 AirDrop 与 PDF 两个漏洞的组合危害极大。另一位评论者 neuralkoi 根据原文理解,认为研究者仍持有包括沙箱逃逸在内的三个严重 iOS 漏洞利用,并质疑这些漏洞是否已报告给 Apple,这属于评论者的解读,未经原文证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#AirDrop`, `#0-click exploit`, `#TLS vulnerability`, `#vulnerability research`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 被曝自 2025 年 12 月起含后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表披露,上游 anacron 自 2025 年 12 月起被植入后门。由于未提供原帖正文,以下细节均来自 Hacker News 评论者,尚未经主要公告核实。据评论,受影响版本为 2.3-46 至 2.3-53,已进入 Debian testing/sid、Ubuntu 26.10 和 Kali;Debian stable\(trixie 仅有 2.3-43\)不受影响。有评论称,后门载荷从 /tmp 读取,因此攻击者至少需要具备写文件的能力,看起来更像本地提权而非远程入口。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是类似 cron 的任务调度程序,用于在休眠或不常开机的桌面、笔记本上补跑错过的定时任务,评论者称 Ubuntu 26.10 桌面等环境默认会安装它。oss-security 帖子的检索摘要称,这次是在审计 Debian 软件包时发现的:2.3-46 至 2.3-53 版本含有后门,可让攻击者以 root 身份运行哈希值与特定 sha256 相符的 4KB payload。评论者据此推测,攻击者需要先能向 /tmp 写入文件,所以这更像本地提权,而不是远程入侵,不过帖子正文未提供,这一点尚未得到原始公告的完整确认。

**「影响」** 使用 Debian testing/sid、Ubuntu 26.10 或 Kali 的用户应检查是否安装了 anacron 2.3-46 至 2.3-53。有评论者称,Ubuntu 26.10 桌面版默认安装 anacron,27.04 每日构建版和 Debian testing 的 live 镜像也是如此。检测方面,有评论者提醒,若后门已运行,按 4096 字节查找 /tmp 文件会漏掉载荷,因为 anacron 会添加邮件头,使文件变为约 4300 字节;该评论者建议改用 grep 搜索特定 Message-ID 的 /tmp/anacron-\* 文件。此方法仅为社区建议,未经官方确认,且文件可能已被删除。

**「社区讨论」** 评论者对攻击目标和意图感到困惑:mzajc 指出 anacron 主要面向桌面和笔记本,而载荷读取自 /tmp 意味着攻击者必须先能写文件;aphysically 也疑惑为何费尽心思做社会工程,却只实现本地提权。eikenberry 则质疑为何会合并一个对老旧稳定软件包毫无明显价值的大改动,担心审查流于形式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#anacron`, `#backdoor`, `#linux-distributions`, `#open-source-security`

---

<a id="item-tech-news-3"></a>
### [黄仁勋称英伟达将成为前沿 AI 模型公司，并考虑出租芯片](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

据二手来源 vectorwire.ai 报道，黄仁勋表示英伟达将成为一家前沿 AI 模型公司。在最终用途存在疑问的场景中，英伟达可能不再出售芯片，而是“出租”产品，并在整个供应链中保留技术所有权。目前没有原始访谈或正文可供核对，报道也没有给出模型细节、发布时间或租赁条款，这些说法应视为未经证实的转述。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** Nvidia 长期以向 OpenAI、Anthropic 等模型公司出售 GPU 为主业，同时在机器人、生物等“物理 AI”领域自研模型。这次报道称黄仁勋表示，Nvidia 要在语言模型上也成为前沿模型公司，并在“终端用途存疑”的地区保留芯片所有权、改为出租。有搜索结果提到，Nvidia 此前曾提出向海外客户出租芯片以遏制走私，但这些信息来自二手来源，尚未得到原始来源或官方表态的证实。

**「潜在影响」** 如果这些说法属实，英伟达将与 OpenAI、Anthropic 等大客户在模型层直接竞争。芯片采购方也可能面临从购买转向租赁的合同安排，这会影响部署控制权、成本结构和合规要求。由于缺乏具体条款，目前还无法判断哪些客户或哪些地区会受到影响，相关企业应等待英伟达官方说明后再调整采购计划。

**「社区讨论」** Hacker News 上有评论者认为，“租赁”模式是借芯片追踪和监管需求转向硬件即服务，并为英伟达开辟新的增长点；也有人担心英伟达与现有客户竞争，不过另一些人认为客户可能自研 GPU 或 ASIC，英伟达是被迫应对。还有评论指出，英伟达最大的障碍是招聘训练前沿模型的稀缺人才，而在机器人领域，工厂出于延迟、安全和连续性考虑，更倾向于把推理硬件部署在本地，而不是依赖云端。这些都是评论者的个人看法，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://aiaiai.fyi/story/nvidia-rent-chips-foreign-customers-smuggling-1u5g1">Nvidia proposes renting chips to foreign customers to curb smuggling...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#frontier AI models`, `#AI industry strategy`, `#hardware-as-a-service`, `#AI chips`

---

<a id="item-tech-news-4"></a>
### [荷兰法院 reportedly 责令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

据路透社标题及社区转引,荷兰一家法院已责令 Meta 停止在荷兰销售其智能眼镜。社区评论引述的判决理由是:外观普通的眼镜可能就是 Meta 眼镜,旁人只能自行判断对方是否在拍摄,例如查看有无 LED 指示灯。提供的原文内容被截断,判决的具体法律依据、禁令期限、适用范围以及 Meta 是否上诉均无法确认。评论还提到,眼镜品牌厂商 Luxottica 也被起诉,但该说法尚未得到原文佐证。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 的智能眼镜外观与普通眼镜相近，却内置摄像头，争议焦点在于旁人难以判断自己是否正在被拍摄。CNBC 和美联社报道称，荷兰法院在周四裁定 Meta 须立即停止在荷兰销售这类眼镜，理由是隐私风险。Hacker News 评论区引述的判决理由称，旁人得自行分辨对方戴的是普通眼镜还是 Meta 眼镜，并查看有没有 LED 提示灯；这段引文和具体法律依据尚未经原始判决文本核实。

**「社区讨论」** 有评论者质疑,手机、胸前口袋里的相机和商店监控同样可能拍摄,为何只限制眼镜。另有评论者认为,在公共场所用隐蔽设备偷拍陌生人本就违反荷兰刑法,未经同意发布还会承担民事责任,因此问题在于现有法律的执行。这些都是评论者的个人观点,不代表判决的实际内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/netherlands-meta-glasses-ban-18dbbeb3bfd5f4401945d70ae9c43b5f">Dutch court bans sales of Meta glasses | AP News</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in ...</a></li>

</ul>
</details>

**标签**: `#Meta smart glasses`, `#privacy regulation`, `#wearables`, `#Netherlands court ruling`, `#surveillance`

---

<a id="item-tech-news-5"></a>
### [Fermion Research 称 Neutrino-2 可将 26B 推理模型压缩至 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/) ⭐️ 6.5/10

Fermion Research 发布了 Neutrino-2,宣称能把一个 26B 参数的“前沿级”推理模型压缩到 4.8 GB,约合每个权重 1.5 比特,面向本地和边缘推理。本次仅获得标题、链接和部分评论,没有文章正文、基准测试或公开发布细节,因此“前沿级”的说法尚未得到验证。评论者称其提供兼容 OpenAI 的 /v1/chat/completions 接口,在一块租用的 RTX 3090 上最多支持 8 个并发请求,实测总吞吐约 201.7 tok/s;由于模型限制,多请求并发时无法运行 MTP\(多 token 预测\)头。

hackernews · thrtythreeforty · 12月24日 06:01 · [社区讨论](https://news.ycombinator.com/item?id=51033885)

**「背景」** 大模型的权重通常以 16 位精度存储,26B 参数的模型体积约 50 GB,远超普通消费级设备的显存或内存,因此本地推理常靠量化压缩权重。按 4.8 GB 与 26.4B 参数粗算,平均每个权重约 1.5 比特,属于很激进的压缩。Fermion Research 官网称,Neutrino-2 把一个 26.4B 的循环\(looped\)推理模型压缩约 11 倍,保留官方版本 98.8% 的准确率;这是厂商自述的数字,尚无独立复现。

**「影响」** 如果这些数字属实,拥有 3090 这类消费级显卡的开发者可以在本地部署 26B 级推理模型,并通过兼容 OpenAI 的接口接入现有 agent 工具。但评论指出其推理引擎似乎是闭源的,且目前没有可复现的基准,因此在引擎公开、质量得到独立评测之前,应把它当作待验证的演示,而不是 llama.cpp 的现成替代品。

**「社区讨论」** 评论者对速度表示认可,但对质量和开放程度存疑:sbinnee 认为其引擎闭源,并怀疑模型不会比 Gemma 强多少,因此仍会使用 llama.cpp;1dom 则对它与 2 比特以下量化模型的对比持怀疑态度。另有用户用 opencode 测试时发现 3090 上的速度不错,但模型会反复检查代码、重复思考,不过他也承认可能是自己的用法有问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fermionresearch.com/research/neutrino-2/">Neutrino-2: Frontier 26B Reasoning in 4.8 GB · Fermion Research</a></li>
<li><a href="https://www.fermionresearch.com/">Fermion Research · Efficient on-device and server AI models</a></li>

</ul>
</details>

**标签**: `#local-llm`, `#model-compression`, `#quantization`, `#edge-inference`, `#proprietary-inference-engine`

---

<a id="item-tech-news-6"></a>
### [Jeff Geerling 在 Arm 工作站上运行 macOS,并配 AMD RDNA3 的 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 6.5/10

据标题和链接,Jeff Geerling 在一台 Arm 架构的 System76 Thelio Astra 工作站上运行了 macOS,并为 AMD RDNA3 显卡做出了 Metal 驱动,让这台非苹果硬件具备 GPU 加速能力。由于未提供文章正文,驱动的完成度、性能、稳定性、所用系统版本以及是否公开发布,均无法核实。目前只能确认这是一个爱好者性质的实验成果,不能视为已有成熟、可用的方案。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非苹果硬件上运行 macOS。苹果转向自研 Arm 芯片并停止支持 Intel 后,社区中有人\(如评论者 orthogonal\_cube\)原本认为这类玩法会就此终结。这个项目的硬件是 System76 的 Arm 工作站 Thelio Astra,AppleInsider 的报道称,最终做出的 Metal 驱动可用于 AMD Polaris、RDNA2 和 RDNA3 独立显卡。评论者 steelbrain 提到,Metal 没有面向 GPU 驱动开发者的公开规范,这是此类驱动的难点之一,但该说法未经原文证实。

**「影响」** 社区评论提到了具体的后续工作:steelbrain 建议用他在 metal2vulkan 项目中的 Metal 一致性测试套件来检验该驱动。这类测试有助于发现驱动与 Metal 规范的偏差,但目前没有证据表明项目已面向普通用户开放,也没有证据表明它已能用于日常工作。

**「社区讨论」** 评论者中,steelbrain 指出 Metal 复杂且没有面向 GPU 驱动作者的公开规范,因此建议用一致性测试验证驱动。orthogonal\_cube 原以为 M1 和 Intel 支持终止会让 Hackintosh 就此终结,对这种做法仍能延续表示欣慰,但认为成本可能比以前更高;georgeburdell 则认为多数人想要的恰恰相反,即苹果硬件搭配别的操作系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm`, `#metal-gpu-driver`, `#amd-rdna3`, `#macos`

---

<a id="item-tech-news-7"></a>
### [OpenAI 为 ChatGPT 和 Codex 上线文字生成声音功能](https://deploymentsafety.openai.com/sound) ⭐️ 6.5/10

OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，用户可按文字描述生成音效、环境声、器乐和语音，Go 及以上付费方案可用。功能由一个新训练的模型驱动，但不支持编辑已有录音。安全方面，系统在生成前后各设一道审查，并为输出音频嵌入谷歌 DeepMind 的 SynthID 水印；OpenAI 称自残和性内容类别的综合拦截率最低分别为 96.3% 和 96.6%，这是厂商自报数据，来源内容未提供独立验证。

telegram · zaihuapd · 12月24日 04:16

**「背景：内容溯源与 SynthID」** SynthID 是谷歌 DeepMind 的水印技术，用于给 AI 生成内容打上标记，以便日后识别其来源。OpenAI 在 2026 年 5 月 19 日的文章中介绍过其内容溯源工作，涉及 Content Credentials、SynthID 和一个验证工具。此次声音生成功能把 SynthID 用到了音频上。

**「影响」** Go 及以上方案的用户和 Codex 的使用者可以直接用文字生成音频素材，不必另外使用专门工具。该功能只能从文字生成，不能修改现有录音，需要处理已有音频的用户仍需其他工具。来源未说明新模型的名称、技术细节或 Codex 中的具体集成方式，实际表现还有待实测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/advancing-content-provenance/">Advancing content provenance for a safer, more ... - OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#audio generation`, `#ChatGPT`, `#SynthID watermarking`, `#AI safety`

---

<a id="item-tech-news-8"></a>
### [腾讯混元开源 Hy4.1 flash：220B MoE，主打办公与电脑操作](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 6.5/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash，重点补强办公、前端开发和电脑操作能力。该模型为混合专家（MoE）架构，总参数 2200 亿，每个 token 激活 120 亿，支持图文输入和 100 万 token 上下文。官方称其 OSWorld 2.1 任务成功率为 74.9%，比 Hy4 flash 高 6.8 个百分点，定价与 Hy4 flash 持平。旗舰 Hy4 也同步更新，官方称其减少了过度思考、更省 token，价格不变。以上数据均来自厂商自述，来源中未提供独立评测、架构与训练细节或许可证信息。

telegram · zaihuapd · 12月24日 07:34

**「背景」** OSWorld 是评测多模态智能体在真实电脑环境中完成网页浏览、文件处理等任务的基准，任务成功率是衡量“电脑操作”能力的常用指标。Hy4.1 flash 是 Hy4 flash 的升级版，两者在 Hugging Face 上都被列为 220B 参数的图文转文本模型。官方 GitHub 说明称，Hy4.1 flash 的电脑操作能力已接入 WorkBuddy，适合网页导航、表单填写、文件整理等日常任务，多应用协同和专业工作流仍在改进。

**「影响」** 对正在评估电脑操作类智能体的开发者而言，Hy4.1 flash 提供了一个可下载的开源选项，且官方称价格与上一代持平。但“迄今最高性价比”和 74.9% 的成绩尚无第三方验证，其开源许可证条款也未在来源中说明。因此在部署或商用前，应先自行复测，并核对 Hugging Face 页面上的许可证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>
<li><a href="https://huggingface.co/tencent/Hy4.1-flash">tencent/Hy4.1-flash · Hugging Face</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>

</ul>
</details>

**标签**: `#Tencent Hunyuan`, `#open-source LLM`, `#mixture-of-experts`, `#computer-use agents`, `#OSWorld benchmark`

---

<a id="item-tech-news-9"></a>
### [微软计划把原生 NVMe 驱动带到 Windows 11，服务器测试读取提升约 34%](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 6.5/10

微软计划把原生 NVMe 驱动引入消费版 Windows 11。该驱动在读写时可跳过 SCSI 命令转换。在配备四块企业级 SSD 的 Windows Server 测试中，4 KB 随机读取从每秒约 1000 万次提升到约 1340 万次，增幅约 34%。微软 8 月称目标是年内进入预览版；Windows Latest 了解到，更多预览版可能在 2027 年 1 月支持，若延迟则为 2 月，这一时间尚未得到官方确认。

telegram · zaihuapd · 12月25日 01:28

**「背景：Windows Server 2025 已先行支持」** NVMe 是为闪存设计的存储协议，但 Windows 此前一直通过 SCSI 风格的 I/O 路径处理 NVMe 请求，需要额外做命令转换。微软已在 Windows Server 2025 中重写了 I/O 路径以原生支持 NVMe，该功能需安装 10 月的累积更新，并通过注册表项手动启用。此次报道的 34% 提升来自这一服务器实现，消费版 Windows 11 能否获得同等收益，目前还没有公开数据。

**「影响」** 这一数据来自服务器环境和企业级 SSD，不能直接等同于普通 Windows 11 PC 的提升。原文也没有给出测试方法，消费级 NVMe 用户应等预览版上线和独立测试结果出来后，再判断实际收益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcommunity.microsoft.com/blog/windowsservernewsandbestpractices/announcing-native-nvme-in-windows-server-2025-ushering-in-a-new-era-of-storage-p/4477353">Announcing Native NVMe in Windows Server 2025: Ushering in a ...</a></li>
<li><a href="https://www.tomshardware.com/desktops/servers/windows-server-2025-gains-native-nvme-support-14-years-after-its-introduction-groundbreaking-i-o-stack-drops-scsi-emulation-limitations-for-massive-throughput-and-cpu-efficiency-gains">Windows Server 2025 gains native NVMe support, 14 years after ...</a></li>

</ul>
</details>

**标签**: `#Windows 11`, `#NVMe`, `#Storage Performance`, `#Microsoft`, `#SSD`

---

<a id="item-tech-news-10"></a>
### [Fireworks AI：DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra，成本约 1/44](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 6.0/10

Fireworks AI 在 12 月 23 日发布的评测中称，DeepSeek V4.1 Flash 在编程基准 DeepSWE 上得分 80%，GPT-6.3 Astra 为 77.8%，两者差距在统计误差之内。单次尝试的推理成本分别为 0.16 美元和 6.98 美元，约相差 44 倍。但在稳定性上 Astra 仍领先：若只统计每次尝试都能解出的任务，Astra 表现更好。文中的成本只含推理费用，不含人工审核。

telegram · zaihuapd · 12月24日 03:00

**「背景」** DeepSWE 由 Datacurve 提出，用来评估编程智能体在原创、长周期软件工程任务上的表现，任务涉及代码库探索和多文件修改。Fireworks 9 月的文章曾称 DeepSeek-V4.1-Flash 在编程准确率上与 GPT-6 Astra 相当，单任务成本约为后者的 1/15。DeepSeek 又在 12 月 15 日发布了更新版 V4.1 Flash-1214，但现有材料没有说明这次评测用的是哪个版本。

**「影响」** 对正在评估编程智能体成本的团队来说，这组数据说明单次尝试的价格可能不是唯一的衡量标准。如果任务需要稳定、可重复地完成，或需要人工审核，实际总成本可能会缩小差距。该结果来自销售开源模型推理服务的厂商，且摘要未给出样本量和测试配置，建议先用自己的任务复测，再决定是否切换模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fireworks.ai/blog/deepseek-v4-1-flash-vs-astra-benchmarks">DeepSeek-V4.1-Flash vs GPT-6 Astra: Coding Benchmarks | Fireworks</a></li>
<li><a href="https://technode.com/2026/12/15/deepseek-v4-1-flash-1214-vs-gpt-6-3-astra-are-ai-models-evolving-along-two-different-paths/">DeepSeek V4.1 Flash-1214 vs. GPT-6.3 Astra: are AI models ...</a></li>
<li><a href="https://deepswe.net/">DeepSWE Benchmark : GPT vs Claude for Agentic Coding</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#coding benchmarks`, `#inference cost`, `#open models`, `#AI agents`

---