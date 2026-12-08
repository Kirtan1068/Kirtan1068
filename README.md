<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=Kirtan1068&style=flat-square&color=58A6FF&label=PROFILE+VIEWS)

# Hi 👋, I'm Kirtan Shah

### Software Engineer | AI Systems Builder

*"Architecture first, code second. Build things that ship."*

📍 Ahmedabad, India

</div>

---

### 🧑‍💻 About Me

I build at the intersection of **software engineering and AI systems**. I like to understand a system end to end before I write code: the architecture, the failure modes, and how each piece talks to the next.

Right now I'm building **Cypher**, a voice-controlled AI desktop assistant, and exploring **agentic AI** and **AI for cybersecurity**.

🤝 Open to **freelance work** and **collaborations**.

---

### 🛠️ Technology Stack

![Tech Stack](https://skillicons.dev/icons?i=python,qt,ts,nodejs,flutter,dart,postgres,opencv)

---

### 🎯 Areas of Focus

| 🚀 Core Engineering | 🧠 AI & Voice Systems | 🖥️ Desktop & Automation |
| --- | --- | --- |
| **Python Development**<br>Async, event-driven apps | **LLM Integration**<br>Gemini, layered reasoning | **Desktop Apps**<br>PySide6 / Qt interfaces |
| **Full-Stack Basics**<br>TypeScript, Node.js | **Speech Pipelines**<br>VAD, STT, TTS | **System Automation**<br>Apps, files, web, media control |
| **Mobile**<br>Cross-platform Flutter | **Agent Memory**<br>Vector stores, long-term recall | **Computer Vision**<br>OpenCV, MediaPipe |

---

### 🚀 Featured Project

## 🎙️ Cypher: Voice-Controlled AI Desktop Assistant

Cypher is a real-time, voice-controlled AI assistant for the desktop, built in Python. It listens to you, understands natural language (**English, Hindi and Hinglish**), carries out actions on your computer, and talks back, like a local Jarvis.

**Status:** 🚧 In active development (Phase 5)

#### ✨ Highlights

- 🗣️ **Natural voice conversations** with multilingual support (English, Hindi, Hinglish)
- ⚡ **Interruption handling:** cut Cypher off mid-sentence and it stops and listens
- 🧭 **5-state conversation engine:** `IDLE → ATTENTION → LISTENING → THINKING → SPEAKING`
- 🧠 **3-layer brain:** instant rule-based intent classification, then local reasoning, then Gemini only when needed (rate-limited and cached to keep API calls low)
- 💾 **Long-term memory** with Mem0 and a local Qdrant vector store
- 🖱️ **System automation:** open apps, manage files, run web searches, control media
- 🔒 **Action sandboxing** for safer command execution
- 🐾 **Mascot UI** built with PySide6

#### 🔄 How a voice command flows

```text
Mic (16kHz) → Silero VAD → Speech-to-Text → Wake word ("cypher") 
   → Brain (Intent → Local → Gemini) → Action Handler → Edge TTS → Speaker
                                  ▲                                  │
                                  └──── interruption detected ───────┘
```

#### 🧰 Tech used

| Layer | Technology |
| --- | --- |
| Language & UI | Python 3.11, PySide6, qasync |
| Audio I/O | sounddevice (PortAudio) |
| Voice activity detection | Silero VAD (ONNX), energy-based fallback |
| Speech-to-Text | Google STT via SpeechRecognition (Faster-Whisper available as an option) |
| Text-to-Speech | Edge TTS (Chatterbox TTS optional) |
| LLM | Google Gemini 2.5 Flash |
| Memory | Mem0 + Qdrant (local) |
| Architecture | Event-driven, async, modular action handlers |

---

### 📊 GitHub Statistics

<div align="center">

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Kirtan1068&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=false)](https://github.com/Kirtan1068)
[![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Kirtan1068&layout=compact&theme=github_dark&hide_border=true&langs_count=8)](https://github.com/Kirtan1068)

[![Streak Stats](https://streak-stats.demolab.com/?user=Kirtan1068&theme=github-dark-blue&hide_border=true&background=0D1117&stroke=30363D&ring=58A6FF&fire=58A6FF&currStreakNum=C9D1D9&sideNums=C9D1D9&currStreakLabel=8B949E&sideLabels=8B949E&dates=8B949E)](https://github.com/Kirtan1068)

[![Contribution Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=Kirtan1068&bg_color=0d1117&color=58a6ff&line=1f6feb&point=58a6ff&area=true&hide_border=true)](https://github.com/Kirtan1068/github-readme-activity-graph)

</div>

---

### 🌐 Let's Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Kirtan1068)
<!-- Add your own links below, then delete this comment:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-HANDLE)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
-->

**🚀 Building systems that listen, think, and act.**
*💼 Open to freelance work and collaborations.*

</div>
