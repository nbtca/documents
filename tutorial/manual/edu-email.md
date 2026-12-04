---
order: 5
maintainers:
  - user: LazuliKao
    since: 2025-12
---
# 教育邮箱用途

教育邮箱是学校在教育网域名（`.edu.cn`）下发给在校生的邮箱。厂商没法逐个核验学籍，于是把“能收到教育域名的邮件”当作学生身份的凭证，这是各类学生优惠认证的基本原理，也是这个邮箱最大的价值。

本文讲宁理的邮箱怎么注册，以及实测和核实过的用途。

## 宁理的教育邮箱

学校邮箱在 [宁理邮箱](https://mail.nbt.edu.cn/)。点“用户自注册”，输入学号等身份信息。如果提示已注册，改走“忘记密码”按指引重置。
<Figure src="/media/2026/12/cae85ace-1135-4eea-ad35-15b09c61d7bb.webp" alt="登录界面" />

“用户自注册”指向的是校内地址 `10.80.96.15`，在校外打不开。第一次注册要连校园网，或者先连学校的 VPN。

注册后有三个地址指向同一个账户：

- `你的学号@nbt.edu.cn`
- `你的学号@nit.zju.edu.cn`
- `你的学号@nit.net.cn`

三个地址共用一个邮箱空间，发给其中任何一个，另外两个也能收到，只收到一封。学校图书与信息技术中心的[启用新域名通知](https://lib.nbt.edu.cn/shownew/showdetail.php?id=2548)写明了这一点。

前两个是 `edu.cn` 结尾，厂商认这两个。第三个不是教育域名，认证时用不上。

同一个账户，各厂商认的域名不一样，一个被拒就换另一个重试：

| 服务 | 认的域名 | 记录 |
| --- | --- | --- |
| JetBrains | `@nbt.edu.cn` | 2026-12-5 实测，直接通过 |
| Azure for Students | `@nit.zju.edu.cn` | 实测通过，第一次填完显示无资格，过几天再看 |
| GitHub Education | `@nbt.edu.cn` | 不能直接通过，要交学籍材料 |

这套邮箱由网易企业邮箱托管。登录页底部写明由学校信息技术中心管理，页面上带的是网易企业邮的客户端下载和帮助链接。

## 常见用途

- **开发工具**：JetBrains 全家桶、GitHub Student Developer Pack（含 Copilot）
- **云服务**：Azure for Students、阿里云学生券
- **工业软件**：Autodesk 教育版
- **笔记与文档**：Notion 教育版、扫描全能王

Apple 教育优惠、Apple Music 学生价（¥5一个月）、京东校园、网易云学生会员走的是学信网或学生证，不依赖教育邮箱，本文一笔带过。

## 详细教程

### JetBrains 全家桶

- **用途**

JetBrains 给符合条件的学生和教师免费的全家桶许可证，包含 IntelliJ IDEA、PyCharm、WebStorm、CLion 等，每年续期。许可范围见 [JetBrains 学生授权页面](https://www.jetbrains.com/community/education/#students)。

- **步骤**

1. 打开 [JetBrains 学生授权页面](https://www.jetbrains.com/community/education/#students)
2. 用 `@nbt.edu.cn` 注册 JetBrains 账号
3. 按页面指引完成验证

- **实测** `@nbt.edu.cn` 结尾的邮箱可以直接通过验证，不用交学生证。

### 扫描全能王

- **用途**

扫描全能王（CamScanner）在 App 内使用教育邮箱登录即可。官方使用指南写着 “.edu 等后缀教育邮箱注册，专享更多服务”，见 [扫描全能王用户指南](https://v3.camscanner.com/user/guide)。

### GitHub Student Developer Pack

学生身份认证的详细步骤（学信网证明、翻译、拍照等），另见 [GitHub Education 认证指南](/tutorial/manual/github-education-verification)。

认证通过后，GitHub Student Developer Pack 提供一批开发工具和服务的免费或优惠权限。到 [Pack 页面](https://education.github.com/pack) 逐个领取，常见的几项：

| 权益 | 内容 | 额外条件 |
| --- | --- | --- |
| GitHub Copilot Student | 代码补全不限量，连带有限的 Chat 与 Agent 额度 | 无 |
| GitHub Codespaces | Pro 档每月 180 核时、20 GB 存储 | 无 |
| DigitalOcean | 200 美元额度 | 充 5 美元激活，要外币卡或 PayPal |
| Namecheap / Name.com | `.me`、`.app`、`.dev` 首年免费 | 无 |
| Heroku | 每月 13 美元，共 24 个月 | 必须绑卡，超额实扣 |
| MongoDB Atlas | 50 美元额度 | 要卡或 PayPal |
| 1Password | 个人版 1 年 | 注意次年续费 |
| Educative / Boot.dev | 6 个月 / 3 个月 | 无 |

子项每年有增减，以你登录后看到的 Pack 页面为准。

- **步骤**

0. 在 GitHub 个人设置的 Emails 里添加 `@nbt.edu.cn` 并完成验证。顺手把个人简介写一点，让账号看起来像真人在用。
1. 打开 [GitHub Education](https://education.github.com/pack)
2. 用教育邮箱登录或注册 GitHub 账号
3. 点 “Get your Pack”，按指引提交申请

官方文档列了四种可接受的材料：带注册日期的学生证、课程表、成绩单、在读证明，见 [Apply to GitHub Education as a student](https://docs.github.com/en/education/about-github-education/github-education-for-students/apply-to-github-education-as-a-student)。

同一页还有一条规则：如果系统发现你学校近期的申请人用学校邮箱通过了验证，后来的申请人也必须用学校邮箱。申请页要求填学校邮箱的话，先把它加进去并验证。

- **实测**
  
  无法直接通过，用学信网生成中文学籍证明，浏览器翻译成英文，在校内网络下用手机拍电脑屏幕，连照片一起提交可以通过。直接上传截图容易提示重复，没通过的话隔几分钟换一种方式重交。

### Azure for Students（微软云服务）

- **用途**

Azure for Students 是微软给在校学生的免费云服务订阅。每年有 100 美元的免费额度，要在头 12 个月内用完，不用信用卡。激活一年后，最后一个月会提示续期，续期后余额恢复 100 美元。条款见 [Azure for University Students 的条款页](https://azure.microsoft.com/en-us/pricing/offers/ms-azr-0170p/)，申请入口见 [Azure for Students](https://azure.microsoft.com/en-us/free/students/)。

教育栏里还有多个 `Windows Server` 版本的激活码，属于正版，有需要可以取用。

<Figure src="/media/2026/12/8b76b2c7-ebfa-4cb6-b5c6-d4888f92d1d4.webp" alt="Azure网页界面" />

- **步骤**

1. 打开 [Azure for Students](https://azure.microsoft.com/en-us/free/students/)
2. 用 `@nit.zju.edu.cn` 注册或登录
3. 按指引完成验证

第一次填完各种信息后如果显示没有资格，不要慌，可以过几天或一周后再登录看看，可能就激活了。

### Autodesk 教育版

- **用途**
  
Autodesk 给符合条件的学生和教师免费的教育许可证，AutoCAD、Revit、Maya、Fusion 等都在内，一次 1 年，到期再续。资格和步骤见 [Autodesk 学生手册](https://www.autodesk.com.cn/support/account/education/students-educators/students-guide)。

- **步骤**

认证走 SheerID，用教育邮箱通常能自动过，过不了就上传学生证或在读证明。

### 阿里云

- **用途**

阿里云的大学生优惠，每年可以拿到 300 元代金券，用于购买指定云服务器等服务。规则见 [云工开物](https://university.aliyun.com/)页面里的“活动规则”一节：通过学生认证的中国高校学生，每 12 个月可以领一张，有效期 1 年，只能抵扣部分公共云产品。

<Figure src="/media/2026/12/b615e240-4292-4094-b153-f59a389619ac.webp" alt="阿里云学生认证300元抵扣金" />

- **步骤**

1. 访问 [https://university.aliyun.com](https://university.aliyun.com/)
2. 完成学生认证，入口以页面要求为准

- **实测**

  300 元是余额形式，花多少扣多少，可以用来抵扣阿里云百炼大模型 API 调用，也可以买一年 2C0.5G 的海外服务器，国内服务器一年似乎要加几十元。券不是现金，下单前先在结算页确认能不能抵扣。

### Notion 教育版

- **用途**

Notion 的个人教育版对单人工作区免费，官方说明见 [Get the Education Plan for students and teachers](https://www.notion.com/help/notion-for-education)。三个前提：

- 学校在 WHED 名单里
- 登录用的是学校邮箱，而且是账户的**主邮箱**，作为附加地址加进去不算
- 每个学年重新验证一次

- **步骤**

1. 用 `@nbt.edu.cn` 注册或登录 Notion
2. 打开 `Settings` → `Plans` → `Education`
3. 点 `Get free Education plan`

提示邮箱后缀未被收录，就换 `@nit.zju.edu.cn` 再试。

<Figure src="/media/2026/12/437c8a47-84f5-467e-8fab-5b370f847f5b.webp" alt="Notion ui界面" />

拿到以后不要升级到 Plus 或 Business，官方写明升级会永久终止这个工作区的教育资格。

<Figure src="/media/2026/12/6ab13932-a930-46eb-bcd9-7ff3fe1fa475.webp" alt="升级plus后的设置显示" />

## 收信与安全

- 教育邮箱是实名身份，学号写在地址里。拿它注册第三方服务，等于把学号和姓名交给对方。
- 重要账号的找回邮箱不要只填教育邮箱。毕业停用以后，这条找回路径会一起失效。
- 收到“学生认证”“账号异常”一类的邮件，先看发件域名再点链接。
- 不要把邮箱借给别人做认证。学校有权停用，出了事按校规处理。

## 更多待补充
