# AI Meeting Assistant

A free, open-source alternative to paid meeting-notes tools. Give it a YouTube link or a local audio/video file and it will transcribe the meeting, summarise it, pull out action items, decisions and open questions, and let you **chat with the transcript** using Retrieval-Augmented Generation (RAG).

Works as a Streamlit web app or a simple command-line tool.

---

## Features

- **Flexible input**: YouTube URL or any local audio/video file (anything FFmpeg can read)
- **English transcription**: runs locally with OpenAI Whisper, no API cost
- **Hindi / Hinglish transcription**: uses Sarvam AI and translates to English while transcribing
- **Long-meeting support**: audio is split into 10-minute chunks before transcription
- **Map-reduce summary**: the transcript is summarised in parts, then merged into one bullet-point summary
- **Structured extraction**: action items (task, owner, deadline), key decisions, and open questions
- **Auto-generated title** for each meeting
- **Chat with your meeting**: ask questions and get answers grounded only in the transcript (ChromaDB + Gemini embeddings)
- **Two interfaces**: a Streamlit UI and a terminal CLI

---

## How It Works

```
YouTube URL / local file
        |
        v
  yt-dlp + pydub  -->  16 kHz mono WAV  -->  10-minute chunks
        |
        v
  Transcription
    english   -> Whisper (local)
    hinglish  -> Sarvam AI (25 s pieces, translated to English)
        |
        v
  Full transcript
        |
        +--> Title, Summary, Action items, Decisions, Questions   (Gemini 2.5 Flash via LangChain)
        |
        +--> 500-character chunks -> Gemini embeddings -> ChromaDB -> RAG chat
```

---

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python 3.10+ |
| Audio | yt-dlp, pydub, FFmpeg |
| Speech-to-text | OpenAI Whisper (local), Sarvam AI (Hindi/Hinglish) |
| LLM orchestration | LangChain (LCEL) |
| LLM | Google Gemini 2.5 Flash |
| Embeddings | Google `gemini-embedding-001` |
| Vector database | ChromaDB |
| UI | Streamlit |

---

## Project Structure

```
ai-meeting-assistant/
├── app.py                  # Streamlit web app
├── main.py                 # CLI entry point and pipeline
├── requirements.txt
├── .env.example            # Template for your API keys
├── core/
│   ├── __init__.py
│   ├── transcriber.py      # Whisper / Sarvam routing
│   ├── summarizer.py       # Title + map-reduce summary
│   ├── extractor.py        # Action items, decisions, questions
│   ├── rag_engine.py       # RAG chain for chat
│   └── vector_store.py     # ChromaDB + embeddings
└── utils/
    ├── __init__.py
    └── audio_processor.py  # Download, convert, chunk audio
```

---

## Prerequisites

- **Python 3.10 or newer**
- **FFmpeg** installed and available on your PATH
  - Windows: `winget install ffmpeg` (or download from ffmpeg.org)
  - macOS: `brew install ffmpeg`
  - Ubuntu/Debian: `sudo apt install ffmpeg`
- A **Google Gemini API key** (free tier available at https://aistudio.google.com/apikey)
- A **Sarvam AI API key** (only needed for Hindi/Hinglish): https://www.sarvam.ai

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ai-meeting-assistant.git
cd ai-meeting-assistant

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## Configuration

Copy the example environment file and fill in your keys:

```bash
cp .env.example .env
```

```env
GOOGLE_API_KEY=your_gemini_api_key
SARVAM_API_KEY=your_sarvam_api_key     # only for Hinglish
WHISPER_MODEL=small                    # tiny | base | small | medium | large
SARVAM_STT_MODEL=saaras:v2.5
```

Never commit your `.env` file. It is already listed in `.gitignore`.

---

## Usage

### Web app

```bash
streamlit run app.py
```

1. Paste a YouTube URL or a local file path in the sidebar.
2. Choose `english` or `hinglish`.
3. Click **Analyse**.
4. Read the summary, action items, decisions and open questions, then ask follow-up questions in the chat box.

### Command line

```bash
python main.py
```

You will be prompted for the source and language, and after the report is printed you can chat with the meeting in the terminal. Type `exit` to quit.

### Use as a library

```python
from main import run_pipeline, ask_question

result = run_pipeline("https://www.youtube.com/watch?v=...", language="english")
print(result["summary"])
print(ask_question(result["rag_chain"], "What deadlines were mentioned?"))
```

---

## Language Support

| Option | Engine | Notes |
|--------|--------|-------|
| `english` | Whisper (local) | Larger models are more accurate but slower. Uses GPU if available. |
| `hinglish` | Sarvam AI | Hindi and mixed Hindi-English audio, translated to English. Needs internet and an API key. |

---

## Troubleshooting

- **`ffmpeg not found`**: install FFmpeg and restart your terminal.
- **Whisper is slow**: set `WHISPER_MODEL=base` or `tiny`, or run on a machine with a GPU.
- **Sarvam returns an error**: check `SARVAM_API_KEY`, and make sure your audio is not corrupted. The code already splits audio into 25-second pieces to respect the API limit.
- **YouTube download fails**: update yt-dlp with `pip install -U yt-dlp`.
- **Gemini quota errors**: the free tier has rate limits. Wait a minute and retry, or use a shorter recording.

---

## Limitations

- Transcripts do not identify individual speakers (no diarization).
- Answer quality depends on transcript quality, especially for noisy audio.
- The chat only knows the most recently analysed meeting.

## Roadmap

- [ ] Export report as PDF / TXT
- [ ] Speaker diarization
- [ ] Support for more Indian languages
- [ ] Saved history of past meetings

---

## Contributing

Issues and pull requests are welcome. Fork the repo, create a feature branch, and open a PR describing your change.

## License

Released under the MIT License. See `LICENSE` for details.

## Acknowledgements

[OpenAI Whisper](https://github.com/openai/whisper), [Sarvam AI](https://www.sarvam.ai), [LangChain](https://www.langchain.com), [ChromaDB](https://www.trychroma.com), [Streamlit](https://streamlit.io), [yt-dlp](https://github.com/yt-dlp/yt-dlp), [Google Gemini](https://ai.google.dev)
