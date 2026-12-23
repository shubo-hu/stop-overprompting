# Stop Overprompting

English | [简体中文](README.zh-CN.md)

A skill that stops your agent writing 2025-style prompts for today's models.

What your agent writes:

> You are a world-class senior code reviewer with 20 years of experience. Think step by step. You MUST follow these steps EXACTLY:
>
> 1. Read every file.
> 2. List all issues.
> 3. Rate each one from 1 to 10.
> 4. NEVER answer without reading files first.
>
> IMPORTANT: NEVER skip a step. ALWAYS output a table.

What you want it to write:

> This change touches the login page and goes live tonight. It's hard to roll back, so I want to know if anything in it could lock users out or lose data. Look wherever you think matters, and tell me what you couldn't check.

Agents often write prompts like it's 2025 because of training data cutoff. Prompts for GPT-4o no longer suit today's models. Tell them why the job matters, and leave the how to them.

Notes on particular models are dated and will go stale, so they live in [model-notes.md](skills/stop-overprompting/references/model-notes.md), with links to the vendors' own guides.

**How it differs from the official one:** Claude Code's own [`/doctor prompt-audit`](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md) checks the prompts you already have. This one is for writing new ones. It is also less restrictive, with fewer DON'Ts and MUSTs.

The examples are made up to show the idea.

## Install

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

**Claude app**

Download this repository, zip the folder `skills/stop-overprompting`, and upload the ZIP as a custom skill. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.

**Other agents**

```bash
npx skills add shubo-hu/stop-overprompting
```

It lets you pick your tool. This command and the Antigravity one use Vercel's [skills](https://github.com/vercel-labs/skills) installer, which needs Node.js. You can also copy `skills/stop-overprompting` by hand.

The folder follows the open [Agent Skills](https://agentskills.io/specification) format, so tools that support it should be able to read it. I have only used it with Claude.

## Making it yours

This grew out of my own daily use, so some passages describe my experience. They are marked "the author" so that your agent doesn't mistake my preferences for yours. Change anything that doesn't suit you.

I set the ideas, the standards and the feedback, and Claude drafted most of the text with me. If something seems wrong or is missing its reason, please open an issue.

## My other skills

- [Only My Rules](https://github.com/shubo-hu/only-my-rules): finds the rules your agents made up and wrote down as if you had asked for them.
- [Attention Is All I Have](https://github.com/shubo-hu/attention-is-all-i-have): keeps each formula, figure and explanation side by side.

## License

[MIT](LICENSE)
