---
order: 19
maintainers:
  - user: m1ngsama
    since: 2026-10
---

# 让 AI 审一页文档

本文讲怎样给 AI agent 装上协会的审稿 skill `nbtca-docs-review`，让它按本站的写法审一页文档。装上以后，agent 会先交一份报告，只改你同意的那几条。

## 这个 skill 管什么

如果只对 agent 说“帮我把这页改好一点”，它往往直接改文件，还会凭记忆往里加内容。装了这个 skill，agent 会先交报告，等你回复再动手。拿不准的事实，它写成问题留给作者，自己不改。

这个 skill 只审写法，例如一页是不是只讲一件事，标题和步骤清不清楚，有没有空话。事实对不对，仍然要你自己核实，方法见[用 AI 帮忙写文档](/tutorial/manual/ai-assisted-writing)。

skill 是一个放着说明文件的文件夹，agent 碰到对应的任务时会自动读这些文件，格式见 [Agent Skills 规范](https://agentskills.io/specification)。这个 skill 只在 Claude Code 里测试过。

## 第一步：安装 skill

克隆 skill 仓库，把其中的 `nbtca-docs-review` 文件夹复制到 agent 的 skills 目录。Claude Code 的个人 skills 目录是 `~/.claude/skills/`，出处见 [Claude Code 文档](https://code.claude.com/docs/en/skills#where-skills-live)。

::: code-group

```bash [macOS / Linux]
git clone https://github.com/nbtca/skills.git
mkdir -p ~/.claude/skills
cp -r skills/skills/nbtca-docs-review ~/.claude/skills/
```

```powershell [Windows]
git clone https://github.com/nbtca/skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse skills\skills\nbtca-docs-review "$HOME\.claude\skills\"
```

:::

Windows 的命令没有测试过。用别的 agent 时，把目标目录换成那个 agent 的 skills 目录，位置查它的文档。如果 `git clone` 连不上 GitHub，见[上网、搜索与网络排障](/tutorial/manual/net-usage)。

**验证**：`~/.claude/skills/nbtca-docs-review/` 下有一个 `SKILL.md` 文件和一个 `references` 文件夹。

## 第二步：让 agent 审一页

告诉 agent 要审哪一页，下面三种说法任选一种：

- 给出本站的网址，例如“帮我审一下 `https://docs.nbtca.space/tutorial/manual/google-calendar`”。
- 给出本地仓库里的文件路径。
- 直接把草稿发给它，并说明这一页属于哪个板块。

**验证**：agent 回复一份报告，分“结论”“问题”“需要核实”“维护者”四节，最后问你按哪几条改。这时它还没有改任何文件。

“问题”一节最多七条，每条标明是“行文”还是“结构”。行文只改措辞，不改内容。结构包括拆分页面、删掉或移动章节、改标题。改结构会影响网址或锚点，通常要单独开一个 Pull Request。

## 第三步：选出要改的条目

回复要改的条目编号，例如“按 1、3、6 改”，agent 只改这几条。如果你本地有仓库，agent 会直接改文件，你用 `git diff` 检查后再提交。如果你只用网页编辑器，agent 会给出改好的全文，你把全文粘贴进编辑框，再按[写一页文档](/tutorial/manual/writing-documents)提交。

**验证**：改动里只有你选的那几条，页面开头两行 `---` 之间的元信息没有变。

## 处理“需要核实”一节

这一节列的是 agent 发现了、但不该由它回答的问题，例如页面里前后矛盾的说法、它没法检查的链接和命令，以及缺了关键条件的句子。这些问题要你自己查清，或者去问这一页的维护者。查清之前，不要改原句。

## agent 不会替你做的事

agent 不改事实。版本号、命令、人名和日期有疑问时，它只提出问题。

对 `archived/` 下照录原件的页面，agent 不改正文。发现像是笔误的地方，它会请你对照原件。

页面缺了一节时，agent 只指出缺什么，不替作者写。

## 相关页面

- [用 AI 帮忙写文档](/tutorial/manual/ai-assisted-writing)：哪些活可以交给 AI。
- [写一页文档](/tutorial/manual/writing-documents)：提交流程。
- [nbtca/skills](https://github.com/nbtca/skills/tree/main/skills/nbtca-docs-review)：这个 skill 的源文件。
