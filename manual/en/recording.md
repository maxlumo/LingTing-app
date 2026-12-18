# Record a meeting

LingTing records two sides, each to its own file:

- **Them** is the system audio: what the other people say, coming out of your Mac.
- **Me** is your microphone.

## Start

Any of these starts a recording with the sources chosen in the Recorder:

- The menu bar panel: **Start Recording**. The panel closes and the recording goes on in the floating bar.
- The main window: **Record** in the toolbar, or the **Recorder** page.
- The keyboard shortcut **⌥⌘R**, which starts and stops (change it in **Settings > General > Keyboard shortcuts**).
- A `lingting://start` link (see [Shortcuts and links](shortcuts-and-links.md)).
- A meeting app turning on the microphone, if [Automation](automation.md) is on.

Before you start, the Recorder shows one row per source, with a switch, a picker (which microphone; which app's sound) and a level meter. By default the system audio is all apps; **Settings > Recording > System audio from** can limit it to the app chosen in the panel.

## While recording

The controls are in the floating bar, the Recorder page and the menu bar panel:

- **Mute** stops recording your microphone without stopping the recording: the Me side records silence, like muting in a meeting. The floating bar says **Mic muted**.
- **Pause** stops both sides and the clock; **Resume** goes on in the same files. The pause is left out of the recording and its duration. The microphone's in-use light stays on while paused.
- **Mark** bookmarks this moment. Marks show in the transcript at their time; you can rename or remove them later.
- **Stop** ends the recording and saves it.

The Recorder page has three panes, **Captions**, **Notes** and **Chat**, side by side or as tabs. See [Live captions](live-captions.md), [Notes](notes.md) and [After recording](after-recording.md) for Chat.

## The floating bar

A small bar above all apps and full-screen meetings, so you can control the recording without leaving the meeting. Clicking it does not take focus from the meeting app. It shows the time, the app being recorded, a meter per side, **Panels**, **Mark**, **Mute**, **Pause** and **Stop**. **Panels** opens a box under it with Captions, Notes and Chat as tabs.

It is not shown on top of LingTing's own main window or menu bar panel. **Settings > General > Floating controls** sets when it shows: While recording (the default), Always or Never. With **Show it when you switch to another app while recording** on (the default), it also appears when you switch to another app while LingTing's window is still partly visible behind it, and hides again when you come back. The × on the bar hides it for now.

![The Recorder page while recording, with live captions and notes](../images/en/window-captions-weekly.png)

## Where the recording goes

Each recording is a folder in your recordings folder, by default `<year>/<month>/<date>_<time>_<title>/`, holding one file per side (`them.m4a`, `me.m4a` with the default format), `meta.json`, and later your notes, the transcript and the minutes. These are ordinary files you can open, copy or back up. See [Library](library.md).
