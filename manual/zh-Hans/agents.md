# AI agent

你的录音都是普通文件，所以 Mac 上的 AI agent（Claude Code、Codex 之类）可以直接读：列出你的会议、搜索、读转写、你的笔记或纪要，并回答关于它们的问题。

用 LingTing 0.1.1 时，agent 只读。`transcription.md` 和 `minutes.md` 是 LingTing 自己生成的，还会重新生成，所以改它们不会改到 app 里的内容，而且可能被覆盖（见[资料库](library.md)）。skill 也是这样告诉 agent 的。

## 把 skill 给你的 agent

LingTing 的 skill 教 agent 怎样做这些事：[skills/lingting](https://github.com/maxlumo/LingTing-app/tree/main/skills/lingting)。把 `lingting` 文件夹复制到你的 agent 的 skills 文件夹里：

- Claude Code：`~/.claude/skills/lingting/`
- Codex：`~/.agents/skills/lingting/`

LingTing 0.1.1 在录音文件夹根目录写的那份 `AGENTS.md` 讲的是一个 `lingting` 命令行工具，下载版里并没有它，所以请把 skill 交给你的 agent。

## 它读到的内容去了哪里

agent 读到的内容，包括转写和笔记，会发给这个 agent 自己的 AI 服务，按那个 agent 的条款处理。这不经过 LingTing，LingTing 也不会为此询问你。LingTing 的 AI 设置和密钥都不会被用到。
