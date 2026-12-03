---
order: 7
maintainers:
  - user: m1ngsama
    since: 2026-09
---

# VitePress

本文讲本站怎样把一堆 Markdown 文件变成网站，以及除了标准语法，你还能用哪些写法。

## 文件和网址的对应

本站用 [VitePress](https://vitepress.dev/) 1.6.4 构建。VitePress 是基于 [Vite](https://vite.dev/) 和 Vue 的静态站点生成器，它[把每个 Markdown 文件编译成一个页面](https://vitepress.dev/guide/routing)，页面的网址就是文件相对仓库根目录的路径。

| 文件                   | 网址                 |
| ---------------------- | -------------------- |
| `tutorial/markdown.md` | `/tutorial/markdown` |
| `tutorial/index.md`    | `/tutorial/`         |

所以**文件名就是网址**，改文件名就等于换了网址，别处的链接会跟着失效，起名时要想清楚。站内链接都写成以 `/` 开头的绝对路径，文件移动后，搜这个路径就能把链接一次改全。

[vitepress.dev](https://vitepress.dev/) 上的文档现在按 2.0 测试版写，其中有些功能 1.6.4 还没有，例如脚注。拿不准时，以本站构建出来的结果为准。通用的 Markdown 语法见 [Markdown](/tutorial/markdown)，仓库的协作规则见 [CONTRIBUTING.md](https://github.com/nbtca/documents/blob/main/CONTRIBUTING.md)，本文不再重复。

## frontmatter

文件开头两行 `---` 之间的 YAML 叫 [frontmatter](https://vitepress.dev/guide/frontmatter)，它描述这一页，本身不显示在正文里。本站规定了自己的字段：

```yaml
---
order: 12 # 在侧栏分组里的位置，缺省则排到末尾
maintainers:
  - user: m1ngsama # GitHub 用户名，不带 @
    since: 2026-09 # YYYY-MM
---
```

`archived/` 下的页面用 `archive:` 代替 `maintainers:`，里面有 `date`、`source`、`transcriber` 等字段。具体要求以仓库里的测试为准，少了字段或格式不对，CI 就会失败。

## 自定义容器

本站用得最多的扩展是[自定义容器](https://vitepress.dev/guide/markdown#custom-containers)，写法如下：

```md
::: warning 注意
内容
:::
```

VitePress 提供 `tip`、`info`、`warning`、`danger` 和 `details` 五种容器。类型后面的文字是标题，不写就用默认标题。`details` 显示成可以折叠的块，适合放篇幅长、又不是人人都要看的内容。

本站按 [ASD-STE100](https://www.asd-ste100.org/) 的规则把提示分成三级，只用下面三种写法：

| 写法                | 用途                                       |
| ------------------- | ------------------------------------------ |
| `::: danger 警告`   | 操作可能使人受伤，例如触电、电池起火。     |
| `::: warning 注意`  | 操作可能损坏设备或丢失数据。               |
| `::: info 注`       | 只提供信息，不包含命令。                   |

警告和注意的第一句写一条明确的命令，接着用一两句话说明风险。把它们放在对应的操作步骤前面。

## 代码块的几种写法

[代码组](https://vitepress.dev/guide/markdown#code-groups)把同一件事在不同系统上的写法放进几个标签页。本站凡是分平台的命令都这样写：

````md
::: code-group

```bash [macOS]
brew install node@22
```

```powershell [Windows]
winget install OpenJS.NodeJS.22
```

:::
````

要[高亮某几行](https://vitepress.dev/guide/markdown#line-highlighting-in-code-blocks)，在语言后面写行号，例如 ` ```js{2,4-6} `。

在代码行末尾写 `// [!code ++]` 或 `// [!code --]` 注释，这一行会显示成绿色或红色，用来[标出增删](https://vitepress.dev/guide/markdown#colored-diffs-in-code-blocks)。

写 `<<< @/path/to/file` 可以[直接导入仓库里的文件](https://vitepress.dev/guide/markdown#import-code-snippets)。源文件改了，页面上的代码会跟着变，不会过时。

## 其他可用的扩展

| 写法                   | 效果                                                                               |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `[[toc]]`              | 在这个位置生成本页目录                                                             |
| `:tada:`               | [emoji](https://vitepress.dev/guide/markdown#emoji)                                |
| `> [!NOTE]`            | [GitHub 风格的提示块](https://vitepress.dev/guide/markdown#github-flavored-alerts) |
| ` ```mermaid `         | 流程图，本站通过插件启用                                                           |

流程、结构和先后顺序用 Mermaid 画出来，比纯文字清楚。不需要图的地方就不要画。

## 标题锚点

中文标题生成的锚点保留汉字，空格换成连字符，英文字母变成小写。例如 `## 代理相关的环境变量` 的锚点是 `#代理相关的环境变量`，`## Git 的代理配置层级` 的锚点是 `#git-的代理配置层级`。

在别的页面引用锚点之前，先构建一次，从产物里取出实际的锚点：

```bash
pnpm docs:build
grep -oE '<h2[^>]*id="[^"]+"' .vitepress/dist/tutorial/markdown.html
```

改了标题，别处指向它的锚点链接就断了。改之前先搜一遍哪些页面在引用它：

```bash
grep -rn 'tutorial/你改的那页#' tutorial/ archived/ about/ process/
```

`pnpm run ci:verify` 也会查出这类断链，但自己先搜一遍，可以少返工一次。你也可以用 [`{#自定义锚点}`](https://vitepress.dev/guide/markdown#custom-anchors) 给标题定一个固定的锚点，以后改标题文字，锚点也不会变。

## 本站的编者按标记

`archived/` 下用 `〔〕` 标出编者按，本站给它做了专门的样式，规则写在 `utils/markdown-pipeline.ts` 里。

如果整段文字以 `〔` 开头，这一段会显示成一个带“编者”标签的框：

```md
〔上面两份纪要都保留在本站。两者详略之别，正是这一节所指。〕
```

写在句子中间的 `〔〕` 不会变成框，按普通文字显示。

以 `〔待核实`、`〔待补充` 或 `〔待补` 开头的内容，会显示成带同名标签的待办标记，用来标出本站不肯靠猜来补的空缺：

```md
〔待核实：当时的具体人数原件未记。〕
```

这套标记只在 `archived/` 下用，其他页面不要用。

## 本站自有组件

VitePress 允许[在 Markdown 里直接写 Vue 组件](https://vitepress.dev/guide/using-vue)。本站在 `.vitepress/theme/components.ts` 里注册了十一个组件：`Band`、`FactStrip`、`Figure`、`FigureGrid`、`LinkCard`、`LinkCards`、`MarkdownRules`、`PageHero`、`Split`、`Timeline` 和 `TimelineEntry`。

最常用的是 `Figure`。跟直接插图片相比，它多了替代文字、图注和出处：

```md
<Figure src="../assets/example.webp" alt="给读不到图的人描述画面" caption="图注写图上看不见的信息" date="2026-09" source="协会照片档案" />
```

`alt` 写给看不到图片的人，描述画面本身。`caption` 写图上看不出来的信息，例如时间、场合、这张图为什么值得看。两者不要写成一样的内容。

图片都用 WebP 格式。本站开了[图片懒加载](https://vitepress.dev/guide/markdown#image-lazy-loading)，读者滚动到图片附近时才下载它。写法照着已有的页面写就行，`concepts/` 和 `about/` 下有很多例子。

## 开发、构建和预览

| 命令                | 用途                                 |
| ------------------- | ------------------------------------ |
| `pnpm docs:dev`     | 开发服务器，改完即时刷新             |
| `pnpm docs:build`   | 生成 `.vitepress/dist/` 下的最终站点 |
| `pnpm docs:preview` | 起一个本地服务器托管上一步的产物     |

如果还没有构建过，`docs:preview` 会提示你先运行 `docs:build`。

## 验证要看构建产物

开发服务器和正式构建走的是两条路。开发服务器边打开边编译，正式构建还要打包、生成静态页面、给资源文件名加上哈希。所以有些问题只在构建产物里出现：

- 图片在开发服务器上能显示，构建后却指向一个不存在的文件。
- Markdown 在开发服务器上渲染正常，构建后却显示成原样的符号，见[强调的边界规则](/tutorial/markdown#强调的边界规则)。
- 组件在开发服务器上能用，生成静态页面时却因为用到了浏览器才有的功能而报错。

所以判断对不对，要看 `dist` 里的 HTML，不要看开发服务器上的页面：

```bash
pnpm docs:build
pnpm run ci:verify                    # 检查产物完整性与断链
grep -r "要确认的内容" .vitepress/dist/
```

推送前把四项检查都跑一遍：

```bash
pnpm run ci:lint
pnpm test -- --run
pnpm docs:build
pnpm run ci:verify
```

## 延伸阅读

- [VitePress 官方文档](https://vitepress.dev/)
- [VitePress 的 Markdown 扩展](https://vitepress.dev/guide/markdown)
- [在 Markdown 中使用 Vue](https://vitepress.dev/guide/using-vue)
- [Vite 官方文档](https://vite.dev/)
- [本仓库的 CONTRIBUTING.md](https://github.com/nbtca/documents/blob/main/CONTRIBUTING.md)
