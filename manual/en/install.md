# Install and first run

## What you need

A Mac with Apple silicon and macOS 15 or later. Apple Speech, one of the two transcription engines, needs macOS 26 or later; on macOS 15 to 25, captions and transcripts need the built-in engine's model (step 4).

## Getting LingTing

- **Direct download**: the dmg on the [releases page](https://github.com/maxlumo/LingTing-app/releases). Open it and drag LingTing to Applications. It is signed with a Developer ID and notarized by Apple.
- **Mac App Store**: the same app as a separate install. It starts with its own settings and asks for its own permissions; it does not take over the direct download's. Amazon Bedrock and Google Vertex AI take an API key only there (see [AI services](ai-services.md)).

LingTing lives in the menu bar. Click its icon to open the panel; double-click it to open the main window.

## The welcome window

The first time LingTing opens, a welcome window walks through five steps. You can open it again later from **Settings > General > Show Welcome Window…**.

1. **Welcome.** LingTing records each side of a meeting in its own file: the other side from system audio, you from the microphone.
2. **Permissions.** Choose what LingTing records:
   - **Them: system audio** needs Screen & System Audio Recording. Click **Allow…**. This permission takes effect only after LingTing relaunches; the step shows **Relaunch** when it is needed.
   - **Me: microphone** needs Microphone. If you said no before, **Open System Settings** takes you to Privacy & Security > Microphone.
   - Turn on at least one side to record. A side that is off needs no permission.
   - **Continue** is available once every side that is on has its permission. **Not Now** goes on without them.
3. **Recordings.** Where recordings go: choose a folder. Each recording gets a folder in it with one file per side and a `meta.json`. You also pick the file format here (M4A, WAV or FLAC). **Continue** is available once a folder is chosen. Change any of this later in **Settings > Storage**.
4. **Transcription.** Built-in transcription is optional. Without its model, recordings are transcribed with Apple Speech, which needs macOS 26 or later; on macOS 15 to 25, download the model here or later to get captions and transcripts. The download is checked file by file and stays on this Mac. You can go on while it downloads, or download it later in **Settings > Captions**.
5. **Start recording.** The keyboard shortcuts, and two switches:
   - **Record meetings automatically**: when Zoom, Teams, Tencent Meeting and other meeting apps turn on the microphone, recording starts after a 5-second countdown you can cancel. See [Automation](automation.md).
   - **Open LingTing at login**, on by default: LingTing starts in the menu bar when you log in. Turn it off here or later in **Settings > General**.

   **Open LingTing** finishes. Only then is LingTing added to your login items, and only if the switch is on. If macOS refuses, LingTing says so and you can try again in Settings > General.

If you go on without a permission, LingTing still works. While a side that is on lacks its permission, LingTing reminds you at each launch with the same window, where **Not Now** closes it, and a recording does not start without the permission.

![The last step of the welcome window](../images/en/onboarding-start.png)
