# ClipIt

ClipIt watches Twitch, Kick and YouTube live streams on your PC, notices when chat goes wild, and cuts those moments into ready-to-post vertical clips with subtitles and a hook line.

Everything runs on your own computer. No account, no upload, no subscription.

## Download

Get **ClipIt-Setup.exe** from the [latest release](../../releases/latest) and run it.

- Windows 10 or 11, 64-bit
- About 2 GB of free space, plus room for recordings
- An NVIDIA graphics card makes subtitles and rendering much faster, but isn't required

Windows may show "Windows protected your PC" because the installer isn't signed. Click **More info**, then **Run anyway**.

## What it does

- **Records live streams** from Twitch, Kick and YouTube, and VODs (past broadcasts)
- **Finds the moments** by watching how fast chat moves, plus laughs, screams and cheers in the audio
- **Cuts vertical clips** (9:16, 4:5, 1:1 or 16:9) with the streamer's face framed, silences trimmed and swear-word filtering
- **Writes subtitles and a hook** using free AI that runs on your PC (optional Gemini or Claude key for better hooks)
- **Editor** with a timeline, undo and redo, text and pictures, music, caption styles and your own brand kit (watermark, handle, platform logos)
- **Browser extension** for Brave and Chrome: a Record button on stream pages, a chat-heat meter, and Alt+Shift+C to clip the last moment

## Add the browser extension

1. Open `brave://extensions` (or `chrome://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension` folder. The Start menu has a shortcut to it: **ClipIt browser extension folder**.

## Free local AI (optional)

During setup, tick **Install free local AI** to get Ollama and a model for hooks and clip scores. It downloads a few GB. Without it, ClipIt uses a built-in scorer, or a Gemini or Claude key you add in Settings.

## Uninstall

Windows Settings, then Apps, then ClipIt, then Uninstall. Your clips stay in place unless you delete them.
