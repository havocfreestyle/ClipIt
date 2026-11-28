<p align="center">
  <img alt="ClipIt icon" src="assets/icon.svg" width="120">
</p>

<h1 align="center">ClipIt</h1>

<p align="center"><strong>Turn the best moments of any live stream into vertical clips, on your own PC</strong></p>

<p align="center">
  <a href="https://github.com/havocfreestyle/ClipIt/releases/latest"><img src="https://img.shields.io/badge/-Download_for_Windows-gray?style=flat-square&labelColor=FF4F3A&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmZmZmIiBzdHJva2Utd2lkdGg9IjIuMjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDN2MTIiLz48cGF0aCBkPSJtNyAxMCA1IDUgNS01Ii8%2BPHBhdGggZD0iTTQgMTd2MmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJ2LTIiLz48L3N2Zz4%3D" alt="Download ClipIt for Windows"></a>
  <a href="https://github.com/havocfreestyle/ClipIt/releases/latest"><img src="https://img.shields.io/github/v/release/havocfreestyle/ClipIt?style=flat-square&label=version&color=gray&labelColor=14141A" alt="Latest version"></a>
  <a href="https://github.com/havocfreestyle/ClipIt/releases"><img src="https://img.shields.io/github/downloads/havocfreestyle/ClipIt/total?style=flat-square&label=downloads&color=gray&labelColor=14141A" alt="Downloads"></a>
  <a href="https://github.com/havocfreestyle/ClipIt/stargazers"><img src="https://img.shields.io/github/stars/havocfreestyle/ClipIt?style=flat-square&color=gray&labelColor=14141A" alt="GitHub stars"></a>
</p>

ClipIt records Twitch, Kick and YouTube streams, notices the moments chat goes wild, and cuts them into ready-to-post vertical clips with subtitles and a hook line. Everything runs on your own computer: no account, no uploads, no subscription.

⭐ If ClipIt saves you time, star this repo so more streamers and editors can find it.

## Get started

1. Download **[ClipIt-Setup.exe](https://github.com/havocfreestyle/ClipIt/releases/latest)** for Windows 10 or 11 (64-bit).
2. Run it. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. The installer isn't signed yet.
3. Open ClipIt, paste a channel link, and press **Start clipping**.

You need about 4 GB of free space, plus room for recordings. No admin rights are needed.

**Browser extension (optional):** adds a Record button and a chat-heat meter to stream pages, and Alt+Shift+C clips the last moment. Open `brave://extensions` or `chrome://extensions`, turn on **Developer mode**, click **Load unpacked**, and choose the folder from the Start menu shortcut **ClipIt browser extension folder**.

## Why ClipIt?

- **Never miss the moment:** watches chat speed, laughs, screams and cheers, and clips the spikes for you
- **Ready to post:** vertical 9:16 (or 4:5, 1:1, 16:9) with the streamer's face framed and silences trimmed
- **Subtitles and hooks:** word-by-word captions and a hook line written by free AI that runs on your PC
- **A real editor:** timeline with undo and redo, text, pictures, music, caption styles and your own brand kit
- **Works where you watch:** Twitch, Kick and YouTube, live or past broadcasts
- **Free and private:** nothing leaves your computer, and no paid AI is needed

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.png">
  <img alt="ClipIt records the stream, spots the moment chat spikes to five times its normal speed, and cuts a vertical clip with a hook and subtitles" src="assets/how-it-works-light.png" width="960">
</picture>

## FAQ

### How does it know what to clip?

ClipIt learns how fast each streamer's chat normally moves. When messages suddenly jump well above that, or the audio has a big laugh, scream or cheer, it saves the 30 seconds around it and turns that into a clip. You can also press **Clip** (or Alt+Shift+C) yourself at any time.

### Do I need an AI key?

No. Hooks and clip scores come from a built-in scorer, or from a free local AI model you can install during setup. You can add a Gemini or Claude key in Settings if you want different hooks, but it's optional.

### What hardware do I need?

A 64-bit Windows 10 or 11 PC. An NVIDIA graphics card makes subtitles, rendering and the free local AI much faster, but ClipIt also works on the processor alone.

### Will recordings fill up my drive?

No. Recordings are deleted after 6 hours by default, and ClipIt stops recording before your drive gets full. Your clips are never deleted automatically. You can change both settings, and choose which folder recordings go in, under **Settings > Storage**.

### Is it free and private?

Yes. ClipIt is free, and your recordings, clips and settings stay on your computer. It only connects to the stream sites to watch, and to an AI service if you add your own key.
