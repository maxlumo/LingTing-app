---
name: lingting
description: Read and edit the meetings LingTing recorded on this Mac — list and search recordings, read a transcript, notes or minutes, and (a LingTing version newer than 0.1.1) change a recording's title or tags, add to its notes, write or edit its minutes, or correct its transcript. Use when the user asks about a recorded meeting (what was said, decisions, follow-ups) or wants a recording renamed, tagged, annotated, summarised or corrected. Plain shell commands on plain files; needs no extra tool. Never deletes, never writes into a recording being made, never touches the audio.
---

# LingTing's recordings

LingTing is a macOS app that records meetings. Each recording is a folder
of ordinary files in the user's recordings folder (the library): the
audio, `meta.json` (title, times, tags, marks), the transcript, the user's
notes and the minutes. You read them with plain commands and, with a LingTing
version newer than 0.1.1, you edit four of them directly: LingTing notices
the change, its open window shows it, and it never writes its own version
over what you wrote on its own (only the user can have it replace an
edited file, below).

## Before you start

- **Which version.** Reading works with every LingTing version. Editing
  needs a version newer than **0.1.1**; 0.1.1 and older can write their
  own version over an edited file. As of 2026-12-29 no newer version has
  been released. Read the installed version with:

  ```sh
  plutil -extract CFBundleShortVersionString raw /Applications/LingTing.app/Contents/Info.plist
  ```

  At 0.1.1 or below, only read; tell the user that editing needs a newer
  LingTing. If LingTing is not in `/Applications`, ask the user where it
  is.
- **Which folder.** LingTing downloaded from GitHub keeps the library in
  `~/Documents/LingTing` unless the user chose another (Settings >
  Storage). LingTing from the App Store has no default: the library is the
  folder the user chose when they first opened it. Ask the user if you are
  not sure. A library has an `AGENTS.md` at its root that
  starts with "# LingTing recordings". Libraries from older versions have
  an `AGENTS.md` that tells you to use a `lingting` command most users
  don't have, and not to edit files; where it and this skill differ,
  follow this skill.
- macOS may ask the user before a shell reads `~/Documents`; the command
  waits for that answer. If it isn't given, don't retry: ask the user.

In the commands below, `LIB` is the library folder:

```sh
LIB="$HOME/Documents/LingTing"   # or the folder the user named
```

## Reading

Each recording is a folder under `LIB`, by default
`YYYY/MM/<date>_<time>_<title>/`, for example
`2026/12/2026-12-18_0930_Weekly-sync/` (the user can change the pattern
in Settings > Storage). Find recordings by their `meta.json`, not by a
path you remembered: a folder is renamed when the user renames the
recording in LingTing. Folders whose names start with a dot (`.Deleted/`,
`.Staging/`) are not recordings.

| Task | Command |
|---|---|
| List recordings, newest first: start, id, title, file | `find "$LIB" -name meta.json -not -path '*/.*' -exec jq -r '[.startedAt, .id, .title, input_filename] \| @tsv' {} + \| sort -r` |
| The most recent recordings | `find "$LIB" -name meta.json -not -path '*/.*' -exec jq -r '[.startedAt, .id, .title, input_filename] \| @tsv' {} + \| sort -r \| head -n 20` |
| Recordings in a time range, oldest first: start, title, tags, file | `find "$LIB" -name meta.json -not -path '*/.*' -exec jq -r --arg from '<from>' --arg to '<to>' 'select(.startedAt >= $from and .startedAt < $to) \| [.startedAt, .title, (.tags \| join(",")), input_filename] \| @tsv' {} + \| sort` |
| One recording's id, title, start, end, tags | `jq '{id, title, startedAt, endedAt, tags}' "<folder>/meta.json"` |
| Search titles, tags, notes, minutes and transcripts | `grep -rli --include='*.md' --include=meta.json --exclude=AGENTS.md '<words>' "$LIB" --exclude-dir='.*'` |
| Search the minutes only | `grep -rli --include=minutes.md '<words>' "$LIB" --exclude-dir='.*'` |
| Find words in one transcript, with the turn line (who, when) | `awk -v w='<words>' '/^\*\*.+\*\* · [0-9:]+$/ { turn = $0 } index($0, w) { print turn; print }' "<folder>/transcription.md"` |
| Read the transcript (who said what, with times) | `cat "<folder>/transcription.md"` |
| Read the user's notes | `cat "<folder>/notes.md"` |
| Read the minutes | `cat "<folder>/minutes.md"` |

**In a large library, read little.** List the latest with the 20-line
command, not the whole list. For a meeting "two months ago", list that
time range: `<from>` and `<to>` are dates (`2026-10-20`), compared with
`startedAt`, which is UTC, so widen the range by a day. Read the minutes,
if there are any, before a transcript: they are a few KB, a transcript is
tens. Then find the words in the transcript, with who said them and when,
instead of reading all of it. A meeting without minutes, or whose minutes
don't mention what you are looking for, needs its transcript: search it
for the words first, and read it whole only when you have none.

A file is there only once it has something in it: no notes, no
`notes.md`. `jq` is part of macOS 15 and later; `plutil -extract title raw
"<folder>/meta.json"` reads one field too.

**A recording being made** has no `endedAt` in its `meta.json`. Read it,
but never write into its folder. If one has had no `endedAt` for hours,
it may be a recording cut off by a crash: tell the user to open
LingTing, which recovers it.

## With the user's mail and calendar

LingTing has meetings only. When the user asks about their work ("what
matters most today?", "what should I know before my next meeting?",
"the customer asks when we launch, what do I answer?"), the meetings are
one source of three: use the mail and calendar tools you already have
(an MCP server, a CLI, an app's API) for the other two. LingTing reads
no mail or calendar and gives you no tool for them.

- **Join them by time, then by what was said.** A calendar event's time
  finds the recordings around it ("Recordings in a time range", above).
  LingTing does not record who attended: `meta.json` has no attendees and
  a transcript says Me and Them. So look for the person or project in
  those recordings' text (title and tags when the user named or tagged
  them; LingTing's own title is the app's name and the time; notes,
  minutes, then transcripts). A name or project in a mail finds the
  meetings that mention it the same way. When nothing matches, say that
  LingTing doesn't record attendees.
- **Give every fact with its source and date**: the recording's title,
  date and the time in it (`[12:34]`), the mail's sender and date, the
  event's time. Set them side by side by date; where they disagree (a
  meeting moved a date a mail still has, or a later mail changed what a
  meeting decided), give both and say which is newer; don't settle it
  for the user.
- **What matters most today**: today's events from the calendar; for
  each, the latest meetings about the same people or project and their
  open action items and questions; mails from those people since then.
- **Before the next meeting**: the next event; what was decided and left
  open in the meetings about its people or project; what they wrote
  since.
- **No mail or calendar tool**: say so, answer from the meetings alone,
  and name what you could not check. Never guess what a mail or an event
  says.

## Editing (a version newer than 0.1.1)

You may edit these, and nothing else:

| File | What to change |
|---|---|
| `meta.json` | `title` (one line of text) and `tags` (a list of texts) only; leave every other field as it is |
| `notes.md` | the user's notes, Markdown. Add after what the user wrote; make the file if it isn't there |
| `minutes.md` | the minutes LingTing shows in its Summary pane, Markdown. Edit them, or write them where there are none. A time written `[12:34]` or `[1:02:03]` plays the recording from that moment |
| `transcription.md` | the transcript. Correct what was said; keep each turn line as it is (below) |

**Write a whole file and rename it into place**, so LingTing never reads
half of it, and only after reading the old one worked: a file you can't
read is not a missing one. Read the file just before: LingTing may have added a mark to
`meta.json`, or the user typed notes, since you last read it. `F` is the
recording's folder:

```sh
F="<folder>"
# Rename
jq --arg t "Weekly sync 12/18" '.title = $t' "$F/meta.json" > "$F/.meta.json.new" && mv "$F/.meta.json.new" "$F/meta.json"
# Add a tag, remove a tag
jq --arg t "Launch" '.tags |= (if index([$t]) then . else . + [$t] end)' "$F/meta.json" > "$F/.meta.json.new" && mv "$F/.meta.json.new" "$F/meta.json"
jq --arg t "Old" '.tags -= [$t]' "$F/meta.json" > "$F/.meta.json.new" && mv "$F/.meta.json.new" "$F/meta.json"
# Add to the notes: a copy of them first; if notes.md is there but can't be read, stop
TEXT="- Bob sends the agenda"
N="$F/.notes.md.new"
if [ ! -e "$F/notes.md" ]; then
  printf '%s\n' "$TEXT" > "$N"
elif cat "$F/notes.md" > "$N"; then
  [ -z "$(tail -c 1 "$N")" ] || printf '\n' >> "$N"
  printf '%s\n' "$TEXT" >> "$N"
else
  rm -f "$N"; echo "notes.md can't be read: not changed" >&2; false
fi && mv "$N" "$F/notes.md"
# Write the minutes (or the transcript): "$NEW" is the whole new file and replaces the old one,
# so put in it everything to keep (the old text, its turn lines, the front matter), then
printf '%s\n' "$NEW" > "$F/.minutes.md.new" && mv "$F/.minutes.md.new" "$F/minutes.md"
```

If a step fails (a `jq` that can't read `meta.json` leaves an empty
`.meta.json.new`), delete the `.new` file you left; the file itself is
unchanged.

- **The transcript's turn lines.** `transcription.md` has a turn line
  per speaker's turn, a blank line, then what was said:

  ```markdown
  **Them** · 0:21

  那上线时间改到 10 月 14 号，大家有问题吗？
  ```

  `Me` is the user (the microphone), `Them` the others (the computer's
  sound), or a name. The time is `m:ss` or `h:mm:ss` from the start.
  Keep these lines: by them LingTing shows the transcript turn by turn
  and follows playback. A file without them is shown as plain Markdown.
  Lines like `> 🔖 Mark 12:34 — label` and `> ⏸ Paused 2 min` come from
  `meta.json`; editing them changes nothing.
- **The front matter** (the `---` block at the top of `minutes.md` and
  `transcription.md`) is LingTing's; keep it or drop it, LingTing doesn't
  show it.
- **Images in the notes**: put the image in the recording's `assets/`
  folder and link it on a line of its own, `![alt](assets/<name>)` (the
  name percent-encoded). LingTing shows only images in that folder.
- **A new title** shows in LingTing; the folder keeps its name until the
  user renames the recording in LingTing.

What LingTing does with your edit: its open window shows it within a few
seconds. When the library is on a network volume or in iCloud, it may
show it only when LingTing next comes to the front. It never writes its own version over
an edited file on its own. Two things the user does still replace one,
without a warning: **Summarize** or **Regenerate** replaces edited
minutes, **Transcribe** or **Transcribe Again** an edited transcript. If
the user is typing notes while you write `notes.md`, both texts are kept.
An edited transcript is shown one paragraph per turn, not sentence by
sentence.

## Rules

- Edit only the four files above; every other file in a recording's
  folder is LingTing's (the audio, `transcripts/`, `ai/`, `chat.md`,
  `transcription.polished.md`): LingTing writes over them or keeps its
  records in them.
- Never write into a recording that has no `endedAt`.
- Never delete anything but a `.new` file you left; deleting is the
  user's, in LingTing.
- LingTing can't check what you do: you have the user's file access. Do
  only what the user asked.
