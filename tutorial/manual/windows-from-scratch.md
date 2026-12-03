---
order: 14
maintainers:
  - user: m1ngsama
    since: 2025-10
---

# 从零开始安装 Windows

本文讲怎样给一台空白电脑装上 Windows，从选版本、下载原版镜像、做启动 U 盘，到装系统，再到配网络、装驱动和常用软件。

## 选择 Windows 版本

装 Windows 11 还是 Windows 10，先看硬件。Windows 11 要求电脑有 TPM 2.0，固件是支持安全启动的 UEFI，CPU 在微软的支持列表里，内存至少 4 GB，硬盘至少 64 GB。完整要求见微软的 [Windows 11 规格](https://www.microsoft.com/zh-cn/windows/windows-11-specifications)，也可以在旧系统里运行微软的“电脑健康状况检查”应用来判断。

<Figure src="../assets/win11-setup-requirements-fail.webp" alt="Windows 11 安装程序显示“这台电脑当前不满足 Windows 11 系统要求”，原因是“该电脑必须支持安全启动”" caption="硬件不满足要求时，安装程序会停在这一页，并写出缺哪一项。" date="2026-12" />

硬件满足要求，就装 Windows 11。Windows 10 已经在 2025 年 10 月 14 日停止支持，之后只有加入扩展安全更新（ESU）计划的电脑还能收到安全更新，个人用户的 ESU 到 2027 年 10 月 12 日结束。硬件达不到 Windows 11 要求的电脑，可以先装 Windows 10 22H2 并加入 ESU，但要告诉机主，这台电脑迟早要换系统或者换硬件。

家庭版和专业版的区别在于功能。日常办公和上网用家庭版就够了。要用远程桌面、Hyper-V 或者加入域，选专业版。

::: warning 注意
只用微软官方或可信镜像站提供的原版 ISO 文件，下载后用 SHA-256 校验。来路不明的修改版镜像可能带有恶意软件，不要使用。
:::

## 下载 Windows

### 从微软官网下载 ISO 文件

首选这种方法。

1. 打开微软的下载页面：
   - Windows 11：<https://www.microsoft.com/zh-cn/software-download/windows11>
   - Windows 10：<https://www.microsoft.com/zh-cn/software-download/windows10>
2. 找到下载 ISO 的部分。在 Windows 11 页面上，它叫“下载适用于 x64 设备的 Windows 11 磁盘映像 (ISO)”。
3. 在下拉菜单里选择“Windows 11（适用于 x64 设备的多版本 ISO）”，单击“立即下载”。这个多版本 ISO 里同时有家庭版和专业版。

   <Figure src="../assets/win11-download-iso.webp" alt="微软下载页的“下载适用于 x64 设备的 Windows 11 磁盘映像 (ISO)”一节，下拉菜单选中了“Windows 11（适用于 x64 设备的多版本 ISO）”，下面是“立即下载”按钮" caption="用 Arm 电脑的话，这一节里有指向 Arm64 版 ISO 的链接。" date="2026-12" />
4. 语言选择“简体中文”，单击“确认”。

   <Figure src="../assets/win11-download-language.webp" alt="“选择产品语言”一节，下拉菜单选中了“简体中文”，下面是“确认”按钮" caption="语言要和以后安装时选的语言一致。" date="2026-12" />
5. 单击页面给出的下载链接。ISO 文件通常有 4 到 6 GB。

::: info 注
在 Windows 电脑上打开 Windows 10 的下载页面，页面只提供媒体创建工具，没有 ISO 下载链接。按 `F12` 打开开发者工具，把 User Agent 改成 iPad 或 macOS，再刷新页面，就会出现 ISO 下载选项“Windows 10（多版本 ISO）”。
:::

### 用媒体创建工具

媒体创建工具（Media Creation Tool）是微软的官方工具，能下载镜像，也能直接做启动 U 盘。

::: warning 注意
媒体创建工具写入 U 盘时，会清空 U 盘里的所有数据。开始前，先备份 U 盘里的东西。
:::

1. 在上面的下载页面，找到“创建 Windows 11 安装媒体”或“创建 Windows 10 安装媒体”，单击下面的“立即下载”。同一页面上的“Windows 11 安装助手”只能升级当前这台电脑，做不了 U 盘，不要下错。

   <Figure src="../assets/win11-media-creation-tool.webp" alt="微软下载页的“创建 Windows 11 安装媒体”一节，说明文字下面注明媒体创建工具不能为 Arm 电脑创建安装媒体，最下面是“立即下载”按钮" caption="媒体创建工具只能做 x64 电脑用的安装 U 盘。" date="2026-12" />
2. 运行下载的 `MediaCreationTool.exe`，接受许可条款。
3. Windows 10 的工具会先问你要做什么，选择“为另一台电脑创建安装介质”。
4. 选择语言、版本和体系结构。体系结构一般选 64 位。
5. 选择介质。选“U 盘”会直接写入 U 盘，U 盘至少要有 8 GB。选“ISO 文件”会把镜像存到本地，以后再写入 U 盘。

### 用第三方镜像站

微软官网下载太慢时，可以去下面这些收录原版镜像的站点下载：

- HelloWindows：<https://hellowindows.cn/>，页面上给出了 SHA-256 校验值。
- MSDN, I Tell You（ITELLYOU）：旧站 <https://msdn.itellyou.cn/>，新站 <https://next.itellyou.cn/>。

::: warning 注意
从微软以外的渠道下载镜像，必须校验 SHA-256。校验值和镜像站给出的完全一致，才能用这个镜像。
:::

校验方法：

1. 在 PowerShell 里运行下面的命令，把路径换成镜像的实际路径：

   ```powershell
   Get-FileHash "C:\路径\你的镜像.iso" -Algorithm SHA256
   ```

2. 把输出的哈希值和镜像站给出的 SHA-256 值逐位对比。

### 用 Visual Studio 订阅

如果你有 Visual Studio 订阅（以前叫 MSDN 订阅），登录 <https://my.visualstudio.com/Downloads> 就能下载各个版本的 Windows 镜像，包括企业版和 LTSC 版。有些高校通过校园协议提供这种订阅，可以问问学校信息中心。

## 制作启动 U 盘

启动 U 盘就是写入了 Windows ISO 的 U 盘，电脑可以从它启动，运行安装程序。你需要一个至少 8 GB 的 U 盘，USB 3.0 或更新的写得更快，再准备好下载的 ISO 文件。

::: warning 注意
写入 ISO 会清空 U 盘里的所有数据。开始前，先备份 U 盘里的东西。
:::

### 用 Rufus

首选这种方法。Rufus 是免费、开源的启动 U 盘制作工具，需要 Windows 8 或更新的系统才能运行。

1. 从 <https://rufus.ie/zh/> 下载 Rufus。便携版不用安装。
2. 插上 U 盘，运行 Rufus。
3. 在“设备”里选择你的 U 盘。
4. 在“引导类型选择”旁单击“选择”，选中 Windows ISO 文件。
5. 选择“分区类型”和“目标系统类型”。现在的电脑一般用 UEFI 启动，选 `GPT` 和 `UEFI (非 CSM)`。装 Windows 11 必须这样选。只有很老、只支持传统 BIOS 的电脑，才选 `MBR` 和 `BIOS (或 UEFI-CSM)`。
6. “文件系统”保持默认的 NTFS。
7. 单击“开始”。写入一般要 5 到 15 分钟。

单击“开始”后，Rufus 会弹出“Windows 用户体验”对话框，可以勾选下面这些选项：

- 移除对 4GB+ 内存、安全引导和 TPM 2.0 的要求
- 移除对登录微软账户的要求
- 创建一个使用此用户名的本地账号
- 禁止数据收集 (跳过隐私设置)

第二、三项可以在安装时跳过联网和微软账户，见[跳过 Windows 11 的联网和微软账户要求](#跳过-windows-11-的联网和微软账户要求)。

::: info 注
第一项能让 Windows 11 装在不满足硬件要求的电脑上，但微软不支持这样做，也不保证这些电脑能收到更新，包括安全更新。勾选之前，先告诉机主这一点。
:::

### 用 Ventoy

一个 U 盘要放好几个镜像时，用 Ventoy。Ventoy 是开源工具，把它装到 U 盘上以后，直接把 ISO 文件复制进去就能启动。一个 Ventoy U 盘可以同时放 Windows 10、Windows 11 和 PE 系统，维修时不用反复重写 U 盘。

1. 从 <https://www.ventoy.net/cn/download.html> 下载 Ventoy。
2. 运行 `Ventoy2Disk.exe`，选择你的 U 盘。
3. U 盘没装过 Ventoy，单击“安装”。装过的，单击“升级”。
4. 装好后，U 盘会分成两个分区。把 Windows ISO 文件复制到大的那个分区。

从这个 U 盘启动时，Ventoy 会列出所有 ISO 文件，选择要用的那个就行。

### 用媒体创建工具写入

如果下载镜像时用的是媒体创建工具，并且在最后一步选了“U 盘”，U 盘已经做好了，不需要别的工具。

### 检查启动 U 盘

1. 在文件资源管理器里打开 U 盘。
2. 用 Rufus 或媒体创建工具做的 U 盘里应该有 `setup.exe`。用 Ventoy 做的，应该能看到你复制进去的 ISO 文件。
3. 分区类型选的是 GPT 时，U 盘里还应该有 `EFI` 文件夹。
4. 手边有虚拟机的话，可以在虚拟机里试试 U 盘能不能启动。

## 安装 Windows

安装分四步：从 U 盘启动，运行安装程序，分区，完成初始设置（OOBE）。

### 第一步：从 U 盘启动

1. 把启动 U 盘插到要装系统的电脑上。
2. 开机，出现厂商标志时连续按启动菜单键。联想和戴尔一般是 `F12`，华硕是 `Esc`，惠普是 `F9`。其他厂商见[各厂商笔记本 BIOS、Boot Manager 与一键恢复入口](/repair/bios-keys)。
3. 在启动菜单里选择你的 U 盘。它通常显示为 U 盘的品牌名，或者 `UEFI: USB xxx`。
4. 用的是 Ventoy U 盘的话，在 Ventoy 菜单里选择 Windows ISO 文件。

启动菜单里找不到 U 盘时：

1. 确认 U 盘插好了。
2. 进入 BIOS，关闭 Secure Boot（安全启动）。
3. U 盘的分区类型是 GPT 时，把启动模式改成 UEFI。
4. 保存设置，重启，再打开启动菜单。

### 第二步：运行安装程序

从 U 盘启动后，屏幕上会出现 Windows 安装程序。下面是 Windows 11 安装程序的步骤：

1. 在“选择语言设置”页面，“要安装的语言”和“时间和货币格式”都选“简体中文(中国大陆)”，单击“下一步”。

   <Figure src="../assets/win11-setup-language.webp" alt="Windows 11 安装程序的“选择语言设置”页面，“要安装的语言”和“时间和货币格式”都是“简体中文(中国大陆)”" caption="安装程序的第一页。" date="2026-12" />
2. 在“选择键盘设置”页面，选择“微软拼音”或“美式键盘”，单击“下一步”。
3. 在“选择安装选项”页面，选择“安装 Windows 11”，勾选“我同意将删除所有内容，包括文件、应用和设置”，单击“下一步”。

   <Figure src="../assets/win11-setup-install-option.webp" alt="“选择安装选项”页面，选中了“安装 Windows 11”，下方有一个“我同意将删除所有内容，包括文件、应用和设置”的复选框" caption="不勾选这个复选框，“下一步”是灰色的。" date="2026-12" />
4. 在“产品密钥”页面，有密钥就输入。没有就单击左下角的“我没有产品密钥”，装完再激活。如果电脑主板里存有密钥，这一页会自动跳过。

   <Figure src="../assets/win11-setup-product-key.webp" alt="“产品密钥”页面，中间是输入框，左下角有“我没有产品密钥”链接" caption="没有密钥时，单击左下角的链接。" date="2026-12" />
5. 如果出现“选择映像”页面，按[选择 Windows 版本](#选择-windows-版本)一节选家庭版或专业版。选的版本要和机主的授权一致，否则装完激活不了。

   <Figure src="../assets/win11-setup-edition.webp" alt="“选择映像”页面，列表里有 Windows 11 家庭版、家庭单语言版和专业版" caption="没有输入密钥时，会让你在这里选版本。" date="2026-12" />
6. 在“适用的声明和许可条款”页面，单击“接受”。

Windows 10 的安装程序界面不同。选完语言后单击“现在安装”，输入或跳过密钥，接受许可条款，再选择“自定义：仅安装 Windows（高级）”。

### 第三步：分区

::: warning 注意
删除分区会清除分区上的所有数据。开始前，确认重要数据都已经备份。电脑有多块硬盘时，确认你操作的是要装系统的那块。
:::

全新安装时，删掉目标硬盘上的所有分区，让安装程序自己分：

<Figure src="../assets/win11-setup-disk-unallocated.webp" alt="“选择安装 Windows 11 的位置”页面，上方是刷新、加载驱动程序、删除分区、格式化分区、创建分区等按钮，列表里只有一项“磁盘 0 未分配空间”" caption="删完所有分区后，列表里只剩一项“未分配空间”。" date="2026-12" wide />

1. 在“选择安装 Windows 11 的位置”页面，选中目标硬盘上的一个分区，单击“删除分区”。
2. 对这块硬盘上的每个分区重复第 1 步，直到只剩一项“未分配的空间”。
3. 选中“未分配的空间”，单击“下一步”。安装程序会用整块硬盘，并自动建好 EFI 系统分区等必要分区。

如果要保留 D 盘这样的数据分区，只删除原来的系统分区，也就是 C 盘以及它对应的 EFI 分区和恢复分区，其他分区不要动。然后选中删出来的“未分配的空间”继续安装。

要把一块空硬盘分成系统盘和数据盘，先选中“未分配的空间”，单击“创建分区”，输入大小再单击“应用”。安装程序会同时建好系统分区和 MSR 分区，再把新建的主分区选为安装位置。系统分区小于 52 GB 时，安装程序会提示“系统驱动器至少需要 52 GB 或更大”，不能继续安装。装完还要装软件和更新，所以建议给 100 GB 以上，也就是 102400 MB。

<Figure src="../assets/win11-setup-disk-partitions.webp" alt="“选择安装 Windows 11 的位置”页面，列表里有 200 MB 的系统分区、16 MB 的 MSR 分区、一个主分区和剩下的未分配空间，下方提示无法安装在这个分区上" caption="这台测试机的主分区只建了 40 GB，所以下方提示不能安装，单击提示可以看到原因。" date="2026-12" wide />

开始安装后，安装程序会复制文件、安装功能和更新，一般要 10 到 30 分钟，中间电脑会自动重启几次。

<Figure src="../assets/win11-setup-installing.webp" alt="蓝色背景的“安装 Windows 11”界面，写着“你的电脑将重启几次，这可能需要一点时间”和完成的百分比" caption="这时不用做任何操作，等它自己走完。" date="2026-12" />

::: warning 注意
电脑第一次重启时，拔下 U 盘。不拔的话，电脑可能又从 U 盘启动，重新进入安装程序。
:::

### 第四步：初始设置（OOBE）

装完后，屏幕上会出现初始设置界面，也就是 OOBE。

1. 地区选择“中国”。
2. 键盘布局选择“微软拼音”，跳过第二种键盘布局。
3. 到联网界面时，Windows 11 家庭版和专业版要求联网，并登录微软账户。要用本地账户的话，见下一节。
4. 设置用户名和密码。
5. 隐私设置里的位置、诊断数据、广告 ID 等选项全部关掉。

   <Figure src="../assets/win11-oobe-privacy.webp" alt="“为你的设备选择隐私设置”页面，“位置”下方的开关显示“是”" caption="每一项开关都要单击一次才会关掉。" date="2026-12" />
6. 在中国区安装时，还会出现“同意个人数据跨境传输”页面，读完后单击“下一步”。
7. 等系统配置完成，进入桌面。

### 跳过 Windows 11 的联网和微软账户要求

本地账户就能满足个人使用的需要。微软账户可以同步设置和 OneDrive，但会上传更多使用数据。

最可靠的方法是做 U 盘时就在 Rufus 里勾选“移除对登录微软账户的要求”，或者“创建一个使用此用户名的本地账号”，安装时会自动跳过联网要求。

以前常用的方法是在 OOBE 的联网界面按 `Shift + F10` 打开命令提示符，输入下面的命令再按 Enter：

```cmd
oobe\bypassnro
```

电脑重启后会再次进入 OOBE，这时联网界面会出现“我没有 Internet 连接”，单击它就能创建本地账户。

<FigureGrid>
<Figure src="../assets/win11-oobe-network.webp" alt="联网界面，只有“安装驱动程序”按钮，“下一步”是灰色的" caption="运行命令之前，不联网就不能继续。" date="2026-12" />
<Figure src="../assets/win11-oobe-network-no-internet.webp" alt="同一个联网界面，右下角多了“我没有 Internet 连接”" caption="运行命令并重启以后。" date="2026-12" />
</FigureGrid>

2026 年 12 月下载的 Windows 11 26H2 正式版镜像（版本 26300）里，这个命令仍然有效。微软在 2025 年 10 月的预览版里已经开始移除这类方法，以后的镜像可能用不了。提示找不到命令时，就改用 Rufus。

## 配置网络

新装的 Windows 经常没有网卡驱动，台式机和部分笔记本更常见。装驱动要联网，联网又要驱动，所以先解决联网问题。

进入桌面后，看任务栏右下角的网络图标。显示 Wi-Fi 图标，说明无线网卡驱动已经有了，直接连 Wi-Fi。显示有线连接图标，插上网线就行。显示红叉，或者根本没有网络图标，说明网卡驱动缺失，用下面的方法解决。

### 网卡没有驱动时

<Figure src="../assets/win11-device-manager-unknown.webp" alt="设备管理器窗口，“其他设备”下面有一串带黄色感叹号的“未知设备”" caption="没装驱动的设备显示成带黄色感叹号的“未知设备”。" date="2026-12" />

比较新的 Intel Wi-Fi 网卡（例如 AX201、AX211、BE200）、台式机上的 Realtek 2.5G 有线网卡，以及版本较老、不认识新硬件的 Windows，都经常遇到这种情况。

#### 用手机 USB 共享网络

这种方法最简单。

1. 用数据线把手机连到电脑上。
2. 在手机上打开 USB 共享网络：
   - Android：`设置` → `更多连接方式` → `USB 网络共享`。不同品牌的位置不一样。
   - iPhone：`设置` → `个人热点`，打开“允许其他人加入”。Windows 电脑上要先装好 Apple 的“Apple 设备”应用或 iTunes，否则认不出 iPhone 的网络。连上后，在 iPhone 上单击“信任”。
3. 电脑会自动识别手机网络并联网。

#### 提前准备网卡驱动

在另一台能上网的电脑上下载网卡驱动，复制到 U 盘：

1. 查清楚目标电脑的网卡型号。可以在设备管理器里看，也可以去电脑厂商官网查这台机器的规格。
2. 从网卡厂商官网下载驱动：
   - Intel 无线网卡：<https://www.intel.cn/content/www/cn/zh/download-center/home.html>
   - Realtek 网卡：<https://www.realtek.com/Download>
3. 把驱动复制到 U 盘，拿到目标电脑上安装。

#### 用离线网卡驱动工具

“驱动总裁（离线网卡版）”和“360 驱动大师网卡版”这类工具自带常见的网卡驱动，不联网也能装。维修队成员的 U 盘里最好常备一份，遇到什么机型都能用上。

### 连接校园网

大部分高校的[校园网](/concepts/campus-network-auth)要在网页上认证，或者用专用客户端登录。

用网线时，插上网线，在浏览器里随便打开一个网页，一般会自动跳到校园网认证页面，输入学号和密码登录。用无线时，先连校园 Wi-Fi（例如 `NBUT-WiFi`），再在浏览器里认证。学校要求用专用客户端的，按学校网络中心的说明下载安装。

## 安装驱动和基础组件

联网后，先装好所有硬件驱动，再装系统运行需要的基础组件。

### 安装硬件驱动

#### 从电脑厂商官网下载

首选这种方法，最安全，也最可靠。在电脑厂商的支持页面输入机型或序列号，下载对应的驱动。

| 厂商 | 驱动下载页面                                  |
| ---- | --------------------------------------------- |
| 联想 | <https://support.lenovo.com/>                 |
| 华硕 | <https://www.asus.com.cn/support/>            |
| 惠普 | <https://support.hp.com/cn-zh/drivers>        |
| 戴尔 | <https://www.dell.com/support/home/zh-cn>     |
| 宏碁 | <https://www.acer.com.cn/support.html?type=1> |
| 华为 | <https://consumer.huawei.com/cn/support/>     |
| 小米 | <https://www.mi.com/service/notebook>         |

按下面的顺序安装：

1. 芯片组驱动（Chipset）。它是主板芯片组的基础驱动，影响系统是否稳定。
2. 显卡驱动（Graphics）。Intel 或 AMD 集成显卡的驱动从 Intel 或 AMD 官网下载。独立显卡的驱动从 NVIDIA（<https://www.nvidia.cn/drivers/>）或 AMD（<https://www.amd.com/zh-cn/support/download/drivers.html>）官网下载。
3. 声卡驱动（Audio）。一般是 Realtek 的，从电脑厂商官网下载。
4. 触控板驱动（Touchpad）。笔记本要装，不装的话触控板手势用不了。
5. 蓝牙驱动（Bluetooth）。要连蓝牙耳机、鼠标时装。
6. 其他驱动，例如指纹识别、摄像头、读卡器，按需要装。

#### 用 Windows 更新

Windows 更新能识别大部分常见硬件，并自动装上驱动。

1. 打开 `设置` → `Windows 更新`。
2. 单击“检查更新”，等系统下载并安装。
3. 打开“可选更新”，勾选里面的驱动并安装。

Windows 更新装的显卡驱动一般不是最新版。玩游戏的话，去 NVIDIA 或 AMD 官网下载最新驱动。

#### 用驱动管理工具

不知道硬件型号时，可以用工具自动检测并安装驱动。Snappy Driver Installer Origin（SDIO，<https://www.snappy-driver-installer.org/>）开源、免费、没有广告，还支持离线驱动包。驱动总裁自带大量驱动，适合批量装机。

::: warning 注意
不要用“驱动人生”“驱动精灵”这类工具的在线版，它们常常顺带装上别的软件。实在要用，就用离线版或网卡版，装完驱动马上卸载。
:::

### 安装运行库和基础组件

下面这些组件很多软件和游戏都要用，全部装上。

#### Visual C++ 运行库

用 Visual C++ Redistributable AIO（All in One）可以一次装好所有版本，从 GitHub 下载：<https://github.com/abbodi1406/vcredist>。也可以从微软官网下载最新版：<https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist>。

#### .NET Framework 3.5 和 .NET 运行时

部分老软件要用 .NET Framework 3.5。在开始菜单里搜索“Windows 功能”，打开“启用或关闭 Windows 功能”，勾选“.NET Framework 3.5（包括 .NET 2.0 和 3.0）”，单击“确定”。这一步要联网下载。Windows 11 26H1 及以后的版本不再自带这个组件，要从微软官网下载单独的安装程序，见[在 Windows 11 上安装 .NET Framework 3.5](https://learn.microsoft.com/zh-cn/dotnet/framework/install/dotnet-35-windows-11)。

较新的软件要用 .NET 运行时，现在受支持的是 .NET 10 和 .NET 11，从 <https://dotnet.microsoft.com/zh-cn/download> 下载。软件提示缺哪个版本，就装哪个版本。

#### DirectX

Windows 自带的 DirectX 一般够用。部分老游戏还要装 DirectX End-User Runtime：<https://www.microsoft.com/zh-cn/download/details.aspx?id=35>。

#### 7-Zip

Windows 自带的解压功能支持的格式不多。7-Zip 免费、开源，`.7z`、`.rar`、`.tar`、`.gz` 等大多数压缩格式都能解开。下载地址：<https://7-zip.org/>。

## 推荐软件

下面的软件适合大学生，大多免费、开源，或者有教育优惠。

### 浏览器

| 软件    | 说明                                          | 下载地址                                   |
| ------- | --------------------------------------------- | ------------------------------------------ |
| Firefox | 开源浏览器，注重隐私                          | <https://www.firefox.com/zh-CN/>           |
| Chrome  | 扩展最多                                      | <https://www.google.cn/intl/zh-CN/chrome/> |
| Edge    | Windows 自带，基于 Chromium，可用 Chrome 扩展 | 系统自带                                   |

装好浏览器后，可以装上 uBlock Origin 扩展屏蔽广告。

### 办公软件

| 软件             | 说明                                     | 下载地址                         |
| ---------------- | ---------------------------------------- | -------------------------------- |
| Microsoft Office | 功能最全的办公套件，学校可能提供正版授权 | 向学校信息中心咨询               |
| LibreOffice      | 免费、开源，兼容 Office 格式             | <https://zh-cn.libreoffice.org/> |
| WPS Office       | 个人版免费，兼容 Office 格式             | <https://www.wps.cn/>            |

::: info 注
很多高校通过校园正版化项目提供 Microsoft 365 教育版，用学校邮箱就能免费激活。具体问学校信息中心，或者看学校的正版软件平台。
:::

### 聊天软件

| 软件     | 说明                   | 下载地址                 |
| -------- | ---------------------- | ------------------------ |
| 微信     | 国内最常用的聊天软件   | <https://weixin.qq.com/> |
| QQ       | 学生常用               | <https://im.qq.com/>     |
| Telegram | 注重隐私，技术社区常用 | <https://telegram.org/>  |

### 开发工具

| 软件                    | 说明                                       | 下载地址                                                 |
| ----------------------- | ------------------------------------------ | -------------------------------------------------------- |
| VS Code                 | 代码编辑器，插件多                         | <https://code.visualstudio.com/>                         |
| Git                     | 版本控制工具                               | <https://git-scm.com/>                                   |
| Windows Terminal        | 终端（Windows 11 自带，Windows 10 需安装） | 在 Microsoft Store 中搜索安装                            |
| PowerShell 7            | 跨平台的新版 PowerShell                    | <https://github.com/PowerShell/PowerShell>               |
| JetBrains IDE           | 专业 IDE，学生免费                         | <https://www.jetbrains.com/zh-cn/academy/student-pack/>  |
| Visual Studio Community | 微软的 IDE，用于 C++、C# 和 .NET 开发      | <https://visualstudio.microsoft.com/zh-hans/>            |

::: info 注
IntelliJ IDEA、PyCharm、WebStorm 等 JetBrains IDE 对在校学生免费，用学校邮箱申请。GitHub 的 Student Developer Pack 也提供很多开发工具和服务的免费额度：<https://education.github.com/pack>。
:::

### 实用工具

| 软件             | 说明                                       | 下载地址                                             |
| ---------------- | ------------------------------------------ | ---------------------------------------------------- |
| Everything       | 文件搜索工具                               | <https://www.voidtools.com/zh-cn/>                   |
| Snipaste         | 截图和贴图工具                             | <https://www.snipaste.com/>                          |
| PotPlayer        | 视频播放器（官网在境外，校园网可能打不开） | <https://potplayer.daum.net/>                        |
| Geek Uninstaller | 卸载软件并清除残留                         | <https://geekuninstaller.com/>                       |
| Dism++           | 系统优化和清理工具                         | <https://github.com/Chuyu-Team/Dism-Multi-language>  |
| Bitwarden        | 开源密码管理器                             | <https://bitwarden.com/>                             |
| Clash Verge Rev  | 网络代理工具                               | <https://github.com/clash-verge-rev/clash-verge-rev> |
| TrafficMonitor   | 在任务栏显示网速、CPU 和内存占用           | <https://github.com/zhongyang219/TrafficMonitor>     |

### 安装软件时注意什么

::: warning 注意
只从软件官网下载。搜索结果里标着“广告”的链接不要点，它们通常指向捆绑了其他软件的下载站。
:::

运行安装程序时，每一步都看清楚，把“安装 XXX 浏览器”“设 XXX 为主页”这类捆绑选项取消勾选。安装路径可以改到 C 盘以外的分区，例如 `D:\Software\`，少占一些 C 盘空间。

360、腾讯电脑管家、2345 这类安全软件不要装，Windows 自带的 Microsoft Defender 已经够用。

## 个性化设置

系统、驱动和软件都装好后，再按机主的习惯调整设置。

### 任务栏

在 Windows 11 中，打开 `设置` → `个性化` → `任务栏`：

- 在“任务栏行为”里，把“任务栏对齐方式”改成“靠左”，还可以勾选“在系统托盘时钟中显示秒”。
- 在“任务栏项”里，关掉“小组件”“任务视图”等不用的按钮。

在 Windows 10 中，右键单击任务栏，在“搜索”里选“隐藏”或“显示搜索图标”，再取消勾选“显示 Cortana 按钮”。想让任务栏图标小一点，打开 `设置` → `个性化` → `任务栏`，开启“使用小任务栏按钮”。

### 关闭数据收集

Windows 默认会收集大量使用数据。关闭的步骤：

1. 打开 `设置` → `隐私和安全性`（Windows 11）或 `设置` → `隐私`（Windows 10）。
2. 在“常规”里，关掉“允许应用使用广告 ID”“允许网站通过访问我的语言列表来提供本地相关内容”等所有选项。
3. 在“诊断和反馈”里，把诊断数据设为“必需”，关掉“改进墨迹书写和键入”和“量身定制的体验”。
4. 在“活动历史记录”里，取消勾选“在此设备上存储我的活动历史记录”。

专业版和企业版还可以用组策略设置：

1. 按 `Win + R`，输入 `gpedit.msc`，按 Enter。
2. 打开 `计算机配置` → `管理模板` → `Windows 组件` → `数据收集和预览版本`。
3. 把诊断数据设为最低级别。

### 电源计划

<Figure src="../assets/win11-settings-power.webp" alt="“系统 > 电源”设置页，有“屏幕、睡眠和休眠超时”“节能模式”和“电源 按钮控件”几项" caption="台式机上，这一页叫“电源”。笔记本上叫“电源和电池”，还会显示电池信息。" date="2026-12" />

笔记本打开 `设置` → `系统` → `电源和电池`（Windows 11）或 `电源和睡眠`（Windows 10）。插着电时，电源模式设为“最佳性能”，屏幕 10 到 15 分钟后关闭。用电池时，电源模式设为“平衡”或“最佳能效”，屏幕 5 分钟后关闭。

台式机打开 `控制面板` → `硬件和声音` → `电源选项`，选择“高性能”电源计划。列表里没有“高性能”时，在 PowerShell 里运行下面的命令启用它：

```powershell
powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```

专业版和企业版还可以用“卓越性能”电源计划。先在 PowerShell 里运行下面的命令，再到电源选项里选择“卓越性能”：

```powershell
powercfg /duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
```

### Windows 更新

Windows 更新默认在后台下载和安装更新，有时会挑一个不合适的时间重启电脑。

::: warning 注意
不要完全关闭 Windows 更新。安全更新会修补系统漏洞，关掉更新后电脑更容易被恶意软件攻击。能调整的只是更新的时间。
:::

打开 `设置` → `Windows 更新` → `高级选项` → `活动时间`，设置平时用电脑的时间段，Windows 不会在这段时间里自动重启。近期有重要的工作或考试时，可以暂停更新，Windows 11 最多能暂停 35 天。

Windows 更新页面上还有一个“在最新更新可用后立即获取”开关。关掉它不影响安全更新，只是非安全更新和新功能会晚一些到。

<FigureGrid>
<Figure src="../assets/win11-update-settings.webp" alt="“Windows 更新”设置页，上方写着“你使用的是最新版本”，下面是“在最新更新可用后立即获取”开关、“暂停更新”和“高级选项”" caption="开关、暂停更新和高级选项都在这一页。" date="2026-12" />
<Figure src="../assets/win11-update-pause.webp" alt="单击“选取日期”后弹出的日历，可选日期从 12 月 3 日到次年 1 月 7 日" caption="暂停更新的日期最多选到 35 天以后。" date="2026-12" />
</FigureGrid>

### 文件资源管理器

1. 打开文件夹选项。在 Windows 10 中，单击功能区的“查看”，再单击“选项”。在 Windows 11 中，单击顶部的 `...`，再单击“选项”。
2. 在“常规”选项卡里，把“打开文件资源管理器时打开”从默认的“快速访问”改成“此电脑”。
3. 在“查看”选项卡里，取消勾选“隐藏已知文件类型的扩展名”，再选择“显示隐藏的文件、文件夹和驱动器”。显示扩展名后，伪装成文档的病毒文件（例如 `.docx.exe`）一眼就能认出来。

### 默认应用

打开 `设置` → `应用` → `默认应用`，把浏览器、视频播放器和 PDF 阅读器分别设成机主装的软件，例如 Chrome 或 Firefox、PotPlayer。Edge 也能打开 PDF。

### 输入法

Windows 自带微软拼音输入法。想换第三方输入法，可以用小狼毫（Rime，<https://rime.im/>），它开源、没有广告，可以深度定制。用搜狗、百度等输入法的话，在设置里关掉“广告推送”和“热点推荐”，再关掉云联想，免得把你打的字上传。

微软拼音的常用快捷键：

| 快捷键             | 作用                     |
| ------------------ | ------------------------ |
| `Ctrl + Shift + B` | 打开 Emoji 面板          |
| `Win + .`（句号）  | 打开 Windows 的表情符号面板 |
| `Ctrl + Shift + F` | 切换简体和繁体           |
