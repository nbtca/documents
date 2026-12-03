---
order: 2
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# 终端、shell 与 PATH

这篇讲你输入一行命令以后，shell 做了哪些事。

## 概览

平时说的“终端命令”，其实牵涉到三样东西。终端模拟器是那个窗口程序，负责显示文字、接收键盘输入，它自己不执行命令。macOS 上常用的是 Terminal 和 iTerm2，Windows 上是 Windows Terminal，Linux 的各个桌面环境都自带一个。shell 读取你输入的那一行，解析以后交给对应的程序去执行，zsh、bash、fish 和 PowerShell 都是 shell。命令本身可以是 `git`、`curl` 这样独立的程序，也可以是 shell 自己实现的内建命令。

配置写在 shell 里，所以换一个终端模拟器，配置不用改，换 shell 才要改。

macOS 的默认 shell 是 zsh。[Apple 的说明](https://support.apple.com/en-us/102360)写的是“Starting with macOS 10.15, your Mac uses zsh as the default login shell and interactive shell”。多数 Linux 发行版默认用 bash，Windows 上是 PowerShell。

查看你的默认 shell，或者 PowerShell 的版本：

::: code-group

```bash [macOS / Linux]
echo $SHELL
```

```powershell [Windows]
$PSVersionTable.PSVersion
```

:::

Windows 上的 PowerShell 有两代。系统自带的是 Windows PowerShell 5.1，版本号以 `5.1` 开头。另外安装的 PowerShell 7 版本号以 `7.` 开头。两代有几处行为不同，下文会分别注明。

## shell 怎么找到一个命令

你输入 `git` 以后，shell 按固定的顺序一处一处找，用第一个找到的。

zsh 和 bash 先看这个名字是不是别名、函数或内建命令，都不是，再按 `PATH` 里的目录从左到右找同名程序。POSIX 的 [Command Search and Execution](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_01_04) 一节规定了这个顺序。

PowerShell 的顺序按[官方文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence)是别名、函数、cmdlet，最后才是外部程序。别名排在最前面，所以在 Windows PowerShell 5.1 里输入 `curl`，运行的不是 curl，而是 `Invoke-WebRequest`。[5.1 版的文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-5.1)写明它有 `iwr`、`curl`、`wget` 三个别名，而它的参数跟真正的 curl 完全不同。详见[计算机网络与代理](/tutorial/computer-networking-and-proxies#powershell-用户要多注意两点)。

查一个名字实际会运行什么：

::: code-group

```bash [macOS / Linux]
command -v git      # 实际会执行的那一个
type -a git         # 列出所有命中，按优先级排列
echo $PATH
```

```powershell [Windows]
Get-Command git                 # 实际会执行的那一个
Get-Command git -All            # 列出所有命中，按优先级排列
Get-Alias curl -ErrorAction SilentlyContinue   # 这个名字是不是别名
$env:PATH -split [IO.Path]::PathSeparator
```

:::

`PATH` 里的多个目录，macOS 和 Linux 用冒号分隔，Windows 用分号分隔。上面的 PowerShell 命令用 `[IO.Path]::PathSeparator` 取当前系统的分隔符，你不用记。

## 装了新版本却没生效

`type -a` 或 `Get-Command -All` 列出好几行，说明 `PATH` 里有好几个同名程序，排在前面的那个会被执行。在装过 Homebrew 的 Mac 上，zsh 里运行 `type -a git`，输出可能是这样：

```text
git is /opt/homebrew/bin/git
git is /usr/bin/git
```

Homebrew 装的 Git 排在系统自带的前面，所以 `git --version` 显示的是 Homebrew 那个的版本。想用另一个，就调整 `PATH` 里目录的顺序，反复重装没有用。

zsh 还会把找到的路径记在一张表里。装了新命令，shell 却还指向旧路径时，运行 [`rehash`](https://zsh.sourceforge.io/Doc/Release/Shell-Builtin-Commands.html) 清掉这张表。

## 配置写了却不生效

这几乎总是因为配置写进了一个这次启动没有读的文件。三种 shell 读哪些文件、什么时候读，规则差别很大。

shell 启动时有两个互相独立的属性。login shell 是登录时启动的那个 shell，例如用 `ssh` 登录服务器。interactive shell 是等你输入命令的 shell。一个 shell 可以两者都是，也可以只是其中一个，或者都不是，例如运行脚本的 shell。

### zsh

[zsh 手册](https://zsh.sourceforge.io/Doc/Release/Files.html#Startup_002fShutdown-Files)规定，下面这些文件只要满足条件，都会按顺序读取：

1. `/etc/zshenv`，总是读，手册说 this cannot be overridden。
2. `~/.zshenv`，总是读。
3. login shell 读 `/etc/zprofile`，然后读 `~/.zprofile`。
4. interactive shell 读 `/etc/zshrc`，然后读 `~/.zshrc`。
5. login shell 读 `/etc/zlogin`，然后读 `~/.zlogin`。

`.zlogin` 的名字看起来像最先读，实际排在 `.zshrc` 后面。

上面的 `~` 其实是 `$ZDOTDIR`，没有设置 `ZDOTDIR` 时才用 `$HOME`。

### bash

bash 的规则跟 zsh 不同。按 [GNU Bash 手册](https://www.gnu.org/software/bash/manual/bash.html#Bash-Startup-Files)，interactive login shell 先读 `/etc/profile`，再按顺序找 `~/.bash_profile`、`~/.bash_login` 和 `~/.profile`，**只读第一个存在且可读的文件**，后面的就不看了。不是 login 的 interactive shell 只读 `~/.bashrc`。

所以 login shell 不会读 `.bashrc`。手册建议在 `~/.bash_profile` 里加上这一行，让 login shell 也读 `.bashrc`：

```bash
if [ -f ~/.bashrc ]; then . ~/.bashrc; fi
```

### PowerShell

PowerShell 有[四个 profile 文件](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles)，按适用范围区分：所有用户还是当前用户，所有宿主程序还是当前宿主程序。查看它们在你电脑上的位置：

```powershell
$PROFILE | Get-Member -MemberType NoteProperty | ForEach-Object { $_.Name; $PROFILE.($_.Name) }
```

平时改的是 `CurrentUserCurrentHost`，也就是 `$PROFILE` 本身指向的那个文件。这个文件默认不存在，要先创建：

```powershell
if (-not (Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }
notepad $PROFILE
```

### 三种 shell 对照

| 场景                         | zsh                   | bash                        | PowerShell   |
| ---------------------------- | --------------------- | --------------------------- | ------------ |
| login 加 interactive         | 五步都读              | 三个文件选一个读            | profile      |
| 只是 interactive，不是 login | `.zshenv` 和 `.zshrc` | 只读 `.bashrc`              | profile      |
| 运行脚本                     | 只读 `.zshenv`        | 只读 `$BASH_ENV` 指向的文件 | 也读 profile |

新开的终端窗口是哪一行，要看终端程序的设置。运行 `echo $0`，输出以短横线开头，例如 `-zsh`，就是 login shell。`ssh` 登录得到的是 login shell。Linux 上的 [GNOME Terminal](https://help.gnome.org/users/gnome-terminal/stable/pref-login-shell.html.en) 要在设置里勾选 Run command as a login shell 才启动 login shell。PowerShell 只有加上 [`-NoProfile`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh) 才不读 profile。

文件放错的典型症状有两种。一种是手动 `source` 一次就正常，新开一个窗口又不行。另一种是在终端里能用的命令，脚本里找不到。

改完配置，新开一个窗口，或者在当前窗口重新加载：

::: code-group

```bash [macOS / Linux]
source ~/.zshrc     # bash 换成 ~/.bashrc
```

```powershell [Windows]
. $PROFILE
```

:::

## 环境变量为什么只对新开的程序生效

在 shell 里设置的变量，默认只有当前 shell 能看到。把它设成[环境变量](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html#tag_08_01)以后，从这个 shell 启动的程序会各得到一份副本。

::: code-group

```bash [macOS / Linux]
FOO=bar          # 仅当前 shell 可见
export FOO=bar   # 此后启动的程序可见
env | grep FOO
```

```powershell [Windows]
$FOO = "bar"          # 仅当前 PowerShell 可见
$env:FOO = "bar"      # 此后启动的程序可见
Get-ChildItem Env:FOO
```

:::

因为程序拿到的是副本，所以它改了变量，你的 shell 不受影响。你现在设置的变量，对已经在运行的程序也没有作用。关掉窗口，这些变量就没有了。

代理相关的环境变量也遵循这条规则，见[计算机网络与代理](/tutorial/computer-networking-and-proxies#为什么浏览器能通而终端不通)。

## 引号决定 shell 会不会改动你的字符串

shell 执行命令之前，会先把命令行展开。zsh 有哪些展开，见[手册的 Expansion 一章](https://zsh.sourceforge.io/Doc/Release/Expansion.html)，POSIX 里对应的是 [Word Expansions](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06)。其中[引号](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02)决定哪些字符不再有特殊含义，[字段拆分](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_06_05)决定展开的结果按什么拆成几个参数，[模式匹配](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_14)规定 `*`、`?` 和 `[...]` 的含义。

在 bash 里，同一个变量有三种写法，处理方式不同：

| 写法      | 变量展开 | 通配符展开 | 按空格拆词 |
| --------- | -------- | ---------- | ---------- |
| `$file`   | 会       | 会         | 会         |
| `"$file"` | 会       | 不会       | 不会       |
| `'$file'` | 不会     | 不会       | 不会       |

假设 `file` 的值是 `my notes.md`，那么 `rm $file` 会拆成两个参数，删掉 `my` 和 `notes.md` 两个文件。你要的是 `rm "$file"`，所以引用变量时要习惯加上双引号。

zsh 默认不会对 `$file` 按空格拆词，也不会展开里面的通配符，除非打开了 [`SH_WORD_SPLIT` 和 `GLOB_SUBST` 选项](https://zsh.sourceforge.io/Doc/Release/Options.html)。但同一段命令可能拿到 bash 里运行，所以在 zsh 里也照样加双引号。

PowerShell 的规则见 [about_quoting_rules](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_quoting_rules)。双引号里的变量会展开，单引号里的不会。PowerShell 不按空格拆分变量的值，所以上面删错文件的事不会发生。

## Windows 上脚本跑不起来

在 Windows 上运行 PowerShell 脚本，可能看到含有 `cannot be loaded because running scripts is disabled` 的报错。这是[执行策略](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies)不允许运行脚本，不是你装错了东西。在 Windows 客户端上，Windows PowerShell 5.1 默认的执行策略是 `Restricted`，不允许运行任何脚本。

```powershell
Get-ExecutionPolicy -List                                  # 先看当前设置
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

`RemoteSigned` 允许运行你在本机写的脚本，从网上下载的脚本则要有签名。`-Scope CurrentUser` 只改你自己的账户，不需要管理员权限。

## 退出码、管道和重定向

命令结束时会留下一个[退出码](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_08_02)，`0` 表示成功，其他值表示失败。[管道](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_09_02)和[重定向](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_07)的语法也由 POSIX 规定。

::: code-group

```bash [macOS / Linux]
echo $?          # 上一条命令的退出码
cmd1 && cmd2     # cmd1 成功才执行 cmd2
cmd1 || cmd2     # cmd1 失败才执行 cmd2
cmd1 | cmd2      # cmd1 的输出接入 cmd2 的输入
cmd > file       # 覆盖写入
cmd >> file      # 追加
cmd 2> file      # 只重定向错误输出
```

```powershell [Windows]
$LASTEXITCODE    # 上一个外部程序的退出码
$?               # 上一条命令是否成功，布尔值
cmd1; if ($?) { cmd2 }   # cmd1 成功才执行 cmd2
cmd1 && cmd2     # PowerShell 7 起支持 && 和 ||
cmd1 | cmd2      # 管道传的是对象，不是文本
cmd > file       # 覆盖写入
cmd >> file      # 追加
cmd 2> file      # 只重定向错误输出
```

:::

PowerShell 和 zsh、bash 最大的差别在管道。PowerShell 的管道传的是对象，不是文本。`Get-Process | Where-Object CPU -gt 100` 传过去的是进程对象，不用再从一段文字里解析出 CPU 的值。[`&&` 和 `||`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipeline_chain_operators) 在 Windows PowerShell 5.1 里不能用，要写成上面 `if ($?)` 的形式。

## 按需开关代理

如果把代理变量直接写进启动文件，代理软件没运行时，所有联网的命令都会失败。可以定义两个函数当开关，需要时才打开代理：

::: code-group

```bash [macOS / Linux]
# 写进 ~/.zshrc 或 ~/.bashrc
proxyon() {
  export all_proxy=socks5h://127.0.0.1:PORT
  export http_proxy=$all_proxy
  export https_proxy=$all_proxy
}

proxyoff() {
  unset all_proxy http_proxy https_proxy ALL_PROXY HTTP_PROXY HTTPS_PROXY
}
```

```powershell [Windows]
# 写进 $PROFILE
function proxyon {
  $env:http_proxy  = "http://127.0.0.1:PORT"
  $env:https_proxy = $env:http_proxy
}

function proxyoff {
  Remove-Item Env:http_proxy, Env:https_proxy -ErrorAction SilentlyContinue
}
```

:::

把 `PORT` 换成你电脑上代理软件实际监听的端口。函数要写进 interactive shell 会读的文件，也就是 `.zshrc`、`.bashrc` 或 `$PROFILE`，不要写进 `.zprofile`。`proxyoff` 把大写和小写的变量名都清掉了，原因见[计算机网络与代理](/tutorial/computer-networking-and-proxies#同一个变量-不同程序读法不同)。

## 常用命令对照

| 做什么                   | macOS / Linux           | Windows                                  |
| ------------------------ | ----------------------- | ---------------------------------------- |
| 当前在哪个目录           | `pwd`                   | `Get-Location`                           |
| 列出目录内容             | `ls` / `ls -la`         | `Get-ChildItem` / `Get-ChildItem -Force` |
| 切换目录                 | `cd`                    | `Set-Location`                           |
| 创建目录                 | `mkdir -p`              | `New-Item -ItemType Directory -Force`    |
| 创建空文件               | `touch`                 | `New-Item -ItemType File`                |
| 复制                     | `cp`                    | `Copy-Item`                              |
| 移动或重命名             | `mv`                    | `Move-Item`                              |
| 删除                     | `rm` / `rm -r`          | `Remove-Item` / `Remove-Item -Recurse`   |
| 打印文件                 | `cat`                   | `Get-Content`                            |
| 在文本中查找             | `grep`                  | `Select-String`                          |
| 用文件管理器打开当前目录 | `open .` / `xdg-open .` | `explorer .`                             |

PowerShell 给其中多数命令预设了 `ls`、`cd`、`cat` 这样的别名，按 Unix 的习惯输入通常也能用。某个别名到底指向哪个命令，用 `Get-Alias` 查。

用命令删除的文件不进回收站。删除前先列出目录内容，确认路径没错，删目录时尤其要小心。

## 延伸阅读

- [zsh 手册](https://zsh.sourceforge.io/Doc/Release/index.html)
- [GNU Bash 手册](https://www.gnu.org/software/bash/manual/bash.html)
- [PowerShell 文档](https://learn.microsoft.com/en-us/powershell/)
- [POSIX.1-2024 Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html)，三种 shell 共同遵循的基本行为
