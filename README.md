# LingTing

LingTing is a macOS menu bar app that records a conversation, transcribes both
sides, and keeps your notes next to the transcript.

This repository is where LingTing's users report problems and ask for changes,
and where the app downloads its speech model. The app's source code is not
here.

## Download

[LingTing 0.1.1 (513)](https://github.com/maxlumo/LingTing-app/releases/tag/v0.1.1-513),
for macOS 15 or later on Apple silicon: open the dmg and drag LingTing to
Applications. It is signed with a Developer ID and notarized by Apple.

## Manual

[The user manual](manual/README.md), in English and Simplified Chinese: installing, recording, automation, captions, transcripts, notes, the library, AI services, shortcuts and links, settings, privacy and common questions.

## Privacy

[Privacy policy](PRIVACY.md).

## For AI agents

[skills/lingting](skills/lingting) is a skill that teaches an AI agent (Claude Code, Codex and others) to read your LingTing recordings and, with a LingTing version newer than 0.1.1 (none is released yet as of 2026-12-29), to edit their titles, tags, notes, minutes and transcripts; LingTing shows the change and does not write over it on its own. Copy the folder into your agent's skills folder (`~/.claude/skills/` or `~/.agents/skills/`).

## Feedback

[Open an issue](https://github.com/maxlumo/LingTing-app/issues/new) and say
what you did, what happened and what you expected, with your LingTing version
and macOS version. In LingTing, **Help > Send Feedback…** opens that page with
the versions filled in.

Issues here are public. Leave out recordings, transcripts and anything else you
would not want others to read.

## Model files

LingTing downloads its model package from this repository's releases the
first time the built-in transcription engine is used, and checks it; there is
nothing to download by hand. The package carries the licenses and notices of
the models in it.

---

LingTing 是一个 macOS 菜单栏应用：录下一场对话，转写双方的发言，并把你的笔记放在转写旁边。

这个仓库用来收集使用反馈，并存放应用下载的语音模型；应用的源代码不在这里。

- 下载：[LingTing 0.1.1 (513)](https://github.com/maxlumo/LingTing-app/releases/tag/v0.1.1-513)，macOS 15 及以上、Apple 芯片；打开 dmg，把 LingTing 拖进“应用程序”。已用 Developer ID 签名并经 Apple 公证。
- 使用手册：[manual/README.md](manual/README.md)（英文与简体中文）。
- 隐私政策：[PRIVACY.md](PRIVACY.md)。
- 给 AI agent：[skills/lingting](skills/lingting)：教 AI agent 读取你的 LingTing 录音；比 0.1.1 新的 LingTing 版本里（截至 2026-12-29 还没有发布），还能直接改标题、标签、笔记、纪要和转写，LingTing 会显示改动，不会自己把它盖掉。把这个文件夹复制到 agent 的 skills 文件夹里。
- 反馈：[新建 issue](https://github.com/maxlumo/LingTing-app/issues/new)，写明你做了什么、出现了什么、你期望什么，以及 LingTing 和 macOS 的版本（在 LingTing 里点“帮助 > 发送反馈…”会打开这个页面并填好版本）。issue 是公开的，请不要附上录音、转写或其他不想公开的内容。
- 模型：内置转写引擎首次使用时，应用会从本仓库的 release 自动下载模型包并校验，不需要手动下载。模型的许可与来源声明随包附带。
