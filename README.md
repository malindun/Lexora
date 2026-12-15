# Lexora

**AI-powered document & UI layout reconstructor.** Upload a screenshot or photo of a document or interface, and Lexora analyses its layout with Google Gemini Vision and rebuilds it as a clean, printable PDF using ReportLab.

## Features

- 📄 **Screenshot → PDF** — reconstructs the layout of an uploaded image as a professional, printable PDF document
- 🖥️ **Streamlit web UI** — dark-mode dashboard for uploading images and downloading results
- ⚡ **FastAPI bridge** — a parallel REST API (`POST /reconstruct`) so other tools can call Lexora programmatically and receive a PDF binary
- 🔑 **Bring your own key** — uses your own Google Gemini API key, read from the environment

## How it works

1. You upload a PNG or JPEG screenshot/photo.
2. Gemini Vision analyses the image and extracts the layout elements.
3. ReportLab rebuilds those elements into a structured PDF.
4. You download the reconstructed document.

## Getting started

```bash
git clone https://github.com/malindun/Lexora.git
cd Lexora
pip install -r requirements.txt
```

Set your Gemini API key:

```bash
export GOOGLE_API_KEY="your-api-key"
```

Run the web UI:

```bash
streamlit run app.py
```

## API usage

With the app running, external tools can reconstruct a document through the FastAPI bridge:

```bash
curl -X POST -F "file=@screenshot.png" http://localhost:8000/reconstruct --output reconstructed.pdf
```

## Tech stack

- Python
- Streamlit (web UI)
- FastAPI + Uvicorn (REST API bridge)
- Google Gemini Vision (`google-genai`)
- ReportLab (PDF generation)
- Pillow (image handling)

## Maintainer

Built and maintained by [Malindu Nethsara](https://github.com/malindun) — primary maintainer.

## License

MIT
