# Live captions

While you record, LingTing can show what each side says as captions, in the Recorder page's **Captions** pane and in the floating bar's box. Captions are drafts; the full transcript is made after the recording stops (see [After recording](after-recording.md)).

## When captions run

**Settings > Captions > Live captions while recording**:

- **Always**: both sides are transcribed for the whole recording, shown or not, and the captions are saved with the recording.
- **Only while shown**: both sides are transcribed while the captions are on screen, in the main window or the floating bar, and rest 2 seconds after they are hidden. What was not captioned is in the whole transcript.
- **Off**: nothing is transcribed while you record.

**Transcribe the whole recording when it stops** makes the full transcript on this Mac from the recorded audio.

## Two engines

Under **Engines** you choose one for **Live captions** and one for **After recording**:

- **Built-in LingTing ASR** runs on this Mac; audio for captions never leaves it. It detects the language itself: Chinese, English and the two mixed. Its output is in Simplified Chinese. It needs a model download, once (below).
- **Apple Speech** is part of macOS, which downloads its speech model when needed. It needs macOS 26 or later. It uses the language you set under **Language**.

Until the built-in model is downloaded, recordings are transcribed with Apple Speech. On macOS 15 to 25 Apple Speech is not available, so captions and transcripts need the built-in model; how LingTing shows this on those systems has not been checked.

## Language

**Language** is for Apple Speech: Chinese (China mainland), Chinese (Taiwan), Chinese (Hong Kong), Cantonese (China mainland) or English (United States). A new install starts with the one that matches the first of your Mac's preferred languages it can (English, Chinese or Cantonese), or Chinese (China mainland) if none matches. A language you choose is kept.

## Vocabulary

**Names and terms**: people, products and jargon, spelled your way. Built-in LingTing ASR listens for them while it transcribes, and may write one in place of a word that sounds like it. Apple Speech does not use them while transcribing. They are saved with every transcript, for correcting it later. **Edit as Text…** lets you paste a list.

## Display

**Caption** chooses both sides, them only or me only; **Text size** small, medium or large.

## The built-in model

**Download Model** in **Settings > Captions** (it shows the size), or step 4 of the welcome window. The download is checked file by file and stays on this Mac; nothing else is sent. You can close the window while it downloads.

![Settings > Captions](../images/en/settings-captions.png)
