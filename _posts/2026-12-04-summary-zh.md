---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 57 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [Chrome 将自 2027 年 3 月 15 日起停止信任 ECDSA P-256 的 CA 密钥](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 宣布「量子飞跃」计划，目标 2027 年全面后量子化](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE，权重暂未公布](#item-tech-news-3) ⭐️ 7.5/10
4. [Tailscale v1.106 为 WireGuard VPN 加入后量子密钥交换](#item-tech-news-4) ⭐️ 7.0/10
5. [Raschka 估算开源权重模型落后闭源前沿多远，HN 争论差距](#item-tech-news-5) ⭐️ 7.0/10
6. [千问开源原生多模态 MoE 模型 Qwen4-35B-A3B，采用 Apache 2.0 协议](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenEuroLLM 发布 Prelude 9B：全套资产以 Apache 2.0 开放](#item-tech-news-7) ⭐️ 7.0/10
8. [SemiAnalysis：Trainium3 在 InferenceX 上性价比据称优于 GB300](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B：小激活模型的显存与解码开销优化](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [美国商品期货交易委员会拟规范预测市场营销与激励计划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Chrome 将自 2027 年 3 月 15 日起停止信任 ECDSA P-256 的 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 安全团队于 12 月 3 日宣布，自 2027 年 3 月 15 日起，Chrome 计划不再信任使用 ECDSA P-256（secp256r1）密钥的证书颁发机构（CA）。据转述，证书链挂在这类 CA 下的网站需要更换证书，否则会看到全屏警告页。同日，Mozilla 表示因美国国家安全局建议尽快迁移到后量子密码，Firefox 将调整密钥共享配置：无法使用混合后量子方案时，优先选择 P-384 而非 P-256。本文未获取 Google 原文，以上细节来自转载消息和评论区引文，具体适用范围与例外条件尚待原文核实。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景：CA 信任与后量子迁移」** 浏览器通过根证书信任库决定信任哪些证书颁发机构（CA）。CA 用自己的密钥签发网站证书，因此一旦停止信任某类 CA 密钥，其下的证书链都会失效。Chrome 称，自己已推进后量子密码（PQC）十多年，现在因形势更紧迫而加快节奏，并计划自 2027 年 3 月 15 日起不再信任 ECDSA P-256 的 CA 密钥。Mozilla 同期表示，美国国家安全局建议“立即迁移”到后量子密码，Firefox 因此加快迁移；据第三方报道，自 2024 年 10 月支持后量子方案以来，Firefox 发起的 TLS 握手已有 52% 受其保护。

**「影响」** 持有由 P-256 CA 签发证书的网站运营者，应在 2027 年 3 月 15 日前确认自己的证书链是否依赖此类 CA，并准备换用其他证书链。CA 需要规划新的根与中间密钥。由于具体范围尚未经原文确认，应以 Google 与 Mozilla 的正式文档为准。

**「社区讨论」** 有评论者引用 Bruce Schneier 的说法，称有可靠消息源称 P-256“被破解”，但这是二手转述，细节不明，不能视为已证实。另一位评论者认为浏览器更新根证书较容易，但物联网、工业设备和车载系统很难跟进；还有人疑惑，既然 NSA 建议 P-384 和 ML-KEM-1024，为何各浏览器仍趋向采用混合方案 X25519MLKEM768，并猜测可能与数据包大小等实际限制有关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://blog.mozilla.org/en/mozilla/post-quantum-transition/">Accelerating Mozilla&#x27;s post-quantum cryptography transition</a></li>
<li><a href="https://quantumzeitgeist.com/post-quantum-security-mozilla-speeds-nsa/">Mozilla speeds up post-quantum security after NSA warning</a></li>

</ul>
</details>

**标签**: `#Chrome`, `#post-quantum cryptography`, `#HTTPS`, `#web PKI`, `#certificate authorities`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 宣布「量子飞跃」计划，目标 2027 年全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 发布博文，宣布名为 Project Quantum Leap 的计划，目标是在 2027 年让其基础设施实现“完全后量子”（fully post-quantum）。这是一项公开承诺的计划，并非已交付的能力。由于未提供博文正文，具体采用的算法、“完全”的覆盖范围以及推进时间表均无法核实。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景：为何要迁移到后量子密码」** 目前互联网广泛使用的 RSA 和椭圆曲线密码，其安全性依赖于大数分解和离散对数难题；一旦出现足够强大的量子计算机，Shor 算法理论上就能破解这类难题。后量子密码学改用另一类被认为能抵御量子算法的数学问题，用来替换这些算法。Cloudflare 的博文称，计划在 2027 年让所有产品及内部基础设施实现完全后量子化，并要求关键供应商使用后量子密码来保护其数据。

**「对迁移评估的影响」** 正文未提供，Cloudflare 将采用哪些算法、“完全后量子”覆盖哪些范围都无法确认，因此运营者不能只凭“后量子”标签判断自家部署是否安全，而应按具体算法逐一核对。Anthropic 的研究针对的是具体方案：其中 HAWK 签名方案被显著削弱，《洛杉矶时报》报道称还有两项标准背后的数学问题被理论上攻破。Cloudflare 自己的博文则称，这些攻击需要尚不存在的量子计算机，现有加密和连接仍然安全，这是厂商的说法，本文未做独立验证。

**「社区讨论」** Hacker News 评论者的质疑集中在两点：一是标准的可信度，有人推荐 Daniel Bernstein 的文章，质疑攻击者能否“购买”对弱化密码学的标准化；二是 AI 密码分析与后量子方案的关系，有人询问后量子算法本就针对量子算法设计，并非针对 AI，为何能抵御 AI。另有评论转述 Cloudflare CEO 的说法，称应假定所有使用 RSA 或椭圆曲线的系统都已不安全，但该说法为二手转述，此处未经核实；也有评论者认为，未使用 Cloudflare 的项目不应因此松懈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/pq-is-still-safe/">Post-quantum cryptography is still safe | Cloudflare Blog</a></li>
<li><a href="https://www.latimes.com/business/story/2026-12-01/anthropics-ai-finds-flaws-in-future-proof-encryption">Anthropic’s AI finds flaws in future-proof encryption</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#Cloudflare`, `#internet-security`, `#cryptography-standards`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [MiniMax-M4 发布：2.74 万亿参数原生多模态 MoE，权重暂未公布](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.5/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4：总参数 2.74 万亿，每 token 激活约 660 亿，上下文窗口 100 万 token。官方称其在长周期编程和智能体任务上居开源模型前列，并称在华为升腾 950DT 上单芯片解码吞吐为 1589 tps、每用户 100 tps。博客还称，在 100 TPS 输出速度下，M4 在 950DT 上的吞吐是 Kimi K3.1 在 NVIDIA GB300 上的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%。这些性能与效率数字均为厂商自述，现有材料中没有独立验证，也没有基准测试数据、架构细节或许可条款；Telegram 来源还提到模型权重尚未公布，与「开放权重」的标题表述存在出入，应以官方仓库的实际发布状态为准。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景：MoE 架构与国产芯片部署」** 混合专家（MoE）模型的总参数量很大，但每个 token 只激活其中一小部分参数，M4 的总参数为 2.74 万亿，每 token 激活约 660 亿，因此推理成本取决于激活参数、显存容量和芯片间互联。文中比较的是 MiniMax 官方公布的服务吞吐曲线：华为升腾 950DT 单芯片在每用户 100 tps 下解码吞吐为 1589 tps，对比对象是运行在英伟达 GB300 或 GB200 上的开源模型。这些数据来自厂商自己的博客和技术报告，目前没有独立复现。另外，Telegram 摘要称权重尚未公布，而 GitHub 页面称其为开放权重模型，两种说法不一致，使用前需核实实际发布状态。

**「对部署与选型的影响」** 对想自托管或迁移到 M4 的团队来说，现阶段还不能按“开放权重”来规划：Telegram 来源称模型权重尚未公布，许可条款在现有材料中也没有给出，需先在 GitHub 仓库确认。升腾 950DT 的吞吐数据只是厂商的说法，而且对比的是 M4 与 Kimi K3.1 两个不同模型，不是同一模型在两种硬件上的测试。外部资料显示 950DT 配 144 GB HBM，GB300 最高 288 GB，与“HBM 容量为 50%”的说法大体吻合，但这只能佐证规格，不能证明吞吐。在有独立测试之前，较稳妥的做法是通过 OpenRouter 等接口，用自己的编程和智能体任务评估 M4，而不是只看官方基准。

**「社区讨论」** 有评论者对国产芯片上的服务成本效率感到惊讶，但这建立在厂商数据之上；另一位用户则提醒，自己的体验是 M2、M3 似乎过度拟合基准测试，实际编程表现不如 Kimi K2.7 和 K3/3.1，建议对 M4 保持谨慎。Simon Willison 通过 OpenRouter 做了非正式测试，认为从低到最高各推理级别的结果都不错，但这只是个人的小规模试用，不能代表系统评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://code.minimax.io/tools/minimax-m4">MiniMax M 4 : 2 . 74 T Multimodal AI Coding Model | MiniMax Code</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#mixture-of-experts`, `#multimodal-llm`, `#huawei-ascend`, `#inference-efficiency`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 为 WireGuard VPN 加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

据标题和社区讨论,Tailscale v1.106 为其基于 WireGuard 的 VPN 加入了后量子密钥交换,目标是防御“先存储、后解密”\(HNDL\)攻击。由于未能获取原文,具体的算法选择、默认启用情况、兼容性要求和性能影响均无法核实,这里只能依据评论中的信息作出概括。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景：先存储、后解密攻击」** “先存储、后解密”\(HNDL\)指攻击者现在就记录加密流量，等将来量子计算机足够强大后再解密。WireGuard 的密钥交换基于经典椭圆曲线，因此抵御这类攻击需要在握手中加入后量子算法。据 Tailscale 博客的检索摘要，v1.106 在 WireGuard 之外增加了 ML-KEM-768 密钥交换，攻击者必须同时攻破两者才能恢复被记录流量的密钥；另有第三方报道称，只有两端都运行 v1.106 或更新版本时才会自动启用。

**「对 Tailscale 用户的影响」** 据 Tailscale 文档，v1.106 的混合密钥交换可保护已被记录的流量免受未来量子攻击，且无需分发或管理额外密钥；它不使用也不允许配置 WireGuard PSK。不过，GitHub 上有一条议题指出，相关指南仍需说明哪些节点对会使用混合交换、何时会退回经典握手，因此管理员不应默认所有连接都已受保护，应先升级节点，并对照官方文档确认具体适用条件。社区评论（gz5）还提醒，这只覆盖隧道内的流量，隧道之外的链路和静态数据仍需另行保护。

**「社区讨论」** tptacek 认为,这一方案并未让 WireGuard 的 Noise 握手所提供的全部安全属性具备抗量子能力,只是获得了抗量子的临时密钥交换;该交换理论上仍可能受中间人攻击,但中间人攻击不在 HNDL 威胁的范围内。gz5 则指出,即使应用或底层网络尚不支持后量子密码,也可以通过 Tailscale 隧道获得针对 HNDL 的保护,不过隧道之外的链路和静态数据仍需另行保护;他还提到 OpenZiti 和 NetBird 可作为完全自托管或开源的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>
<li><a href="https://dzen.ru/a/axHhpPc3ACxN7YB8">В Tailscale 1 . 106 туннели получили постквантовый обмен... | Дзен</a></li>
<li><a href="https://github.com/tailscale/tailscale/issues/22856">Post-quantum guide still describes hybrid WireGuard ... - GitHub</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN security`, `#harvest-now-decrypt-later`

---

<a id="item-tech-news-5"></a>
### [Raschka 估算开源权重模型落后闭源前沿多远，HN 争论差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka 发表文章，估算开源权重大模型与闭源前沿模型之间的差距。由于未提供正文，文章的方法、数据和具体结论无法核实。该帖在 Hacker News 上获得 683 分、545 条评论，讨论集中在基准测试竞赛、蒸馏以及差距究竟有多大。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指公开发布模型权重、可供下载和本地部署的大语言模型,与只能通过 API 或产品访问的闭源前沿模型相对。检索到的页面摘要显示,Raschka 这篇文章比较了 2024 至 2026 年的开放权重与专有模型,并以“天数”衡量开放权重模型追平此前前沿模型得分所需的时间;但原文正文未提供,具体方法和结论无法核实。评论中提到的 GRPO 等内容属于读者观点,尚未得到独立验证。

**「社区讨论」** 评论者之间存在分歧：shermantanktop 和 DCKing 认为基准分数的“竞赛”思维脱离实际用途，且模型会刻意针对基准优化；gpt5 则认为差距约为 6-7 个月，并称西方实验室自 9 月起进步加速，这些说法未经证实。agnosticmantis 指出，闭源实验室也在受益于开源创新，并以 DeepSeek R1 论文中的 GRPO 为例；syntaxing 则称自己使用开源模型成本极低，已半年多没有购买闭源前沿模型。以上均为个人观点或个人经验，而非已验证的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#frontier AI`, `#open source AI`, `#model comparison`

---

<a id="item-tech-news-6"></a>
### [千问开源原生多模态 MoE 模型 Qwen4-35B-A3B，采用 Apache 2.0 协议](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 7.0/10

据 Telegram 转载的千问团队消息，千问团队于 12 月 4 日在魔搭社区和 Hugging Face 开源了 Qwen4-35B-A3B 的权重，开发者可按 Apache 2.0 协议免费下载、部署和商用。该模型为原生多模态混合专家（MoE）架构，支持百万词元上下文，每次推理激活约 30 亿参数；千问团队称其量化版本可在单张显卡上运行。Hacker News 上引用的 Artificial Analysis 页面显示，它在 Intelligence Index v5.0.2 上得 25 分，略低于 Mistral Large 4（26）和 Qwen3.8-Flash-Next（28）。除模型链接和这条转载消息外，没有更多官方技术细节，训练数据、具体架构等仍未得到验证。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** 混合专家（MoE）模型的总参数量很大，但每个词元只激活其中一部分专家，所以 Qwen4-35B-A3B 名称里的“35B”指总参数量，“A3B”指每次推理约激活 30 亿参数，这样能在较低算力下运行大模型。外部报道（尚未由官方模型页在本条目中直接验证）称，该模型文本、图像和视频均可输入，原生上下文为 1M 词元，采用 Apache 2.0 协议，并在发布当天支持 transformers、llama.cpp、vLLM、SGLang 和 MLX，同时提供 BF16、FP8 和 GGUF 权重。

**「影响」** 对本地部署和微调社区而言，这是一个许可宽松、可商用的多模态 MoE 选择。已有用户在 96GB 显存的 RTX 6000 级显卡上测试量化版本，Unsloth 也已提供 GGUF 量化权重，并附有量化分析图表供选择版本。需要处理复杂指令的用户应先用自己的任务实测，因为有评论反映其提示遵循能力不及 Qwen3.8-Flash-Next。

**「社区讨论」** 用户 gmerc 报告，在 RTX 6000 上用 NVFP4 加 DFlash2、4 路并发、1M 上下文可达 438 t/s，FP8 为 359 t/s，并称 NVFP4 的精度损失在测量误差内、编程表现不错。但他认为模型在复杂任务上的提示遵循不如自己日常使用的 Qwen3.8-Flash-Next。jjcm 的图像转 HTML 测试则称，这是他见过的首个能还原页面“S”形曲线的本地模型，不过工具调用表现一般。这些均为个人的早期体验，并非系统性评测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://explainx.ai/blog/qwen4-35b-a3b-fp8-open-weights-apache-1m-context-december-2026">Qwen4-35B-A3B-FP8: Open Weights, 1M Context, Apache 2.0 ...</a></li>
<li><a href="https://letsdatascience.com/news/alibaba-qwen-releases-open-weight-qwen4-35b-a3b-under-apache-dfa38350">Alibaba Qwen releases open-weight Qwen4-35B-A3B under Apache-2.0</a></li>
<li><a href="https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/">Alibaba Releases Qwen4-35B-A3B: Open-Weight MoE Model With 1M ...</a></li>

</ul>
</details>

**标签**: `#Qwen4`, `#open-weights LLM`, `#mixture-of-experts`, `#local inference`, `#quantization`

---

<a id="item-tech-news-7"></a>
### [OpenEuroLLM 发布 Prelude 9B：全套资产以 Apache 2.0 开放](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM 项目发布了 9B 参数的基础模型 Prelude。据社区引用的公告内容，本次发布包括基础模型、退火前（pre-anneal）和退火后（post-anneal）检查点、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评估结果，全部采用 Apache 2.0 许可。指令微调（instruct）版本尚未发布。评论者称，下一个 32B 模型正在训练中，其进度可在 Hugging Face 的公开页面上查看。由于未提供原文内容，也没有基准测试数据，Prelude 的实际能力暂时无法判断。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一项欧洲倡议,目标是开发开放的多语言大模型,Prelude 9B 是它发布的首个开放模型。据项目页面介绍,Prelude 是实验性的 9B 多语言稠密基础模型,与中间检查点和训练资源一同发布。Techzine 报道称,该模型在 Leonardo 超级计算机上训练,数据涵盖 35 种语言。评论者补充说,Leonardo 和 LUMI 均由欧盟 EuroHPC JU 提供支持。

**「影响」** 对研究者而言，如果上述资料确实完整公开，就可以复现训练过程，并分析数据配方与各阶段检查点。不过在 instruct 版本和基准测试结果公布之前，它是否适合直接用于应用，尚无法判断，使用前应先自行评测。

**「社区讨论」** 多位评论者肯定其开放程度，认为训练代码、数据处理代码和训练过程均公开，比只发布权重更有价值；评论者还指出该项目使用了 EuroHPC 的 Leonardo 和 LUMI 超算。也有人持保留态度，认为此类项目实际影响往往有限，并怀疑动机在于争取欧洲资金，但同时希望自己判断有误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://www.techzine.eu/news/analytics/146305/openeurollm-launches-fully-open-prelude-9b-model/">OpenEuroLLM launches fully open Prelude 9B model</a></li>

</ul>
</details>

**标签**: `#open-source-llm`, `#european-ai`, `#prelude-9b`, `#eurohpc`, `#training-transparency`

---

<a id="item-tech-news-8"></a>
### [SemiAnalysis：Trainium3 在 InferenceX 上性价比据称优于 GB300](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis 在 Re:Invent 2026 之后发文称，亚马逊 Trainium3 已进入 InferenceX 基准，每美元性能优于英伟达 GB300，其微基准测试也验证了 Annapurna 为机器学习负载从头设计微架构的思路。文章还称，亚马逊 CEO Andy Jassy 在 2026 年第三季度财报电话会上确认，明年将对外销售 Trainium3，而不再只通过 AWS 出租；Annapurna 自 2025 年 12 月重组后归 Peter DeSantis 领导，直接向 Jassy 汇报。文中另提到亚马逊发布了 1.1 万亿参数的开源 MoE 模型 Amazon Ergo（激活 55B 参数），以及基于 SRAM 的低延迟解码芯片 Trainium3SR，并预告了 Trainium4 和 Graviton5 的内容。需要注意：这些性能结论是 SemiAnalysis 的分析观点，所给节选未包含具体数字和测试方法，且文章后半部分在付费墙之后。

rss · Semianalysis · 12月4日 04:01

**「背景：Annapurna 与 Trainium 的演进」** Annapurna 是亚马逊的内部芯片团队，负责 Trainium 加速器和 Graviton CPU。据 SemiAnalysis 称，该团队在 2025 年 12 月的重组中被划出 AWS，改由 Peter DeSantis 领导，直接向 CEO Andy Jassy 汇报，并拥有独立损益。SemiAnalysis 此前在 Trainium2 深度分析中判断，亚马逊有望在芯片、系统和软件层面提供有竞争力的自研芯片，后来又把 Trainium3 称为“Amazon Basics TPU”。文中称 Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 明年将对外销售，不再只通过 AWS 出租。

**「影响」** 如果亚马逊明年确实向外部客户直接销售 Trainium3，需要采购 AI 加速器的企业将多一个可比较的非英伟达选择。不过在看到完整的 InferenceX 数据、测试配置和实际价格之前，买家不宜仅凭这篇分析下结论，应结合自身负载做验证。

**标签**: `#Trainium3`, `#AWS Annapurna`, `#AI accelerators`, `#InferenceX benchmarks`, `#custom silicon`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B：小激活模型的显存与解码开销优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 7.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是多模态 MoE，总参数 35B、激活参数仅 3B，另带 20B 的 N-gram 嵌入表和 2B 的 MTP 模块，原生支持 1M 上下文。这带来两个服务难题：百万级上下文的 KV 缓存与巨大的 N-gram 表如何放进单卡；激活参数太少，每步解码很短，CPU 调度、kernel 启动间隙和采样的开销占比被放大。

**「方案」** 在显存上，模型每 4 层中 3 层是 Gated DeltaNet（固定大小状态），只有 10 层 Qwen Sparse Attention（QSA）需要 KV 缓存，且模型按 NVFP4 KV 训练；据作者称，1M 上下文因此只需 8 GiB，而 40 层全用 BF16 全注意力需 80 GiB。20B 的 N-gram 表（FP8 检查点为 20.5 GB）放在锁页主机内存中，每个 token 只读少量行，NVIDIA 上通过侧流在前一层计算时预取。

在解码开销上，作者列出三项优化：把 MTP 第 2、3 步的索引器元数据改为在 GPU 上原地更新（\#58449），使两步能作为一个 CUDA graph 重放；重写 top-k/top-p 掩码 kernel，把每个 token 的词表拆给多个 program，避免 4 位置验证只能用 148 个 SM 中的 4 个（\#66792）；对门控残差和 Gated DeltaNet 的短依赖 kernel 链使用 PDL，把不依赖前驱的加载提前到等待之前。在单张 B300、FP8 检查点上，单请求为 514 tokens/s（P50 TPOT 1.91 ms），4 并发为每请求 336 tokens/s；平均每步接受 2.25 个 MTP token。

RL 方面，关闭 batch invariance 时 vLLM 与训练器有 97.8% 的 token 不一致；在 GB200 上开启 VLLM\_BATCH\_INVARIANT=1 后，10 步 DAPO 训练中为 0/682,536 的 bit 不匹配，同时保留 NVFP4 KV、MTP-3、前缀缓存和 CUDA graph。代价是吞吐降至未开启时的 79.4%–92.7%，取决于负载（RL rollout 为 92.7% 和 89.2%，8K 输入长请求为 88.5% 和 79.4%）。需注意，基准均为单硬件且多为自测，也没有逐项消融来分离各优化的贡献。

**「启示」** 作者的论点是：混合线性/稀疏注意力加上原生低精度 KV，能大幅压缩长上下文成本；而当激活参数很小时，性能瓶颈会从矩阵计算转向调度、启动和采样等周边开销。同时，逐位一致的 RL 在保留生产级服务特性的前提下可行，只需付出可量化的吞吐代价。

**标签**: `#vLLM`, `#LLM inference optimization`, `#MoE serving`, `#KV cache quantization`, `#batch-invariant RL`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国商品期货交易委员会拟规范预测市场营销与激励计划](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）周四发布拟议规则，要求预测市场交易所对第三方代为投放的广告负责，禁止含重大不实内容的营销，并要求激励计划在实施前经该机构审查，目前这些计划只需交易所自行认证。规则仍处于提案阶段，将进入公众意见征询期。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 预测市场是让用户对事件结果下注的平台,美国商品期货交易委员会\(CFTC\)将其合约视为衍生品;按现行规则,交易所上线产品只需自行向 CFTC 备案\(自我认证\),无需事先批准\(tool-2-1\)。今年 6 月《华尔街日报》调查称,Polymarket 的营销让内容创作者看似在平台上盈利,实际并未投入资金。

**「影响」** Kalshi 和 Polymarket 等平台若规则获得通过，其拉新奖励和推广方式须先过监管审查，并承担第三方广告的责任；CFTC 称，旨在保护散户交易者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cftc.gov/IndustryOversight/ContractsProducts/ListingProcedures/index.htm">Listing Procedures | CFTC</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC rulemaking`, `#retail trader protection`, `#Kalshi and Polymarket`, `#derivatives regulation`

---