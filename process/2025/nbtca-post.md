---
order: 4
maintainers:
  - user: m1ngsama
    since: 2025-10
---

# 撰写并发布你的第一篇 NBTCA 博客

每位社员都可以给 [NBTCA 博客](https://nbtca.space/blog)投稿，不限专业，也不限题材，学习笔记、活动回顾、工具指南和读书心得都行。

博客的源文件在 [Home 仓库](https://github.com/nbtca/Home)。投稿时，你在这个仓库里加一个 Markdown 文件，再创建一个 Pull Request（PR）。维护者评审后合并，文章就会发布到网站上。

投稿可以在网页上做，也可以在电脑上做。第一次投稿，建议在网页上做，只用浏览器，不用装软件。如果你已经会用终端，或者文章里图片和代码很多，可以在电脑上用 Git 和 Node 写作和构建，发布前就能看到文章的样子。

如果从来没有创建过 PR，先在 [dev101 练习仓库](https://github.com/nbtca/dev101)提交一段自我介绍。那里的流程和这里一样，要写的内容更少，出了错也不要紧。

## 投稿前先确认

稿件被退回，多半跟工具无关，而是下面这几个问题。

文章合并后，任何人都能看到它和你的署名，修改记录也会一直保留。署名用昵称加 GitHub 主页就够了，班级、学号和手机号都不要写。

截图和照片最好自己截、自己拍。用别人的图片，要先确认对方允许转载，并在文中写明出处。网上搜到的图大多有版权，不能直接用。

写教程时，每一步都自己照着做一遍。示例代码要能运行，文中介绍的功能要在已经发布的版本里找得到，否则读者照着做会卡住。

可以用 AI 起草，但每个事实、命令和链接都要自己核对，方法见[用 AI 帮忙写文档](/tutorial/manual/ai-assisted-writing)。

## 准备文章

### 元信息

每篇文章开头有一段元信息，夹在两行 `---` 之间。复制下面的模板，改成你自己的内容：

```markdown
---
layout: "../../layouts/MarkdownPost.astro"
title: "文章标题"
pubDate: 2026-12-02
description: "一两句话说明这篇文章讲什么，会显示在博客列表里。"
author:
  name: "你的昵称"
  url: "https://github.com/你的GitHub用户名"
cover:
  url: "https://nbtca.space/images/posts/文章名-cover.webp"
  alt: "一句话描述封面画面"
tags: ["标签一", "标签二"]
---

正文从这里开始。
```

- `layout` 照抄，不要改。
- `pubDate` 写成 `2026-12-02` 的格式。
- `tags` 的第一个标签会显示成文章的分类。
- `cover` 可以不写。要写的话，`url` 必须以 `https://nbtca.space/images/posts/` 开头，原因见下一节。

正文用 Markdown 写，常用语法见 [Markdown](/tutorial/markdown)。

### 图片

图片放进 `public/images/posts/` 文件夹，文件名用文章名开头，例如 `my-first-post-settings.webp`。在电脑上投稿，也可以给每篇文章建一个子文件夹，例如 `public/images/posts/my-first-post/`。

在文章里这样引用：

```markdown
![一句话描述画面](https://nbtca.space/images/posts/my-first-post-settings.webp)
```

图片用 WebP 格式，每张不超过 500 KB。PNG 和 JPG 可以在 <https://squoosh.app> 转换，打开网页后拖入图片，在右侧把格式选为 WebP，再下载。

文件名用英文小写字母和连字符，按图片内容起名，不要用 `IMG_0069.jpg` 这样的名字。在网页上投稿时，先在电脑上改好文件名再上传。

方括号里要写一句话描述画面，不能空着，看不到图片的读者靠它理解内容。

::: warning 注意
封面不要写成 `./_assets/cover.png` 这样的本地路径。构建时，本地封面会整张转成文字塞进首页和博客列表，让这些页面大好几倍，分享文章链接时也显示不出封面。
:::

图片要等 PR 合并后才发布，所以合并以前，`https://nbtca.space/images/posts/…` 这样的网址还打不开。

## 做法一：在网页上投稿

1. 打开 <https://github.com/nbtca/Home>，登录你的 GitHub 账号。如果没有账号，先在 <https://github.com> 注册。
2. 单击右上角的 **Fork**，再单击 **Create fork**。你的账号下会出现一份仓库副本，地址是 `github.com/你的用户名/Home`。后面的操作都在这份副本里做。
3. 新建文章。打开 `src/pages/posts` 文件夹，单击 **Add file**，再单击 **Create new file**。
   - 文件名填 `文章名.md`，用英文小写和连字符，例如 `my-first-post.md`。
   - 粘贴元信息模板和正文。单击 **Preview** 能看到大致效果，图片和样式要等发布后才显示。
   - 单击 **Commit changes**，提交说明写“投稿：文章标题”，提交到 `main`。这是你自己副本的 `main`，不影响协会的仓库。
4. 上传图片。回到仓库首页，打开 `public/images/posts` 文件夹，单击 **Add file**，再单击 **Upload files**，把改好名字的图片拖进去。提交说明写“添加《文章标题》的图片”，单击 **Commit changes**。
5. 创建 PR。回到仓库首页，单击 **Contribute**，再单击 **Open pull request**。确认上方写的是把 `你的用户名/Home` 的 `main` 合并进 `nbtca/Home` 的 `main`。
6. 标题写“投稿：文章标题”，在说明里用一两句话介绍文章，单击 **Create pull request**。

**验证**：页面跳到一个编号为 `#数字` 的 PR，里面有你新增的文章和图片。

## 做法二：在电脑上投稿

先按[配一台能跑本站的电脑](/tutorial/manual/local-dev-setup)的第一步到第四步安装 Git、GitHub CLI、Node 和 pnpm。Home 使用 Node 24，版本写在仓库的 `.node-version` 文件里。

1. Fork 并克隆仓库：

   ```bash
   gh repo fork nbtca/Home --clone
   cd Home
   pnpm install
   ```

   有 Home 写权限的成员直接克隆 `nbtca/Home`，不需要 Fork。

2. 创建分支：

   ```bash
   git switch -c post/文章名
   ```

3. 新建 `src/pages/posts/文章名.md`，把图片放进 `public/images/posts/`。
4. 启动预览，在浏览器里打开终端显示的地址，找到你的文章：

   ```bash
   pnpm dev
   ```

5. 写完以后，完整构建一次：

   ```bash
   pnpm build
   ```

   没有报错再继续。构建失败时，在输出里找含有你的文件名的那一行。

6. 提交并推送：

   ```bash
   git add src/pages/posts/文章名.md public/images/posts
   git commit -m "post: 添加《文章标题》"
   git push -u origin post/文章名
   ```

7. 创建 PR：

   ```bash
   gh pr create --repo nbtca/Home --title "投稿：文章标题"
   ```

**验证**：终端输出一个 PR 链接，打开后能看到你的改动。

## 评审和修改

从 Fork 提交的 PR 不会自动构建网站，合并前全靠维护者人工检查。提交前，对照[准备文章](#准备文章)一节，把元信息和图片再检查一遍，可以少改几次。

维护者读完文章会在 PR 里留言，意见可能涉及格式、事实、版权和隐私。你可以按意见修改，也可以留言说明自己的理由。在网页上投稿的，在你的副本里打开文件，单击铅笔图标修改并提交。在电脑上投稿的，改完提交，再运行 `git push`。PR 会自动更新，不用重新创建。

评审通过后，维护者会合并 PR，几分钟后文章就出现在 <https://nbtca.space/blog>。

## 故障排查

| 情况 | 处理方法 |
| --- | --- |
| 找不到 **Contribute** 按钮 | 打开 <https://github.com/nbtca/Home/compare>，单击 **compare across forks**，选择你的仓库和分支 |
| 评审说封面是本地路径 | 把封面上传到 `public/images/posts/`，`url` 改成 `https://nbtca.space/images/posts/图片文件名` |
| `pnpm build` 失败 | 在输出里找到含有你的文件名的那一行。常见原因是元信息里少了引号，或者缩进不对 |
| `git push` 提示没有权限 | 运行 `git remote -v`，确认地址里是你的用户名，也就是推送到了自己的 Fork |
| 文章合并了，但网站上没有 | 等几分钟再刷新。半小时后还没有，就在 PR 里留言 |

还是解决不了，就在群里提问，或者在 PR 里留言。
