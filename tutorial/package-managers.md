---
order: 4
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# 包管理器与 Node 工具链

这篇讲安装开发工具有哪几种方法，以及怎样装上本仓库要求的版本。

## 概览

安装开发工具有三种方法。最简单的是官方安装包，从官网下载安装程序，双击装完，不用打开终端。第二种是包管理器，在终端输入一条命令，它会下载、安装软件，并记下装了什么。装的软件多了，包管理器更省事，但要先把包管理器本身装好。第三种是版本管理器，它能在同一台电脑上装好几个版本，随时切换。只有你同时参与几个要求不同版本的项目时，才需要它。

如果你只想给本仓库写文档，用官方安装包就够了。

各个系统的命令为什么不同，见[操作系统](/tutorial/operating-systems)。

## 本仓库要求的版本

`package.json` 里有这两项要求：

```json
{
  "engines": { "node": "^22", "pnpm": "9.0.0" },
  "packageManager": "pnpm@9.0.0"
}
```

::: info 注
Node 和 pnpm 的版本，以及哪些 Node 版本自带 Corepack，都会随上游发布而变化。本页最后核对于 2026-12。以 `package.json` 的 `engines` 和 `packageManager` 字段，以及 [Node 官方发布计划](https://nodejs.org/en/about/previous-releases)为准。
:::

`^22` 表示任何 22.x 版本都可以，23 或更高的不行。Node 22 现在处于维护期的长期支持（Maintenance LTS），按 [Node 的发布计划](https://github.com/nodejs/Release)，支持到 2027 年 4 月 30 日。装了别的大版本，`pnpm install` 会打印一行 `Unsupported engine` 警告。

pnpm 必须是 9.0.0。版本不同的 pnpm 可能写出跟仓库 lockfile 不兼容的结果。

## 官方安装包

这种方法最简单，也最不容易出错。

Node.js 从[官方下载页](https://nodejs.org/en/download)下载，选 22 这条 LTS 线。下载页默认给的是最新的 LTS 版本，不是 22，要手动选。macOS 下载 `.pkg`，Windows 下载 `.msi`，双击后按提示装完。Linux 上官方提供预先编译好的压缩包，但多数人习惯用下面讲的包管理器。

Git 从 [git-scm.com/downloads](https://git-scm.com/downloads) 下载，同样双击安装。在 macOS 上还可以直接在终端输入 `git`，系统会提示你安装命令行工具，装完就有 Git 了。

装完以后，**新开一个终端窗口**再检查。安装程序改的是系统的 `PATH`，已经打开的窗口读不到新的值，原因见[终端、shell 与 PATH](/tutorial/terminal-shell-and-path#环境变量为什么只对新开的程序生效)。

```bash
node -v      # 期望 v22.x
git --version
```

## 系统的包管理器

### macOS 上的 Homebrew

[Homebrew 的安装文档](https://docs.brew.sh/Installation)要求 Apple Silicon 处理器和 macOS 15 或更高版本。Intel 处理器的 Mac 只有最低一级的支持，官方安装脚本在 Intel Mac 上会直接退出。从源码编译软件时，还需要 Xcode 的命令行工具（Command Line Tools，CLT）。安装脚本发现电脑上没有命令行工具时，会自动装上。你也可以先自己装：

```bash
xcode-select --install
```

装好 Homebrew 以后，要把它的目录加进 `PATH`。安装脚本最后会打印具体的命令，形如 `eval "$(/opt/homebrew/bin/brew shellenv)"`。如果你的 shell 是 zsh，脚本让你把这一行写进 `.zprofile`，为什么是这个文件，见[配置写了却不生效](/tutorial/terminal-shell-and-path#配置写了却不生效)。

Homebrew 把所有软件装在一个前缀目录下。安装文档是这样说的：

> The script installs Homebrew to its default prefix (`/opt/homebrew` for Apple Silicon and `/home/linuxbrew/.linuxbrew` for Linux) so that you don't need _sudo_ after Homebrew's initial installation when you install formulae.

以前在 Intel 处理器的 Mac 上，前缀是 `/usr/local`。从 Intel 机器迁移过来的 Mac 上，两个前缀可能都有，运行 `command -v brew` 能看到实际用的是哪一个。

```bash
brew install node@22 git
```

`node@22` 是带版本号的软件包，Homebrew 不会把它加进 `PATH`。装完以后运行 `brew info node@22`，按输出里的说明把它的目录加进 `PATH`，`node -v` 才能找到它。Node 22 已经进入维护期，Homebrew 把 `node@22` 标成了 deprecated，安装时会打印一条警告，不影响使用。

### Windows 上的 winget 和 Scoop

[winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) 是 Windows 自带的包管理器，Windows 11 和较新的 Windows 10 都有，Windows 10 要 1809 或更高版本：

```powershell
winget install OpenJS.NodeJS.22
winget install Git.Git
```

`OpenJS.NodeJS.LTS` 装的是最新的 LTS 版本，现在已经不是 22，所以这里用 `OpenJS.NodeJS.22`。

[Scoop](https://github.com/ScoopInstaller/Scoop) 是另一个选择，做法不同。按[它的说明](https://github.com/ScoopInstaller/Scoop#what-does-scoop-do)，Scoop 安装软件时不弹出 UAC 提示，不显示安装向导，也不会往 `PATH` 里塞一堆目录。每个软件装在自己的目录里，再通过 shim 统一提供命令。装 Scoop 之前，要先允许 PowerShell 运行脚本，做法见[Windows 上脚本跑不起来](/tutorial/terminal-shell-and-path#windows-上脚本跑不起来)。

### Linux 发行版自带的包管理器

```bash
sudo apt install git      # Debian、Ubuntu
sudo dnf install git      # Fedora、RHEL
sudo pacman -S git        # Arch
```

装 Node 要小心。发行版软件仓库里的 Node 常常落后好几个大版本，装完可能达不到 `^22`。先查一下仓库里的版本：

```bash
apt policy nodejs         # 或 dnf info nodejs / pacman -Si nodejs
```

版本不合适，就用[官方预编译包](https://nodejs.org/en/download)，或者下一节的版本管理器。

## 版本管理器

如果你同时参与好几个项目，它们要求的 Node 版本又不一样，就需要版本管理器。有了它，你可以按项目切换 Node 版本，不用反复卸载重装。

| 工具                                                         | 平台                                |
| ------------------------------------------------------------ | ----------------------------------- |
| [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) | macOS、Linux                        |
| [nvm-windows](https://github.com/coreybutler/nvm-windows)    | Windows                             |
| [fnm](https://github.com/Schniz/fnm#installation)            | macOS、Linux、Windows，用 Rust 编写 |

以 nvm 为例：

```bash
nvm install 22
nvm use 22
```

Node 官方下载页提醒，这些工具和它们的安装脚本不由 Node.js 项目维护，出了问题要去找各自的作者。

## 安装 pnpm

pnpm 由 Corepack 管理，它按 `packageManager` 字段取用对应版本的 pnpm。Corepack 随 Node 一起发布，但只在一段版本范围内。[Corepack 的 README](https://github.com/nodejs/corepack) 写的是：

> Corepack is distributed with Node.js from version 14.19.0 up to (but not including) 25.0.0.

Node 官网也不再放 Corepack 的文档，`https://nodejs.org/api/corepack.html` 现在会跳转到这个 GitHub 仓库。

本仓库要求的 Node 22 在这个范围内，装好 Node 22 就有 Corepack，直接启用：

```bash
corepack enable
```

如果你装的是 Node 25 或更高版本，会发现没有 `corepack` 命令，要先单独安装：

```bash
npm install -g corepack
corepack enable
```

检查版本：

```bash
node -v      # v22.x
pnpm -v      # 9.0.0
```

## pnpm 版本对不上时

`pnpm -v` 显示的不是 9.0.0，说明 `PATH` 里有另一个 pnpm 排在前面，常见的原因是以前用 Homebrew 或 npm 全局装过 pnpm。

::: code-group

```bash [macOS / Linux]
command -v pnpm     # 实际会执行的那一个
type -a pnpm        # 列出所有命中
```

```powershell [Windows]
Get-Command pnpm -All
```

:::

处理方法见[装了新版本却没生效](/tutorial/terminal-shell-and-path#装了新版本却没生效)。

## 锁定版本的四个地方

| 位置                                                                             | 作用                                                                   |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `dependencies` 里的版本范围                                                      | 声明能接受哪些版本，语法是[语义化版本](https://semver.org/lang/zh-CN/) |
| `pnpm-lock.yaml`                                                                 | 记录实际装了哪些确切版本，换一台电脑装出来也一样                       |
| [`engines`](https://docs.npmjs.com/cli/v11/configuring-npm/package-json#engines) | 声明项目要求的 Node 和包管理器版本                                     |
| `packageManager`                                                                 | 指定包管理器和它的版本，Corepack 读的就是这个字段                      |

`packageManager` 的格式见 [Corepack 文档](https://github.com/nodejs/corepack#when-authoring-packages)。它的值形如 `pnpm@9.0.0`，必须写成 `名称@x.y.z`，后面还可以加一段哈希，用来校验下载的文件。

安装依赖时用这条命令：

```bash
pnpm install --frozen-lockfile
```

它要求 lockfile 和 `package.json` 一致，不一致就报错，不会悄悄改写 lockfile。CI 和多人协作都用它，不要只运行 `pnpm install`。

## pnpm 跟 npm、Yarn 的差别

npm 随 Node 一起发布。Yarn 在 [2016 年 10 月 11 日发布](https://classic.yarnpkg.com/blog/2016/10/11/introducing-yarn/)，主打每次安装结果一致和 lockfile。pnpm 的不同在于文件怎么放到磁盘上。[pnpm 的设计说明](https://pnpm.io/motivation)写道：

> When packages are installed, their files are hard-linked or cloned (copy-on-write) from that single place, consuming no additional disk space.

也就是说，同一个版本的包在整台电脑上只存一份，各个项目的 `node_modules` 用硬链接指向它。同一份说明还提到，npm 和 Yarn Classic 会把所有包提升到 `node_modules` 的最上层，于是代码能用到项目没有声明的依赖。pnpm 默认不这样做。

## 延伸阅读

- [pnpm 官方文档](https://pnpm.io/)
- [Homebrew 文档](https://docs.brew.sh/)
- [Node.js 发布计划与 LTS 状态](https://nodejs.org/en/about/previous-releases)
- [语义化版本 2.0.0](https://semver.org/lang/zh-CN/)
- [npm package.json 字段说明](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)
