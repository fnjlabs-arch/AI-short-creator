# Clipster ✨

> Powered by SadSha

Clipster is an AI-powered tool that turns long videos into short clips. It works best for videos with multiple speakers and topics, such as interviews and documentaries. Clipster finds the most engaging parts of the video, adds captions and transitions, and makes the clips ready for social media.

Based on [shreesha345/AI-short-creator](https://github.com/shreesha345/AI-short-creator) (MIT, © 2023 Shreesha aithal), rebranded as **Clipster**. Original LICENSE and attribution kept intact.

## How it works

1. `video_downloader.py` — downloads a YouTube video and extracts its subtitles with stable-ts.
2. `transcript_analysis.py` — asks OpenAI (gpt-3.5-turbo-16k) to pick the most viral 30–58 second sections and writes `main_part.json`.
3. `video_cutter.py` — cuts those sections out of the long video into `Clips/`.
4. `face.py` — face-tracks each clip and re-crops it to vertical 9:16 in `output/` as `best_video_*.mp4`.
5. `last_edit.py` — sets the caption video length in the Remotion project.
6. `process.py` — extracts audio, generates word-level subtitles and renders the captioned clip with Remotion (`caption/`).

Run the whole pipeline with:

```bash
python main.py
```

## Installation

Step 1: install the packages for Remotion to work.

```bash
cd caption
npm install
```

Step 2: install the Python packages.

```bash
cd ..
pip install -r requirements.txt
```

Step 3: copy `.env.example` to `.env` and paste your OpenAI credential.

```bash
OPENAI_API_KEY=<redacted>
```

Step 4: run the script.

```bash
python main.py
```

Notes:

- All paths are relative to the repo root — the old hard-coded `D:\AI-video-maker\...` Windows paths are gone.
- `requirements.txt` lists only the packages the scripts import. The author's original full `pip freeze` is kept in `requirements-legacy.txt`.
- `transcript_analysis.py` uses the legacy `openai==0.28` API (`ChatCompletion.create`, gpt-3.5-turbo-16k). That pin is intentional — migrating to openai 1.x is a Remixer job (see the clean report).
- The scripts assume `python` is on your PATH (they shell out to `python <step>.py`).

## Contributing

Contributions are always welcome!

See `CONTRIBUTING_GUIDE.md` for ways to get started.

Please adhere to this project's `code of conduct`.
