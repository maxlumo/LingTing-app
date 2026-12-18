# Questions

## I allowed Screen & System Audio Recording, but the other side is not recorded

This permission takes effect only after LingTing relaunches. Use **Relaunch** in the welcome window or the reminder, or quit and open LingTing again. **Settings > General > Permissions** shows whether each permission is allowed; **Check Again** reads it again.

## LingTing does not record my microphone

Turn on LingTing in **System Settings > Privacy & Security > Microphone**, then come back. **Open System Settings** in LingTing's reminder takes you there.

## Which Macs does it run on?

Macs with Apple silicon and macOS 15 or later. On macOS 15 to 25, captions and transcripts need the built-in model, since Apple Speech needs macOS 26.

## The built-in model will not download

The download needs enough free space and a connection to GitHub. If it fails or there is not enough space, LingTing says so; try again with **Download Model** in **Settings > Captions**. The recording itself is kept either way. Until the model is downloaded, recordings are transcribed with Apple Speech on macOS 26 and later; on earlier systems, once the model is downloaded, use **Transcribe** on the recording's page (see [After recording](after-recording.md#transcript)).

## LingTing says it can't open my recordings folder

LingTing no longer has access to the folder. Choose it again in **Settings > Storage > Recordings folder** to allow access.

## The menu bar icon is gone

If you ⌘-dragged it out, open LingTing again (from the Dock, Finder or Spotlight) and it comes back. If it was turned off in **System Settings > Menu Bar**, LingTing opens its main window with a notice and **Open System Settings** so you can allow it again.

## A chat app's voice message started a recording

See [Automation: voice messages](automation.md#voice-messages-in-chat-apps). Turn that app off in **Settings > Automation** if you do not want it watched.

## Feedback

[Open an issue](https://github.com/maxlumo/LingTing-app/issues/new) and say what you did, what happened and what you expected. **Help > Send Feedback…** opens that page with the versions filled in. Issues are public: leave out recordings, transcripts and anything you would not want others to read. For a failed job, **Show Details…** gives an error report you can attach (see [After recording](after-recording.md#when-something-fails)).
