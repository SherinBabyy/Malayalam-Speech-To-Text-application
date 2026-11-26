# 🎙️ Malayalam Speech-to-Text (ASR) using Fine-tuned Whisper

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-REST%20API-black?logo=flask)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow?logo=huggingface)
![Google Colab](https://img.shields.io/badge/Trained%20on-Google%20Colab%20T4-orange?logo=googlecolab)

An end-to-end **Malayalam Automatic Speech Recognition (ASR)** web application built by fine-tuning OpenAI's **Whisper-small** model on Malayalam audio data. Built during an internship at the **High Court of Kerala IT Directorate**, this project addresses low transcription accuracy for Malayalam—a low-resource language—by adapting a pre-trained multilingual model using transfer learning and pairing it with a React + Flask web interface.

---

## 🧠 Problem Statement

Malayalam is significantly underrepresented in Whisper's pre-training data compared to high-resource languages like English (~10–50 hours vs. thousands of hours), often resulting in language misidentification or transcription errors out of the box. This project fine-tuned Whisper-small on a curated Malayalam dataset and enforced Malayalam language decoding to achieve high-accuracy script output for real-world use.

---

## 🏗️ System Architecture

```text
Browser Microphone (React + Web MediaRecorder API)
        │
        ▼  HTTP POST /transcribe (WAV Audio)
Python Flask REST API (Local or Google Colab + ngrok)
        │
        ▼  Forced Malayalam Decoding (language="ml")
Whisper Model (Fine-tuned Whisper-small / Whisper-large-v3)
        │
        ▼  JSON Response
Interactive React Editor (Edit / Copy / Download / Save)
```

---

## ✨ Key Features

- 🎙️ **In-Browser Audio Recording:** Record, stop, and play back Malayalam audio directly from the browser using the Web `MediaRecorder` API.
- 🤖 **Fine-Tuned Whisper Model:** Adapted `openai/whisper-small` via transfer learning on 1,099 Malayalam audio-transcript pairs.
- 🇮🇳 **Forced Malayalam Decoding:** Configured with `language="ml"` and an initial Malayalam prompt (`"നമസ്കാരം"`) to ensure consistent Malayalam script generation.
- 📝 **Interactive Post-Processing Editor:** Edit transcribed text directly in the UI, copy to clipboard, download as a `.txt` file, or save edits to the backend (`/save_transcription`).
- 🌐 **Flexible Deployment:** Supports both local Flask execution (`backend/app.py`) and cloud GPU execution via Google Colab + `ngrok` (`malayalamstt.ipynb`).

---

## 📊 Training Results

| Parameter | Value |
| :--- | :--- |
| **Base Model** | `openai/whisper-small` |
| **Dataset Size** | 1,099 Malayalam audio-transcript pairs |
| **Training Epochs** | 10 |
| **Batch Size** | 4 (with gradient accumulation × 2) |
| **Learning Rate** | `1e-5` |
| **GPU** | NVIDIA Tesla T4 (Google Colab) |
| **Training Time** | ~50 minutes |
| **Initial Training Loss** | 0.1555 |
| **Final Training Loss** | **0.0064** |
| **Precision** | FP16 (Mixed Precision) |

> **Result:** Reduced training loss by **~96%** over 10 epochs (`0.1555` → `0.0064`).

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **ASR Model** | OpenAI Whisper (`openai/whisper`) |
| **Fine-Tuning** | HuggingFace Transformers (`Seq2SeqTrainer`) |
| **Backend API** | Python 3.10+, Flask, Flask-CORS |
| **Tunneling** | `ngrok` (`pyngrok`) |
| **Audio Processing** | FFmpeg, `torchaudio` |
| **Frontend** | React, Vite, JavaScript (ES6+), CSS3 |
| **Training Environment** | Google Colab (Tesla T4 GPU) |
---

## 📁 Project Structure

```text
MalSpeechToText/
├── frontend/                  # React + Vite web interface
│   ├── src/
│   │   ├── App.jsx            # Main application layout
│   │   ├── App.css            # Application styling
│   │   └── Recorder.jsx       # Audio recording, API calls & editable text UI
│   └── package.json
│
├── backend/                   # Flask REST API server
│   ├── app.py                 # Transcription & text saving endpoints
│   └── requirements.txt       # Python dependencies
│
├── malayalamstt.ipynb         # Google Colab notebook for fine-tuning & ngrok API
└── README.md
```

---

## 🚀 How to Run

### Prerequisites
- **Node.js** (v18+ recommended)
- **Python** (3.10+)
- **FFmpeg** installed and added to your system PATH

### Option A: Run Locally (Flask + React)

1. **Start the Backend:**
   ```bash
   cd backend
   pip install -r requirements.txt
   python app.py
   ```
   *(Note: Change `MODEL_SIZE` in `backend/app.py` to `"small"` or `"base"` on laptops with 8 GB RAM).*

2. **Start the Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Open the local URL shown in your terminal (typically `http://localhost:5173`).

### Option B: Run Fine-Tuning & Cloud API on Google Colab
1. Open `malayalamstt.ipynb` in **Google Colab** and select **Runtime > Change runtime type > T4 GPU**.
2. Mount Google Drive containing your malayalam audio dataset.
3. Run the cells to fine-tune the model and start the Flask + `ngrok` server, then update the API endpoint in `frontend/src/Recorder.jsx` with the generated `ngrok` URL.

---
## 🔬 Technical Details

### Why Whisper-small?
Whisper is a multilingual ASR model pre-trained by OpenAI. While it supports Malayalam, the language is underrepresented in training data (~10–50 hours vs. thousands of hours for English). Whisper-small was chosen as an optimal balance between model capacity and training feasibility on a free Colab T4 GPU.

### What is Fine-tuning?
Fine-tuning is a transfer learning technique where a pre-trained model is further trained on domain-specific data. Instead of training from scratch, Whisper's existing speech representations are adapted for Malayalam using 1,099 audio-transcript pairs.

---

## 📈 Sample Output

- **Input:** Malayalam audio (WAV, 16kHz)
- **Output:**
  ```text
  ഒരു ഉത്പന്നം അല്ലെങ്കിൽ സേവനം തകരാറിലായാൽ, ഉപഭോക്താവ് ഫെഡറൽ കമ്മീഷനിൽ പരാതിപ്പെടാം.
  ```
<img width="1920" height="922" alt="internship" src="https://github.com/user-attachments/assets/c37bf072-0b71-40aa-b133-e3ae472ad381" />

---

## 🔮 Future Improvements

- [ ] Expand dataset to 10,000+ samples for stronger dialect generalization
- [ ] Evaluate benchmark accuracy using Word Error Rate (WER)
- [ ] Implement LoRA (PEFT) for faster, parameter-efficient fine-tuning
- [ ] Add WebSocket audio streaming for live word-by-word transcription
---

## 👨‍💻 Author

**Sherin Baby**  
B.Tech in Computer Science and Engineering  
Jyothi Engineering College, Thrissur | APJ KTU

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/sherinbaby)
[![GitHub](https://img.shields.io/badge/GitHub-SherinBabyy-black?logo=github)](https://github.com/SherinBabyy)
[![Email](https://img.shields.io/badge/Email-sherinbaby413%40gmail.com-red?logo=gmail)](mailto:sherinbaby413@gmail.com)

---
