# 🎙️ Malayalam Speech-to-Text (ASR) Web Application

![Python](https://shields.io)
![Flask](https://shields.io)
![React](https://shields.io)
![OpenAI Whisper](https://shields.io)
![HuggingFace](https://shields.io)

An end-to-end **Malayalam Automatic Speech Recognition (ASR)** web application powered by **OpenAI Whisper**, a **Python Flask REST API**, and a **React** frontend. Users can record Malayalam speech directly in the browser, transcribe it into Malayalam script, edit the output, and save or download the text.

---
## 🧠 Problem Statement & Technical Approach

Low-resource languages like **Malayalam** are underrepresented in standard Automatic Speech Recognition (ASR) training data compared to English, often leading to language misidentification or transcription errors.

- **Forced Language Decoding:** Whisper's automatic language detection can misclassify short Malayalam clips. Passing `language="ml"` and `initial_prompt="നമസ്കാരം"` forces the decoder to consistently output accurate Malayalam script.
- **Human-in-the-Loop Editing:** Because regional accents and proper nouns can still require minor corrections, the React UI includes an editable text workspace connected to a `/save_transcription` endpoint.

---
## 🏗️ System Architecture

```text
Browser Microphone (React + Web MediaRecorder API)
        │
        ▼  HTTP POST /transcribe (WAV Audio)
Python Flask REST API
        │
        ▼  Forced Malayalam Decoding (language="ml")
OpenAI Whisper Model
        │
        ▼  JSON Response
Editable Transcription UI (Copy / Download / Save to Backend)
```

---

## ✨ Key Features

- 🎙️ **In-Browser Audio Recording:** Record, stop, and play back audio clips directly from the browser using the Web `MediaRecorder` API.
- 🇮🇳 **Forced Malayalam Decoding:** Configured with `language="ml"` and a Malayalam initial prompt (`"നമസ്കാരം"`) for consistent Malayalam script generation.
- 📝 **Interactive Post-Processing Editor:** Edit transcribed text directly in the UI, copy to clipboard, download as a `.txt` file, or save edits to the backend (`/save_transcription`).
- 🧠 **Fine-Tuning Pipeline Included:** Includes `malayalamstt.ipynb` demonstrating transfer learning of `whisper-small` on a Malayalam audio-transcript dataset using HuggingFace `Seq2SeqTrainer` on a Google Colab T4 GPU.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, JavaScript (ES6+), CSS3, Web MediaRecorder API |
| **Backend** | Python, Flask, Flask-CORS |
| **Speech Recognition** | OpenAI Whisper (`openai-whisper`), PyTorch, FFmpeg |
| **Model Fine-Tuning** | HuggingFace Transformers, `Seq2SeqTrainer`, Google Colab (T4 GPU) |

---

## 📁 Project Structure

```text
MalSpeechToText/
├── frontend/                  # React + Vite web interface
│   ├── src/
│   │   ├── App.jsx            # Main application layout
│   │   ├── App.css            # Application styling
│   │   └── Recorder.jsx       # Audio recording, API integration & text editor
│   └── package.json
│
├── backend/                   # Flask REST API server
│   ├── app.py                 # Inference (/transcribe) & persistence (/save_transcription) endpoints
│   └── requirements.txt       # Python dependencies
│
├── malayalamstt.ipynb         # Google Colab notebook for fine-tuning Whisper-small
└── README.md
```

---

## 🚀 Local Setup & Installation

### Prerequisites
- **Node.js** (v18+ recommended)
- **Python** (3.10+)
- **FFmpeg** installed and added to your system PATH (required by `openai-whisper` for audio decoding)

### 1. Start the Backend (Flask API)
```bash
cd backend
pip install -r requirements.txt
python app.py
```
> **Note:** `app.py` defaults to `MODEL_SIZE = "large-v3"` for high accuracy (~10 GB RAM/VRAM recommended). On standard laptops, change `MODEL_SIZE` in `backend/app.py` to `"small"` or `"base"`.

### 2. Start the Frontend (React)
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the local URL shown in your terminal (typically `http://localhost:5173`), allow microphone permissions, and start recording.

---

## 🔮 Future Enhancements

- [ ] Integrate WebSockets for real-time streaming transcription while speaking
- [ ] Add noise-reduction preprocessing before model inference
- [ ] Containerize frontend and backend with Docker for one-command deployment
