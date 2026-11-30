# Writing Copilot

[简体中文](README.zh-CN.md)

[![skills.sh](https://img.shields.io/badge/skills.sh-install-black)](https://github.com/mengqin/writing-copilot#install)

Writing Copilot is an Agent Skill for drafting, editing, reviewing, summarizing, and translating in English and Chinese. It helps remove formulaic language and unnecessary repetition while preserving the author's meaning, voice, and degree of certainty.

We built it by combining guidance from several English and Chinese writing skills. We added our own scene routing so the agent can select guidance by deliverable and target language. We also consolidated overlapping rules and moved detailed checks and examples into references that the agent reads as needed.

## What it handles

| Context | Examples |
|---|---|
| Everyday writing | Articles, emails, reviews, product copy, and public talks |
| Conversation and explanation | Messages, summaries, detailed explanations, guided walkthroughs in chat, and comparisons |
| Academic writing | Papers, abstracts, responses to reviewers, grant proposals, and conference talks |
| Developer writing | READMEs, standalone technical tutorials, API docs, pull requests, commit messages, and incident reports |

Each context has guidance in both languages. An explanation of a study in chat and an abstract for a journal, for example, use different guides. [Skill instructions](SKILL.md)

## Install

### Via skills.sh

Run this from your project directory.

```sh
npx skills add https://github.com/mengqin/writing-copilot --skill writing-copilot
```

Add `-g` to install for your user account across projects. [Writing Copilot on skills.sh](https://skills.sh/mengqin/writing-copilot/writing-copilot)

### Manual installation

For a personal Claude Code installation, clone the repository into your skills directory.

```sh
git clone https://github.com/mengqin/writing-copilot.git ~/.claude/skills/writing-copilot
```

If you downloaded the ZIP from GitHub's `main` branch, rename the extracted `writing-copilot-main` folder to `writing-copilot`. Copy the folder into your client's skill directory and keep `SKILL.md` and `references/` together.

| Client | Where to put the folder |
|---|---|
| Claude Code | `~/.claude/skills/writing-copilot/` for personal use or `.claude/skills/writing-copilot/` for a project |
| Codex and other Agent Skills clients | In the client's documented skill location, with `writing-copilot/SKILL.md` as the entry point |

When updating an existing installation, check `metadata.version` in the copy your client loads. To try a local edit, give the agent the path to that copy of `SKILL.md`. [Agent Skills format](https://agentskills.io/specification) · [Claude Code installation](https://code.claude.com/docs/en/skills)

## Use

Ask your agent to use `writing-copilot` and describe the output you want. Clients that support automatic selection can also load it when the writing task matches. Simple questions and casual chat use it on request.

- “Use writing-copilot to polish this abstract. Keep the claims, numbers, and citations.”
- “Translate this incident report into English. Preserve commands and keep confirmed findings separate from suspected causes.”
- “Summarize these meeting notes. Keep decisions, owners, and open questions when the notes specify them.”
- “Edit only the second paragraph. Give me a numbered list of changes I can accept or undo individually.”

By default, editing preserves factual claims and flags material evidence gaps. Ask explicitly if you want claims adjusted to match the evidence. You can also set the tone, level of detail, and edit scope in plain language. Numbered revisions use a text record of changes and their dependencies, so exact replay depends on the available source and revision history. [Editing controls](references/controls.md) · [Revision protocol](references/revision-protocol.md)

## License

Writing Copilot is released under the MIT License. Keep the applicable upstream notices when redistributing. [MIT License](LICENSE) · [Third-party notices](THIRD-PARTY-NOTICES.md)

## Acknowledgments

Thanks to the authors and contributors whose work shaped Writing Copilot.

- English editing patterns and techniques. [stop-slop](https://github.com/hardikpandya/stop-slop) · [humanizer](https://github.com/blader/humanizer)
- Chinese editing patterns and guidance for different registers. [shuorenhua](https://github.com/MrGeDiao/shuorenhua) · [Humanizer-zh](https://github.com/op7418/Humanizer-zh)
- Academic editing and guidance on matching claims to evidence. [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)
- Inspiration for readable, efficient conversation. [attention-span](https://github.com/alexgreensh/attention-span)

The notices also credit ARMS through academic-humanizer and list Wikipedia's *Signs of AI writing* as a background source. [Third-party notices](THIRD-PARTY-NOTICES.md)
