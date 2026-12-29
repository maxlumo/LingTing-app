# AI agents

Your recordings are ordinary files, so an AI agent on your Mac (Claude Code, Codex and the like) can read them: list your meetings, search them, read a transcript, your notes or the minutes, and answer questions about them.

With LingTing 0.1.1, an agent only reads. LingTing makes `transcription.md` and `minutes.md` itself and makes them again, so an edit to them changes nothing in the app and may be overwritten (see [Library](library.md)). The skill tells an agent the same.

## Giving your agent the skill

The LingTing skill tells an agent how to do all this: [skills/lingting](https://github.com/maxlumo/LingTing-app/tree/main/skills/lingting). Copy the `lingting` folder into your agent's skills folder:

- Claude Code: `~/.claude/skills/lingting/`
- Codex: `~/.agents/skills/lingting/`

The `AGENTS.md` that LingTing 0.1.1 writes at the root of your recordings folder describes a `lingting` command-line tool that the download does not include, so give your agent the skill.

## Where what it reads goes

What an agent reads, transcripts and notes included, goes to that agent's own AI service, under that agent's terms. It does not pass through LingTing, and LingTing does not ask you about it. LingTing's AI settings and keys are not used.
