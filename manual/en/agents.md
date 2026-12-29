# AI agents

Your recordings are ordinary files, so an AI agent on your Mac (Claude Code, Codex and the like) can read them: list your meetings, search them, read a transcript, your notes or the minutes, and answer questions about them.

With LingTing 0.2.0 or later, an agent can also edit four things directly: a recording's title and tags, its notes, its minutes, and its transcript. It can write minutes for a recording that has none. The open window shows the change within a few seconds, and LingTing never writes its own version over a file an agent edited. Only you replace one: **Summarize** or **Regenerate** replaces edited minutes, and **Transcribe** or **Transcribe Again** an edited transcript, without a warning. An edited transcript is shown one paragraph per speaker's turn, not sentence by sentence. If you type notes while an agent writes them, both are kept. When your recordings folder is on a network volume or in iCloud, the window may show the change only when you bring LingTing to the front.

The skill tells an agent to edit only those four things, never to delete anything, and never to touch a recording that is still being made. An agent has whatever access to your files you gave it, so LingTing cannot stop it from doing otherwise. What LingTing itself makes sure of: it does not write over what an agent wrote, except when you ask it to as above.

The Mac App Store version does not have this yet: there an agent only reads.

## Giving your agent the skill

The LingTing skill tells an agent how to do all this: [skills/lingting](https://github.com/maxlumo/LingTing-app/tree/main/skills/lingting). Copy the `lingting` folder into your agent's skills folder:

- Claude Code: `~/.claude/skills/lingting/`
- Codex: `~/.agents/skills/lingting/`

An agent that has no skills can read a shorter version in `AGENTS.md` at the root of your recordings folder, which LingTing 0.2.0 and later write there.

## Where what it reads goes

What an agent reads, transcripts and notes included, goes to that agent's own AI service, under that agent's terms. It does not pass through LingTing, and LingTing does not ask you about it. LingTing's AI settings and keys are not used.
