# AdaptivePrompt AI Tutor

An adaptive AI tutoring web application built as an MCA project. It provides a personalized Tutor mode, a separate conversational Chat mode, practice evaluation, progress tracking, and an AI provider abstraction for Gemini and Groq.

## Features

- **Adaptive Tutor:** structured explanations, adaptive learning context and selected prompt strategies.
- **Practice & evaluation:** practice prompts with AI feedback.
- **Chat mode:** separate chat sessions and history.
- **Progress & gamification:** XP, streaks, activity and practice tracking.
- **Factuality layer:** backend-supported factuality checking.
- **Authentication:** Supabase authentication and backend JWT verification.
- **Provider abstraction:** Gemini and Groq configurable from backend environment settings.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Next.js App Router, TypeScript, Tailwind CSS |
| Backend | FastAPI, Python |
| Database & authentication | Supabase, PostgreSQL |
| AI | Gemini, Groq |

## Repository layout

```text
frontend/              Next.js application
backend/               FastAPI service
supabase/migrations/    SQL migrations
scripts/               Release verification scripts
README.md              Project overview and setup
RUNBOOK.md              Run and verification guide
SUPABASE_SETUP.md       Supabase setup instructions
```

## Getting started

### 1. Requirements

- Python 3.10+ (use a version compatible with the packages in `backend/requirements.txt`)
- Node.js and npm
- A Supabase project
- Gemini and/or Groq API key

### 2. Configure environment variables

Copy `backend/.env.example` to `backend/.env` and `frontend/.env.local.example` to `frontend/.env.local`, then populate the required values. Never commit secrets.

Backend (`backend/.env`):

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (backend only)
- `SUPABASE_JWT_SECRET` (only for legacy JWT signing, if needed)
- `GEMINI_API_KEY` and/or `GROQ_API_KEY`
- `CORS_ORIGINS`

Frontend (`frontend/.env.local`):

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `NEXT_PUBLIC_API_URL` (for local development, `http://localhost:8000`)

### 3. Set up Supabase

Follow [`SUPABASE_SETUP.md`](SUPABASE_SETUP.md) and apply the SQL migration files in `supabase/migrations/` to your Supabase project. Configure authentication as documented there.

### 4. Start the backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 5. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.

## Verification

Refer to [`RUNBOOK.md`](RUNBOOK.md) for authentication, Tutor, Chat, factuality, provider fallback and security checks. The release verification script is available at `scripts/verify_release.py`.

## Security

- Do not commit `.env`, `.env.local`, API keys, tokens, Supabase service-role keys or private user data.
- Keep provider keys and Supabase service-role credentials backend-only.
- The backend derives the authenticated user identity from the verified JWT; do not trust a user ID supplied by the frontend.

## Prompt-engineering strategies

The Tutor selects among prompt approaches including persona-based zero-shot scaffolding, few-shot Socratic prompting, and stepwise explanations with an internal self-check.

## Contributing

Issues and pull requests for bugs, improvements and documentation are welcome.

## License

No license has been specified yet. All rights are reserved unless a license is added.
