# VeriVoice — Reliable AI Voice Agent & Observability Console

Built for the **GDG on Campus VCET · Dimensity Labs AI Voice Agent Challenge (PS-01)**.

## Architecture Overview

VeriVoice implements the 6-layer modular voice pipeline with deterministic verification and zero-hallucination guardrails:

1. **Caller Interface & Real-Time Audio (`/src/lib/audio.ts`, `/src/components/LiveVoiceStudio.tsx`)**: Captures 16kHz PCM microphone audio and plays back 24kHz PCM audio streams over WebSocket (`/ws/live-voice`) with instant client + server barge-in cancellation. Also includes a text-turn fallback inside the same session.
2. **Gemini Live & Model Routing (`/server/gemini.ts`, `/server/liveVoice.ts`)**:
   - **Live Streaming Voice**: `gemini-4-live` (`v1beta` Live API) with minimal thinking for low first-audio latency, live input/output transcription, and Hinglish/English fluency.
   - **Cost-Aware Text Routing**: Routes simple KB lookups to `gemini-3.1-flash-lite` and multi-step booking/recovery turns to `gemini-4-hydrogen` with `ThinkingLevel.LOW` and prompt caching.
3. **Model Context Protocol (MCP) Server (`/server/mcp.ts`)**: Exposes a real JSON-RPC 2.0 endpoint (`/api/mcp`) implementing `initialize`, `tools/list`, `resources/list`, `resources/read`, and `tools/call` for 11 deterministic tools (`search_knowledge_base`, `verify_caller_identity`, `check_availability`, `get_my_appointments`, `book_appointment`, `book_custom_appointment`, `reschedule_appointment`, `cancel_appointment`, `create_reminder`, `list_reminders`, `escalate_to_human`).
4. **Safety, Verification & Fault Recovery (`/server/db.ts`, `/server/mcp.ts`)**:
   - Persistent atomic workspace store (`/data/verivoice-db.json`).
   - Strict 403 cross-customer access protection requiring verified phone + 4-digit PIN before viewing/rescheduling/cancelling appointments.
   - Live Fault & Recovery Simulator (`API Timeout`, `Slot Race Condition`, `Human Desk Offline` callback fallback) with zero false booking confirmations.
5. **10-Scenario Automated Regression Suite (`/server/testsSuite.ts`)**: Verifies all 10 challenge scenarios (business hours, out-of-KB anti-hallucination, booking, slot conflict, verified reschedule, barge-in, Hinglish, handoff fallback, timeout recovery, and cross-customer PII protection).
6. **Self-Improving Voice Agent Loop (`/server/gemini.ts`, `/src/components/SelfImproveView.tsx`)**: Clusters escalated/failed call transcripts, proposes a KB or policy fix with an auto-generated regression test, validates it in an isolated sandbox, and gates production deployment behind explicit human operator approval with one-click version rollback.

## Local Setup

```bash
npm install
# Set GEMINI_API_KEY in environment / Secrets
npm run dev
```

Open `http://localhost:3000`

# BOLO AI – Reliable AI Voice Agent & Observability Platform

**An intelligent, real-time AI voice assistant powered by Google Gemini, designed to understand natural conversations and perform useful actions.**

Built for the **GDG on Campus VCET – Dimensity Labs AI Voice Agent Challenge (PS-01).**

## 🚀 Live Demo

[Open BOLO AI Application](https://ais-pre-57havotflazuclmjdesijs-750649351181.asia-northeast1.run.app)

## 📂 GitHub Repository

[BOLO-AI Source Code](https://github.com/Rutuja-digitalworld/BOLO-AI)

## 📌 Project Overview

BOLO AI is an AI-powered voice and text assistant that enables users to communicate naturally with an intelligent agent. It uses Google's Gemini models for conversational intelligence and real-time voice interaction.

Unlike a traditional chatbot, BOLO AI can also perform actions such as appointment booking, rescheduling, cancellation, reminder creation, and knowledge-base searches through integrated tools.

The platform focuses on real-time communication, reliable action execution, user verification, fault recovery, and observability.

## ✨ Key Features

- **Real-Time Voice Interaction:** Captures microphone audio and streams it through WebSockets.
- **Text-Based Conversation:** Supports text input as an alternative to voice.
- **Multilingual Communication:** Supports English and Hinglish conversations.
- **AI-Powered Responses:** Uses Google Gemini models for conversational intelligence.
- **Appointment Management:** Check availability, book, reschedule, and cancel appointments.
- **Reminder Management:** Create and retrieve reminders.
- **Knowledge Base Search:** Retrieve approved workspace information.
- **Identity Verification:** Protects customer appointment information.
- **Automated Testing:** Includes a 10-scenario regression testing suite.
- **Self-Improvement:** Analyzes failed calls and proposes improvements with human approval.
- **Observability Dashboard:** Tracks calls, latency, estimated costs, transcripts, and tool execution.

## 🏗️ System Architecture

The application follows a modular architecture:

1. **Frontend:** React and TypeScript provide the user interface and voice interaction.
2. **Backend:** Node.js and Express handle API requests, authentication, and application logic.
3. **Real-Time Communication:** WebSockets transport live audio between the browser and backend.
4. **AI Integration:** Google Gemini handles conversational intelligence and voice responses.
5. **MCP Integration:** Model Context Protocol connects the AI with application tools.
6. **Data Persistence:** JSON-based workspace storage maintains application data.

## 🧠 Technology Stack

| Technology        | Purpose                       |
| ----------------- | ----------------------------- |
| React             | Frontend interface            |
| TypeScript        | Application development       |
| Vite              | Development and build tooling |
| Tailwind CSS      | UI styling                    |
| Node.js           | Backend runtime               |
| Express.js        | API server                    |
| WebSocket         | Real-time communication       |
| Google Gemini API | AI intelligence               |
| @google/genai     | Gemini SDK                    |
| MCP               | Tool integration              |
| JSON              | Data persistence              |

## 🔧 AI Tools & Capabilities

BOLO AI integrates 11 application tools:

1. `search_knowledge_base`
2. `verify_caller_identity`
3. `check_availability`
4. `get_my_appointments`
5. `book_appointment`
6. `book_custom_appointment`
7. `reschedule_appointment`
8. `cancel_appointment`
9. `create_reminder`
10. `list_reminders`
11. `escalate_to_human`

These tools allow the assistant to interact with application functionality rather than only generating conversational responses.

## 🛡️ Security & Reliability

- Authenticated user sessions.
- Customer data access protection.
- Identity verification for sensitive appointment operations.
- Confirmation requirements for appointment changes.
- Fault and recovery simulation.
- Protection against false booking confirmations.
- Human approval for production configuration improvements.

## 🧪 Automated Testing

The project includes a 10-scenario automated regression suite covering:

- Business hours.
- Out-of-knowledge-base questions.
- Appointment booking.
- Slot conflicts.
- Verified rescheduling.
- Voice interruption (barge-in).
- Hinglish conversations.
- Human handoff fallback.
- API timeout recovery.
- Cross-customer privacy protection.

## 🔄 Self-Improvement Module

The self-improvement workflow analyzes failed or escalated calls, identifies recurring issues, and proposes knowledge-base or policy improvements.

Proposed changes are validated in an isolated test environment and require human approval before production application.

## 📁 Project Structure

```text
BOLO-AI/
├── data/
│   └── verivoice-db.json
├── public/
│   └── assets/
├── server/
│   ├── actions.ts
│   ├── db.ts
│   ├── gemini.ts
│   ├── liveVoice.ts
│   ├── mcp.ts
│   └── testsSuite.ts
├── shared/
│   └── types.ts
├── src/
│   ├── components/
│   ├── lib/
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── server.ts
├── package.json
├── vite.config.ts
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Node.js and npm
- Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Rutuja-digitalworld/BOLO-AI.git
cd BOLO-AI
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Replace the placeholder with your own Gemini API key.

**Never commit `.env` files, API keys, or other secrets to GitHub.**

### 4. Start the Application

```bash
npm run dev
```

### 5. Open in Browser

```text
https://ais-pre-57havotflazuclmjdesijs-750649351181.asia-northeast1.run.app/
```

## 📦 Available Scripts

| Command           | Description                  |
| ----------------- | ---------------------------- |
| `npm install`     | Install dependencies         |
| `npm run dev`     | Start the application server |
| `npm run build`   | Build frontend assets        |
| `npm run preview` | Preview the Vite build       |
| `npm run lint`    | Run TypeScript checks        |

## 🎯 Project Objective

The goal of BOLO AI is to move beyond traditional chatbot interactions by combining real-time voice communication, AI-powered reasoning, practical tool execution, security, and continuous reliability testing into one platform.

## 👥 Project Information

**Project Name:** BOLO AI
**Challenge:** Dimensity Labs AI Voice Agent Challenge (PS-01)
**Community:** GDG on Campus VCET

## 🔗 Important Links

- **GitHub:** [https://github.com/Rutuja-digitalworld/BOLO-AI](https://github.com/Rutuja-digitalworld/BOLO-AI)
- **Live Application:** [https://ais-pre-57havotflazuclmjdesijs-750649351181.asia-northeast1.run.app](https://ais-pre-57havotflazuclmjdesijs-750649351181.asia-northeast1.run.app)
- **Demo Video:** Add your public demo video link here.

