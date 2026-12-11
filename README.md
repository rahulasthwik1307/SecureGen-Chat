# SecureGen Chat — Dual AI Arena 🥊🔐
### Intelligent Multi-Model Conversational Platform with Serverless Edge Security & Biometric Liveness Verification

[![React](https://img.shields.io/badge/React-18.3.1-blue.svg?logo=react&style=flat-square)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.4.5-646CFF.svg?logo=vite&style=flat-square)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4.1-38B2AC.svg?logo=tailwind-css&style=flat-square)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-pgvector_%26_Auth-3ECF8E.svg?logo=supabase&style=flat-square)](https://supabase.com/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-AI_Edge_Gateway-F38020.svg?logo=cloudflare&style=flat-square)](https://workers.cloudflare.com/)
[![KaTeX](https://img.shields.io/badge/KaTeX-LaTeX_Math_Rendering-00D4B2.svg?logo=latex&style=flat-square)](https://katex.org/)
[![License](https://img.shields.io/badge/License-MIT-black.svg?style=flat-square)](LICENSE)

---

## 🌟 Overview

**SecureGen Chat (Dual AI Arena)** is a high-security, comparative artificial intelligence workspace designed for students, researchers, engineers, and curious thinkers. Instead of relying on a single AI's perspective, SecureGen Chat simultaneously queries and streams side-by-side responses from two complementary, state-of-the-art models:

1. **⚡ Qwen 3.8 27B**: Ultra-fast conversational model (~350+ t/s) delivering high-velocity drafting, code snippets, and structured tables.
2. **🧠 OpenAI GPT-OSS 120B**: Deep step-by-step reasoning model featuring an interactive, collapsible **Reasoning Lab** that reveals real-time Chain-of-Thought thinking processes.

SecureGen Chat enforces an uncompromising **Defense-in-Depth** security architecture: client-side 3D facial landmark tracking, dual-direction head-turn liveness verification, server-side biometric challenge-response validation using Supabase `pgvector`, and cryptographic `X-Biometric-Grant` tokens required for all model inference.

---

## 🚀 Key Features

### 🥊 1. Real-Time Dual Model Arena
* **Simultaneous SSE Streaming**: Real-time Server-Sent Events (SSE) stream responses simultaneously into parallel contender cards.
* **Collapsible Reasoning Lab**: Real-time extraction of `<think>` reasoning blocks into an expandable, inspectable drawer showing step-by-step logic.
* **KaTeX LaTeX Math Rendering**: Mathematical, quantum physics, and engineering formulas render natively in high-fidelity mathematical typography (display and inline math) via `remark-math` and `rehype-katex`.
* **Neo-Brutalist Syntax Highlighting**: Custom dark-mode code blocks with language indicators and Anime.js tactile copy feedback.
* **Duel Adjudication & Scoreboard**: Declare round winners with one click; dynamic header scoreboard tracks Qwen vs. GPT-OSS victory tallies with celebratory particle bursts.

---

### 🛡️ 2. Biometric Liveness & Multi-Layer Security
* **Interactive Dual-Direction Liveness**: Prevents photo and video replay attacks via real-time 3D landmark tracking that verifies a complete head-turn sequence (**Center ➔ Turn Left ➔ Turn Right ➔ Return to Center**).
* **Best-of-3 Confidence Capture**: Samples video frames during calibration and selects the highest-confidence 128-dimensional facial embedding.
* **Server-Validated Biometric Grants**: Face descriptors are validated on the server using cryptographic challenges and cosine distance matching via Supabase `pgvector` (`verify_biometric_challenge`).
* **Hardware Camera Watchdog**: Hardware camera tracks and recording indicators are unconditionally shut down on all routes outside Face Registration and Login.
* **Multi-Method Authentication**: Supports Email/Password + OTP Verification and Google OAuth with seamless handle collision resolution (`@username`).
* **Zero Secret Leakage**: Third-party LLM API keys are never bundled into the client application; queries are securely signed and routed through an Edge AI Gateway (Cloudflare Worker or local Vite proxy).
* **Explicit Sign Out Revocation**: Logging out instantly revokes active biometric grants on the database (`revoke_biometric_grants`), signs out GoTrue sessions, and clears local tokens.

---

### 🎙️ 3. Continuous Live Voice Dictation
* **Interim Speech Streaming**: Speak naturally into your microphone; speech streams live into the prompt textarea as partial transcriptions.
* **Intelligent Silence Recovery**: Automatically recovers from browser speech engine pauses, continuing dictation until you explicitly click Stop.
* **Triple-Buffer Deduplication**: Separates base prompt text, finalized speech sentences, and transient interim chunks to completely eliminate repeated words.
* **Graceful Permissions Handling**: Non-blocking alerts for microphone denial, hardware disconnection, or noisy audio environments.

---

### 💾 4. Cloud Persistence & Fast Caching
* **Hybrid Cloud + Local Storage**: Dual-persistence architecture synchronizing conversations with Supabase PostgreSQL (`chat_sessions`, `chat_messages`) while preserving an offline fallback via IndexedDB (`Dexie.js`).
* **Sub-Millisecond SWR In-Memory Caching**: Opens chat history instantly with zero layout shifts and zero repeated loading spinners.
* **Tab & Reload Restoration**: Cloud conversations automatically resume across page reloads, browser restarts, and user sign-ins.
* **Safe Incremental Updates**: Appends messages incrementally without destructive bulk deletions, eliminating race conditions.

---

### 🔗 5. Immutable Sharing & Vector Document Export
* **Read-Only Public Snapshots**: Generate immutable, 24-character unguessable shareable links (`/share/:shareId`) that allow anyone to view a duel duel transcript without needing to log in.
* **Privacy-First Sharing**: Strips email addresses, user IDs, biometric data, API keys, and internal prompts from all shared records; injects `noindex, nofollow` headers to block search engine indexing.
* **Owner-Controlled Revocation**: Revoke access to any shared conversation at any time with one click.
* **Configurable Expiration**: Choose between Never, 7 Days, or 30 Days auto-expiration for shared links.
* **Professional Multi-Page PDF Export**: Generates vector-rendered PDF transcripts via `jspdf`, formatted with dual responses, prompts, and scoreboards.
* **Clean Markdown Export**: Download clean GitHub-Flavored Markdown transcripts (`.md`) with code blocks and tables.

---

### 🎨 6. Neo-Brutalist Design & Stability
* **Raw Swiss Neo-Brutalist Aesthetic**: High-contrast black outlines (`3px solid #000000`), hard offset drop-shadows (`shadow-neo`), and playful color accents (Pop Yellow `#FFDE59`, Pop Pink `#FF5470`, Pop Blue `#3366FF`, Pop Mint `#00F5D4`).
* **Custom Message Memoization**: Historical messages are strictly memoized via `areChatMessagePropsEqual`, ensuring that streaming chunks or typing in the textarea never causes re-rendering lag in past duel rounds.
* **Neo-Brutalist Global Error Boundary**: Intercepts unhandled JavaScript runtime exceptions with diagnostic details, offering "Reload Arena" and "Reset to Fresh Duel" actions to prevent white-screen crashes.

---

## 🧩 Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend Framework** | React 18, Vite 6, React Router v7 |
| **Styling & Design** | Tailwind CSS, Neo-Brutalist Design Tokens, FontAwesome 6, React Icons (fa6) |
| **Animation & Micro-Interactions** | Anime.js v4, GSAP, CSS Keyframes |
| **Biometrics & Computer Vision** | `face-api.js`, TensorFlow.js (`@tensorflow/tfjs`), `tfjs-image-recognition-base` |
| **Typography & Markdown** | `react-markdown`, `remark-gfm`, `remark-math`, `rehype-highlight`, `rehype-katex`, `katex`, `highlight.js` |
| **Cloud Database & Auth** | Supabase (PostgreSQL, `pgvector`, Row Level Security, GoTrue Auth) |
| **Local Storage Fallback** | IndexedDB via `Dexie.js` |
| **Edge Gateway** | Cloudflare Workers (Edge AI Gateway) / Vite Dev Server Proxy |
| **Audio & Speech** | Web Speech API (`webkitSpeechRecognition`), Web SpeechSynthesis |
| **Document Generation** | `jspdf`, `html2canvas` |

---

## 📁 Project Structure

```
chatbot/
├── cloudflare-worker/              # Production Serverless AI Gateway
│   ├── src/index.js               # Edge worker enforcing JWT & X-Biometric-Grant
│   └── wrangler.toml              # Cloudflare Worker deployment configuration
├── public/
│   ├── models/                    # face-api.js neural network weight files
│   │   ├── ssd_mobilenetv1_...    # Face detection network weights
│   │   ├── face_landmark_68_...   # 68-point 3D landmark model
│   │   └── face_recognition_...   # 128-dimensional embedding model
│   └── arena-icon.svg             # Application favicon and brand mark
├── src/
│   ├── assets/                    # Icons and vector graphics
│   ├── components/
│   │   ├── ChatHistory.jsx        # Persistent history sidebar with SWR caching
│   │   ├── ChatMessage.jsx        # Dual contender cards, KaTeX math, code blocks
│   │   ├── CompleteProfile.jsx    # OAuth handle assignment screen
│   │   ├── DualArenaLogo.jsx      # Neo-Brutalist animated brand SVG
│   │   ├── ErrorBoundary.jsx      # Global runtime exception interceptor
│   │   ├── FaceCapture.jsx        # Webcam kiosk with dual-direction liveness
│   │   ├── LoadingSpinner.jsx     # Tactile loading state indicators
│   │   ├── Login.jsx              # Credentials & biometric sign-in screen
│   │   ├── Logout.jsx             # Secure sign-out with biometric grant revocation
│   │   ├── Register.jsx           # Account creation with face enrollment
│   │   ├── ShareDialog.jsx        # Shareable link generator modal
│   │   ├── SharedConversationView.jsx # Public read-only duel viewer
│   │   ├── VoiceButton.jsx        # Continuous interim speech dictation button
│   │   └── Welcome.jsx            # Interactive landing and demo battle screen
│   ├── contexts/
│   │   └── AuthContext.jsx        # Supabase GoTrue + Biometric grant session provider
│   ├── db/
│   │   └── db.js                  # Cloud-synchronized Dexie.js + Supabase persistence
│   ├── hooks/
│   │   └── useUserChat.js         # Reactive chat state management hook
│   ├── styles/                    # Component-specific Neo-Brutalist stylesheets
│   ├── utils/
│   │   ├── api.js                 # Authenticated SSE streaming client
│   │   ├── blinkTracker.js        # Eye aspect ratio (EAR) blink analyzer
│   │   ├── exportChat.js          # Vector PDF and Markdown transcript exporters
│   │   ├── face.js                # face-api.js loader and camera hardware registry
│   │   ├── livenessTracker.js     # State machine for head-turn liveness
│   │   ├── shareChat.js           # Cryptographic token generator and share API
│   │   └── supabase.js            # Supabase client and biometric RPC wrappers
│   ├── App.jsx                    # Core Dual AI Arena application orchestrator
│   ├── main.jsx                   # React root mount with ErrorBoundary and KaTeX
│   └── routes.jsx                 # Route code-splitting with Global Camera Watchdog
├── supabase/
│   └── migrations/                # Database migrations (pgvector, biometric RPCs, RLS)
│       ├── 20261101_init_arena_schema.sql
│       ├── 20261102_fix_biometric_challenge_ambiguity.sql
│       ├── 20261103_add_has_biometric_enrolled.sql
│       ├── 20261104_add_verify_active_biometric_grant.sql
│       ├── 20261105_fix_chat_rls_biometric_grant.sql
│       └── 20261106_create_shared_conversations.sql
├── .env.example                   # Environment configuration template
├── package.json                   # Dependencies and build scripts
└── vite.config.js                 # Vite configuration with local proxy
```

---

## 🛠️ Getting Started Locally

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **npm**: v9.0.0 or higher
* **Webcam & Microphone**: Required for facial verification and voice input
* **Modern Web Browser**: Chrome, Edge, Brave, or Firefox with WebGL enabled

---

### Step 1: Clone and Install Dependencies

```bash
# Clone the repository
git clone https://github.com/rahulasthwik1307/SecureGen-Chat.git
cd SecureGen-Chat

# Install dependencies
npm install
```

---

### Step 2: Configure Environment Variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Configure your environment keys:

```env
# 1. Supabase Client Configuration
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_or_publishable_key

# 2. AI Gateway URL (defaults to /api/duel in local dev)
VITE_GATEWAY_URL=/api/duel

# 3. Server-Side Secret Key (Used strictly by Vite proxy and Cloudflare Worker)
# NEVER prefix with VITE_ to prevent leaking into client bundles!
GROQ_API_KEY=gsk_your_groq_api_key_here
```

---

### Step 3: Run Database Migrations (Supabase)

If using Supabase, execute the SQL files in `supabase/migrations/` in chronological order within your Supabase SQL Editor:

1. `20261101_init_arena_schema.sql` (Creates `profiles`, `biometric_credentials`, `chat_sessions`, `chat_messages`, and `pgvector` extension)
2. `20261102_fix_biometric_challenge_ambiguity.sql` (Refines challenge verification RPC)
3. `20261103_add_has_biometric_enrolled.sql` (Fast biometric enrollment check)
4. `20261104_add_verify_active_biometric_grant.sql` (Cryptographic grant validator)
5. `20261105_fix_chat_rls_biometric_grant.sql` (RLS policies enforcing active biometric grant)
6. `20261106_create_shared_conversations.sql` (Shared read-only snapshots and public RPC)

> **Note**: If Supabase is not configured, SecureGen Chat automatically switches to **offline local mode** using IndexedDB (`Dexie.js`) and local face verification fallback.

---

### Step 4: Start the Development Server

```bash
npm run dev
```

Open your browser at:
```
http://localhost:3000
```

---

### Step 5: Production Build & Type Checking

To verify the production bundle:

```bash
npm run build
```

The output will be compiled into the `dist/` directory with code splitting, optimized KaTeX fonts, and tree-shaken styles.

---

## 🔒 Security Architecture

```
User Webcam ➔ 3D Landmark Tracking ➔ Dual Head-Turn Liveness (Center ➔ Left ➔ Right ➔ Center)
       │
       ▼
Extract Best-of-3 128-D Vector ➔ Supabase pgvector RPC (Challenge-Response)
       │
       ▼
Valid Match (Cosine Dist < 0.45) ➔ Issue Ephemeral Grant Token (X-Biometric-Grant)
       │
       ▼
Prompt Submission ➔ Cloudflare AI Gateway ➔ Validate Token & JWT ➔ Groq LLM Inference (SSE)
```

1. **Zero Biometric Images in Cloud**: Actual facial images never leave your computer's RAM. Only the mathematical 128-dimensional floating-point embeddings are extracted and stored securely under user-isolated PostgreSQL Row Level Security (RLS).
2. **Ephemeral Grant Verification**: The client must prove an active, server-validated biometric session before the Edge Gateway forwards requests to LLM inference engines.
3. **Hardware Privacy**: The `GlobalCameraScreenWatchdog` hook tracks browser location and immediately calls `.stop()` on all video tracks whenever you navigate outside enrollment or login screens.
4. **Search Engine Shielding**: All public shareable snapshot pages include dynamic `<meta name="robots" content="noindex, nofollow" />` tags to prevent web crawlers from indexing private conversations.

---

## 📸 Screenshots

| View | Description |
|---|---|
| **Welcome / Landing** | Interactive battle hero with starter prompts, feature pills, and Neo-Brutalist aesthetics. |
| **Dual Head-Turn Liveness** | Interactive viewfinder guiding users through center, left, and right calibration. |
| **Dual Model Arena** | Qwen 3.8 and GPT-OSS 120B streaming side-by-side with word counts and winner voting. |
| **Reasoning Lab** | Collapsible drawer exposing real-time chain-of-thought logic before the final answer. |
| **KaTeX Math Rendering** | Native rendering of complex mathematical and scientific equations. |
| **Share Dialog & Snapshots** | Clean dialog generating immutable, read-only snapshot links with expiration controls. |

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
