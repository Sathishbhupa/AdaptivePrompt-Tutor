# AdaptivePrompt AI Tutor

An adaptive AI tutoring web application built as an MCA project. It provides personalized Tutor mode, a separate conversational Chat mode, practice evaluation, progress tracking, and an AI provider abstraction for Gemini and Groq.

## Screenshots

### Landing page
![Landing page](docs/screenshots/01-homepage.webp)

### Learning dashboard
![Dashboard](docs/screenshots/02-dashboard.webp)

### Adaptive tutor explanation
![Tutor explanation](docs/screenshots/03-tutor-explanation.webp)

### Practice and AI evaluation
![Practice evaluation](docs/screenshots/04-practice-evaluation.webp)

### Casual chat
![Chat mode](docs/screenshots/05-chat-mode.webp)

### Dashboard activity overview
![Dashboard activity](docs/screenshots/06-dashboard-activity.webp)

## Features

- **Adaptive Tutor:** structured explanations, adaptive learning context and selected prompt strategies.
- **Practice & evaluation:** practice prompts with AI feedback and scoring.
- **Chat mode:** separate chat sessions and history.
- **Progress & gamification:** XP, streaks, activity and practice tracking.
- **Factuality layer:** backend-supported factuality checking.
- **Authentication:** Supabase authentication and backend JWT verification.
- **Provider abstraction:** Gemini and Groq configurable from backend environment settings.

## Architecture

```mermaid
flowchart TD
    A[Student] --> B[Next.js Frontend]
    B --> C[Supabase Auth]
    B --> D[FastAPI Backend]
    D --> E[Prompt Strategy / Tutor Logic]
    E --> F[Gemini or Groq]
    D --> G[Fact-check / Evaluation]
    D --> H[Supabase PostgreSQL]
    H --> I[Sessions, Progress, Practice, XP]
```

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
docs/screenshots/       Project UI screenshots
README.md               Project overview and setup
RUNBOOK.md              Run and verification guide
SUPABASE_SETUP.md       Supabase setup instructions
```

## Getting started

### Requirements
- Python 3.10+ (use a version compatible with packages in `backend/requirements.txt`)
- Node.js and npm
- Supabase project
- Gemini and/or Groq API key

### Configure environment variables
Copy `backend/.env.example` to `backend/.env` and `frontend/.env.local.example` to `frontend/.env.local`, then populate required values. Never commit secrets.

Backend (`backend/.env`): `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (backend only), `GEMINI_API_KEY` and/or `GROQ_API_KEY`, `CORS_ORIGINS`.

Frontend (`frontend/.env.local`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_API_URL` (local: `http://localhost:8000`).

### Set up Supabase
Follow [`SUPABASE_SETUP.md`](SUPABASE_SETUP.md) and apply the SQL migration files in `supabase/migrations/`.

### Start the backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Start the frontend
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:3000.

## Verification
Refer to [`RUNBOOK.md`](RUNBOOK.md) for authentication, Tutor, Chat, factuality, provider fallback and security checks. The release verification script is available at `scripts/verify_release.py`.

## Security
- Never commit `.env`, API keys, tokens, service-role keys or private user data.
- Keep provider keys and Supabase service-role credentials backend-only.
- Derive authenticated user identity from verified JWTs; do not trust frontend-supplied user IDs.

## Prompt strategies
The Tutor uses prompt approaches such as persona-based scaffolding, Socratic/few-shot prompting and stepwise explanations with self-checking.

## Roadmap / recommended improvements
- Add a short demo video or GIF showing the core learning flow.
- Add a deployment/live-demo link when available.
- Add automated CI checks (lint, type-check, backend tests and release verification).
- Add an issue template and pull-request template.
- Add a license after choosing the intended reuse terms.
- Add alt text and keep screenshot assets reasonably compressed.

## Contributing
Issues and pull requests for bugs, improvements and documentation are welcome.

## License
No license has been specified yet. All rights are reserved unless a license is added.
