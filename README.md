<div align="center">

# 🧠 Agent Twin

**An AI version of you: it learns how you write, remembers what you've done, and talks in your cloned voice.**

Built at the **CS Hub Hackathon** · Django · Google Gemini 2.0 Flash · ElevenLabs

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-3.14-A30000?logo=django&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-2.0_Flash-8E75B2?logo=googlegemini&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-Voice_Cloning-000000)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)

<a href="https://github.com/SA-Ahmed24/Agent-Twin/releases/download/v1.0/Agent-Twin-Hackathon-Demo.mp4">
  <img src="docs/images/demo-thumbnail.jpg" alt="Watch the Agent Twin hackathon demo" width="760">
</a>

<sub>▶ Click to watch the 1:48 demo (also on the <a href="https://github.com/SA-Ahmed24/Agent-Twin/releases/tag/v1.0">v1.0 release page</a>)</sub>

</div>

---

## The problem

Generic AI writing tools don't know *you*. Every time you ask for a cover letter or a LinkedIn post you re-paste your résumé, re-explain your experience, and then rewrite the output so it sounds like a person wrote it.

**Agent Twin keeps a long-term memory of who you are and how you write.** It then uses that memory to produce content that reads like your own, and it can answer questions about you out loud in your cloned voice.

## Highlights

| | |
|---|---|
| ✍️ **Writing-style learning** | Upload essays, résumés or posts. Gemini extracts your tone, formality, average sentence length, vocabulary, and signature phrases into a structured style profile. |
| 🧠 **Long-term memory** | Experiences (internships, projects, roles, achievements) and personal info are pulled out of documents, images *and* ongoing chats, then stored as structured records. |
| 🗂️ **Memory timeline** | A visual timeline shows everything the twin has learned about you and where each memory came from. |
| 💬 **Context-aware generation** | Résumés, cover letters, LinkedIn posts and emails are generated from your memories + style profile, with follow-ups that remember the conversation. |
| 🗣️ **Voice twin** | Record a sample → ElevenLabs clones your voice → ask your twin a question and hear the answer in your voice. |
| 🔗 **Shareable voice agent** | Generate a public link (e.g. for recruiters) that lets anyone talk to your twin, protected by per-token rate limiting. |
| 📄 **Multimodal input** | Handles text, PDFs, images and audio, with upload validation for file type and size. |

## Screenshots

<table>
  <tr>
    <td><img src="docs/images/memory-timeline.jpg" alt="Memory timeline"><p align="center"><b>Memory timeline</b>: 27 experiences extracted from uploads</p></td>
    <td><img src="docs/images/chat.jpg" alt="Chat"><p align="center"><b>Chat</b>: writing in the user's own voice</p></td>
  </tr>
  <tr>
    <td><img src="docs/images/onboarding-upload.jpg" alt="Onboarding"><p align="center"><b>Onboarding</b>: drop in writing samples</p></td>
    <td><img src="docs/images/voice-agent.jpg" alt="Voice agent"><p align="center"><b>Voice agent</b>: cloned voice and shareable links</p></td>
  </tr>
</table>

## How it works

```mermaid
flowchart LR
    U[User uploads<br/>text · PDF · image · audio] --> P[File parser<br/>+ validators]
    P --> G1[Gemini: extract<br/>writing style]
    P --> G2[Gemini: extract<br/>facts & experiences]
    C[Chat messages] --> G3[Gemini: extract new<br/>memories from chat]
    G1 --> DB[(Memory store<br/>WritingStyle · Experience<br/>PersonalInfo · DocumentMemory)]
    G2 --> DB
    G3 --> DB
    DB --> R[Memory retriever<br/>builds context]
    R --> GEN[Gemini: generate content<br/>in the user's style]
    GEN --> OUT[Résumé · cover letter ·<br/>LinkedIn post · email]
    GEN --> TTS[ElevenLabs TTS<br/>cloned voice]
    TTS --> V[Private / public<br/>voice agent]
```

**Under the hood**

- **`api/services/gemini_service.py`**: prompt-engineered Gemini calls that return structured JSON for style extraction, fact and experience extraction, image analysis, conversation-memory extraction, and style-conditioned generation.
- **`api/services/memory_extractor.py` / `memory_retriever.py`**: turn model output into normalized Django models, de-duplicate memories, and assemble a compact context window for generation.
- **`api/services/voice_service.py`**: ElevenLabs voice cloning, text-to-speech and voice lifecycle management.
- **`api/models.py`**: `WritingStyle`, `Experience`, `PersonalInfo`, `DocumentMemory`, `VoiceProfile`, and `VoiceShareToken` (with request quotas for public links).
- **`frontend/`**: framework-free HTML/CSS/JS: chat UI, onboarding wizard, memory timeline, and an animated-waveform voice UI.

## Tech stack

| Layer | Tech |
|---|---|
| Backend | Python, Django 4.2, Django REST Framework, django-cors-headers |
| AI | Google Gemini 2.0 Flash (text + vision) |
| Voice | ElevenLabs voice cloning + TTS, Web Speech API |
| Parsing | PyPDF2, Pillow, pydub |
| Frontend | Vanilla JavaScript, HTML5, CSS3 |
| Database | SQLite (dev); Postgres-ready via Django ORM |

## Run it locally

```bash
git clone https://github.com/SA-Ahmed24/Agent-Twin.git
cd Agent-Twin
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # add your GEMINI_API_KEY and ELEVENLABS_API_KEY
python manage.py migrate
python manage.py runserver
```

Then open **http://localhost:8000**, sign up, and upload a few writing samples.

> Keys: [Google AI Studio](https://aistudio.google.com/) (Gemini) · [ElevenLabs](https://elevenlabs.io) (voice). Voice features are optional; everything else works with just a Gemini key.

<details>
<summary><b>API reference</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup/` · `/api/auth/login/` · `/api/auth/logout/` | Session auth |
| GET | `/api/auth/user/` | Current user |
| POST | `/api/onboarding/upload/` · GET `/api/onboarding/status/` | Onboarding flow |
| POST | `/api/upload-sample/` | Upload text/file for analysis |
| POST | `/api/generate/` | Generate content in the user's style |
| GET | `/api/memory/view/` · POST `/api/memory/reset/` | View / reset memory |
| POST | `/api/voice/upload-sample/` | Upload a voice sample for cloning |
| POST | `/api/voice/ask/` · GET `/api/voice/profile/` | Private voice agent |
| POST | `/api/voice/share/create/` · GET `/api/voice/share/list/` | Manage shareable links |
| POST | `/api/voice/public/<token>/ask/` · GET `.../status/` | Public (rate-limited) voice agent |

</details>

<details>
<summary><b>Project structure</b></summary>

```
Agent-Twin/
├── agent_twin/            # Django project settings & URLs
├── api/
│   ├── models.py          # Memory, style, voice & share-token models
│   ├── views.py           # REST endpoints + page views
│   ├── auth_views.py      # Signup / login / logout
│   ├── services/          # Gemini, memory extraction/retrieval, ElevenLabs
│   └── utils/             # File parsing & upload validation
├── frontend/              # HTML pages + static CSS/JS
├── docs/images/           # README media
└── requirements.txt
```

</details>

## What's next

- Vector-embedding retrieval (pgvector) instead of full-context memory injection
- Deploy with Postgres + object storage for uploads
- Fine-grained privacy controls for what the public voice agent can reveal

## Author

**Syed Abdullah Ahmed** · [GitHub @SA-Ahmed24](https://github.com/SA-Ahmed24)

## License

[MIT](LICENSE)
