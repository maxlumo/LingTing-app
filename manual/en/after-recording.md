# After recording

Open a recording from the library (or from the last recordings listed in the menu bar panel). Its page has a bar with the title, the player and the waveforms, and up to four panes in a fixed order: **Transcript**, **Notes**, **Summary** and **Chat**. Each can be shown or hidden, side by side or as tabs (**Panes** in the bar).

## Title

Click the title to rename the recording. Return or a click outside saves; Esc puts the old title back. The recording's folder is renamed with it.

## Playing

The player plays both sides in sync. **Space** plays and pauses; there are 15-second back and forward buttons, a speed menu and a **Both / Them / Me** switch. The bookmark button adds a mark at the playback position.

## Transcript

The transcript is grouped into turns, **Them** and **Me**, each with its time. Double-click a sentence to play from there. The sentence being played is highlighted and the pane follows playback; **Back to Playing** returns to it after you scroll away.

- If no transcript was made, **Transcribe** makes one; **Transcribe Again** (in the pane's ⋯ menu) makes it again, for example with another engine (see [Live captions](live-captions.md)).
- Marks show as small labels in the transcript at their time. Click one to play from it; its menu has **Play from here**, **Rename Mark…** and **Remove Mark**.

## Polish

**Polish** asks an AI service to tidy the transcript: it removes filler words and false starts, fixes punctuation, corrects words that were likely misheard (using your vocabulary) and sets paragraphs. It keeps each speaker's words and never summarizes or adds content. It needs a service chosen in **Settings > AI > Use for** (see [AI services](ai-services.md)). Before sending to a server, LingTing shows what will be sent (text only, never audio) and asks, each time unless you checked **Don't ask again for <server>**. The polished version is marked **AI draft**; **Original | Polished** in the pane's header switches between the two.

## Summary

**Summary** shows minutes written by an AI service: a short summary, topics with their points, decisions, action items (with owner and due date only when someone said them), open questions and the next meeting. Each item has the moment it came from; click it to play from there. The pane is read only and marked **AI draft**. **Regenerate** writes it again.

## Chat

Ask questions about this recording, such as "When is the launch now?". Answers come from the transcript and cite the moments they come from; click one to play from there. Chat needs an AI service set for **Live chat** in **Settings > AI > Use for**. During a recording, Chat in the Recorder page answers from the captions so far.

## When something fails

A failed transcription, polish or minutes job shows its reason with **Retry** and **Show Details…**. The details have an error report you can copy or save and attach to [feedback](faq.md#feedback). It contains the error, the job's settings, the macOS and LingTing versions and LingTing's own recent log lines, with keys and tokens masked; never the transcript or audio.

![A recording's page with the transcript, summary and chat](../images/en/window-detail-chat.png)
