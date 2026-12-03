---
order: 6
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# Markdown

本文讲你写的 Markdown 按哪套规则解析，哪些写法会渲染出错，以及本站的检查会拦下什么。

## 现在通行的两套规则

Markdown 是 John Gruber 在 2004 年提出的。他的[原始说明](https://daringfireball.net/projects/markdown/syntax)附了一个 Perl 写的转换程序，但没有把边界情况规定清楚，各家实现对同一段文字常常给出不同的结果。后来有了两套更严格的规则。[CommonMark](https://spec.commonmark.org/) 把语法逐条写死，还附了一整套测试用例，当前版本是 [0.31.2](https://spec.commonmark.org/0.31.2/)。[GitHub Flavored Markdown](https://github.github.com/gfm/)（GFM）在 CommonMark 的基础上加了表格、任务列表等五项扩展。

写本站的文档，按 CommonMark 加 GFM 理解就够了，拿不准时以 CommonMark 规范为准。本站在这之上还有自己的扩展，见 [VitePress](/tutorial/vitepress)。

## 基本语法

| 写法                      | 结果            |
| ------------------------- | --------------- |
| `# 标题` 到 `###### 标题` | 一到六级标题    |
| `**粗体**`                | 粗体            |
| `*斜体*`                  | 斜体            |
| `` `代码` ``              | 行内代码        |
| `- 项` 或 `1. 项`         | 无序 / 有序列表 |
| `> 引用`                  | 引用块          |
| `---`                     | 分隔线          |

链接和图片这样写：

```md
[显示的文字](/tutorial/markdown)
![给读不到图的人描述画面](./assets/example.webp)
```

站内链接写成以 `/` 开头的绝对路径。

代码块的前后各用三个反引号，开头要标上语言：

````md
```bash
pnpm install --frozen-lockfile
```
````

段落之间要空一行。只换一行不会分段，两行会连成一段。

## 强调的边界规则

下面两行只差一个句号的位置，渲染结果却完全不同，本站就出过这个问题。

| 写法             | 渲染结果               |
| ---------------- | ---------------------- |
| `**加粗。**后文` | 星号原样显示，没有变粗 |
| `**加粗**。后文` | 正常变粗               |

原因在 CommonMark 对[右侧界定符](https://spec.commonmark.org/0.31.2/#right-flanking-delimiter-run)的定义：

> A right-flanking delimiter run is a delimiter run that is (1) not preceded by Unicode whitespace, and either (2a) not preceded by a Unicode punctuation character, or (2b) preceded by a Unicode punctuation character and followed by Unicode whitespace or a Unicode punctuation character.

意思是，结尾的 `**` 前面如果是标点，后面就必须是空白或标点，否则它不算结束标记。开头的 `**` 有一条[对称的规则](https://spec.commonmark.org/0.31.2/#left-flanking-delimiter-run)。

下表每一行都用本站的 markdown-it 实际渲染过。别的 Markdown 实现在边界上可能不一样。

| 输入                   | 是否生效 |
| ---------------------- | -------- |
| `**加粗。**后文`       | 否       |
| `**加粗，**后文`       | 否       |
| `**加粗!**后文`        | 否       |
| `**bold.**after`       | 否       |
| `后文**。加粗**`       | 否       |
| `**加粗**。后文`       | 是       |
| `**加粗。** 后文`      | 是       |
| `**加粗。**、后文`     | 是       |
| `前文，**加粗**，后文` | 是       |

从表里能看出，标点在星号里侧、而星号外侧紧挨着普通字符时，强调就会失效。英文也一样，`**bold.**after` 同样不生效。中文里更常碰到，因为中文标点后面一般不加空格。

避开的办法是**把标点放到星号外面**，写 `**加粗**。后文`，不写 `**加粗。**后文`。

渲染失败时，源文件看上去一切正常，所以改完要在构建产物里确认，方法见 [VitePress](/tutorial/vitepress#验证要看构建产物)。

## GFM 的五项扩展

下面几项不在 CommonMark 里，[GFM 规范](https://github.github.com/gfm/)给每一项单独写了一节。

[表格](https://github.github.com/gfm/#tables-extension-)用 `|` 分列，第二行用 `---` 隔开表头，冒号控制对齐：

```md
| 左对齐 | 居中 | 右对齐 |
| :----- | :--: | -----: |
| a      |  b   |      c |
```

[任务列表](https://github.github.com/gfm/#task-list-items-extension-)写作 `- [ ]` 和 `- [x]`。[删除线](https://github.github.com/gfm/#strikethrough-extension-)写作 `~~文字~~`。

[自动链接](https://github.github.com/gfm/#autolinks-extension-)会把文中裸露的网址变成链接。本站的检查不允许裸网址，你要写成带方括号和圆括号的完整链接，或者用尖括号把网址包起来。

[禁用部分 HTML 标签](https://github.github.com/gfm/#disallowed-raw-html-extension-)会把 `<script>`、`<iframe>` 等标签转义成文字。本站用的 markdown-it 不做这一项转义。

## 转义和展示语法本身

要显示 `*`、`_`、`#`、`` ` `` 这些符号本身，在前面加一个反斜杠。哪些字符可以这样转义，见 CommonMark 的[反斜杠转义](https://spec.commonmark.org/0.31.2/#backslash-escapes)一节。

要在文中展示 Markdown 写法，用行内代码最省事，因为行内代码里的内容不会被解析。要展示一整段带三个反引号的内容，外面用四个反引号包住。

## 中文的引号和方括号

引号用 `“”`，不用 `「」`。在中文句子里引用英文原文，也用 `“”` 括起来。

`〔〕` 是编者按专用的符号，只在 `archived/` 下使用，本站会把它渲染成特殊的样式，见 [VitePress](/tutorial/vitepress#本站的编者按标记)。

## 本站的检查会拦下什么

`pnpm run ci:lint` 会运行 [markdownlint](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md)。本站关掉了其中四条规则，所以行多长都行（MD013），可以写 HTML（MD033），第一行不必是标题（MD041），强调用星号还是下划线都行（MD049）。

其余规则都开着。在本地提交时，行尾空格、连续空行和文件末尾缺换行这类问题会自动修好。在线编辑器报出的问题，下面都有说明。单击报错旁边的“规则说明”，会跳到对应的那一条。编辑器里标着“自动修复”的问题可以一键改好，其余的按说明手动改。

<MarkdownRules />

在本地写作时，多数问题也可以用这条命令自动修好：

```bash
pnpm run lint
```

它会直接改好文件。改完再运行 `pnpm run ci:lint`，确认没有剩下的问题。

## 延伸阅读

- [CommonMark 规范 0.31.2](https://spec.commonmark.org/0.31.2/)，附带可以运行的测试用例
- [CommonMark 在线试验场](https://spec.commonmark.org/dingus/)，拿不准某种写法时可以直接试
- [GitHub Flavored Markdown 规范](https://github.github.com/gfm/)
- [markdownlint 规则说明](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md)
- [John Gruber 的原始语法说明](https://daringfireball.net/projects/markdown/syntax)
