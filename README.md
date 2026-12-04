
# Sabi Studio

**Bringing African Stories to Life with AI.**

Sabi Studio is an AI-powered video creation platform designed for African storytellers. It transforms text prompts, scripts, images, and voice notes into animated and cinematic video experiences, combining AI-assisted storytelling, character-based voice generation, sound design, and video generation.

The platform aims to support authentic African languages, accents, expressions, and storytelling styles.

---

## System Architecture

```mermaid
flowchart TB
    U[User / Storyteller]

    subgraph FRONTEND["Frontend — React + Tailwind CSS"]
        UI[User Interface]
        DASH[Dashboard]
        PROJECT[Project Workspace]
        EDITOR[Script and Scene Editor]
    end

    subgraph SUPABASE["Supabase Backend"]
        AUTH[Authentication]
        DB[(PostgreSQL Database)]
        STORAGE[Supabase Storage]
        EDGE[Edge Functions]
    end

    subgraph AI["AI Services Layer"]
        CLAUDE[Claude API]
        VOICE[African Voice Generation API]
        IMAGE[AI Image Generation API]
        VIDEO[AI Video Generation API]
        AUDIO[Music and Sound Effects API]
    end

    OUTPUT[Generated Video and Project Assets]

    U --> UI
    UI --> DASH
    DASH --> PROJECT
    PROJECT --> EDITOR

    UI --> AUTH
    PROJECT --> DB
    PROJECT --> STORAGE
    PROJECT --> EDGE

    EDGE --> CLAUDE
    EDGE --> VOICE
    EDGE --> IMAGE
    EDGE --> VIDEO
    EDGE --> AUDIO

    CLAUDE --> DB
    VOICE --> STORAGE
    IMAGE --> STORAGE
    VIDEO --> STORAGE
    AUDIO --> STORAGE

    STORAGE --> OUTPUT
    OUTPUT --> U
```

### Architecture Overview

| Layer | Responsibility |
|---|---|
| React | Interactive frontend and project workspace |
| Tailwind CSS | Responsive interface and styling |
| Supabase Auth | User registration, login and session management |
| Supabase Database | User profiles, projects, scripts, characters, scenes and generation records |
| Supabase Storage | Images, voice recordings, generated audio, storyboards and video assets |
| Supabase Edge Functions | Secure orchestration of external AI APIs and background task coordination |
| Claude API | Story development, scriptwriting, dialogue and scene generation |
| Voice AI APIs | Character voices, African languages and regional accents |
| Image AI APIs | Character references, environments and visual assets |
| Video AI APIs | Scene animation and video generation |
| Audio APIs | Background music, sound effects and audio processing |

---

## African Voice Technology

A core part of Sabi Studio is authentic African voice generation.

The platform is designed to support natural-sounding speech in:

- Hausa
- Igbo
- Yoruba
- Nigerian Pidgin
- Other African languages and regional dialects as suitable voice models become available.

### Voice Generation Requirements

The voice system should support:

- Language-specific pronunciation and intonation.
- Nigerian and regional accent variations.
- Character-specific voice assignment.
- Different voices for individual characters in the same scene.
- Dialogue generation from screenplay text.
- Consistent character voices across multiple scenes.
- Emotional expression and natural speech delivery.
- Voice selection based on language, accent and character requirements.

### Recommended Voice API Integrations

| Provider | Role |
|---|---|
| **ElevenLabs** | Multilingual text-to-speech, voice design and character voice generation; verify support and quality for each African language and accent. |
| **Azure AI Speech** | Text-to-speech and speech recognition where supported African-language voices are available. |
| **Google Cloud Text-to-Speech** | Alternative multilingual speech generation for supported languages and voices. |
| **Hugging Face** | Access to open-source speech models and experimentation with African-language voice models. |

**Important:** African-language support must be validated at the individual language and accent level. General multilingual support does not guarantee authentic Hausa, Igbo, Yoruba or Nigerian Pidgin speech.

---

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Styling | Tailwind CSS |
| Backend / BaaS | Supabase |
| Authentication | Supabase Auth |
| Database | Supabase PostgreSQL |
| File Storage | Supabase Storage |
| Serverless Backend | Supabase Edge Functions |
| AI Scriptwriting | Anthropic Claude API |
| Voice Generation | ElevenLabs, Azure AI Speech, Google Cloud TTS, or suitable African-language models |
| Image Generation | External AI image-generation APIs |
| Video Generation | External AI video-generation APIs |
| Audio | Music and sound-effects generation APIs |
| Version Control | Git and GitHub |

---

## AI Workflow

```mermaid
flowchart TD
    A[User Prompt / Image / Voice Note]
    B[Claude API: Story and Script Development]
    C[Character and Scene Breakdown]
    D[Character Voice Assignment]
    E[Voice Generation]
    F[Visual Asset Generation]
    G[AI Video Generation]
    H[Music and Sound Effects]
    I[Audio and Visual Synchronization]
    J[Final Video]
    K[Human Review and Editing]

    A --> B
    B --> C
    C --> D
    C --> F
    D --> E
    E --> I
    F --> G
    G --> I
    H --> I
    I --> J
    J --> K
```

---

## Getting Started

### Requirements

- Node.js
- npm
- Supabase project
- Required external AI API credentials

### Installation

```bash
git clone https://github.com/realjeffvictor/sabi-studio.git
cd sabi-studio

npm install
```

### Environment Variables

Create a `.env` file for local development:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

Store private API credentials, including Claude and voice/video provider keys, in Supabase Edge Function secrets. Never expose private API keys through frontend environment variables.

### Run Locally

```bash
npm run dev
```

---

## Project Status

**Active Development**

The platform foundation includes the frontend, Supabase integration, user authentication, project management direction and AI-powered creative workflow development.

Advanced voice, image, video and audio integrations are being developed and evaluated.

---

## Author

**Victor Isaac**

- [LinkedIn](https://www.linkedin.com/in/victoronjefuisaac)
- [Email](mailto:jeffvictorit@gmail.com)
- [Portfolio](https://realjeffvictor.github.io)
