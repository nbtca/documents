---
order: 5
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# Git 的理念与模型

本文讲 Git 在仓库里存了什么、怎样存。知道了这些，各条命令的行为就能自己推出来，不用死记。

## 概览

Git 每次提交都把整个目录当时的样子存成一份快照。快照里的每个对象都用内容的哈希值命名，所以内容一样的对象名字也一样，写进去以后就不能再改。平时用 Git，就是把改动在工作区、索引和 HEAD 这三个位置之间搬来搬去。分支、标签和 HEAD 都只是指向某次提交的指针，所以创建和切换都很快。

文中的术语链接指向 [Git 官方术语表](https://git-scm.com/docs/gitglossary)，想看原始定义可以点进去。

## Git 存的是快照

有的版本控制系统只记录每次改了哪几行。Git 记录的是每次提交时所有文件的完整内容，并把它们拆成四种对象：

- [blob](https://git-scm.com/docs/gitglossary#def_blob_object) 存一个文件的内容，不存文件名。
- [tree](https://git-scm.com/docs/gitglossary#def_tree_object) 对应一个目录，列出目录里的 blob 和子 tree，以及它们的名字和权限。
- [commit](https://git-scm.com/docs/gitglossary#def_commit_object) 指向一个 tree，记着作者、时间和说明，还指向上一次提交，也就是父提交。
- [tag](https://git-scm.com/docs/gitglossary#def_tag_object) 给某个对象起一个名字，并附上说明。

文件名存在 tree 里，不在 blob 里。所以两个文件内容相同，仓库里只存一份 blob。

## 对象名就是内容的哈希

Git 用对象内容的哈希值给对象命名，术语表把这个名字叫作 [object name](https://git-scm.com/docs/gitglossary#def_object_name)。内容相同，名字就一定相同。内容一改，名字也跟着变，得到的是一个新对象，原来的对象保持不变。

每个 commit 都记着父提交的名字，所以提交历史连成了一条哈希链。改了历史上的某次提交，它后面每次提交的名字都会变。rebase 会改掉这些名字，所以人们说它“重写历史”。别人已经拿到的提交，重写以后就和他们手里的对不上了，所以推送过的提交不要随便重写。

Git 默认的哈希算法仍是 SHA-1。按[过渡设计文档](https://git-scm.com/docs/hash-function-transition)的说法，Git 在 2018 年底选定 SHA-256 接替它。新建仓库时可以用 [`git init`](https://git-scm.com/docs/git-init) 的 `--object-format` 选项指定算法，`git init` 的文档里写着：

> `sha1` is the default. Note: At present, there is no interoperability between SHA-256 repositories and SHA-1 repositories.

查看当前仓库用的是哪一种：

```bash
git rev-parse --show-object-format
```

## 工作区、索引、HEAD

| 位置                                                            | 是什么                                           |
| --------------------------------------------------------------- | ------------------------------------------------ |
| [工作区](https://git-scm.com/docs/gitglossary#def_working_tree) | 你正在编辑的那些文件                             |
| [索引](https://git-scm.com/docs/gitglossary#def_index)          | 下一次提交的草稿，`git add` 往这里放，也叫暂存区 |
| [HEAD](https://git-scm.com/docs/gitglossary#def_HEAD)           | 当前分支最新那次提交                             |

```bash
git status          # 三者之间的差异
git diff            # 工作区 与 索引 的差异
git diff --staged   # 索引 与 HEAD 的差异
```

新手常遇到这种情况：改了文件，`git commit` 却说没有可提交的内容。这是因为改动还在工作区，没有用 `git add` 放进索引。

## 分支只是一个指针

很多人以为[分支](https://git-scm.com/docs/gitglossary#def_branch)是一份代码副本。其实它只是指向某次提交的指针，存在 `.git/refs/` 下，文件里只写着一个对象名。所以创建分支几乎不花时间，也不占空间。提交时，当前分支的指针会移到新提交上。

[HEAD](https://git-scm.com/docs/gitglossary#def_HEAD) 通常指向当前分支，再由分支指向提交。如果 HEAD 直接指向某次提交，就处在 [detached HEAD](https://git-scm.com/docs/gitglossary#def_detached_HEAD) 状态，这时做的提交不属于任何分支。[reflog](https://git-scm.com/docs/gitglossary#def_reflog) 记着这些指针最近每一次移动，操作失误以后可以靠它找回原来的提交。

```bash
git switch -c new-branch   # 建分支并切过去
git branch -v              # 各分支指向哪次提交
git reflog                 # 指针移动记录
```

以前 `git checkout` 既切分支又恢复文件。现在这两件事分给了 [`git switch`](https://git-scm.com/docs/git-switch) 和 [`git restore`](https://git-scm.com/docs/git-restore)，前者切分支，后者恢复文件。`git checkout` 仍然可以用。

## 合并与变基

合并两个分支时，Git 先找出它们最近的共同祖先，叫作 [merge base](https://git-scm.com/docs/git-merge-base)，再拿共同祖先和两边的最新版本做三方比较。如果当前分支的提交全都在对方的历史里，Git 只要把指针往前移，这叫 [fast-forward](https://git-scm.com/docs/gitglossary#def_fast_forward)，不会产生新提交。否则 Git 会生成一个有两个父提交的[合并提交](https://git-scm.com/docs/gitglossary#def_merge)。

[rebase](https://git-scm.com/docs/gitglossary#def_rebase) 的做法不同。它把你的提交一个一个重新应用到新的起点上。父提交变了，提交的名字也就变了，所以 rebase 得到的是一批新提交，原来那批不再有分支指向它们。

merge 保留了历史上真实的分叉，rebase 让历史变成一条直线，但换掉了提交的名字。选哪个，要看别人有没有在这些提交的基础上继续工作。如果有，就不要 rebase。

## 冲突长什么样

两个分支改了同一处，Git 不知道该留哪一边，就把两边的内容都写进文件，然后停下来等你决定。[git-merge 文档](https://git-scm.com/docs/git-merge#_how_conflicts_are_presented)说明了这种标记：

```text
<<<<<<< HEAD
你这边的内容
=======
对方的内容
>>>>>>> other-branch
```

解决冲突时，先打开文件，删掉 `<<<<<<<`、`=======` 和 `>>>>>>>` 这三行标记和不要的内容，只留下最终想要的内容。然后用 `git add` 告诉 Git 这个文件已经处理好，最后用 `git commit` 完成合并。

```bash
git status          # 列出还有哪些文件处于冲突状态
git add 文件名
git commit
```

如果想放弃这次合并，回到合并前的状态：

```bash
git merge --abort
```

## 和远程交换

每次克隆得到的都是一个完整的仓库，包含全部历史。和别人交换提交要通过[远程仓库](https://git-scm.com/docs/gitglossary#def_remote)。

| 命令                                                          | 做什么                                  |
| ------------------------------------------------------------- | --------------------------------------- |
| `git clone`                                                   | 首次把整个仓库复制到本地                |
| [`git fetch`](https://git-scm.com/docs/gitglossary#def_fetch) | 把远程的新提交取回本地，不动你的工作区  |
| [`git pull`](https://git-scm.com/docs/gitglossary#def_pull)   | fetch 之后再 merge 或 rebase 进当前分支 |
| [`git push`](https://git-scm.com/docs/gitglossary#def_push)   | 把本地提交送到远程                      |

`git push -u origin branch` 里的 `-u` 把远程的 `branch` 记成本地分支的[上游分支](https://git-scm.com/docs/gitglossary#def_upstream_branch)。记下以后，在这个分支上运行 `git push` 和 `git pull` 都不用再写远程和分支名。

`pull` 会直接改动你的当前分支。如果想先看看别人改了什么再决定怎么合并，就用 `fetch`。

## HTTPS 还是 SSH

同一个仓库可以用两种地址访问，两种地址的认证方式不同。

```bash
git remote -v       # 先看你用的是哪种
```

以 `https://github.com/...` 开头的地址走 HTTPS，用令牌认证。每次都输入令牌很麻烦，可以让[凭据存储](https://git-scm.com/docs/gitcredentials)记住它。各平台常用的凭据存储不同，macOS 用钥匙串，Windows 用 Git Credential Manager，Linux 上常用 libsecret。用 `gh auth login` 登录时，GitHub CLI 可以把自己设成 Git 的凭据助手，这样就不用另外配置了。

以 `git@github.com:...` 开头的地址走 SSH，用一对密钥认证，配置方法见 [GitHub 的 SSH 文档](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)。

排查网络问题时要记住，**`http.proxy` 只对 HTTPS 地址生效**，远程地址是 SSH 时它不起作用，见[给 Git 单独配代理](/tutorial/computer-networking-and-proxies#给-git-单独配代理)。

## 跨平台协作的两个坑

不同[操作系统](/tutorial/operating-systems)处理换行符和文件名大小写的方式不同。大家用不同的系统改同一个仓库时，这两处差别最容易出问题。

### 换行符

Linux 和 macOS 用 `LF` 换行，Windows 一般用 `CRLF`。如果换行符没有统一，Windows 上的成员只改了一行，提交后的 diff 也可能显示整个文件都变了。

[`core.autocrlf`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreautocrlf) 决定 Git 在检出和提交时怎样转换换行符：

> Setting this variable to "true" is the same as setting the text attribute to "auto" on all files and `core.eol` to "crlf". Set to true if you want to have CRLF line endings in your working directory and the repository has LF line endings. This variable can be set to `input`, in which case no output conversion is performed.

通常 Windows 上设为 `true`，macOS 和 Linux 上设为 `input`。但这要靠每个人自己设置，更可靠的办法是在仓库里放一个 [`.gitattributes`](https://git-scm.com/docs/gitattributes) 文件，让规则跟着仓库走。

::: info 注
仓库里的 `.gitattributes` 优先于你本机的 `core.autocrlf`。改本机配置以前，先看看仓库里有没有 `.gitattributes`。
:::

### 大小写

Windows 和 macOS 的默认文件系统不区分大小写，Linux 区分。在 Mac 上把 `Readme.md` 改名为 `readme.md`，Git 可能认为什么都没变，而 Linux 上的 CI 会因为找不到文件而失败。

所以改名要用 Git 的命令，不要在访达或资源管理器里直接改：

```bash
git mv Readme.md readme.md
```

相关的配置是 [`core.ignoreCase`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-coreignoreCase)。在不区分大小写的文件系统上，`git clone` 和 `git init` 创建仓库时会自动把它设为 `true`。

## 不想提交的文件

构建产物、依赖目录和本地配置不要放进仓库。在 [`.gitignore`](https://git-scm.com/docs/gitignore) 里每行写一个匹配规则：

```text
node_modules/
.vitepress/dist/
.DS_Store
```

`.gitignore` 只管还没有提交过的文件。一个文件已经提交过，再写进 `.gitignore` 也不会从仓库里消失，要先把它从索引里移出去：

```bash
git rm --cached 文件名
```

## 哪些概念其实属于 GitHub

Git 本身只有分支、提交和远程仓库。Pull Request、fork、评审和分支保护都是 GitHub 这类平台加上去的功能。

Pull Request 请求把一个分支合并进另一个分支，大家也在里面评审和讨论。fork 在平台上给你复制一份属于自己的仓库。评审时，评审人可以留言，也可以批准修改。分支保护限制谁能向某些分支推送，以及合并前要满足什么条件。

NBTCA 怎样用这些功能，见 [GitHub 工作流](/tutorial/manual/github-workflow)。

## 常用命令动了什么

| 命令         | 动了什么                                       |
| ------------ | ---------------------------------------------- |
| `git add`    | 工作区 → 索引                                  |
| `git commit` | 索引 → 新的 commit 对象，并把当前分支指针前移  |
| `git switch` | 移动 HEAD，并把工作区换成目标提交的内容        |
| `git merge`  | 造一个有两个父提交的 commit，或直接前移指针    |
| `git rebase` | 用新的父提交重放出一批新 commit                |
| `git reset`  | 移动分支指针，按参数决定是否一并改索引和工作区 |
| `git reflog` | 只读，列出指针移动记录                         |

## 延伸阅读

- [《Pro Git》第 10 章 Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)，中文版见[同书中文翻译](https://git-scm.com/book/zh/v2)
- [Git 官方术语表](https://git-scm.com/docs/gitglossary)
- [Git 官方参考手册](https://git-scm.com/docs)
- [GitHub 的 SSH 连接文档](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
