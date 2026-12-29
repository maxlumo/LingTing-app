# AI agent

你的录音都是普通文件，所以 Mac 上的 AI agent（Claude Code、Codex 之类）可以直接读：列出你的会议、搜索、读转写、你的笔记或纪要，并回答关于它们的问题。

LingTing 0.2.0 及以后的版本里，agent 还可以直接改四样东西：录音的标题和标签、笔记、纪要、转写。没有纪要的录音，它也可以写一份。开着的窗口几秒内就会显示改动，LingTing 不会拿自己的版本盖掉 agent 改过的文件。只有你自己能替换它：点 **生成纪要** 或 **重新生成** 会替换改过的纪要，点 **转写** 或 **重新转写** 会替换改过的转写，都不另行提示。改过的转写按“一个人说的一段”显示，不再细到每一句。你正在写笔记、agent 同时改了笔记时，两边的内容都会留下。录音文件夹在网络盘或 iCloud 里时，窗口可能要等你把 LingTing 切到前台才更新。

skill 告诉 agent 只改这四样、不要删除任何东西、不要碰还在录的录音。agent 拥有你给它的文件权限，所以 LingTing 拦不住它不照做。LingTing 自己能保证的是：除了上面你自己要求的那几种情况，它不会盖掉 agent 写的内容。

Mac App Store 的版本暂时还没有这些：在那里 agent 只读。

## 把 skill 给你的 agent

LingTing 的 skill 教 agent 怎样做这些事：[skills/lingting](https://github.com/maxlumo/LingTing-app/tree/main/skills/lingting)。把 `lingting` 文件夹复制到你的 agent 的 skills 文件夹里：

- Claude Code：`~/.claude/skills/lingting/`
- Codex：`~/.agents/skills/lingting/`

没有 skill 功能的 agent，可以读录音文件夹根目录里的 `AGENTS.md`，那是一个简短的版本，由 LingTing 0.2.0 及以后的版本写在那里。

## 它读到的内容去了哪里

agent 读到的内容，包括转写和笔记，会发给这个 agent 自己的 AI 服务，按那个 agent 的条款处理。这不经过 LingTing，LingTing 也不会为此询问你。LingTing 的 AI 设置和密钥都不会被用到。
