---
order: 2
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# 配一台能跑本站的电脑

本文说明怎样把仓库克隆到自己的电脑上，在本地运行整个站点，再从创建分支到合并完整地改一次。

## 概览

只改文档内容的话，不用配本地环境，[在网页上写](/tutorial/manual/writing-documents)更快。要改导航结构、批量处理图片、改站点代码，或者一次改很多页，才需要本地环境。第一次配置大约要半小时。

每一步后面都写了怎样验证。验证没有通过，就不要继续下一步。命令分 macOS、Linux 和 Windows 三种写法。

## 第一步：确认终端能访问 GitHub

浏览器能打开 GitHub，终端不一定能连上，因为两者用的代理设置不一样。

在终端中运行：

::: code-group

```bash [macOS / Linux]
curl -I https://github.com
```

```powershell [Windows]
curl.exe -I https://github.com
```

:::

输出的第一行是 `HTTP/2 200` 这样的响应，就说明终端能连上 GitHub，可以转到第二步。

如果命令一直没有输出，或者提示超时，就要给终端单独配置代理。原理和三个平台的设置方法见[计算机网络与代理](/tutorial/computer-networking-and-proxies#让终端走代理)，按需开关代理的函数见[终端、shell 与 PATH](/tutorial/terminal-shell-and-path#按需开关代理)。

在 Windows 上一定要写 `curl.exe`，原因见[计算机网络与代理](/tutorial/computer-networking-and-proxies#powershell-用户要多注意两点)。

## 第二步：安装 Git 和 GitHub CLI

Git 必须安装。GitHub CLI（`gh`）可以不装，但装了以后，登录和创建 PR 都可以交给它，少点几次网页。

最简单的方法是从官网下载安装包，Git 在 [git-scm.com/downloads](https://git-scm.com/downloads)，GitHub CLI 在 [cli.github.com](https://cli.github.com/)。也可以用包管理器安装：

::: code-group

```bash [macOS]
brew install git gh
```

```bash [Linux]
sudo apt install git            # Debian、Ubuntu
sudo dnf install git            # Fedora、RHEL
sudo pacman -S git github-cli   # Arch，gh 在官方库里
```

```powershell [Windows]
winget install Git.Git
winget install GitHub.cli
```

:::

::: info 注
上面几个发行版里，只有 Arch 的官方库有 `gh`。在 Debian、Ubuntu 和 Fedora 上，要先添加 GitHub 的软件源。添加的方法会随上游变化，本页不抄录，请按 [gh 的官方 Linux 安装说明](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)操作。

不装 `gh` 也可以。后面用到 `gh` 的地方，都写了只用 Git 的做法。
:::

各种安装方法的比较见[包管理器与 Node 工具链](/tutorial/package-managers)。

**验证**：

```bash
git --version
gh --version      # 没装 gh 时会提示找不到命令，不影响后面的步骤
```

## 第三步：登录 GitHub

设置 Git 的署名和登录 GitHub 是两件事，`git config` 只管前一件，两件都要做。

1. 设置 Git 的署名。提交记录里会写上这个名字和邮箱：

   ```bash
   git config --global user.name "你的 GitHub 用户名"
   git config --global user.email "你的 GitHub 邮箱"
   ```

2. 登录 GitHub：
   - 装了 `gh` 的，运行 `gh auth login`，依次选择 `GitHub.com`、`Login with a web browser` 和 `HTTPS`。问到 `Authenticate Git with your GitHub credentials?` 时回答 `Y`，再按提示在浏览器里完成登录。
   - 没装 `gh` 的，在 GitHub 网页上生成一个 personal access token。第一次运行 `git push` 时，把它当作密码输入，系统的凭据存储会记住它。

3. 装了 `gh` 的，运行 `gh auth status` 检查登录状态。输出里有 `Logged in to github.com account 你的用户名`，说明登录成功。

各平台的凭据存储和两种远程地址在认证上的区别，见 [HTTPS 还是 SSH](/tutorial/git-concepts#https-还是-ssh)。

## 第四步：安装 Node 和 pnpm

本仓库要求 **Node 22 和 pnpm 9.0.0**。换成别的版本，可能出现很难查明原因的错误。

1. 安装 Node 22。最简单的方法是在[官方下载页](https://nodejs.org/en/download)选择 22 版本，下载安装包。也可以用包管理器安装：

   ::: code-group

   ```bash [macOS]
   brew install node@22
   brew link node@22
   ```

   ```bash [Linux]
   apt policy nodejs        # Debian、Ubuntu
   dnf info nodejs          # Fedora、RHEL
   pacman -Si nodejs        # Arch
   # 发行版自带的版本常常太旧。先确认版本，再决定是否使用
   ```

   ```powershell [Windows]
   winget install OpenJS.NodeJS.22
   ```

   :::

   在 macOS 上，Homebrew 默认不把 `node@22` 加进 `PATH`，所以要再运行 `brew link node@22`。在 Windows 上，`OpenJS.NodeJS.LTS` 现在装的是更新的 LTS 版本，不是 22，所以要用 `OpenJS.NodeJS.22`。

2. 打开一个新的终端窗口。安装程序修改了系统的 `PATH`，已经打开的窗口读不到新的 `PATH`，原因见[环境变量为什么只对新开的程序生效](/tutorial/terminal-shell-and-path#环境变量为什么只对新开的程序生效)。
3. 启用 pnpm：

   ```bash
   corepack enable
   ```

   Node 22 自带 corepack。如果提示找不到这条命令，说明你装的 Node 不是 22 版本。

**验证**：

```bash
node -v      # v22.x
pnpm -v      # 9.0.0
```

如果 `pnpm -v` 显示的不是 9.0.0，先不要继续，按[装了新版本却没生效](/tutorial/terminal-shell-and-path#装了新版本却没生效)找出系统实际用的是哪一个 pnpm。

## 第五步：克隆并运行

```bash
mkdir -p ~/Developer && cd ~/Developer
git clone https://github.com/nbtca/documents.git   # 安装了 gh 时，也可以用 gh repo clone nbtca/documents
cd documents
pnpm install --frozen-lockfile
```

克隆和安装依赖只需要做一次。

**验证**：

```bash
pnpm docs:dev
```

终端会显示 `http://localhost:5173/` 这样的地址。在浏览器里打开它，能看到文档站就说明成功了。让这个命令一直运行着，改了文件，页面会马上刷新。要停止时按 `Ctrl + C`。

## 一次修改的完整流程

### 创建分支

不要直接在 `main` 上改。每次开始新任务，先把 `main` 更新到最新，再创建分支：

```bash
git switch main
git pull
git switch -c docs/你这次要做的事
```

分支名用英文，`docs/` 前缀表示这是文档修改。

**验证**：运行 `git branch`，`*` 标在你新建的分支前面。

分支的概念见 [Git 的理念与模型](/tutorial/git-concepts#分支只是一个指针)。

### 修改并预览

1. 让 `pnpm docs:dev` 一直运行，在浏览器里看修改的效果。
2. 运行 `git status`，看看改了哪些文件。

写作要求见[写一页文档](/tutorial/manual/writing-documents#写作上的几条硬要求)。

### 提交

```bash
git add .
git commit -m "docs: 用英文一句话说清这次改了什么"
```

提交信息用英文写，格式是 `类型: 描述`，文档修改的类型是 `docs`。为什么 `add` 和 `commit` 要分两步，见[工作区、索引、HEAD](/tutorial/git-concepts#工作区、索引、head)。

### 推送前检查

推送以前，先在本地跑一遍 CI 会做的检查：

```bash
pnpm run ci:lint
pnpm test -- --run
pnpm docs:build
pnpm run ci:verify
```

四条命令都不能报错。判断改得对不对，要看构建出来的页面，不要看 `docs:dev` 里的页面，原因见 [VitePress](/tutorial/vitepress#验证要看构建产物)。

如果改了标题，要确认别的页面指向这个标题的锚点链接还能用，方法见[标题锚点](/tutorial/vitepress#标题锚点)。

### 推送并创建 PR

```bash
git push -u origin docs/你这次要做的事
gh pr create --web
```

第一次推送一个分支时加 `-u`，以后推送这个分支只要运行 `git push`。

没装 `gh` 的，推送成功后终端会显示一个创建 PR 的链接，打开它就行。也可以打开仓库页面，GitHub 会在页面顶部提示你刚推送的分支。

**验证**：在 GitHub 上能看到这个 PR，PR 下方的检查全部通过。

### 从评审到合并

维护者会在 PR 里留言。需要修改时，在同一个分支上改完再推送：

```bash
git add .
git commit -m "docs: address review comments"
git push
```

PR 会自动更新，不用重新创建。评审通过后，维护者合并 PR。

### 下一次

下一次修改，从“创建分支”这一步重新开始：

```bash
git switch main
git pull
git switch -c docs/下一件事
```

## 故障排查

| 现象                                | 参考                                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------- |
| 浏览器能开 GitHub，终端连不上       | [计算机网络与代理](/tutorial/computer-networking-and-proxies)                    |
| 换了代理之后 Git 突然连不上         | [给 Git 单独配代理](/tutorial/computer-networking-and-proxies#给-git-单独配代理) |
| 命令找不到，或版本号跟装的对不上    | [终端、shell 与 PATH](/tutorial/terminal-shell-and-path#装了新版本却没生效)      |
| 配置写了却不生效                    | [配置写了却不生效](/tutorial/terminal-shell-and-path#配置写了却不生效)           |
| Windows 上脚本跑不起来              | [执行策略](/tutorial/terminal-shell-and-path#windows-上脚本跑不起来)             |
| `pnpm -v` 不是 9.0.0                | [包管理器与 Node 工具链](/tutorial/package-managers#pnpm-版本对不上时)           |
| 合并时出现一堆 `<<<<<<<`            | [冲突长什么样](/tutorial/git-concepts#冲突长什么样)                              |
| 明明只改了一行，diff 却显示整个文件 | [跨平台协作的两个坑](/tutorial/git-concepts#跨平台协作的两个坑)                  |
| 三种系统为什么处处不同              | [操作系统](/tutorial/operating-systems)                                          |

## 推送前检查单

- [ ] 当前分支不是 `main`。
- [ ] 内部链接以 `/` 开头，并且可以打开。
- [ ] 图片是 WebP 格式，并且在页面中正常显示。
- [ ] 新页面有 `maintainers`。
- [ ] 本地的四条检查都通过。
- [ ] 提交信息是英文。
