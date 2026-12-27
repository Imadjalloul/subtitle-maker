# Subtitle Maker

Generate accurate `.srt` subtitles from any movie or video on Windows — plus optional English learner subtitles that explain idioms, slang, and tricky words right inside the line. Works completely offline on your PC, or in ~2 minutes per movie using free cloud AI.

**[Download Subtitle Maker v1.0.0 for Windows (64-bit)](https://github.com/Imadjalloul/subtitle-maker/releases/download/v1.0.0/SubtitleMaker-v1.0.0-win64.zip)** (`106 MB` · no Python or FFmpeg install needed · [All Releases & Checksums](https://github.com/Imadjalloul/subtitle-maker/releases/latest))

![Subtitle Maker](docs/screenshot.png)

## Why People Use It

| Normal auto-subtitles | Subtitle Maker (Learner Mode) |
|---|---|
| Skips quiet whispers or breaks on 2-hour movies | Levels quiet dialogue and splits long films cleanly |
| Leaves fake credits like `amara.org` or `Radio-Canada` | Filters common silent-scene hallucinations |
| Misspells character names | Optional **Names / Title** hint keeps spellings accurate |
| Literal or awkward translations with zero context | Faithful English + one short note on idioms and false friends |

Example `.en.srt` output from a French film:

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

## Quick Start (No Experience Needed)

### Step 1 — Download and open

1. Click **[SubtitleMaker-v1.0.0-win64.zip](https://github.com/Imadjalloul/subtitle-maker/releases/download/v1.0.0/SubtitleMaker-v1.0.0-win64.zip)** to download the app.
2. Open your **Downloads** folder, **right-click the `.zip` file → Extract All… → Extract**.
3. Open the new `SubtitleMaker` folder and double-click **`SubtitleMaker.exe`**.
4. *First time only:* Windows may show a blue *"Windows protected your PC"* popup because this is an independent, unsigned free app. Click **More info**, then **Run anyway**.

### Step 2 — Pick your mode

| Mode | Account / Key needed? | Internet? | Speed (2-hour movie) | Accuracy |
|---|---|---|---|---|
| **Groq Cloud (`large-v3`)** *(Recommended)* | Free Groq key (no card) | Yes | ~2–3 min | Highest |
| **Local (`small`)** | None | No | ~15–25 min on CPU | Good |
| **Local Max (`medium`)** | None | No | ~30–45 min on CPU | High |

If you want to stay 100% offline, select **Local (small)** or **Local Max (medium)** and skip straight to **Step 4**.

### Step 3 — Get your free API keys (optional, takes ~1 minute)

Think of an **API key** like a free personal pass that lets the app talk directly to Groq or Google on your behalf. Neither requires a credit card, and you only paste them once — Subtitle Maker saves them automatically.

#### A. Free Groq Key *(for fast `large-v3` speech transcription)*

1. Open **[console.groq.com/keys](https://console.groq.com/keys)** (or click **Get Free Key** next to *Groq Key* inside the app).
2. Sign in with your Google or GitHub account.
3. Click **Create API Key**, type any short name (for example `subtitles`), and click **Submit**.
4. Click **Copy**, then paste it into the **Groq Key** box in Subtitle Maker.

#### B. Free Gemini Key *(optional — fixes typos and adds English learner notes)*

1. Open **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)** (or click **Get Free Key** next to *Gemini Key* inside the app).
2. Sign in with your Google account.
3. Click **Create API key** and copy the key (it starts with `AIza...`).
4. Paste it into the **Gemini Key** box in Subtitle Maker.

### Step 4 — Generate and watch with subtitles

1. Click **1. Choose Video…** and pick any `.mp4`, `.mkv`, `.avi`, `.mov`, or `.webm` file.
2. Leave **Audio** on `Auto-detect` (or choose the movie's language).
3. *(Optional)* Type the movie title or a few character names into **Names / Title** so names are spelled properly.
4. Click **2. Generate Subtitles**.
5. When it finishes, your `.srt` files appear **in the exact same folder as your movie** (for example `movie.fr.srt` and `movie.en.srt`).
6. **To watch with them:** Open the movie in **VLC**, **MPV**, or **PotPlayer** — subtitles usually load automatically. If they don't, drag the `.srt` file straight onto the video window while it's playing (or in VLC click **Subtitle → Add Subtitle File…**).

## Under the Hood

For anyone curious about the pipeline:

- **Audio decoding & leveling:** Decodes via PyAV/FFmpeg DLLs with in-place 2-second RMS leveling so whispered dialogue stays audible without distorting loud peaks.
- **Quiet-boundary chunking:** Splits full-length movies at the quietest 250ms window near ~4-minute (local) or ~10-minute (cloud) boundaries so RAM stays low.
- **Hallucination filtering:** Drops low-confidence/high `no_speech_prob` segments and common subtitle credit artifacts.
- **Context-aware AI pass:** Optional Gemini Flash pass fixes homophones and punctuation using surrounding lines, with automatic model failover and a backup translation fallback so English cues don't get stuck in the source language.
- **Safe writes & format:** Saves a raw Whisper `.srt` checkpoint first, then writes final UTF-8 (BOM) `.srt` files with clean line wrapping that never splits `[learner hints]`.
- **Command-line flags:** `SubtitleMaker.exe movie.mkv --groq --en` (also supports `--small` / `--medium`).

## FAQ

**Does this cost money?**
No. Subtitle Maker is free, offline mode needs no accounts, and both Groq and Google AI Studio offer free API tiers with no credit card.

**Are my videos or API keys uploaded to your server?**
No — there is no developer server. Your keys stay on your PC in `%LOCALAPPDATA%\SubtitleMaker\config.json`, and requests go straight from your computer to Groq/Google (or nowhere at all in Local mode).

**Can I verify the download is untouched?**
Yes. Compare against `SHA256SUMS.txt` on the release page:

```powershell
certutil -hashfile SubtitleMaker-v1.0.0-win64.zip SHA256
```

**Windows showed a warning when opening the `.exe`. Is that normal?**
Yes. Independent free apps without a paid code-signing certificate trigger Windows SmartScreen on first run. Click **More info → Run anyway**.

## Support

If Subtitle Maker helped you watch a film you couldn't find subtitles for, a **star on GitHub** helps other people discover it.

You can also support future updates on **[Ko-fi](https://ko-fi.com/imadjalloul)**.

## License

Copyright © 2026 Imad Jalloul. All rights reserved.

Official releases are free for personal, non-commercial use. See [LICENSE](LICENSE) for details.
