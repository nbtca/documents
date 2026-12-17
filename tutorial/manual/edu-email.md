---
order: 5
maintainers:
  - user: LazuliKao
    since: 2025-12
---
# 教育邮箱用途

教育邮箱是学校在教育网域名（`.edu.cn`）下发给在校生的邮箱。厂商没法逐个核验学籍，于是把“能收到教育域名的邮件”当作学生身份的凭证，这是各类学生优惠认证的基本原理，也是这个邮箱最大的价值。

本文讲[浙大宁波理工学院](/concepts/school)的邮箱怎么注册，以及实测和核实过的用途。

## 宁理的教育邮箱

学校邮箱在 [宁理邮箱](https://mail.nbt.edu.cn/)。点“用户自注册”，输入学号等身份信息。如果提示已注册，改走“忘记密码”按指引重置。

<Figure src="/media/2026/12/cae85ace-1135-4eea-ad35-15b09c61d7bb.webp" alt="宁理邮箱登录页" />

“用户自注册”指向的是校内地址 `10.80.96.15`，在校外打不开。连上校园网并完成[网页认证](/concepts/campus-network-auth)以后，校内地址都能访问，再回来点注册，填写学号、姓名和证件号。

注册后有三个地址指向同一个账户：

- `你的学号@nbt.edu.cn`
- `你的学号@nit.zju.edu.cn`
- `你的学号@nit.net.cn`

<Figure src="/media/2026/12/71482c0c-3ad4-4296-abc8-01c7c770882c.webp" alt="邮箱设置里的三个地址" />

三个地址是同一个收件箱，发到哪个都只收到一封。学校图书与信息技术中心的[启用新域名通知](https://lib.nbt.edu.cn/shownew/showdetail.php?id=2548)写明了这一点。

前两个是 `edu.cn` 结尾，厂商认这两个。第三个不是教育域名，认证时用不上。

同一个账户，各厂商认的域名不一样，一个被拒就换另一个重试：

| 服务 | 认的域名 | 记录 |
| --- | --- | --- |
| JetBrains | `@nbt.edu.cn` | 2026-12-05 实测，直接通过 |
| Azure for Students | `@nit.zju.edu.cn` | 2026-12-05 实测直接激活，显示无资格时过几天再看 |
| GitHub Education | `@nbt.edu.cn` | 域名被接受，但只用邮箱过不了，要交学籍材料 |

这套邮箱由网易企业邮箱托管。登录页底部写明由学校信息技术中心管理，页面上带的是网易企业邮的客户端下载和帮助链接。邮箱毕业后不会停用，可以一直用下去。

## 常见用途

开发工具有 JetBrains 全家桶和 GitHub Student Developer Pack，后者包含 Copilot。云服务有 Azure for Students 和阿里云学生券。办公和数据分析有 Microsoft 365 教育版、Tableau 和 Origin，做实验报告、课程作业都用得上。设计和工程软件有 Figma 教育版和 Autodesk 教育版。笔记和文档类有 Notion 教育版和扫描全能王。下文逐个讲怎么领。

Apple 教育优惠、Apple Music 学生价（每月 5 元）、京东校园、网易云学生会员走的是学信网或学生证，不依赖教育邮箱，本文不展开。[Unity 学生版](https://unity.com/products/unity-student)也一样，官方写明不需要学校邮箱，交在读材料走 SheerID 认证即可。

## 详细教程

### JetBrains 全家桶

JetBrains 给符合条件的学生和教师免费的全家桶许可证，包含 IntelliJ IDEA、PyCharm、WebStorm、CLion 等。许可一次 1 年，在读期间每年续期，到期前两周会收到邮件提醒。许可范围见 [JetBrains 学生授权页面](https://www.jetbrains.com/community/education/#students)。

1. 打开 [JetBrains 学生授权页面](https://www.jetbrains.com/community/education/#students)
2. 用 `@nbt.edu.cn` 注册 JetBrains 账号
3. 按页面指引完成验证

2026-12-05 实测，`@nbt.edu.cn` 可以直接通过验证，不用交学生证。

教育许可只能用于学习和学术研究，兼职、实习的工作项目不能用，见 [JetBrains 授权说明](https://sales.jetbrains.com/hc/en-gb/articles/11564854623378-I-m-a-student-and-I-work-part-time-Can-I-use-my-free-educational-license-for-my-work-apprenticeship-or-internship-projects)。毕业后买个人版可以打六折，见 [毕业优惠说明](https://sales.jetbrains.com/hc/en-gb/articles/11564686450322-Are-there-any-special-offers-for-students-upon-graduation)。

### GitHub Student Developer Pack

学生身份认证的详细步骤（学信网证明、翻译、拍照等），另见 [GitHub Education 认证指南](/tutorial/manual/github-education-verification)。

认证通过后，GitHub Student Developer Pack 提供一批开发工具和服务的免费或优惠权限。到 [Pack 页面](https://education.github.com/pack) 逐个领取，常见的几项：

| 权益 | 内容 | 额外条件 |
| --- | --- | --- |
| GitHub Copilot Student | 代码补全不限量，另有一份 AI 额度用于 Chat 和 Agent，模型只能自动选择 | 无 |
| GitHub Codespaces | 免费使用 Pro 档额度 | 无 |
| Namecheap | `.me` 域名 1 年，外加 1 年 SSL 证书 | 无 |
| Name.com | `.app`、`.dev`、`.live` 等后缀任选一个免费域名 | 账户邮箱不能和别人重复 |
| Heroku | 每月 13 美元额度，共 24 个月 | 年满 18 岁，要绑信用卡或借记卡，超出额度会扣费 |
| MongoDB Atlas | 50 美元额度，外加一次免费认证考试 | 要绑信用卡或 PayPal，兑换码 90 天内不用会过期 |
| 1Password | 免费 2 年，含开发者工具 | 到期后不再免费 |
| Educative / Boot.dev | 6 个月 / 3 个月 | 无 |

子项每年有增减，表中内容按 2026 年 12 月的 Pack 页面整理，以你登录后看到的为准。Heroku 的条件见 [Heroku 学生页面](https://www.heroku.com/github-students)，MongoDB 的条件见 [MongoDB 学生页面](https://www.mongodb.com/students)。

1. 在 GitHub 个人设置的 Emails 里添加 `@nbt.edu.cn`，并点邮件里的链接完成验证
2. 把个人资料填完整，至少写上姓名和简介
3. 打开 [GitHub Education](https://education.github.com/pack)
4. 点“Get your Pack”，按指引提交申请

官方文档列了四种可接受的材料：带注册日期的学生证、课程表、成绩单、在读证明，见 [Apply to GitHub Education as a student](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)。

同一页还有一条规则：如果系统发现你学校近期的申请人用学校邮箱通过了验证，后来的申请人也必须用学校邮箱。申请页要求填学校邮箱的话，先把它加进去并验证。

2026-12-05 实测只靠教育邮箱无法直接通过。用学信网生成中文学籍证明，浏览器翻译成英文，在校内网络下用手机拍电脑屏幕，连照片一起提交可以通过。直接上传截图容易提示重复，没通过的话隔几分钟换一种方式重交。

### Azure for Students（微软云服务）

Azure for Students 是微软给全日制在校学生的免费云服务订阅。开通后有 100 美元额度，12 个月内有效，不用信用卡。快满一年时微软会发邮件提醒，重新申请一次就能续期，额度恢复到 100 美元。额度用完或到期又没续期的话，部署的资源会被停用。条款见 [Azure for University Students 的条款页](https://azure.microsoft.com/en-us/pricing/offers/ms-azr-0170p/)。

1. 打开 [Azure for Students](https://azure.microsoft.com/en-us/free/students/)，点 `Start free`
2. 用 `@nit.zju.edu.cn` 注册或登录
3. 按指引完成验证

<Figure src="/media/2026/12/8b76b2c7-ebfa-4cb6-b5c6-d4888f92d1d4.webp" alt="Azure for Students 申请页" />

2026-12-05 实测直接激活成功。如果第一次填完信息后显示没有资格，不要慌，过几天或一周后再登录看看，可能就激活了。

<Figure src="/media/2026/12/cf01e256-2fe3-4a85-8493-b76ae597000a.webp" alt="Education → Software 页面的截图" />

订阅有效期间，Azure 门户 Education 页面的 Software 一栏可以免费下载 Windows Server、SQL Server、Visio Professional 等软件，其中 Windows Server 带正版激活码。微软写明这些软件只能用于学习、非商业研究和开发测试，不能拿去跑正式业务，见 [Azure for Education 常见问题](https://learn.microsoft.com/en-us/azure/education-hub/faq)。剩余额度在 [Azure Sponsorships](https://www.microsoftazuresponsorships.com/) 查看。

### 阿里云

阿里云的大学生优惠叫“云工开物”。通过阿里云学生认证的高校在校生，每 12 个月可以领一张 300 元优惠券，自领取之日起 1 年内有效，到期作废。券每天数量有限，先到先得。只能抵扣部分公共云产品，不能买域名、虚拟主机和云市场产品，也不能和其他优惠券同时用。规则见 [云工开物](https://university.aliyun.com/)页面里的“活动规则”一节。

1. 访问 [云工开物](https://university.aliyun.com/)
2. 完成学生认证，入口以页面要求为准

<Figure src="/media/2026/12/b615e240-4292-4094-b153-f59a389619ac.webp" alt="阿里云学生认证 300 元抵扣金" />

300 元是余额形式，花多少扣多少。实测可以用来抵扣阿里云百炼大模型 API 调用，也可以买一年 2C0.5G 的海外服务器。能抵扣哪些产品会随时调整，下单前先在结算页确认。

### Microsoft 365 教育版

微软给教育邮箱提供免费的 Office 365 A1，包含网页版的 Word、Excel、PowerPoint、OneNote 和 Outlook。A1 不含完整的桌面版 Office，桌面版要学校购买 A3 等付费方案。在读期间可以一直用，资格随时可能被重新核验。条款见 [Microsoft 365 教育版](https://www.microsoft.com/en-us/education/products/office)。

1. 打开 [Microsoft 365 教育版](https://www.microsoft.com/en-us/education/products/office)，点 `Get started for students`
2. 填 `@nbt.edu.cn`，按指引完成验证

能不能领要看学校在微软那边有没有给学生开通。`nbt.edu.cn` 和 `nit.zju.edu.cn` 两个域名都已经接入了微软，但学生能否用它们领到 A1、能否装桌面版，有待实测补充。

### Tableau

Tableau 给全球在读学生免费的 Tableau Desktop 和 Tableau Prep 许可，一次 1 年，在读期间可以续期，做数据可视化课程作业常用。申请入口见 [Tableau for Students](https://www.tableau.com/academic/students)。

申请表里填学校邮箱，组织填学校名称，职位选 Student。学校邮箱过不了的话，可以上传学生证、在读证明等材料。审核通过后，许可证密钥会发到邮箱。

### Origin 学习版

Origin 是理工科画图和数据分析常用的软件。OriginLab 给中国等部分国家的全日制学生免费的 OriginPro 学习版，条件是有学校邮箱。资格见 [OriginPro 学习版](https://www.originlab.com/OriginProLearning.aspx)。

学习版一次 6 个月，绑定一台电脑，每个项目最多打开 12 个窗口，超出的窗口会保存但打不开。写课程实验报告够用，做毕业设计这类大项目可能会碰到窗口上限。官方写明这是限时活动，申请前以页面为准。

### Figma 教育版

Figma 给在校学生和教师免费的教育版，大学生拿到的是 Professional 档，学生一次 1 年，到期仍符合条件就重新申请。资格见 [Figma for Education](https://help.figma.com/hc/en-us/articles/360041061214-Figma-for-Education)。

1. 用 `@nbt.edu.cn` 注册或登录 Figma，账户邮箱就是认证用的邮箱
2. 按 Figma for Education 帮助页里的申请入口，走 SheerID 认证
3. 认证时关掉 VPN，邮箱域名要和填写的学校对得上

认证通过后再改账户邮箱，教育资格会被撤销。官方还写明教育版只在部分地区开放，没有列出名单。2026-12-16 用 `@nbt.edu.cn` 登录 Figma 实测，教育版申请页提示当前地区暂不支持教育计划，无法继续申请，所以还不能确认这个域名能否通过认证。

### Autodesk 教育版

Autodesk 给符合条件的学生和教师免费的教育许可证，AutoCAD、Revit、Maya、Fusion 等都在内，一次 1 年，到期前 30 天会发邮件提醒，在读期间每年重新认证。资格和步骤见 [Autodesk 学生手册](https://www.autodesk.com.cn/support/account/education/students-educators/students-guide)。

2026-12-05 实测通过，认证由 SheerID 审核。申请前先检查 Autodesk 账户里的姓名，要和学生证上的一致，否则容易被要求补交材料。需要补交时，上传学生证或在读证明。

### Notion 教育版

Notion 的个人教育版对单人工作区免费，官方说明见 [Get the Education Plan for students and teachers](https://www.notion.com/help/notion-for-education)。申请有三个前提：

- 学校在 WHED（世界高等教育数据库）名单里
- 登录用的是学校邮箱，而且是账户的**主邮箱**，作为附加地址加进去不算。Notion 不接受学生证等其他材料
- 每年用学校邮箱重新验证一次，到期前会提醒

1. 在电脑网页版或桌面客户端，用 `@nbt.edu.cn` 注册或登录 Notion，手机 App 里领不了
2. 打开侧边栏的 `Settings`，点 `Upgrade plan`
3. 点 `Get free education plan`，学校能被识别就会自动升级

提示邮箱后缀未被收录，就换 `@nit.zju.edu.cn` 再试。拿到以后，方案页的当前方案会显示“教育 Plus 版”。

<Figure src="/media/2026/12/6ab13932-a930-46eb-bcd9-7ff3fe1fa475.webp" alt="Notion 方案页显示教育 Plus 版" />

不要再点方案页里 Plus、商业版或企业版的“升级”，官方写明升级会永久终止这个工作区的教育资格。

### 扫描全能王

扫描全能王（CamScanner）在本文早先引用的用户指南里写过“.edu 等后缀教育邮箱注册，专享更多服务”。这个页面现在已经跳转到官网首页。

2026-12-14 实测，用教育邮箱登录后获得会员权益。会员有 10 GB 云空间，扫描件自动同步到云端；没有广告；证件模式支持多种复印件格式，身份证、护照可以正反面拼到一页；PDF 工具能加密、添加电子签名，分享出去不带水印；拍图识字把图片里的文字转成可编辑文本；拼图模式适合把多张发票、票据拼成一页；还能把 PDF 转成 Word，对着纸质表格拍照直接转成 Excel。

## 收信与安全

- 教育邮箱是实名身份，学号写在地址里。拿它注册第三方服务，等于把学号交给对方。
- 收到“学生认证”“账号异常”一类的邮件，先看发件域名再点链接。
- 不要把邮箱借给别人做认证。认证绑定的是你的学籍，借出去等于让别人冒用你的学生身份。
