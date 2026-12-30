---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 42 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [glibc 存在 26 年的本地提权漏洞:无需密码即可获得 root](#item-tech-news-1) ⭐️ 8.0/10
2. [oss-security 披露 ConfusedTCP:Linux 默认配置下可远程触发内核内存破坏](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌称测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-3) ⭐️ 7.5/10
4. [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想,尚未验证](#item-tech-news-4) ⭐️ 7.0/10
5. [路透:英伟达客户考虑转向谷歌 TPU 与 AMD 芯片](#item-tech-news-5) ⭐️ 7.0/10
6. [GitHub 仓库 dualcoll 称给出 MD5+SHA-1 与 MD5+SHA-0 拼接哈希的首批碰撞](#item-tech-news-6) ⭐️ 6.5/10
7. [Telegram 开源 tinyasr：支持 75 种语言的端侧语音识别库](#item-tech-news-7) ⭐️ 6.5/10
8. [NHTSA 将特斯拉电子门把手调查升级为工程分析，涉约 370 万辆](#item-tech-news-8) ⭐️ 6.5/10
9. [CCC 演讲称隐私是手段而非目标，HN 评论争论其框架](#item-tech-news-9) ⭐️ 6.0/10
10. [EWM：让 Emacs 充当 Wayland 合成器的项目](#item-tech-news-10) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 存在 26 年的本地提权漏洞:无需密码即可获得 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章称,glibc 中存在一个已有 26 年历史的漏洞,可让本地攻击者在无需密码的情况下提权至 root。由于未能获取原文内容,受影响的版本、CVE 编号、补丁状态和利用细节均无法核实。评论中的技术分析认为,问题可能由一连串字符串处理和字符集解析缺陷组成:特权环境变量黑名单漏掉了 \`OUTPUT\_CHARSET\`,字符集“名称”可接受可编程的替换规则,未知选项被忽略,攻击者借此夹带字节。评论还提到,以 NUL 分隔的列表在 UTF-7 编码下会让 NUL 变成 \`+AA\`,从而改变 strlen 等函数计算出的长度。以上均为评论者的转述,而非原文已核实的结论。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景:setuid 程序与环境变量过滤」** setuid 程序\(如 \`su\`\)以 root 权限运行,因此 glibc 需要在这类程序中屏蔽可被用户操控的危险环境变量。据 HN 评论分析,这一机制依赖黑名单,而黑名单漏掉了 \`OUTPUT\_CHARSET\`。Wakefield 的写-up 称,其测试在 Debian 12 上设置 \`LANGUAGE=de\` 和 \`OUTPUT\_CHARSET=UTF-7\`,再用无效参数运行 \`su\` 触发问题。第三方报道称该问题编号为 CVE-2026-136270,属于自 2000 年起存在的格式化字符串注入,影响 glibc 2.2–2.44,Ubuntu 和 Debian 已提供修复包;这些细节来自二手报道,尚未经本文来源独立核实。

**「影响」** glibc 是绝大多数 Linux 发行版的基础库,因此只要漏洞属实,多用户系统和共享主机的管理员就需要关注。但目前没有确认的受影响版本或补丁信息,建议等发行版安全公告和 CVE 公布后再据此升级。评论里有人称原文未提供 exploit.py,因此无法独立验证漏洞是否可复现。

**「社区讨论」** BoppreH 认为这一问题再次说明字符串操作容易出错,并列出了黑名单遗漏、字符集选项被忽略、NUL 分隔列表等多个环节;k0dyn 也感叹,若 C 语言的数组长度是带外属性,局面会大不相同。另一些评论则偏向推测,如预言 AI 将在两年内取代整个 Linux 软件栈,或称这印证了 GrapheneOS 对桌面 Linux 的批评,这些只是个人观点,并无证据支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>

</ul>
</details>

**标签**: `#glibc`, `#privilege-escalation`, `#linux-security`, `#vulnerability-research`, `#memory-safety`

---

<a id="item-tech-news-2"></a>
### [oss-security 披露 ConfusedTCP:Linux 默认配置下可远程触发内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表上出现一篇披露,称 Linux 内核存在名为 “ConfusedTCP” 的内存破坏漏洞,可在默认配置下被远程触发。原帖正文未能获取,受影响版本、CVE 编号、可利用性和补丁状态均无法由现有材料确认,具体根因也没有说明。评论中流传的临时缓解办法是用 iptables 的 u32 规则,丢弃内嵌特定地址\(0x7f000006\)的 ICMP destination-unreachable 包。作者另给出了详细文章 https://agus.red/ConfusedTCP,但本摘要未能核实其内容。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** oss-security 帖子的检索摘要称，该问题自 Linux v3.6（2012-09-30）起就可能被远程触发。内核会顺着一个指针找到每 CPU 的统计计数器并执行自增，指针异常时就会破坏内核内存，轻则内核崩溃，理论上可能导致远程代码执行。评论者提到的缓解规则会丢弃 ICMP“目的地不可达”报文，讨论也涉及 IPv6 套接字上处理 IPv4 流量的双栈机制，但这些只是社区推测，正文无法获取，具体根因、受影响版本和补丁状态仍需以原帖及作者文章为准。

**「影响」** 若披露属实,运行 Linux 且使用默认配置的主机都应核对自己的内核版本是否受影响,并留意发行版的补丁公告。在补丁到位前,可参考评论中的 iptables 规则作为临时缓解。该规则来自社区,未经验证,邮件存档里的命令还被误改;评论者 jwilk 给出的完整命令是:sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 &quot;0&gt;&gt;22&amp;0x3C@20=0x7f000006&quot; -j DROP。部署前应先核对原文并测试。

**「社区讨论」** 讨论主要集中在 IPv6 套接字上承载 IPv4 流量\(双栈\)所带来的复杂度:wahern 指出 OpenBSD 已移除这一能力,因为认为它会增加内核复杂度。grey-area 则指出原帖的 “Blast radius: Universal” 与后文所说 7.4 不受影响相矛盾,并疑惑漏洞为何在补丁发布后才披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#tcp-networking`, `#memory-corruption`, `#oss-security`

---

<a id="item-tech-news-3"></a>
### [谷歌称测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 7.5/10

据转载自 Telegram 的摘要（谷歌博文正文未直接提供），谷歌确认 12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭到入侵。攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌称已阻断攻击者的访问，没有迹象显示模型被篡改、有内部人员参与，客户、用户和训练数据也未被未授权访问，未发布的下一代模型未受影响。谷歌正配合执法部门调查，并表示针对 AI 公司模型代码的窃取和蒸馏尝试在增多。以上均为谷歌的自述，目前没有独立验证，攻击者身份和被窃代码的具体内容也未公开。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌在博客中说明，攻击者利用与员工凭据相关的漏洞，进入托管 Gemini 模型的独立云测试环境，并复制了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两个版本的代码。谷歌称已阻断攻击者对该环境的访问。需要注意，博客原文先说“代码”被获取，后又说未发现其他“模型”被访问，评论区读者认为这一措辞含糊；目前被窃取的究竟是推理代码还是模型权重，公开材料并未说明。

**「潜在影响」** 按谷歌的说法，用户和客户数据未受影响，因此普通用户暂无需采取行动。但此事说明，即使是独立的测试环境，一旦员工凭据被利用，模型相关代码也可能外泄。其他开发和托管 AI 模型的机构可以据此重新审视测试环境的凭据管理和访问隔离。

**「社区讨论」** 有评论者指出谷歌的措辞含糊：博文先说被窃的是“代码”，后文又说未接触其他“模型”，这位评论者推测被窃的可能是推理引擎之类的代码，且攻击者或许还在谷歌的基础设施上运行过推理，这只是猜测。另有评论者对谷歌主动披露表示意外，认为在许多公司倾向于隐瞒入侵的环境下，这一做法并不常见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini ... | The Guardian</a></li>

</ul>
</details>

**标签**: `#security-incident`, `#ai-model-security`, `#data-exfiltration`, `#google`, `#credential-compromise`

---

<a id="item-tech-news-4"></a>
### [GitHub 仓库声称证明 GL\_n 朗兰兹互反律与广义黎曼猜想,尚未验证](https://github.com/constantterm/gln) ⭐️ 7.0/10

一个名为 constantterm/gln 的 GitHub 仓库声称证明了数域上 GL\_n 的朗兰兹互反律以及广义黎曼猜想\(Grand Riemann Hypothesis\),在 Hacker News 上获得约 301 分、207 条评论。目前所依据的材料只有该仓库、一个被截断的《科学美国人》文章链接和社区评论,没有同行评审,也没有独立验证,作者身份和来源同样不明确。因此这只是一项未经证实的主张,不是已确认的数学结果。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领是一组把数论、自守形式理论和几何联系起来的猜想；GL\_n 互反律是其中的核心情形。广义黎曼猜想则是黎曼猜想向更一般 L 函数的推广。Hacker News 上的相关讨论称，此前关于 Selberg 类的猜想上周已被推翻。与该仓库相关的材料还包括 MIT 页面上的 Lean 验证文件，以及对 Alpöge 此前 Lean 证明的镜像仓库，后者标注为“Alpöge–Anonymous–Claude”证明。这些材料只说明有形式化文件和相关发布，不等于数学界已独立确认该证明成立。

**「影响」** 如果证明成立,评论者列出的一批公开问题将随之解决,包括数域上椭圆曲线的模性、广义 Ramanujan 猜想和权-monodromy 猜想,对数论研究影响很大。但在数学界审查并确认之前,读者和研究者不宜把其中任何结论当作已证定理来引用或依赖。

**「社区讨论」** 评论者 xcodevn 根据仓库内容与此前公开的经涂改版本在 100 列换行上高度吻合,推测作者可能是 Alpoge 或其合作者;这只是基于格式线索的推断,并非证实。QuesnayJr 则列出若证明成立会解决的 ProofAtlas 前 100 个公开问题,同时表示不确定其中一些是否为完整结果;mfn 则讨论了这类成果对研究组织方式的影响,这些都属于个人看法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity for GLn and...</a></li>
<li><a href="https://github.com/Deicyde/alpoge-dec14">GitHub - Deicyde/ alpoge - dec 14 : Unofficial, unmodified mirror of the...</a></li>

</ul>
</details>

**标签**: `#langlands-program`, `#number-theory`, `#riemann-hypothesis`, `#unverified-proof`, `#mathematics`

---

<a id="item-tech-news-5"></a>
### [路透:英伟达客户考虑转向谷歌 TPU 与 AMD 芯片](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

据路透社 12 月 29 日援引知情人士报道,英伟达客户越来越愿意讨论改用谷歌和 AMD 的芯片。谷歌预计 2027 年芯片产量将追平英伟达,Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。英伟达则称芯片供不应求,预计下一财年营收增长 75%,财务影响短期内可能有限。以上均为匿名消息源的说法,此处来自 Telegram 的二手转述,尚未获得公司公开证实。

telegram · zaihuapd · 12月30日 02:09

**「背景」** TPU 是谷歌自研的 AI 专用芯片，应用面比通用 GPU 窄，有观点认为它在推理等负载上效率更高；过去谷歌主要在自家云服务中使用，近来才向外部客户扩大销售。此前已有报道称 Meta 在讨论租用谷歌云 TPU（2026 年租用、2027 年部署）。另有一篇转述路透的报道称，Meta 租用的是 Crux AI 的 2027 年 TPU 产能，但 Crux AI 是否就是文中所说的谷歌与黑石合资公司，这些二手来源并未给出确认。

**「影响」** 对采购 AI 算力的大客户而言,谷歌 TPU 和 AMD 芯片正成为与英伟达谈判时可用的替代选项。微软商业业务 CEO 表示不想受制于单一供应商,并将继续自研芯片。不过报道称短期财务影响有限,因此目前更像是供应商多元化的信号,而非需求已经转移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://trashexpert.ru/news/hardware-news/meta-google-tpu-crux-2027">Reuters : Meta договорилась об аренде мощностей Google TPU на...</a></li>
<li><a href="https://www.linkedin.com/posts/jonasc1921_ai-google-blackstone-activity-7462478699674685440-C6Dg">Google , Blackstone Joint Venture Challenges Nvidia in AI ... | LinkedIn</a></li>
<li><a href="https://www.cloudspress.com/google-meta-tpu-deal-reported-2026-rental-and-potential-2027-purchases-explained/">Google – Meta TPU Deal: What the Reported 2026 Rental Means</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI chips`, `#AMD`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [GitHub 仓库 dualcoll 称给出 MD5+SHA-1 与 MD5+SHA-0 拼接哈希的首批碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 6.5/10

GitHub 仓库 kpdyer/dualcoll 声称给出了拼接哈希 MD5+SHA-1 和 MD5+SHA-0 的首批具体碰撞实例。原文内容未能获取,仅有标题、仓库链接和评论可用,因此具体输入、计算成本以及能否推广到 SHA-256/SHA-512 都无法核实。据评论者 orlp 的解读,做法是先用现成方法找到 SHA-1 碰撞,让两条消息的 SHA-1 内部状态一致,再追加同一段后缀,并选择该后缀使 MD5 也发生碰撞。

hackernews · kpdyer · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**「背景:级联哈希与 Joux 多重碰撞」** MD5、SHA-1 等采用 Merkle–Damgård 迭代结构的哈希函数,其内部状态按分组依次更新。Joux 在 2004 年的研究表明,只要级联的哈希函数中至少有一个是迭代结构,把两个哈希拼接起来的抗碰撞强度并不比其中最强的单个哈希高多少,代价远低于两者强度相乘。此前不少系统\(如评论中提到的 TLS 1.0 的 MD5+SHA-1 组合\)曾假定级联能显著增强安全性,这一仓库的做法与该已知弱点一致。

**「影响」** 这说明拼接多个迭代式哈希并不能让抗碰撞强度接近各自强度相乘,至少对 MD5 与 SHA-1 这类已被攻破的组合不成立。仍在用这类拼接构造生成唯一标识或做完整性校验的系统,应改用 SHA-256 等现代哈希。对更强哈希组合是否有效,目前没有证据。

**「社区讨论」** orlp 认为该方法聪明但属于增量工作:它先解决较难的 SHA-1 碰撞,再解决 MD5,复杂度更接近 m+n 而非 m\*n。userbinator 认为 SHA-0 的加入意义不大,真正值得注意的是 MD5 碰撞足够容易,可在少量分组内抵消 SHA 的差异。mjuarez 则说自己多年前曾用 SHA-512 加 SHA-1 的拼接做唯一引用,现在不再确信其安全,并想知道攻击能否推广。另有评论贴出一组 SHA-384 数值并标注“VERIFIED”,但评论本身未说明来源,不能据此认定存在 SHA-384 碰撞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://core.ac.uk/download/pdf/300423970.pdf">Microsoft Word - Joux multicollisions attack in Sponge construction</a></li>
<li><a href="https://www.researchgate.net/publication/244341107_Multicollision_Attacks_on_a_Class_of_Hash_Functions">(PDF) Multicollision Attacks on a Class of Hash Functions</a></li>

</ul>
</details>

**标签**: `#hash-collisions`, `#cryptography`, `#MD5`, `#SHA-1`, `#security-research`

---

<a id="item-tech-news-7"></a>
### [Telegram 开源 tinyasr：支持 75 种语言的端侧语音识别库](https://github.com/dkaraush/tinyasr) ⭐️ 6.5/10

Telegram 在 GitHub 和 Hugging Face 上开源了语音识别库 tinyasr，内含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。该库可在手机、电脑上运行，也可通过 WebAssembly 在浏览器中运行，并可免费用于各类项目。创始人 Pavel Durov 称它是 Hugging Face 全类别排名第一的模型，也是 75 种语言中最好的端侧语音转文字模型，但这只是其个人说法，来源中没有提供基准测试、词错误率或对比数据，也未说明许可证细节。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 端侧语音识别把模型直接放在手机、电脑或浏览器里运行，音频不必上传到服务器，但模型体积和内存占用必须足够小。tinyasr 采用 INT4 量化的 Zipformer 模型，让每个模型的下载体积压到约 30–38 MiB（gzip 后），并通过 WebAssembly 在浏览器中本地运行。检索到的 Hugging Face 页面显示该项目使用 GPL-3.0 许可证，这一点源文未提及，可作为使用前的参考。

**「影响」** 对需要本地语音转文字的开发者来说，单个模型仅 30–38 MiB，且支持浏览器和移动端，可以在不把音频上传到服务器的前提下集成语音识别。不过，在接入产品之前，应先查看仓库的许可证，并用自己目标语言的数据实测识别准确率，因为来源并未给出任何准确率或延迟指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush / tinyasr : Lightweight speech recognition library and...</a></li>
<li><a href="https://taim.plus/models/telegrammessenger-tinyasr">TinyASR - TelegramMessenger | TAIM.PLUS</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#on-device-ai`, `#open-source`, `#model-quantization`, `#Telegram`

---

<a id="item-tech-news-8"></a>
### [NHTSA 将特斯拉电子门把手调查升级为工程分析，涉约 370 万辆](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 6.5/10

据 Telegram 转述的 NHTSA 文件，美国国家公路交通安全管理局于 12 月 28 日开启工程分析，把 2025 年 9 月启动的初步评估扩大到约 370 万辆特斯拉车辆，涵盖 Model S、X、3、Y 和 Cybertruck。该机构已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困，另有 1 起受伤。NHTSA 指出，高压系统断电后，门把手和门锁只靠 12V 电池供电；电池没电时，车主只能用跨接启动线外接供电才能进入。车内虽有机械释放杆，但找不到或不会使用的人仍有风险。这只是调查升级，转述中未见结论或召回决定，且未能核对原始 PDF。

telegram · zaihuapd · 12月30日 00:05

**「背景」** 这起调查源自美国国家公路交通安全管理局（NHTSA）2025 年 9 月启动的初步评估，12 月 28 日升级为工程分析，覆盖车型也扩大到约 370 万辆。争议的核心是电子门把手的设计：高压系统断电后，把手和门锁只依赖 12V 低压电池供电，车内虽有机械释放杆，但乘员未必能找到或会使用。

**「影响」** 上述车型的车主应了解车内机械释放杆的位置和用法，并留意 12V 电池状态，家中有儿童或乘客不熟悉车辆时尤其如此。工程分析是比初步评估更深入的阶段，可能促使 NHTSA 要求召回，但现有信息尚不能说明最终结果。

**标签**: `#Tesla`, `#NHTSA`, `#vehicle safety`, `#electronic door handles`, `#regulatory investigation`

---

<a id="item-tech-news-9"></a>
### [CCC 演讲称隐私是手段而非目标，HN 评论争论其框架](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 6.0/10

这是一场混沌通信大会（CCC）的演讲，题为《我们忘记了隐私是手段，而非目标》。从标题和评论推断，演讲认为仅靠隐私增强技术（PETs）无法实现隐私所服务的更深层目标，例如防止操纵和算法成瘾。本条目没有提供演讲全文、字幕或幻灯片内容，因此论点的具体细节、技术深度和新颖性都无法确认，以上只是依据标题与评论的推断。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 据该演讲在 media.ccc.de 的摘要,近年来隐私已从活动人士的诉求,变成法规、资助项目、产品开发和学术研究的核心议题。围绕隐私增强技术\(PETs\)的争论,正是在这一背景下出现:这些技术能否等同于隐私,或实现隐私所服务的目标,例如防止操纵和算法成瘾。目前可用的材料只有标题、摘要和评论,没有演讲全文,因此该演讲的具体论证细节尚无法确认。

**「社区讨论」** Hacker News 评论者主要争论这一框架是否成立：smallnix 认为演讲把 PETs 等同于隐私，更准确的说法应是 PETs 不等于隐私，隐私仍是目标，并称这更像语义之争；ohso4 则认为 PETs 确实解决了其针对的问题，算法成瘾和对大公司的不满属于另一类问题。elzbardico 反对把隐私当作手段，认为每项人权本身就是目标，否则会引入功利主义式的解释困境。以上均为评论者个人观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal">We have forgotten that privacy is a means , not a goal - media. ccc .de</a></li>

</ul>
</details>

**标签**: `#privacy`, `#privacy-enhancing-technologies`, `#CCC-talk`, `#tech-policy`, `#digital-rights`

---

<a id="item-tech-news-10"></a>
### [EWM：让 Emacs 充当 Wayland 合成器的项目](https://codeberg.org/ezemtsov/ewm) ⭐️ 6.0/10

EWM（Emacs Wayland Manager）是托管在 Codeberg 上的开源项目，目标是让 Emacs 充当 Wayland 合成器或窗口管理器，使用户能用 elisp 定制整个桌面。所提供的材料只有项目链接和少量评论，没有 README、架构说明、版本号或成熟度信息，因此其功能完整度、稳定性和兼容性都无法确认。

hackernews · long\_\_\_\_cat · 12月29日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**「背景」** Wayland 中合成器同时承担显示服务器和窗口管理器的角色，因此“让 Emacs 充当合成器”意味着由 Emacs 直接管理窗口。仓库页面称，EWM 把 Wayland 应用呈现为普通的 Emacs buffer，并使用 Emacs 原生的窗口管理、焦点和键绑定，同时提供支持热插拔与分数缩放的多显示器 DRM 后端；ArchWiki 说明退出 Emacs 时合成器也随之关闭并返回 TTY。这一设想并不新：有评论者提到，2022 年 12 月 Hacker News 上已有“Emacs 应该成为 Wayland 合成器”的讨论。

**「影响」** 对习惯用 Emacs 的 Linux 用户来说，这提供了一条把窗口管理也纳入 elisp 配置的路径。不过现有材料没有说明它的成熟度，也没有说明与现有桌面环境的兼容情况，想用它替换日常开发环境的人，应先阅读仓库文档并自行试用评估。

**「社区讨论」** 评论整体偏正面：Procrastes 称它很有吸引力，正考虑用它替换开发环境；lll-o-lll 称自己已在使用，认为能随时用 elisp 修改桌面，借助 AI 代理效率很高。也有人保留意见：correlatequint 因不喜欢 Wayland 仍继续用 X11，并称这是“vibe-coding”时代少见的有趣 Emacs 项目，但该项目的开发方式在材料中未得到证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm/">ezemtsov / ewm : ewm - Emacs Wayland Manager - Codeberg .org</a></li>
<li><a href="https://wiki.archlinux.org/title/EWM">EWM - ArchWiki</a></li>

</ul>
</details>

**标签**: `#emacs`, `#wayland`, `#window-manager`, `#linux-desktop`, `#open-source`

---