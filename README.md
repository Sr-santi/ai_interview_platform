# AI Interviewer Platform

Voice-driven AI-mediated job interview application. Candidates select a role, speak into their microphone, and the AI interviewer asks dynamic, role-grounded questions that adapt to their answers.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Database | PostgreSQL (local Docker or Supabase) |
| ORM | Prisma |
| LLM | OpenRouter (OpenAI-compatible API) |
| STT | Deepgram nova-3, recorded with MediaRecorder and sent through a Server Action |
| TTS | Supertonic (ONNX, in the browser via WebGPU) + SpeechSynthesis fallback |
| Styling | Tailwind CSS v4 |

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+
- A PostgreSQL database
- API keys: [OpenRouter](https://openrouter.ai/keys) (LLM) and [Deepgram](https://console.deepgram.com/) (speech to text)

### Setup

```bash
# 1. Install dependencies (also generates the Prisma client)
npm install

# 2. Set up environment variables
cp .env.example .env
# Edit .env: DATABASE_URL, OPENROUTER_API_KEY, DEEPGRAM_API_KEY

# 3. Push the database schema
npx prisma db push

# 4. Seed sample jobs
npm run db:seed

# 5. Start the dev server
npm run dev
```

No database yet? Run one locally and use its URL:

```bash
docker run -d --name interview-db -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:16
# DATABASE_URL="postgresql://postgres:postgres@localhost:5432/postgres"
```

Open [http://localhost:3000](http://localhost:3000) in a browser with WebGPU (recent Chrome, Edge or Safari) for the in-browser voice; others fall back to SpeechSynthesis. Allow microphone access when asked.

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run db:seed` | Seed database with sample jobs |
| `npm run db:studio` | Open Prisma Studio (DB GUI) |

## Architecture

```
User speaks → MediaRecorder → Server Action → Deepgram (STT) → transcript text
  → Next.js Server Action (proxy) → OpenRouter LLM
  → structured JSON response → Server Action returns to client
  → TTS (Supertonic-3 / SpeechSynthesis) → audio playback
```

- **Server Actions** proxy all LLM and STT calls — `OPENROUTER_API_KEY` and `DEEPGRAM_API_KEY` never reach the browser
- **6 questions** per interview (4 core + 2 follow-ups)
- **Structured output** — LLM returns JSON with `thought_process`, `skills_detected`, `spoken_response`
- **Session persistence** — full transcript and evaluation saved to DB

## Database

Powered by Prisma ORM. Schema includes:

- **Job** — Role definitions with title, description, and LLM system prompt
- **Session** — Interview transcripts (JSON array of Q/A turns) and evaluations

```bash
# Inspect the database
npx prisma studio
```

## Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `OPENROUTER_API_KEY` | OpenRouter API key for LLM inference |
| `DEEPGRAM_API_KEY` | Deepgram API key for speech to text |

All three are required; the app stops at startup and names any that are missing.

## Deployment

Built for Vercel: set the three environment variables in the dashboard and point `DATABASE_URL` at a hosted PostgreSQL (for example the Supabase session pooler shown in `.env.example`).
