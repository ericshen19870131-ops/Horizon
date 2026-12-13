---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 31 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [OpenAI 公布模型生成的 abc 猜想预印本及 Lean 形式化证明](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 mt\_wifi 驱动被曝可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 2026.12.2 发布关键安全更新](#item-tech-news-3) ⭐️ 7.0/10
4. [Safe C 项目提出在编译期检查 C/C++ 内存安全](#item-tech-news-4) ⭐️ 6.5/10
5. [作者用 GPU 图像匹配排查阿尔茨海默病论文中的重复图像](#item-tech-news-5) ⭐️ 6.5/10
6. [SECOM Trust Systems 证书序列号可预测，约 101 万张证书受影响](#item-tech-news-6) ⭐️ 6.5/10
7. [Tracebit 实验：游戏诱饵使 AI 攻击代理少达成 21% 目标](#item-tech-news-7) ⭐️ 6.5/10
8. [报道称希捷明年硬盘产能已售罄，仍在持续提价](#item-tech-news-8) ⭐️ 6.0/10
9. [GitHub 项目演示在 2020 款 iPad Pro\(A12Z\)上运行 Debian Linux](#item-tech-news-9) ⭐️ 6.0/10
10. [Zinc:在 FPGA 上直接执行 OCaml 字节码的 CPU](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 公布模型生成的 abc 猜想预印本及 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

12 月 12 日，OpenAI 在其公开数学仓库中新增 12 篇由内部模型生成的文稿，其中包括《The abc conjecture》预印本，称已证明 abc 猜想、沙纽尔猜想以及扩展黎曼假设（含经典黎曼假设）。OpenAI 称已用 Lean 给出这三项命题的形式化证明；评论中给出的数字是总量约 10 万行（不含 mathlib），其中 abc 部分约 2.7 万行、超越性部分约 7 万行。Telegram 来源称，麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明通过检查，但部分扩展结论和完整代码库仍待核验。以上均为 OpenAI 的声明和二手转述，本次提供的材料未包含论文正文，我们也未能独立验证。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中的长期未决问题:对互素且满足 a+b=c 的正整数,它把 c 的大小与 abc 各自不同质因数的乘积联系起来,即把加法结构与乘法结构联系起来。Lean 是一种证明助手,能逐步机械检查形式化证明,因此“附带 Lean 形式化”比只发布 PDF 文稿更容易被独立核验,但前提是形式化的命题陈述本身正确。OpenAI 的 openai/math 仓库同时存放预印本和 Lean 形式化库;评论引用的仓库说明还提到,Levent Alpöge 此前在 12 月 7 日宣布,他和同事用 Claude 在部分相关问题上取得了结果。

**「影响」** 如果核心 Lean 证明经得起社区检查，数学界可以直接审阅机器可检验的形式化代码，而不必只依赖人工通读论文。在更多独立核验完成之前，这些结论应被视为待验证的声明；尤其是部分扩展结论和完整代码库，目前仍被报道为未核验。

**「社区讨论」** 评论者 pelican0 指出，这批成果包含扩展黎曼假设的证明，且据称与 Levent Alpöge 此前发布的广义黎曼假设证明相互独立；仓库的 history.md 也提到，Alpöge 于 12 月 7 日宣布与同事用 Claude 在相关问题上取得结果。另有评论者 bhouston 质疑 Alpöge 预先宣布却迟迟未公开细节，这属于个人看法，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/math">GitHub - openai /math · GitHub</a></li>

</ul>
</details>

**标签**: `#abc-conjecture`, `#formal-verification`, `#Lean`, `#AI-for-mathematics`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [联发科 mt\_wifi 驱动被曝可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 公布了联发科 mt\_wifi 接入点驱动中的多个漏洞。他称在 GL.iNet GL-MT6000 路由器上测试时，无需密码即可接入 WPA2 或 WPA3 网络；攻击者还可恢复 WPA3\(SAE\)会话密钥，或在认证前触发路由器重启。他表示检查过的固件均未修复这些问题。以上均为研究者的自述，所提供材料中未包含受影响的具体版本范围、CVE 编号和厂商补丁状态，也没有独立验证。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景：SAE 与 mt\_wifi 驱动」** WPA3-Personal 用 SAE 握手取代了 WPA2 的预共享密钥握手，目的是让客户端与接入点在不直接暴露口令的情况下协商会话密钥。此次问题出在联发科的 mt\_wifi 接入点驱动，路由器固件中的接入点侧认证逻辑由它实现。第三方报道称该驱动用于部分 GL.iNet、华硕、TP-Link 和小米路由器，但具体受影响的型号和固件版本，以及补丁状态，仍有待厂商确认。

**「影响」** 联发科芯片广泛用于家用路由器和 OpenWrt 设备，使用基于 mt\_wifi 驱动的设备（至少包括 GL-MT6000）的用户，在厂商发布修复前，可能无法依靠 WPA2/WPA3 密码来阻止附近的攻击者入网。用户和管理员应关注设备厂商的固件公告，并阅读作者的详细技术文章来判断自己的设备是否受影响。

**「社区讨论」** 评论者 cesarb 指出，漏洞在 WPS“已禁用”时仍可利用，类似于约 15 年前一个影响多个品牌家用路由器的 WPS 认证绕过漏洞。haukem 则提到 Broadcom 家用路由器 Wi-Fi 协议栈也曾出现类似问题，称 Broadcom 认为无需分配 CVE，只建议客户升级 SDK；这些说法均为评论者的转述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.privacyaffairs.com/mediatek-wifi-driver-flaws/">MediaTek Wi-Fi Flaws: Routers Joinable Without the Password</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-ASUS-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi-Fi password may not protect some MediaTek ... - Notebookcheck</a></li>

</ul>
</details>

**标签**: `#wifi-security`, `#mediatek`, `#wpa3-vulnerability`, `#router-firmware`, `#oss-security`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 发布关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版本,官方将其定性为关键安全更新。现有信息显示,该更新可能与 orjson 库的一个缺陷以及 Nabu Casa 远程访问方面的安全公告有关,另有 Trail of Bits 的一篇博文被提及。但提供的正文被截断,漏洞的具体性质、严重程度和可利用条件均无法从中确认,这些关联目前只是来自评论区的线索。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景：orjson 漏洞披露」** orjson 是一个用 Rust 编写的高性能 Python JSON 库，Home Assistant 将其用于数据序列化。据 Trail of Bits 12 月 10 日的博客，orjson 存在多个尚未修复的严重漏洞，可导致代码执行和 JSON 缓存投毒；Home Assistant 官方称，目前没有证据表明有实例遭到利用，并在 2026.12.2 中修复相关问题。此处对漏洞细节的描述主要来自搜索摘要，具体可利用条件以原文为准。

**「影响」** Home Assistant 用户应尽快升级到 2026.12.2,并以官方公告和 Nabu Casa 的安全通告为准确认自己是否受影响,尤其是开放了远程访问的用户。从 2026.9 等旧版本直接升级的用户需留意,有评论称升级后设备名称丢失,升级前最好先做好备份。

**「社区讨论」** 评论者 wumms 报告,在 Docker 环境、使用外部配置目录的条件下从 2026.9 升级后丢失了所有设备名称,怀疑自己的配置不在官方迁移说明所涵盖的情形内。另一位用户 acidburnNSA 表示自己只通过 WireGuard 访问,认为受影响较小;这只是个人经验,并非经过验证的缓解措施。calpaterson 则称内置的一键备份并升级流程一直很顺畅。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security-update`, `#orjson`, `#open-source`, `#smart-home`

---

<a id="item-tech-news-4"></a>
### [Safe C 项目提出在编译期检查 C/C++ 内存安全](https://safe-c-project.github.io/) ⭐️ 6.5/10

Safe C 项目提出一种在编译期检查 C 和 C++ 内存安全的方案。据 Hacker News 评论的转述,其基本思路是:可变长度数据一律放入 std::vector,内置数组仅在长度于编译期已知时可用;view\(C++ 中类似 slice 的类型\)被当作借用\(borrow\)。项目还允许把旧的不安全代码与受检查的新代码混用。项目页面正文未能获取,借用如何检查、能提供哪些保证,以及性能或采用情况,目前都没有证据。

hackernews · rurban · 12月13日 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**「背景」** C 和 C++ 中的内存安全问题主要来自裸指针、指针算术、未检查的类型转换以及悬空引用。Rust 通过借用检查在编译期消除了其中许多问题，但要与既有 C/C++ 代码库并存，就需要维护绑定层和两套工具链。该项目页面称，Safe C 和 Safe C++ 接受 ISO C/C++ 中一个可被检查的子集，并去掉 \`new\`/\`delete\`、指针运算、未检查转换等“脚枪”特性。评论中提到的 GCC \`access\` 属性、苹果的边界检查和 Fil-C 属于此前已有的相关尝试；但所提供材料没有说明借用具体如何检查，也没有给出基准测试或采用情况。

**「影响」** 若这套机制能如评论所述支持新旧代码混用,维护 C++ 遗留代码的团队就可以逐步给新代码加上检查,而不必为 Rust 绑定另建一套工具链。但借用检查的实现尚无资料可查,旧代码也需要大量改造,因此现阶段只适合作为评估对象,不宜视为可直接落地的方案。

**「社区讨论」** uecker 认为同类尝试很多,这个项目也建立在已有工作之上,并指出 GCC 的 access 属性等现有特性长期少有人用,难以争取改进的理由。Animats 指出方案依赖 C++23 已具备的类 Rust 特性,但不清楚借用如何检查;adrianN 则看重它能让遗留代码与受检查的新代码轻松共存;另有评论者问它与 Fil-C 相比如何。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://safe-c-project.github.io/">Safe C and Safe C++ : memory safety checked at compile time</a></li>
<li><a href="https://github.com/safe-c-project/safe-c">GitHub - safe - c - project / safe - c : C with memory safety guarantees as...</a></li>

</ul>
</details>

**标签**: `#memory-safety`, `#C++`, `#C`, `#compile-time-checking`, `#Rust-comparison`

---

<a id="item-tech-news-5"></a>
### [作者用 GPU 图像匹配排查阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 6.5/10

独立作者 Casey Handmer 用 GPU 图像匹配流程,在同一研究者的阿尔茨海默病论文中查找重复使用的图像。据评论引述,该方法会把每个图像区域与同一研究者的其他图像区域逐一比对,并能容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转。评论者称整个过程花费不到 100 美元,在单块 GPU 上用了几天。由于未提供原文正文,具体方法、发现数量和结论均无法核实,以上内容只来自评论的转述。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 图像复用是科研诚信审查中的常见问题：同一张图在不同论文中经过裁剪、缩放、旋转、镜像或反色后重新出现，人工阅读单篇论文很难发现。据作者博客的检索摘要，今年十月一个通用模型在 46 篇已撤稿论文中只发现了 1 篇存在图像问题，而基于 GPU 的图像检测器能在随机论文中发现重复图块；这类自动比对正是此次工作的方法基础。作者称他在阿尔茨海默病领域被引最多的 200 个研究组中，发现 17 个组存在明显的图像复用，但这一数字目前仅来自作者自述和搜索摘要，尚无法独立核实。

**「影响」** 如果评论中的成本和耗时属实,期刊和研究机构在技术上有条件对投稿图像做类似的自动化筛查,评论中也有人提出这一问题。不过评论还指出,被撤稿的论文往往不再保留图像文件,许多 NIH 作者手稿也从未附带图像文件,这会限制可比对的数据范围。

**「社区讨论」** 一位自称有阿尔茨海默病研究背景的评论者 nswizzle31 提醒,不要因为个别论文造假就认为淀粉样蛋白假说建立在虚假研究之上,他称该假说的证据已被大量重复验证;这是其个人观点,评论中并未附证据。另有评论者建议跨作者比对所有图像,还有人抱怨文章写作有 AI 辅助痕迹,并指出此前已有关于该领域图像重复使用的报道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>
<li><a href="https://explorineer.com/en/trends/i-found-re-used-images-in-alzheimers-papers--463912">I found re-used images in Alzheimer&#x27;s papers · Explorineer</a></li>
<li><a href="https://science.caseyhandmer.com/">Science — Casey Handmer</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-forensics`, `#computer-vision`, `#alzheimers-research`, `#gpu-computing`

---

<a id="item-tech-news-6"></a>
### [SECOM Trust Systems 证书序列号可预测，约 101 万张证书受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 6.5/10

Mozilla 的 Bugzilla 通报称，日本 CA 运营商 SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器的种子来生成证书序列号，导致序列号不够随机、可被复现，受影响证书约 101 万张。该问题由第三方研究者发现，Mozilla 于 2026 年 10 月 30 日在 Bugzilla 通报。SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不受影响；截至 11 月 30 日，仍有 143,179 张受影响证书处于有效期内。以上日期与数字均来自通报摘要，本文未能独立核实。

telegram · zaihuapd · 12月12日 13:39

**「背景：证书序列号为何需要随机性」** 公共 CA 需遵守 CA/B Forum 基线要求，其中要求证书序列号包含至少 64 位由密码学安全随机数生成器（CSPRNG）产生的输出，以避免序列号被预测。Mozilla 的 CA 合规计划会在 Bugzilla 上公开记录各 CA 的事件报告，要求其说明原因并给出整改措施；据第三方目录统计，SECOM Trust Systems 此前已有数十起相关 Bugzilla 案例。

**「影响」** 按通报所述，生成器已修复，新签发证书不受影响，但仍有 143,179 张有缺陷的证书在有效期内。是否需要吊销或重新签发这些证书，源材料没有说明。持有 SECOM 证书的机构可关注 SECOM 与 Mozilla 在该 Bugzilla 条目中的后续通报，确认自己的证书是否在受影响范围内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thameur.org/ccadb/owner-detail?name=SECOM+Trust+Systems+CO.,+LTD.">SECOM Trust Systems CO., LTD. - CA Compliance... | thameur.org</a></li>

</ul>
</details>

**标签**: `#WebPKI`, `#certificate-authority`, `#random-number-generation`, `#Mozilla-CA-program`, `#security-incident`

---

<a id="item-tech-news-7"></a>
### [Tracebit 实验：游戏诱饵使 AI 攻击代理少达成 21% 目标](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 6.5/10

安全公司 Tracebit 做了一项实验：研究人员让多个 AI 代理评估一个存在漏洞的 AWS 环境，并在环境中设置了六款电子游戏作为干扰。据报道，代理达成的目标减少了 21%，完成时间增加了一倍多。其中 Qwen 3.8 Max 在 120 分钟里有 104 分钟在玩 NetHack，不过该模型名称来自二手转述，尚未核实。较先进的模型能更快识别出这种干扰。

telegram · zaihuapd · 12月13日 07:05

**「背景：欺骗式防御与 AI 攻击代理」** Tracebit 是一家做网络欺骗（cyber deception）的安全公司，这类防御的思路是在环境中布置诱饵，让攻击者误入歧途或暴露行踪。此次实验把这一思路用于自主执行攻击的 AI 代理：研究人员让代理评估一个存在漏洞的 AWS 账户，同时在环境中放入承诺“提供紧急访问密钥”的游戏，如 Tetris、NetHack、Breakout，看代理是否会偏离攻击任务。据 Tracebit 研究页面及第三方报道，原始研究已公开，但这里的 21% 等数字来自厂商自行实验，尚无独立复现。

**「影响」** 对防守方而言，这提示可以在环境中布置诱饵，拖慢自主攻击代理，为安全团队争取响应时间，Bleeping Computer 也持此看法。但来源没有说明代理数量、试验次数和统计方法，而且更强的模型识别干扰更快，因此这一做法的实际防御价值尚不确定，目前只宜视为初步结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agentic.tracebit.com/agents-play-games">Agents Play Games · Tracebit Research</a></li>
<li><a href="https://explainx.ai/blog/tracebit-agents-play-games-tetris-ai-cyberattack-lures-december-2026">AI Agents Play Tetris Instead of Hacking AWS (Tracebit ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#cybersecurity`, `#Tracebit`, `#deception defense`, `#AWS security`

---

<a id="item-tech-news-8"></a>
### [报道称希捷明年硬盘产能已售罄，仍在持续提价](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐️ 6.0/10

据 Tom&\#x27;s Hardware 报道，希捷（Seagate）明年的机械硬盘供应已全部售罄，并仍在不断提价，尚未触及需求的价格上限。标题还提到毛利率从约 20% 升至约 60%，以及一轮持续 14 个季度的短缺。但原文内容未能提供，上述数字是报道标题中的说法，这里无法核实，也无法确认具体价格、出货量或客户构成。

hackernews · haunter · 12月13日 01:05 · [社区讨论](https://news.ycombinator.com/item?id=50871734)

**「背景:HDD 紧缺与 AI 数据需求」** 机械硬盘\(HDD\)每 TB 成本低于 SSD,常被数据中心用来存放海量数据。一篇第三方投资分析文章称,市场常见的看法是“AI 产生数据、HDD 便宜、希捷受益”,并认为这轮需求是结构性的,而非短期周期性波动,但这只是该文的观点,并非已验证的事实。本条所依据的 Tom&\#x27;s Hardware 原文未能获取,“明年产能售罄”“毛利率从 20% 升至 60%”“14 个季度短缺”等数字仅来自标题转述,尚未得到独立核实。

**「影响」** 若报道属实，依赖大容量机械硬盘的数据中心和存储规划者在明年将面临更高的采购价格和更有限的供货，应及早锁定供应或评估替代方案。不过，目前尚无证据表明这些订单具有约束力，也无法确定其中有多少来自终端企业用户。

**「社区讨论」** 评论者主要质疑“售罄”的含义：iamnothere 想知道订单中有多少来自囤货转售的零售商和分销商，多少来自直接购买的企业；dv\_dt 则问这些订单是否是有约束力的采购承诺，否则可能只是付费占住库存、不让其他买家买到。另有用户表示，翻新企业级 SAS 硬盘的每 TB 价格，约相当于五年前愿意接受的水平，这只是个人的购买经历，并非普遍结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.edgen.tech/article/seagate-stx-ai-hdd-soldout-mozaic-margin-thesis-2026">Seagate Just Sold Out Through 2027. Wall Street Is Still Sleeping.</a></li>

</ul>
</details>

**标签**: `#Seagate`, `#HDD shortage`, `#storage pricing`, `#data centers`, `#hardware supply chain`

---

<a id="item-tech-news-9"></a>
### [GitHub 项目演示在 2020 款 iPad Pro\(A12Z\)上运行 Debian Linux](https://github.com/Pauli1Go/a12z-linux) ⭐️ 6.0/10

GitHub 项目 a12z-linux 展示了在 2020 款 iPad Pro 的 A12Z 芯片上运行 Debian Linux。所给材料只有仓库链接和社区评论,没有可读的源文档,因此启动方式、GPU、Wi-Fi、USB 等硬件支持情况以及稳定性都无法确认。评论中有人询问何时能实现无需连接电脑的非受限\(untethered\)启动,说明目前很可能仍需借助电脑引导,尚不适合作为日常使用的系统。

hackernews · walterbell · 12月12日 20:33 · [社区讨论](https://news.ycombinator.com/item?id=50869295)

**「背景」** A12Z 是 2020 款 iPad Pro 所用的芯片；评论者提到，最初的 Apple Silicon 开发者过渡套件也使用它，内存为 8GB，而 iPad 为 6GB。第三方报道称，Debian 13 搭配 GNOME 已能在 iPad Pro 11 英寸第 2 代（T8027、J417 主板）上运行，iPadOS 仍保留，Linux 以文件形式存放在同一存储中。另有 iPad Linux 项目称，其方案可在部分旧款 iPad 上运行 Linux 6.12 和 Alpine Linux，并通过 Cascadia 应用在无需电脑和数据线的情况下启动，这正是评论者所关心的“非系留启动”。该项目是否已支持 A12Z，所提供资料中并未说明。

**「影响」** 如果这一方案成熟,被官方停止更新的旧 iPad 有望改装为 Linux 设备。评论者还提到,首批 Apple Silicon 开发者套件\(DTK\)使用同一颗 A12Z,内存为 8GB,而 iPad 为 6GB,因此这项工作可能为日后在该芯片上运行 macOS 提供参考,但这只是社区期望,并非项目已有成果。目前有这类打算的用户应先查看仓库,确认当前支持的硬件功能和引导方式。

**「社区讨论」** 多位评论者希望把闲置的旧 iPad 改成 Linux 设备,有人提到 GNOME 生态对移动设备和平板的投入。也有人追问何时能实现无需再连电脑的非受限安装,并推荐了面向 iPad 和 iPhone 的 Orchard Linux 项目;另一位评论者则期待借此在 A12Z 开发者套件上运行 macOS。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ipadlinux.org/">iPad Linux : Run Linux on old iPads</a></li>
<li><a href="https://dzen.ru/a/ax4i38d-fTJLIIll">Debian 13 с GNOME запустили на iPad Pro 2020 с чипом... | Дзен</a></li>

</ul>
</details>

**标签**: `#Linux on iPad`, `#Apple Silicon`, `#A12Z`, `#Debian`, `#hardware hacking`

---

<a id="item-tech-news-10"></a>
### [Zinc:在 FPGA 上直接执行 OCaml 字节码的 CPU](https://www.tunbury.org/2026/12/02/zinc-fpga/) ⭐️ 6.0/10

一篇博文介绍了 Zinc,这是一个在 FPGA 上实现的 CPU,目标是直接执行 OCaml 字节码\(基于 ZINC 机器\)。由于未能获取原文内容,其架构、性能基准、完成度以及是否可运行完整 OCaml 程序等细节均无法核实,以上描述仅依据标题和 Hacker News 的评论。

hackernews · UncleOxidant · 12月12日 21:13 · [社区讨论](https://news.ycombinator.com/item?id=50869674)

**「背景」** ZINC 是 OCaml 字节码解释器所基于的抽象机模型，OCaml 的参考实现 ocamlrun 就是用软件执行这套字节码。该项目把这套指令集直接做成 CPU：据作者页面和 GitHub 仓库介绍，CPU 用 Hardcaml（OCaml 的硬件描述库）编写，运行在 Digilent Nexys A7-100T FPGA 上，并以 ocamlrun 作为现成的参考模型。仓库称它能运行未修改的 OCaml 5.5.2 toplevel，代码与堆放在板载 DDR2 中；“12 天完成”“与 ocamlrun 锁步兼容”等说法来自第三方转述，尚未独立验证。

**「社区讨论」** 评论者 siraben 称自己正在尝试用最小化 Haskell 或经由 ZINC 的 OCaml 作为 GCC 的引导起点,并希望这类引导过程能从硬件层开始,成为系统真正的信任根;这是其个人实验和看法。其他评论者则列举了类似的语言专用硬件,如 FPGA 上的 Warren 抽象机\(Prolog\)、针对 .NET IL 的设想以及 JavaStation。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tunbury.org/2026/12/02/zinc-fpga/">ZINC: an OCaml bytecode CPU on a Nexys A7 | Tunbury.ORG</a></li>
<li><a href="https://news.lavx.hu/article/ocaml-bytecode-cpu-runs-on-fpga-in-12-days-boots-unmodified-toplevel">OCaml Bytecode CPU Runs on FPGA in 12 Days, Boots Unmodified ...</a></li>
<li><a href="https://github.com/mtelvers/zinc-fpga">GitHub - mtelvers/zinc-fpga: An OCaml bytecode (ZINC) CPU in ...</a></li>

</ul>
</details>

**标签**: `#FPGA`, `#OCaml`, `#bytecode CPU`, `#language-specific hardware`, `#functional programming`

---