# Subtitle Maker

A small Windows desktop app for generating clean `.srt` subtitles — and optional English learner translations with inline idiom notes — from movies and video files (`.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`).

Transcribe fast using Groq's free Whisper Large-v3 API, or run completely offline on CPU with `faster-whisper`.

![Subtitle Maker](docs/screenshot.png)

## Download

Grab the latest Windows build from **[Releases](https://github.com/Imadjalloul/subtitle-maker/releases/latest)**:

1. Download `SubtitleMaker-v1.0.0-win64.zip`
2. Extract the folder anywhere
3. Run `SubtitleMaker.exe` and pick a video file

No Python or FFmpeg install needed.

## Features

- **Cloud or offline Whisper** — Use Groq `whisper-large-v3` for speed and accuracy, or local INT8 `small` / `medium` models with no internet required.
- **Built for full-length movies** — Splits audio into chunks at quiet boundaries (~4 min local / ~10 min cloud) to avoid memory spikes on 2+ hour films.
- **Dialogue leveling** — Gentle 2-second RMS leveling brings up whispered lines without clipping loud scenes.
- **Hallucination filtering** — Drops common silent-section subtitle artifacts (`amara.org`, broadcast credits, repeated punctuation).
- **Optional Gemini AI pass** — Fixes Whisper homophones, character names, and punctuation using surrounding dialogue context, and can produce accurate English `.en.srt` learner tracks.
- **Saves next to your video** — Writes UTF-8 (BOM) `.srt` files directly beside the source file (e.g. `movie.fr.srt` and `movie.en.srt`), with a raw Whisper safety copy saved first.

## Example Learner Output

When **Gemini AI fix & translate** and **Learner hints** are enabled on a foreign-language film, tricky expressions get one concise bracketed gloss at the end of the line:

```srt
1
00:02:14,120 --> 00:02:17,640
This place is going to cost a fortune.
[coûter bonbon = cost a fortune (colloq.)]

2
00:02:18,050 --> 00:02:20,900
Don't worry, I'll attend the hearing tomorrow.
[assister à = attend/witness, not assist]
```

## API Keys (Optional)

- **Local (`small` / `medium`)** works offline with no keys at all.
- **Groq Cloud (`large-v3`)** requires a free key from [console.groq.com/keys](https://console.groq.com/keys).
- **Gemini AI polish & translation** uses a free key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey).

Keys are stored only on your machine in `%LOCALAPPDATA%\SubtitleMaker\config.json` and sent directly to Groq or Google. Nothing is routed through any third-party server.

## Windows SmartScreen Note

Because this release is not code-signed, Windows may show a SmartScreen warning the first time you launch `SubtitleMaker.exe`. Click **More info → Run anyway**. You can verify the download against `SHA256SUMS.txt` attached to each release.

## Support

If Subtitle Maker saves you time, you can support future updates on [Ko-fi](https://ko-fi.com/imadjalloul).

## License

Copyright © 2026 Imad Jalloul. All rights reserved.

Official releases are free for personal, non-commercial use. See [LICENSE](LICENSE) for details.
