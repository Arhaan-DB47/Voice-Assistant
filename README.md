# 🎙️ Voice Assistant

> A full-stack voice-enabled chatbot that combines **OpenAI GPT** for intelligent conversation, **IBM Watson Speech-to-Text** for voice input, and **IBM Watson Text-to-Speech** for spoken responses — all wrapped in a polished web interface.

Built as part of **Course 8 – Building Generative AI-Powered Applications with Python** in the [IBM AI Developer Professional Certificate](https://www.coursera.org/professional-certificates/applied-artifical-intelligence-ibm-watson-ai).

---

## 📌 Overview

This project is the capstone of the Course 8 series — combining everything learned across previous projects into a single, cohesive voice assistant. Users can **type or speak** their questions, receive intelligent responses from OpenAI's GPT model, and **hear the response read aloud** using IBM Watson's Text-to-Speech with a choice of 14 different voices.

### Architecture

```
┌──────────────────────────────────────────────────────────┐
│                        Browser                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  index.html + style.css + script.js                │  │
│  │  • Type message OR record voice via microphone     │  │
│  │  • Light/Dark mode toggle                          │  │
│  │  • Voice selection dropdown (14 voices)            │  │
│  │  • Audio playback of bot responses                 │  │
│  └─────────┬────────────────────────┬─────────────────┘  │
│            │                        │                    │
│    POST /speech-to-text     POST /process-message        │
│    (audio binary)           (text + voice preference)    │
└────────────┼────────────────────────┼────────────────────┘
             ▼                        ▼
┌──────────────────────────────────────────────────────────┐
│               Flask Backend (server.py)                   │
│                                                          │
│  worker.py                                               │
│  ├── speech_to_text()  ──→  IBM Watson STT API           │
│  ├── openai_process_message()  ──→  OpenAI GPT API       │
│  └── text_to_speech()  ──→  IBM Watson TTS API           │
└──────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
Voice-Assistant/
└── chatapp-with-voice-and-openai-outline/
    ├── server.py                 # Flask server — routes for STT, TTS, and chat
    ├── worker.py                 # Core logic — Watson STT/TTS + OpenAI GPT integration
    ├── Dockerfile                # Docker container configuration
    ├── requirements.txt          # Python dependencies
    ├── LICENSE                   # Apache 2.0 License
    ├── certs/
    │   └── rootCA.crt            # SSL certificate for lab environment
    ├── templates/
    │   └── index.html            # Chat UI with voice recording & playback
    ├── static/
    │   ├── script.js             # Frontend logic — recording, messaging, audio playback
    │   └── style.css             # Light/dark mode styling with animations
    └── models/
        ├── stt/                  # IBM Watson Speech-to-Text Docker model configs
        │   ├── Dockerfile
        │   ├── prepareModels.sh
        │   ├── README.md
        │   └── chuck_var/        # STT configuration files
        └── tts/                  # IBM Watson Text-to-Speech Docker model configs
            ├── Dockerfile
            ├── prepareModels.sh
            ├── README.md
            └── config/           # TTS configuration files
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- An **OpenAI API key** (set as the `OPENAI_API_KEY` environment variable)
- Access to **IBM Watson STT/TTS** services (provided in the IBM Skills Network lab, or self-hosted via the included Docker configs in `models/`)

### Run Locally

```bash
# Clone the repository
git clone https://github.com/Arhaan-DB47/Voice-Assistant.git
cd Voice-Assistant/chatapp-with-voice-and-openai-outline

# Install dependencies
pip install -r requirements.txt

# Set your OpenAI API key
export OPENAI_API_KEY="your-api-key-here"

# Start the server
python server.py
```

The app will be available at `http://0.0.0.0:8000`.

### Run with Docker

```bash
cd Voice-Assistant/chatapp-with-voice-and-openai-outline

# Build the Docker image
docker build -t voice-assistant .

# Run the container
docker run -p 8000:8000 voice-assistant
```

---

## 📖 How It Works

### Backend

#### `server.py` — Flask Server

Exposes three routes:

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Serves the chat interface |
| `/speech-to-text` | POST | Receives raw audio binary, transcribes it via Watson STT, returns JSON text |
| `/process-message` | POST | Receives user text + voice preference, generates GPT response + TTS audio |

#### `worker.py` — AI Service Integration

Contains three core functions that orchestrate the AI pipeline:

| Function | Service | What It Does |
|----------|---------|-------------|
| `speech_to_text()` | IBM Watson STT | Sends audio binary to Watson's `en-US_Multimedia` model and returns the transcription |
| `openai_process_message()` | OpenAI GPT | Sends the user's message to GPT with a system prompt: *"Act like a personal assistant. You can respond to questions, translate sentences, summarize news, and give recommendations."* |
| `text_to_speech()` | IBM Watson TTS | Converts the GPT response text to WAV audio using the user's selected voice |

### Frontend — `index.html` + `script.js` + `style.css`

A feature-rich chat interface built with Bootstrap 4 and jQuery:

- **Dual input modes** — Type a message OR click the 🎤 microphone to record voice
  - The send button dynamically switches between 🎤 (microphone) and ✈️ (send) icons based on input
  - Microphone turns red while recording
- **Voice selection** — Dropdown with 14 voices across English, French, and Italian
- **Audio playback** — Bot responses auto-play as speech; each message has a 🔊 replay button
- **Light/Dark mode** — Toggle switch for theme preference
- **Loading animations** — Bouncing dots appear for both user (STT processing) and bot (GPT processing) loading states
- **Input sanitization** — HTML tags, special characters, and whitespace are stripped from user input

### Available Voices

| Voice | Language |
|-------|----------|
| Michael, Henry, Kevin | English (US) |
| Lisa, Emily, Allison, Olivia | English (US) |
| Kate, Charlotte | English (GB) |
| James | English (GB) |
| Louise | French (CA) |
| Renee, Nicolas | French (FR) |
| Francesca | Italian |

---

## 🧠 AI Services Used

| Service | Provider | Purpose |
|---------|----------|---------|
| **GPT** (gpt-5-nano) | OpenAI | Intelligent conversation — Q&A, translations, summaries, recommendations |
| **Speech-to-Text** | IBM Watson | Transcribes user's microphone audio to text (en-US_Multimedia model) |
| **Text-to-Speech** | IBM Watson | Converts GPT's text response to spoken audio (14 voice options) |

---

## 🐳 Self-Hosted Watson Models

The `models/` directory includes Docker configurations to run IBM Watson STT and TTS locally:

- **`models/stt/`** — Speech-to-Text container supporting English and French
- **`models/tts/`** — Text-to-Speech container with 14 voice models

See the README files within each directory for setup instructions. Requires an [IBM Entitlement Key](https://myibm.ibm.com/products-services/containerlibrary).

---

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|------------|---------|
| [Flask](https://flask.palletsprojects.com/) | Python web server |
| [Flask-CORS](https://flask-cors.readthedocs.io/) | Cross-origin request support |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | GPT model API integration |
| [IBM Watson Speech Services](https://www.ibm.com/products/speech-to-text) | STT and TTS APIs |
| [Bootstrap 4](https://getbootstrap.com/docs/4.5/) | Responsive UI framework |
| [jQuery](https://jquery.com/) | DOM manipulation and AJAX |
| [Font Awesome](https://fontawesome.com/) | Microphone, speaker, and send icons |
| [Docker](https://www.docker.com/) | Containerized deployment |
| [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) | Browser microphone recording |

---

## 🔗 Related Projects

This project is part of a series built during the IBM AI Developer Professional Certificate (Course 8):

| Project | Description |
|---------|-------------|
| [Image Captioning with BLIP & Gradio](https://github.com/Arhaan-DB47/Img_captioning) | AI-powered image captioning — from local inference to automated web scraping |
| [Simple Chatbot Using LLM](https://github.com/Arhaan-DB47/Simple-chatbot-using-LLM) | Terminal-based chatbots using BlenderBot and SmolLM2 |
| [Integrate Chatbot into Web App](https://github.com/Arhaan-DB47/Integrate-chatbot-into-web-application) | Full-stack web chatbot with Flask + custom UI + Docker |
| **Voice Assistant** *(this repo)* | Voice-enabled assistant with OpenAI GPT + IBM Watson STT/TTS |

---

## 📜 License

Licensed under the [Apache License 2.0](./chatapp-with-voice-and-openai-outline/LICENSE).

Original template copyright © 2020 IBM Developer Skills Network.

---

## 👤 Author

**Arhaan Khan** — [@Arhaan-DB47](https://github.com/Arhaan-DB47)
