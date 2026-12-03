---
order: 1
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# 操作系统

这篇讲 macOS、Windows 和 Linux 是怎么来的，以及它们之间哪些差别到今天还会给协作添麻烦。

## 概览

在协会里，你会遇到三种系统：macOS、Windows 和各种 Linux 发行版。按来历，它们只分两支。Linux 和 macOS 属于 Unix 一支，两者的命令、路径写法和权限模型很像，因为它们都大体遵循同一套接口标准。Windows 自成一支，从 Windows NT 发展而来，有自己的一套约定，很多地方和 Unix 不兼容。

本站文档里要分平台写的地方，几乎都是因为这两支不同。知道了这一点，你就不必一条一条去记差异。

::: info 注
本篇只写跟本站读者有关的两支系统，以及它们造成的具体差异。出处只用标准组织和厂商的官方文档。操作系统的完整历史有很多内容只有二手来源，本站不写。
:::

## Unix 一支

Unix 是贝尔实验室在 1970 年前后开发的。后来它分成两条路线，学术界的 BSD 和商业公司的 System V，各自又衍生出很多系统。

系统一多，彼此就不兼容，于是有了标准。现在这套标准叫 Single UNIX Specification，由 [The Open Group](https://www.opengroup.org/membership/forums/platform/unix) 维护。它和 IEEE 的 POSIX 合成了同一份文本，也就是本站多处引用的 [POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/)。UNIX 是注册商标，只有通过认证的系统才能用这个名字。

### Linux

Linux 是 Linus Torvalds 在 1991 年发起的内核项目，源码在 [kernel.org](https://www.kernel.org/)。严格地说，Linux 只是内核。你装到电脑上的是发行版，也就是内核加上一整套用户程序、包管理器和默认配置。

发行版之间主要差在包管理器和默认组件，所以本站的安装命令常常按发行版分开写：

| 发行版系   | 代表                | 包管理器 |
| ---------- | ------------------- | -------- |
| Debian 系  | Debian、Ubuntu      | `apt`    |
| Red Hat 系 | Fedora、RHEL、Rocky | `dnf`    |
| Arch 系    | Arch、Manjaro       | `pacman` |

各发行版用的是同一个内核，`PATH`、权限和路径写法这些底层规则都一样。

### macOS

macOS 的底层系统叫 Darwin，Apple 把它开源了，[XNU 内核的源码](https://github.com/apple-oss-distributions/xnu)放在 GitHub 上。按 XNU 自己的说明，它是混合内核，由 Mach 内核和 FreeBSD 的部分组件组成，macOS 和 iOS 都用它。所以 macOS 终端里的很多命令跟 BSD 一样，跟 Linux 不一样。

所以**同名命令在 macOS 和 Linux 上，参数不一定相同**，`sed`、`date`、`stat` 最常遇到。网上的命令在 Linux 上能运行，在你的 Mac 上报错，多半是这个原因，不是你输错了。

## Windows 一支

早期的 MS-DOS 和建立在它上面的 Windows 9x 是一条线，Windows NT 是另外重新设计的一条线。MS-DOS 那条线早就停了，现在的 Windows 都属于 NT 这条线。

NT 有自己设计的文件系统、路径写法、权限模型和 API，跟 Unix 没有共同的祖先。所以本站的 Windows 命令要单独写。

### WSL

[适用于 Linux 的 Windows 子系统](https://learn.microsoft.com/en-us/windows/wsl/about)（WSL）能在 Windows 上运行真正的 Linux 环境。写代码时很多人用它。在 WSL 里，你按 Linux 的方式操作，本站标着 Linux 的命令都能用。

WSL 里的文件和 Windows 的文件在两套文件系统上。跨过这条边界读写文件比较慢，还会碰到后面讲的换行符和大小写问题。[微软的 WSL 文件系统文档](https://learn.microsoft.com/en-us/windows/wsl/filesystems)也建议，在 Linux 命令行里工作时，把文件放在 WSL 的文件系统里。

## 路径的写法

Unix 一支用正斜杠 `/` 分隔路径，路径从根目录 `/` 开始。

Windows 用反斜杠 `\` 分隔路径，路径前面还有盘符，例如 `C:\`。[微软的文件命名文档](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)规定了这一点，还列出了文件名里不能用的字符：

```text
< > : " / \ | ? *
```

`:` 和 `?` 也在里面。Unix 允许文件名里有这两个字符，所以在 Linux 上合法的文件名，同步到 Windows 时可能根本建不出来。

Windows 上的多数程序也认正斜杠。写跨平台的脚本时，用 `/` 通常更稳。

## 换行符

文本文件里每行的结尾，Unix 一支用一个 `LF` 字符，Windows 传统上用 `CR` 和 `LF` 两个字符。

这会影响协作。Windows 上的成员只改了一行就提交，Git 却可能显示整个文件都变了，因为每一行的结尾字符都换了。

Git 用 `core.autocrlf` 和 `.gitattributes` 处理这个问题，做法见 [Git 的理念与模型](/tutorial/git-concepts)。本仓库怎么处理，以仓库根目录的配置为准。

## 文件名的大小写

Unix 一支的文件系统通常区分大小写，`README.md` 和 `readme.md` 是两个文件。

Windows 默认不区分。微软的文档写的是：

> Do not assume case sensitivity.

同一份文档还说，NTFS 支持 POSIX 那样区分大小写，但默认不这么做。macOS 虽然属于 Unix 一支，它的默认文件系统也不区分大小写。

这一条最容易让 Git 出问题。你在 Mac 上把 `Readme.md` 改名成 `readme.md`，Git 可能认为什么都没变，而 Linux 上的 CI 找不到文件，就会失败。改名时用 `git mv`，不要在访达或文件资源管理器里直接改。

## 权限和可执行文件

Unix 一支给每个文件记三种权限：读、写、执行。文件能不能执行，看它的执行权限。

Windows 用另一套访问控制机制。文件能不能执行，主要看扩展名，例如 `.exe` 和 `.ps1`。

所以跨平台协作时，脚本的执行权限容易丢。Git 会记录这个权限，但从 Windows 提交时不一定能保留下来。

Windows 默认不让运行 PowerShell 脚本，这是执行策略管的，跟文件权限无关，见[终端、shell 与 PATH](/tutorial/terminal-shell-and-path#windows-上脚本跑不起来)。

## 本站文档怎么处理这些差异

| 你会看到的写法                             | 原因                                     |
| ------------------------------------------ | ---------------------------------------- |
| 命令分成 macOS / Linux 和 Windows 两栏     | 两支系统的命令不同                       |
| macOS 和 Linux 的命令不一样时，再分成两栏  | macOS 的很多命令来自 BSD，参数常常不一样 |
| Linux 的安装命令按 apt、dnf、pacman 分开写 | 各发行版的包管理器不同                   |
| 文件名一律用小写字母和连字符               | 避开大小写和保留字符两处差异             |

## 延伸阅读

- [The Open Group 的 UNIX 页面](https://www.opengroup.org/membership/forums/platform/unix)，UNIX 标准和认证
- [POSIX.1-2024](https://pubs.opengroup.org/onlinepubs/9799919799/)，本站多处引用的接口标准
- [kernel.org](https://www.kernel.org/)，Linux 内核官方网站
- [Apple 开源的 XNU 内核](https://github.com/apple-oss-distributions/xnu)
- [WSL 官方文档](https://learn.microsoft.com/en-us/windows/wsl/about)
- [微软的文件命名规则](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file)
