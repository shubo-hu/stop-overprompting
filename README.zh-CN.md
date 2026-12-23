# Stop Overprompting

[English](README.md) | 简体中文

一个 skill：别再让 agent 给现在的模型写 2025 年风味怀旧 prompt。

你的 agent 写的：

> 你是一位拥有 20 年经验的世界级资深代码审查专家。请一步一步思考，必须严格按以下步骤执行：
>
> 1. 阅读每个文件。
> 2. 列出所有问题。
> 3. 给每个问题打 1 到 10 分。
> 4. 严禁不阅读文件就回答。
>
> 重要：绝对不要跳过任何步骤。务必输出表格。

你想让ta写的：

> 这次改动涉及登录页，今晚上线，而且很难回滚。我想知道里面有没有什么会让用户登不进去，或者丢数据。你觉得哪里重要就看哪里，没法确认的也告诉我。

代理写prompt时，往往凭直觉写成训练语料里最常见的样子。

可惜，那边读prompt的早就不是GPT-4o了。

关于具体模型的说明都带日期，也会过时，所以集中堆在 [model-notes.md](skills/stop-overprompting/references/model-notes.md) ，并附各厂官方指南链接。

**和官方的区别：** Claude Code 自带的 [`/doctor prompt-audit`](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) 检查现有的 prompt，这个管写新的 prompt。这个的限制也更少，没那么多“不许”和“必须”。

例子是编的，只为说明意思。

skill 正文是英文，中文提问时一样可用。

## 安装

**Claude Code**

```bash
claude plugin marketplace add shubo-hu/stop-overprompting
claude plugin install stop-overprompting@stop-overprompting
```

**Codex**

```bash
codex plugin marketplace add shubo-hu/stop-overprompting
codex plugin add stop-overprompting@stop-overprompting
```

**Antigravity**

```bash
npx skills add shubo-hu/stop-overprompting -g -a antigravity
```

**Claude 应用**

下载本仓库，把 `skills/stop-overprompting` 文件夹压缩成 ZIP，再作为自定义 skill 上传。具体位置见 Anthropic 的[帮助页面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

**其他代理工具**

```bash
npx skills add shubo-hu/stop-overprompting
```

装的时候可以选你用的工具。这条和 Antigravity 那条用的都是 Vercel 的 [skills](https://github.com/vercel-labs/skills) 安装器，需要先有 Node.js。也可以自己复制 `skills/stop-overprompting` 文件夹。

文件夹遵循开放的 [Agent Skills](https://agentskills.io/specification) 格式，支持这个格式的工具应该都能读取。我自己只在 Claude 里用过。

## 改成适合你的样子

这个 skill 来自我自己的日常使用，所以有些段落讲的是我的经验。这些地方都标明了是“作者”（the author），免得你的代理把我的偏好当成你的。不合适的地方尽管改。

想法、标准和反馈是我的，大部分文字是 Claude 和我一起起草的。如果你觉得哪里不对，或者没讲清理由，欢迎提 issue。

## 我的其他 skill

- [Only My Rules](https://github.com/shubo-hu/only-my-rules)：找出 agent 自己编的、却写成是你要求的规则。
- [Attention Is All I Have](https://github.com/shubo-hu/attention-is-all-i-have)：让公式、图和解释挨在一起。

## 许可证

[MIT](LICENSE)
