# Automation

LingTing can start recording by itself when a meeting begins. It watches which apps are using the microphone: an app on the list below turning on the microphone counts as a meeting starting. Playing a video does not use the microphone, so it does not start a recording.

Turn it on or off with **Settings > Automation > Start recording when a meeting begins**, or with **Record meetings automatically** in the welcome window. It is on by default.

## Which apps

**Settings > Automation** lists the apps in four groups; each app has its own switch:

| Group | Apps | On by default |
|---|---|---|
| Meeting apps | Zoom, Microsoft Teams, Tencent Meeting, VooV Meeting, Feishu / Lark, WeCom, DingTalk, Webex, Amazon Chime | Yes |
| Meetings in a browser | Google Meet, Zoom (web), Teams (web), Webex (web) | Yes |
| Chat apps with calls | Slack huddles, FaceTime, WeChat, QQ, Discord, Skype, WhatsApp, Telegram | Yes |
| Any browser tab | Google Chrome, Safari, Microsoft Edge, Arc, Firefox, Brave | No |

- **Meetings in a browser** are recognised by the window's title: the browser is using the microphone and one of its windows shows the meeting. Switching tabs during the meeting keeps recording.
- **Any browser tab** records whenever any site in that browser uses the microphone, which is why it is off by default.
- Apps that are not on this Mac are listed, dimmed, under **Not installed**, and keep their switch for when you install them.

If you upgraded from a version where chat apps were off by default, they were turned on once. One you turn off stays off.

## The countdown

When a watched app starts using the microphone, the floating bar shows "*App* started a meeting" with a countdown (**Countdown before starting**: none, 5, 10 or 30 seconds; 5 by default) and Cancel. When it reaches zero, recording starts.

From the countdown you can choose **Always record *App* without asking**. That app then starts recording at once, with no countdown. Its row in **Settings > Automation** then says **Records without asking** instead of **Countdown first**. This version has no switch to bring the countdown back for that app.

### Voice messages in chat apps

Chat apps also use the microphone for voice messages. LingTing checks every 2 seconds and cancels the countdown as soon as the app lets go of the microphone, so:

- a voice message that ends before the countdown does is not recorded;
- one that goes on past the countdown (about 5 to 7 seconds with the default) starts a recording, which stops 15 seconds after the microphone is let go;
- in an app set to record without asking, or with **Countdown before starting** set to none, a voice message that is still going when LingTing checks starts a recording.

The countdown bar may also appear for a voice message, then go away when the message ends. This comes from how the countdown works; it has not yet been checked on a real Mac. A short recording made this way shows up in **Cleanup > Suggested** (see [Library](library.md)).

## Stopping

These apply only to recordings that started automatically:

- **Stop when the meeting app releases the microphone** (on by default): the recording stops 15 seconds after the app lets go of the microphone.
- **Ask to stop after silence** (off, 2, 5, 10 or 15 minutes; 5 by default): when both sides have been quiet that long, LingTing asks "Stop recording?" with **Keep Recording** and **Stop**. It never stops by itself: recording goes on until you choose Stop. A meeting may begin with a long silence.

**Notify when a recording starts or stops** (on by default) sends a notification for automatic starts and stops.
