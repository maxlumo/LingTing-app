# Library

The main window lists your recordings, newest first, grouped by day. Each row shows the title, start time, duration, the app it came from, the sides it has and its tags.

## The sidebar

- **Recorder**: start and control a recording (see [Record a meeting](recording.md)).
- **Library**: **All Recordings**, **Today**, and **Auto-recorded** (the ones [Automation](automation.md) started).
- **Apps**: recordings by the app they came from.
- **Tags**: recordings by tag.
- **Cleanup**: **Suggested** and **Recently Deleted** (below).

Each item shows how many recordings it has.

## Search

**Search recordings** in the toolbar finds recordings whose title, app name, tags, mark labels or notes contain every word you type, ignoring case and accents. It does not search inside transcripts.

## Tags and titles

On a recording's page, **Add** in the bar adds a tag; click a tag's × to remove it. Click the title to rename the recording (or choose **Rename…** in the list). Renaming also renames its folder.

## Merge

⌘-click several recordings to merge or delete them together. Merge joins them, in the order shown, into one recording with a mark at each join. The originals move to Recently Deleted, and ⌘Z undoes the merge. A recording that is still running, or was not saved properly, cannot be merged.

## Deleting and getting it back

- **Delete Recording…** moves a recording to **Recently Deleted**, where it stays for 30 days. Select it there and choose **Restore** to bring it back.
- After 30 days, or with **Delete Permanently…** or **Empty…**, it goes to the macOS Trash. LingTing cannot undo that, but Finder can put it back until the Trash is emptied.
- **Settings > Storage > Keep recordings** (Forever by default, or 30, 90, 180 days or 1 year) moves older finished recordings to Recently Deleted. It asks first, with the count, when a shorter period would move some.

## Suggested for deletion

**Cleanup > Suggested** lists recordings under 30 seconds, or where no one speaks on either side, so you can **Keep** or **Delete** them. Nothing is deleted without you.

## The files

The library is a folder of ordinary files, which you choose in **Settings > Storage > Recordings folder** (**Show in Finder** opens it). Each recording is a folder:

```
2026/10/2026-10-08_2317_Budget-review/
  meta.json                  title, times, app, tags, marks
  them.m4a                   the other side
  me.m4a                     your microphone
  notes.md                   your notes
  assets/                    images in your notes
  transcription.md           the transcript, readable
  transcription.polished.md  the polished transcript
  minutes.md                 the minutes
  chat.md                    the chat
  transcripts/               the live captions and each transcription, as .vtt
  ai/                        LingTing's records of the polish, minutes and chat
```

Files appear as you make them; a recording without notes has no `notes.md`. You, or an AI agent, may edit a recording's title and tags in `meta.json`, `notes.md`, `minutes.md` and `transcription.md`: the open window shows the change, and LingTing doesn't write its own version over an edited `minutes.md` or `transcription.md` until you have LingTing make new minutes or a new transcript (see [AI agents](agents.md)). `transcription.polished.md` and `chat.md` are for reading: LingTing makes them again from `ai/`, so editing them changes nothing in the app and may be overwritten. **Folder structure** and **File names** in Settings > Storage change how folders and files are named.

![The library](../images/en/window-library.png)
