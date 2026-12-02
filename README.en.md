<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <b>🇺🇸 English</b> | <a href="./README.ja.md">🇯🇵 日本語</a>
</p>

# Chronicle AI TRPG — Web-Based AI Game Master Engine

> **A multi-session web TRPG engine synchronizing player decisions with an AI Game Master's storytelling, turn-based combat, inventory, bestiary, and dynamic illustrations in real time via a database-to-prompt feedback loop.**

[![Live Service](https://img.shields.io/badge/Live_Demo-Render-46E3B7?logo=render&logoColor=111)](https://trpg-3yyp.onrender.com/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=111)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/DB-Firebase_Firestore-FFCA28?logo=firebase&logoColor=111)
![Google OAuth](https://img.shields.io/badge/Auth-Google_OAuth_2.0-4285F4?logo=google&logoColor=white)
![AI](https://img.shields.io/badge/AI-OpenAI_%2F_Gemini_%2F_AI_Horde-412991?logo=openai&logoColor=white)

**Live App:** https://trpg-3yyp.onrender.com/

---

## 1. Architecture & Session Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor Player as Player (Client)
    participant Server as Express 5 Server
    participant DB as Cloud Firestore (db.js)
    participant AI as AI GM & Illustration Engine

    Player->>Server: 1. Create New Scenario (create.html)
    Server->>DB: Persist Scenario & Issue Scenario ID
    DB-->>Server: Created

    Player->>Server: 2. Enter Scenario & Send Action (game.html / combat.html)
    Server->>DB: Fetch Recent Logs · Stats · Inventory · Bestiary
    DB-->>Server: Context Payload
    Server->>AI: Inject Recent History + Current State
    AI-->>Server: Narration + Structured Tags (Gold/Item/Combat/Image)
    Server->>DB: Persist Parsed State & Dialogue Logs

    Player->>Server: 3. Delete Scenario
    Server->>DB: Delete Scenario Doc & Cloud Illustrations
```

- **Detailed Docs (Korean):** [Frontend (`Readme/frontend.md`)](Readme/frontend.md) · [Backend (`Readme/backend.md`)](Readme/backend.md) · [Data Flow (`Readme/flow.md`)](Readme/flow.md)

---

## 2. Getting Started

```bash
git clone https://github.com/chanchan9741-hash/trpg.git
cd trpg
npm install
```

Create a `.env` file in the project root:
```env
PORT=3000
SESSION_SECRET=your_custom_session_secret_key

SCH_AIHUB_API_KEY=your_sch_aihub_api_key
OPENAI_API_KEY=your_openai_api_key
AI_HORDE_API_KEY=optional_ai_horde_api_key

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# Either provide serviceAccountKey.json or these Firebase Admin env vars:
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_client_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

```bash
npm run dev   # development with --watch
npm start     # production
```

---

## 3. Tech Stack & Design Trade-offs

| Layer | Chosen Stack | Alternative Considered | Rationale |
| :--- | :--- | :--- | :--- |
| **Frontend** | Vanilla HTML5 / CSS3 / ES6+ JS | React / Vue | Fixed 3-panel dark-fantasy layout with minimal overhead and direct Fetch DOM updates |
| **Backend** | Node.js / Express 5 | Spring Boot | Non-blocking I/O for LLM/image APIs and clean SDK integration (`openai`, `@google/genai`, `sharp`) |
| **Database** | Firebase Cloud Firestore (`db.js`) | Relational DB | Schema-flexible storage for evolving AI GM contexts, inventories, and bestiaries; stateless Render friendly |
| **Auth** | Passport Google OAuth 2.0 + Session | Stateless JWT | Server-controlled session integrity with `trust proxy` support on Render |

---

## 4. Problem Solving Highlights (STAR)

### Case 1. Blocking `400 Payload Too Large` & Token Spikes Caused by Accumulated Base64 Artwork
- **S (Situation):** Large `Base64` illustration strings generated mid-session accumulated inside conversation history buffers and were re-sent to the LLM API, exceeding token/payload limits (`400 Bad Request`).
- **T (Task):** Keep rendering generated artwork in the UI/gallery while preventing raw image payloads from entering LLM chat history.
- **A (Action):** Added an interceptor filter in [server.js](server.js) before building LLM prompts to skip `startsWith('data:image')` and `startsWith('http')` strings, while offloading image persistence/cleanup (`saveCloudImage`, `getCloudImage`, `deleteCloudScenarioImages`) to [db.js](db.js) with `Sharp` optimization.
- **R (Result):** Eliminated token explosions and `400 Bad Request` crashes during long multi-turn sessions with frequent AI illustration generation.

### Case 2. Preventing Mutable State (`Map`) Loss & Stabilizing Stateless Render Deployment
- **S (Situation):** Dynamic JS `Map` structures (inventory stacks, `bestiary`) risked serialization loss on DB writes, browser refreshes (`F5`) re-triggered opening narration, and stateless Render hosting required flexible Firebase credential loading.
- **T (Task):** Guarantee state integrity across refreshes and cloud deployments.
- **A (Action):** Applied `Object.fromEntries(...)` JSON object packing prior to persistence, gated opening narration by checking existing message counts, and updated [db.js](db.js) to initialize Firebase Admin across 4 credential paths (`serviceAccountKey.json`, `/etc/secrets/...`, `FIREBASE_SERVICE_ACCOUNT`, and split env vars).
- **R (Result):** Preserved inventory, bestiary, and dialogue logs seamlessly across refreshes and deployed reliably to Render (`https://trpg-3yyp.onrender.com/`).

---

## 5. Repository Structure

```text
trpg/
├── README.md / README.en.md / README.ja.md
├── server.js / db.js / package.json
├── index.html / create.html / edit.html / game.html / chat.html / combat.html / gallery.html
├── public/ (css/, js/, image/)
├── Readme/ (frontend.md, backend.md, flow.md)
└── kudos_*.ipynb
```
