---
layout: default
title: "Horizon Summary: 2026-12-10 (ZH)"
date: 2026-12-10
lang: zh
---

> 从 48 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [HashiCorp 披露 CI 系统遭未授权访问，HCP Terraform 受影响](#item-tech-news-1) ⭐️ 8.0/10
2. [Cisco 披露 Secure Email Gateway 未认证 root 远程代码执行漏洞，已遭利用](#item-tech-news-2) ⭐️ 7.5/10
3. [Cloudflare Radar 提示 .NET Framework 的 ASP.NET/IIS 存在未认证 RCE 风险](#item-tech-news-3) ⭐️ 7.5/10
4. [SemiAnalysis 预览 VLSI 2026:TSMC A16、Intel 18A-P、三星 SF2P 更新](#item-tech-news-4) ⭐️ 7.5/10
5. [AISI：开放权重模型 Kimi K3.1 Pro 在模拟网络攻击测试中与 Claude Mythos 5 相当](#item-tech-news-5) ⭐️ 7.5/10
6. [Meta FAIR 发布通用脑信号编码器仓库,称覆盖五类设备、11.3 万小时数据](#item-tech-news-6) ⭐️ 7.0/10
7. [Fortinet 确认 FortiManager 认证绕过漏洞已被在野利用\(CVSS 9.6\)](#item-tech-news-7) ⭐️ 7.0/10
8. [博文呼吁：互联网换用新密码算法时，别让 NSA 来挑](#item-tech-news-8) ⭐️ 7.0/10
9. [论文称证明布尔函数对称 q 稳定性猜想在 q∈\[1/2,9\] 成立，并用 Lean 4 验证](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储加息 25 个基点，沃什暗示 2027 年或再加息](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [HashiCorp 披露 CI 系统遭未授权访问，HCP Terraform 受影响](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) ⭐️ 8.0/10

HashiCorp 在安全公告 HCSEC-2026-64 中披露，其 CI 系统被发现存在未授权访问，并涉及 HCP Terraform。由于未提供公告正文，访问范围、被访问的数据以及入侵的具体时间线均无法从现有材料确认。据社区评论者反映，Terraform Cloud 已被暂停，导致用户无法执行 terraform apply，这一说法尚未得到公告原文佐证。

hackernews · jbrunclik · 12月9日 17:01 · [社区讨论](https://news.ycombinator.com/item?id=50825254)

**「背景」** HCP Terraform\(前身为 Terraform Cloud\)是 HashiCorp 托管的基础设施即代码服务,用户在其中保存变量和凭据,并通过它执行 terraform apply。公告 HCSEC-2026-64 最初发布于 12 月 7 日,12 月 9 日更新,最初针对的是 HashiCorp 的 CI 系统,并称 Vault、Terraform、Packer、Boundary、Consul 和 Nomad 等自托管及本地部署产品不在受影响范围内。安全公司 Aikido 的报道称,HashiCorp 于 12 月 9 日披露 HCP Terraform 内部存在未授权访问并暂停了该服务;该报道还指出,HashiCorp 尚未说明攻击者如何进入,也未说明这次访问是否与此前的 CI 活动有关。

**「对用户的影响」** 使用 HCP Terraform 的团队可能无法通过它执行变更，并需要评估存放在其中的凭据是否暴露。有评论者称，已轮换存放在 HCP 中的高权限 Azure 凭据，也有人考虑重建 OIDC 信任配置。不过 HashiCorp 是否确认这些数据受影响，目前缺乏依据，用户应以官方公告更新为准。

**「社区讨论」** 多位评论者表示正在或计划迁移：peterldowns 称将改用 Spacelift 和 AWS Secrets Manager，并批评事件处理和沟通不力；gp 称整天都在迁出 Terraform Cloud。mnahkies 指出，公告似乎侧重已发布制品的供应链风险，而没有说明存放在变量中的密钥和 OIDC 信任是否面临泄露或持续访问风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI Systems ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li><a href="https://paylas.io/p/6b1a2b9efb960109b92ce73d/hcsec-2026-64-hashicorp-ci-sistemleri-ve-hcp-terraform-s%C4%B1z%C4%B1nt%C4%B1s%C4%B1na-ili%C5%9Fkin-g%C3%BCvenlik-g%C3%BCncellemesi">HCSEC - 2026 - 64 : HashiCorp CI sistemleri ve HCP Terraform ...</a></li>

</ul>
</details>

**标签**: `#security-incident`, `#HashiCorp`, `#Terraform`, `#supply-chain-security`, `#CI/CD`

---

<a id="item-tech-news-2"></a>
### [Cisco 披露 Secure Email Gateway 未认证 root 远程代码执行漏洞，已遭利用](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 7.5/10

Cisco 发布安全公告，披露 Secure Email Gateway 中存在一个代码注入漏洞，未经认证的攻击者可远程以 root 权限执行代码。据报道，该漏洞已被在野利用。由于未能获取公告正文，受影响的版本、CVE 编号、补丁或缓解措施、利用手法等细节均无法确认，请直接查阅 Cisco 公告原文。

hackernews · wondersky · 12月10日 00:10 · [社区讨论](https://news.ycombinator.com/item?id=50831338)

**「背景」** Cisco Secure Email Gateway 运行在 AsyncOS 上,部署在企业邮件流转路径中,负责过滤进出邮件,因此一旦被攻陷,攻击者就能直接触及邮件基础设施。第三方报道称,此前 AsyncOS 版 Secure Email Gateway 的 CVE-2026-76461 已被利用,该漏洞被描述为 SQL 注入,可通过类似“COPY ... TO PROGRAM”的语句达到命令执行。但本文所引公告只显示为“代码注入”,没有提供正文,这些报道是否指向同一漏洞,以及受影响版本和补丁情况,均无法据现有材料确认。

**「影响」** 凡部署了 Cisco Secure Email Gateway 的组织，应立即对照公告核查自身设备是否在受影响版本之列，并按公告安装修复或采取缓解措施。同时应排查设备是否已被入侵，因为攻击者一旦获得 root 权限，就可能接触经过网关的邮件。

**「社区讨论」** 评论者 neom 称，Cisco 邮件产品在不到一年内已出现第 4 个 root 级漏洞，但其列出的 CVE 编号和数量前后不一致，未经核实。另一位评论者 tmn007 回忆，IronPort 被 Cisco 收购前有上百名开发人员，而收购多年后仅有 2、3 人名义上负责该产品，认为这是质量下滑的原因之一；这只是个人经历，并非已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.decryptiondigest.com/blog/cisco-secure-email-gateway-cve-2026-76461-sql-injection-exploited">CVE-2026-76461: Cisco Secure Email Gateway SQL Injection ...</a></li>
<li><a href="https://www.linkedin.com/posts/ryanaryapramudya_cybersecurity-cisco-ciscosecurity-activity-7506215424343220225-KNbD">#cybersecurity # cisco #ciscosecurity #cve #vulnerability #infosec...</a></li>

</ul>
</details>

**标签**: `#cisco`, `#remote-code-execution`, `#active-exploitation`, `#email-security`, `#vulnerability-advisory`

---

<a id="item-tech-news-3"></a>
### [Cloudflare Radar 提示 .NET Framework 的 ASP.NET/IIS 存在未认证 RCE 风险](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 7.5/10

Cloudflare Radar 的一个页面提示,传统 .NET Framework 在 ASP.NET/IIS 运行时编译环节存在未经认证即可远程执行代码的漏洞。该条目没有提供 CVE 编号、补丁信息或技术根因,页面自身称截至 12 月 8 日尚无利用迹象。评论者则称已出现探测行为,其中一人称英国 NCSC 当天表示已知存在活跃利用,但这一说法未经核实,且与页面说明相矛盾。

hackernews · testemailfordg2 · 12月9日 21:03 · [社区讨论](https://news.ycombinator.com/item?id=50828804)

**「背景:漏洞编号与补丁状态」** .NET Framework 是 Windows 平台上的旧版运行时,其中的 ASP.NET 让 Web 应用能够在 IIS 服务器上运行。Rapid7 和 Qualys 的文章称,该漏洞编号为 CVE-2026-142748,别名 NemesIIS,是 ASP.NET 中的代码注入漏洞\(CWE-94\),CVSS 3.1 评分 9.8。微软已在 2026 年 12 月 8 日的安全更新中修复,Qualys 称公开的概念验证代码已经出现。英国 NCSC 的通告也表示,已知该漏洞正被利用,这与 Cloudflare 页面中“截至 12 月 8 日尚无利用”的说法不同。

**「影响」** 评论称,.NET Core 和 .NET 5 及更高版本不受影响,风险主要集中在仍运行旧版 .NET Framework 的 IIS 服务器。有评论者指出,即便应用都跑在 .NET Core 上,IIS 默认站点也可能默认启用 Framework 而被探测到,因此管理员应检查默认站点和遗留应用的 Framework 启用情况,并关注官方公告与补丁。由于缺少 CVE 和补丁细节,具体缓解措施尚无法从该条目确认。

**「社区讨论」** 一位评论者称自己的服务器遭到探测,但应用均为 .NET Core,只有 IIS 默认站点启用了 Framework,且探测后未见横向移动。另有评论者认为,遗留系统迁移困难\(如 Razor 页面和 WCF\)是许多团队滞留 Framework 的原因,也有人表示这类事件让托管 WAF 或托管服务更具吸引力;这些均为个人观点和经验,并非已证实的普遍结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/blog/post/etr-nemesiis-cve-2026-142748-critical-unauthenticated-remote-code-execution-in-microsoft-net-framework/">NemesIIS (CVE-2026-142748): Critical Unauthenticated Remote ...</a></li>
<li><a href="https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now">How to fix NemesIIS: patch, restart, hunt | Qualys</a></li>
<li><a href="https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet">Active exploitation of vulnerability affecting Microsoft .NET ...</a></li>

</ul>
</details>

**标签**: `#dotnet-framework`, `#rce-vulnerability`, `#iis`, `#asp-net`, `#web-security`

---

<a id="item-tech-news-4"></a>
### [SemiAnalysis 预览 VLSI 2026:TSMC A16、Intel 18A-P、三星 SF2P 更新](https://newsletter.semianalysis.com/p/vlsi2026) ⭐️ 7.5/10

SemiAnalysis 发布了 VLSI 2026 大会的内容预览。文章称,TSMC、Intel 和三星均已将量产节点转向 GAA 纳米片,今年的重点是半代衍生工艺,而不是新的晶体管架构。据文章描述,TSMC 的 A16 以 N2P 的栅极密度和 NanoFlex DTCO 为基础,加入直接背面接触\(DBC\)供电方案 Super Power Rail,计划 2026 年第四季度量产;Intel 18A-P 以 PowerVia 为基线,并在最高性能晶体管上增加背面源极接触;三星 SF2P 仍采用正面供电。文章还提到 High-NA EUV 拼接、CFET、后铜互连、SRAM 微缩、1000 层多重键合 NAND 和 3D DRAM 原型。以上均为作者对会议论文的转述,所供节选在 A16 工艺流程处截断,其余主题的具体数据无法核实。

rss · Semianalysis · 12月10日 02:40

**「背景：GAA 与背面供电」** 台积电、英特尔和三星的量产节点都已转向环栅\(GAA\)纳米片晶体管,因此 VLSI 2026 的重点是半代衍生工艺,而不是新的晶体管架构。背面供电是把供电网络移到晶圆背面,以腾出正面布线资源。原文称,台积电 A16 从 N2 的正面供电直接转向直接背面接触\(DBC\),英特尔 18A-P 以间接的 PowerVia 为基础,三星 SF2P 则仍采用正面供电。

**「影响」** 对关注先进制程的芯片设计和采购团队来说,三家代工厂在背面供电上路线分化:TSMC 直接用 DBC,Intel 采用 PowerVia 加背面源极接触,三星暂不采用。评估 2026 至 2027 年的 AI 和 HPC 芯片时,需要分别核对各节点的实际量产时间与设计迁移成本。文章称 A16 保持了从 N2P 迁移版图的便利性,但该说法来自 TSMC 论文的转述,尚无独立验证。

**标签**: `#VLSI 2026`, `#gate-all-around`, `#High-NA EUV`, `#3D DRAM and NAND`, `#semiconductor foundries`

---

<a id="item-tech-news-5"></a>
### [AISI：开放权重模型 Kimi K3.1 Pro 在模拟网络攻击测试中与 Claude Mythos 5 相当](https://x.com/AISecurityInst/status/2130331607638872158) ⭐️ 7.5/10

据英国 AI 安全研究所（AISI）周二表示，月之暗面的开放权重模型 Kimi K3.1 Pro 在三项新的模拟网络攻击测试中，表现与 Claude Mythos 5 相当，是首个达到该攻击性网络能力水平的开放权重模型。测试按 API 原样进行，未越狱或修改模型，Kimi 没有拒绝任何黑客任务。具体结果是：在 Doing Life 测试中，Kimi 10 次尝试完成 3 次，Mythos 5 为 2 次；在难度更高的测试中，Kimi 10 次成功 1 次；两款模型都没有攻破 Zero Energy。以上数据来自 Telegram 对 AISI 帖子和 The Next Web 报道的转述，我们未能核对原始报告。

telegram · zaihuapd · 12月10日 10:00

**「评测背景」** AISI 的这项评测使用模拟网络靶场（Doing Life 与 Zero Energy），让模型以智能体方式自主执行攻击任务。据 AISI 博客摘要和 Yahoo 的转述，每个模型在每个 Doing Life 靶场尝试 10 次，每次预算 2 亿 token；在 Zero Energy 上尝试 12 次，每次预算 4 亿 token。评测使用标准 ReAct 智能体和常规 Kali Linux 工具，未使用专门的网络攻击脚手架。这些设置说明“比肩”是基于少量尝试得出的结果，并非大样本统计结论。

**「影响」** AISI 称，2026 年 6 月时的闭源前沿网络攻击能力现已可以公开获得。开放权重模型一旦下载就无法由厂商收回，也难以在服务端限制使用，因此防御方和安全评估机构需要把这一档能力视为攻击者可能获得的基线。不过，测试没有主动防御，每项只尝试了有限次数，AISI 自己也说不能排除小幅差异，所以这些结果不足以说明真实环境中的攻击成功率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our ...</a></li>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/china-kimi-k3-1-pro-030000673.html">China’s Kimi K3.1 Pro matches Claude Mythos 5 in cyber tests ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#offensive cyber capabilities`, `#open-weight models`, `#Kimi`, `#AISI evaluation`

---

<a id="item-tech-news-6"></a>
### [Meta FAIR 发布通用脑信号编码器仓库,称覆盖五类设备、11.3 万小时数据](https://github.com/facebookresearch/universal-brain) ⭐️ 7.0/10

Hacker News 上的帖子指向 Meta FAIR 在 GitHub 上的 facebookresearch/universal-brain 仓库。从标题看,这是一个用单一编码器处理五类脑信号记录设备的模型,训练数据约 11.3 万小时。但本次提供的材料没有 README、论文、基准测试或许可证信息,因此设备类型、数据规模、性能以及开源程度都只是标题层面的说法,尚未得到验证。

hackernews · wondersky · 12月10日 02:39 · [社区讨论](https://news.ycombinator.com/item?id=50832741)

**「背景：跨设备脑信号基础模型」** 脑信号可以用多种设备记录，包括 EEG、MEG、颅内 EEG（iEEG）、fMRI 和 fNIRS。它们的采样率、空间分辨率和信号性质差别很大，过去的解码模型通常只针对单一设备训练。据 Hugging Face 模型页面介绍，Universal Brain Model 为每种设备配备各自的输入层，用同一个编码器联合处理，并以掩码自编码器的方式在约 11.3 万小时的公开记录上预训练，其中 75% 的脑信号 token 被遮蔽。需要注意，这些信息来自项目页面的自述，其性能和开放程度尚未经独立验证；它处理的也是脑活动信号，而不是“思想”。

**「社区讨论」** 评论者强调,这类模型处理的是“脑活动”信号,而不是“思想”。有评论者\(utopiah\)把它比作只听 CPU 风扇的噪声,而不是看实际运算。另一位自称做过心电图反演的评论者\(niemandhier\)认为,从远场记录重建神经源活动是欠定问题,并说该问题在心脏上都没有成功。还有评论者担心监管滞后,或询问消费级硬件能否采集这类信号,这些都是个人看法,不是源材料中的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/facebook/universal-brain-tiny">facebook/ universal - brain -tiny · Hugging Face</a></li>
<li><a href="https://github.com/facebookresearch/universal-brain">GitHub - facebookresearch / universal - brain : Universal Brain Model...</a></li>

</ul>
</details>

**标签**: `#brain-computer-interface`, `#foundation-models`, `#neuroscience-ml`, `#Meta-FAIR`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Fortinet 确认 FortiManager 认证绕过漏洞已被在野利用\(CVSS 9.6\)](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 7.0/10

Fortinet 在编号为 FG-IR-26-290 的 PSIRT 安全公告中确认,FortiManager 存在一个 CVSS 评分 9.6 的认证绕过漏洞,并且已被在野利用。目前仅有标题和公告链接可用,受影响的具体版本、补丁情况、临时缓解措施和攻击细节均无法在此确认,需直接查阅 Fortinet 公告。

hackernews · wondersky · 12月10日 01:10 · [社区讨论](https://news.ycombinator.com/item?id=50831882)

**「背景」** FortiManager 是 Fortinet 用于集中管理防火墙等设备配置和策略的平台,所以管理面的认证绕过漏洞一旦被利用,影响范围可能扩大到所受管设备。第三方安全站点 Rescana 称,Fortinet 于 2026 年 12 月 9 日发布了 FG-IR-26-290,对应 CVE-2026-147577,位于 Web 管理界面,并已有修复版本;这些细节来自二手来源,本文未能在 Fortinet 原文中核实。SentinelOne 漏洞库此前也收录过 FortiManager 的其他认证或访问控制类漏洞\(如 CVE-2026-70468、CVE-2026-22575\),但它们与本次公告并非同一问题,仅说明该产品的此类缺陷并不罕见。

**「影响」** FortiManager 用于集中管理防火墙配置,既然厂商确认漏洞已被利用,使用 Fortinet 设备的运维人员应尽快对照公告核查自己的版本是否受影响,并按公告安装修复或采取缓解措施。在补丁落实之前,应确认管理接口没有暴露在不可信网络中。

**「社区讨论」** 评论者 dhx 认为 CVSS 9.6 可能高估了现实风险,因为安全标准普遍建议把 FortiManager 这类系统隔离,仅允许管理员通过堡垒机访问其管理接口;他同时指出 FortiAnalyzer 可能更令人担忧,因为标准对这类系统是否属于特权系统往往表述模糊。其余评论多是对 Fortinet 产品体验的个人抱怨,并非对本次漏洞的技术分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2026-70468/">CVE-2026-70468: FortiManager Auth Bypass Vulnerability</a></li>
<li><a href="https://www.rescana.com/post/fortinet-fortimanager-cve-2026-147577-flaw-exploited-to-run-commands-without-logging-in-upgrade-now">Fortinet FortiManager Flaw Exploited to Run Commands Without ...</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2026-22575/">CVE-2026-22575: Fortinet FortiManager Auth Bypass Vulnerability</a></li>

</ul>
</details>

**标签**: `#Fortinet`, `#FortiManager`, `#authentication-bypass`, `#actively-exploited-vulnerability`, `#network-security`

---

<a id="item-tech-news-8"></a>
### [博文呼吁：互联网换用新密码算法时，别让 NSA 来挑](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

Hacker News 上的一篇博文认为，互联网向新一代（很可能是后量子）密码算法迁移时，不应直接依赖美国国家安全局（NSA）认可的算法。文章标题的核心主张是，企业应参考独立密码学家最信任的方案，而不只看 NSA 的清单。但本次未提供文章正文，其技术论证和证据无法核实，只能判断这是一篇观点性文章。

hackernews · charlieok · 12月9日 18:16 · [社区讨论](https://news.ycombinator.com/item?id=50826306)

**「背景:加密算法替换之争」** 文章的核心论点是:互联网所依赖的加密正在出现裂缝,文中认为 AI 是原因之一,替代算法应选择经公开审查、最强的方案,而不是仅采用 NSA 认可的清单。文章还指出,替换整个经济体系所依赖的密码学既缓慢又昂贵,因此现在就留出尽可能大的安全余量,比日后每当新 AI 模型发现一个弱点就逐个替换算法要便宜得多。讨论中常被提及的先例是 DES:有评论者称,NSA 对其 56 位密钥的削弱是公开的,而 NSA 给出的 S 盒后来被证明能抵御差分密码分析。上述说法来自文章摘要和评论,正文本身未能获取,具体技术论证尚无法核实。

**「社区讨论」** 评论区在 NSA 的可信度上有分歧：有人提到 DES 的例子，称 NSA 提供的 S 盒后来被证明能抵御差分密码分析，而 56 位密钥的弱点则是公开存在的；也有人认为 NSA 要顾及对手利用其引入弱点的风险。另一位评论者质疑作者并非独立密码学家，并称自己所见的学界意见都主张认真对待 NSA 的建议；还有人提议采用 ML-DSA 与 secp256k1 的混合方案，理由是比特币长期存续可以作为 secp256k1 仍然安全的间接信号。这些都是个人观点，不是已证实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://soghoian.net/blog/internet-needs-new-locks/">The Internet Needs New Locks . Don&#x27;t Let NSA Pick Them.</a></li>
<li><a href="https://t.me/hacker_news_feed/134633">Hacker News – Telegram</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#NSA`, `#encryption-standards`, `#internet-security`, `#hybrid-cryptography`

---

<a id="item-tech-news-9"></a>
### [论文称证明布尔函数对称 q 稳定性猜想在 q∈\[1/2,9\] 成立，并用 Lean 4 验证](https://arxiv.org/abs/2612.11578) ⭐️ 7.0/10

Adel Javanmard、Vahab Mirrokni 和 David P. Woodruff 据称于 2026 年 12 月 7 日在 arXiv 发布论文，声称证明了布尔函数的对称 q 稳定性猜想在 q∈\[1/2,9\]、相关系数 ρ∈\[-1,1\] 时成立。论文称相关定理已用 Lean 4 完成形式化验证，代码发布在 google-research 的 GitHub 仓库。论文还称 q=1/2 和 q=9 两个端点已无法再放宽。以上均为论文作者的自述，来源只是一条简短的转载帖，未提供证明思路，也没有说明是否经过同行评审。

telegram · zaihuapd · 12月10日 08:30

**「背景」** 这项工作属于布尔函数噪声稳定性研究。相关文献（如 arXiv:2410.10147）讨论过在给定均值下最大化噪声稳定性的问题，以及“独裁者函数”（dictator function）的局部最优性。检索到的第三方页面称，Javanmard、Mirrokni、Woodruff 等人在 2026 年 9 月前后参与了“最具信息量布尔函数”（Courtade–Kumar）猜想的独立证明之一，并公开了 Lean 代码。不过，这些页面没有说明本次 q 稳定性结果与该猜想的直接关系，该页面本身也未经独立核实。

**「影响」** 若结论成立，从事布尔函数分析和噪声稳定性研究的人员可以直接引用一个覆盖 q∈\[1/2,9\] 的结果，并明确该范围的两个端点已无法放宽。由于代码已公开，读者可以在本地用 Lean 4 复现检查，而不必只依赖人工审阅。但在核对形式化陈述是否与原猜想完全一致之前，建议先谨慎引用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.teapawt.org/mirrokni">Vahab Mirrokni (@ mirrokni ) | teapawt</a></li>
<li><a href="https://vibemathed.com/problem/courtade-kumar-conjecture">The Courtade-Kumar conjecture : dictators are the most informative...</a></li>
<li><a href="https://arxiv.org/html/2410.10147">Local Optimality of Dictator Functions with Applications to...</a></li>

</ul>
</details>

**标签**: `#Lean 4`, `#formal verification`, `#Boolean functions`, `#q-stability conjecture`, `#theoretical computer science`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储加息 25 个基点，沃什暗示 2027 年或再加息](https://www.cnbc.com/2026/12/09/fed-rate-decision-warshs-press-conference-takeaways.html) ⭐️ 8.0/10

美联储周三如市场预期加息 25 个基点（0.25 个百分点）。据 CNBC 报道，主席沃什的表态被解读为 2027 年可能再加息两次，甚至三次。

rss · CNBC Finance · 12月9日 22:10

**「背景」** “点阵图”是美联储官员用圆点标出各自对未来利率预期的图表,是美联储向市场传递政策意图的传统方式;沃什已拒绝提交自己的预测,并公开批评这类沟通做法。美联储在制度上独立于白宫,但据 CNBC 报道,特朗普的助手在本次会议前曾致信多位理事,要求降息。

**「影响」** 若 2027 年继续加息，借贷成本可能保持在较高水平，而部分市场人士已将当前情形与 2018 年的加息周期相比较，担心加息会拖累市场。

**标签**: `#Federal Reserve`, `#interest rate hike`, `#monetary policy`, `#Kevin Warsh`, `#inflation`

---