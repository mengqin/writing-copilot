# Writing Copilot

[English](README.md)

[![skills.sh 安装次数](https://skills.sh/b/mengqin/writing-copilot)](https://skills.sh/mengqin/writing-copilot)

Writing Copilot 是一个面向 AI 助手的中英文写作技能，支持起草、润色、审稿、摘要和翻译。它可以减少套话、重复和模板化表达，同时保留作者的原意、语气和判断的确定程度。

这份技能融合了多个中英文写作与去 AI 味技能的做法。我们加入了自己的场景路由，让助手按交付物和目标语言选择指南。我们也合并了重复规则，把详细的检查项和示例放进按需读取的参考文件。

## 适用场景

| 场景 | 示例 |
|---|---|
| 一般写作 | 文章、邮件、评论、产品文案和公众演讲 |
| 对话与解释 | 消息、摘要、复杂问题的解释、对话式教学和方案比较 |
| 学术写作 | 论文、摘要、审稿回复、基金申请和会议讲稿 |
| 开发写作 | README、独立技术教程、API 文档、PR 说明、提交消息和故障复盘 |

每个场景都有中英文指南。例如，在聊天里解释一项研究和为期刊撰写摘要，会用到不同的指南。 [技能说明](SKILL.md)

## 安装

### 通过 skills.sh 安装

在项目目录运行以下命令。

```sh
npx skills add https://github.com/mengqin/writing-copilot --skill writing-copilot
```

加上 `-g` 可安装到用户级技能目录，在多个项目中使用。 [Writing Copilot 的 skills.sh 页面](https://skills.sh/mengqin/writing-copilot/writing-copilot)

### 手动安装

在 Claude Code 中个人使用时，可以把仓库克隆到个人技能目录。

```sh
git clone https://github.com/mengqin/writing-copilot.git ~/.claude/skills/writing-copilot
```

如果从 GitHub 的 `main` 分支下载 ZIP，先把解压出的 `writing-copilot-main` 目录改名为 `writing-copilot`，再复制到客户端的技能目录。保留其中的 `SKILL.md` 和 `references/`。

| 客户端 | 安装位置 |
|---|---|
| Claude Code | 个人目录 `~/.claude/skills/writing-copilot/`，或项目目录 `.claude/skills/writing-copilot/` |
| Codex 和其他支持 Agent Skills 的客户端 | 放入客户端文档指定的技能目录，入口为 `writing-copilot/SKILL.md` |

更新已有安装时，在客户端实际加载的 `SKILL.md` 中核对 `metadata.version`。试用本地修改时，可以直接给助手该版本的 `SKILL.md` 路径。 [Agent Skills 格式规范](https://agentskills.io/specification) · [Claude Code 安装说明](https://code.claude.com/docs/en/skills)

## 使用

请助手使用 `writing-copilot`，并说明需要交付什么。支持自动选择技能的客户端也可以在任务匹配时加载它。简单问答和闲聊按需使用。

- 「用 writing-copilot 润色这篇摘要，保留主张、数字和引用。」
- 「把这份故障报告译成英文，保留命令，区分已确认的发现和推测的原因。」
- 「总结这些会议记录，保留材料中已经明确的决定、负责人和未决问题。」
- 「只改第二段，给我一份可以逐条接受或撤销的修订清单。」

默认润色保留事实性主张，有实质性的证据缺口时会标出来。如果希望按证据调整主张，可以明确提出。语气、详略和编辑范围也可以用自然语言指定。逐条修订用文本记录改动及其依赖，能否精确重放取决于可用的原文和修订记录。 [编辑参数](references/controls.md) · [修订协议](references/revision-protocol.md)

## 许可证

Writing Copilot 采用 MIT 许可证。再分发时请保留适用的上游声明。 [MIT 许可证](LICENSE) · [第三方声明](THIRD-PARTY-NOTICES.md)

## 致谢

感谢以下项目的作者和贡献者，他们的工作为 Writing Copilot 提供了参考。

- 英文常见问题和润色方法。 [stop-slop](https://github.com/hardikpandya/stop-slop) · [humanizer](https://github.com/blader/humanizer)
- 中文润色模式和不同语域的处理方法。 [说人话（shuorenhua）](https://github.com/MrGeDiao/shuorenhua) · [Humanizer-zh](https://github.com/op7418/Humanizer-zh)
- 学术润色，以及如何让主张与证据相符。 [academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)
- 让对话更易读、便于获取信息的设计思路。 [attention-span](https://github.com/alexgreensh/attention-span)

第三方声明也保留了 academic-humanizer 对 ARMS 的致谢，并列出了维基百科的背景资料《Signs of AI writing》。 [第三方声明](THIRD-PARTY-NOTICES.md)
