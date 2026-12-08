# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CLBH Quick Checkup — a legal risk assessment tool for business owners. Since Oct 2026 it is taken after an audit is booked and doubles as audit intake. Users answer 4 unscored "About your business" questions, 12 scored questions across 6 legal risk areas, and a documents-on-hand checklist, then get a Green/Yellow/Red risk score and submit contact info to receive results via email.

## Commands

### Local Development (Docker)
```bash
docker compose up --build          # Start all services (mongo, backend, frontend)
```
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000/api
- Admin: http://localhost:3000/admin

### Local Development (Without Docker)
```bash
# Backend
cd backend
pip install -r requirements.txt
uvicorn server:app --reload --port 8000

# Frontend
cd frontend
yarn install
yarn start
```

### Frontend
```bash
cd frontend
yarn start      # Dev server (port 3000)
yarn build      # Production build (craco)
yarn test       # Run tests
```

### Linting/Formatting (Backend)
```bash
black backend/
isort backend/
flake8 backend/
mypy backend/
```

## CLBH Pillars (6 Assessment Areas)

Each pillar has 2 scored questions (12 total). The `area` ID is used in code; the `area_name` is user-facing. Older assessments in MongoDB used q1–q24 (4 per pillar); `get_area_for_question()` still maps those.

| ID | Area Name | Questions |
|----|-----------|-----------|
| `contracts` | Customer Contracts & Project Risks | c1, c2 |
| `ownership` | Ownership & Governance | o1, o2 |
| `subcontractor` | Vendors | v1, v2 |
| `employment` | Employment & Safety Compliance | e1, e2 |
| `insurance` | Insurance and Risk Management | i1, i2 |
| `systems` | Systems, Records & Digital Risk | r1, r2 |

Defined in `AREAS` and `AREA_NAMES` dicts in `backend/server.py`. Each question maps to one pillar via its `area` field.

### About your business (unscored audit intake)
`PROFILE_QUESTIONS` (industry, revenue, team, ownership), `PROFILE_DOCUMENTS` (documents on hand) and an optional open question, served with `/api/questions/{module}` under `profile`. The wizard sends them as `profile` on `/api/assessments/submit`; they are stored as `business_profile` on the assessment and copied to the lead. On lead capture they go to Kit as custom fields (`industry`, `revenue_range`, `team_type`, `ownership_type`, `documents_on_hand`, `documents_missing`, `biggest_concern`) and to Eric in a plain-text intake email (`send_intake_email`). Revenue maps to the audit tier in `audit_tier()`. New assessments carry `version: 2`; the admin per-question funnel only counts version 2.

## Architecture

### Backend — Single-file FastAPI app (`backend/server.py`)
Everything lives in one ~1400-line file: models, questions data, scoring logic, API routes, email template, and external integrations. Key sections in order:

1. **Imports & Config** (lines 1-52) — env vars, SMTP config, MongoDB setup
2. **`send_results_email()`** (~line 55) — HTML email template with retry logic, sends via SMTP (`outbound-us1.ppe-hosted.com:587`)
3. **`subscribe_to_kit()`** — ConvertKit API integration for marketing list
4. **Pydantic Models** (~line 500) — `Question`, `AssessmentAnswer`, `AssessmentSubmit`, `AreaScore`, `AssessmentResult`, `Lead`
5. **Quiz Data** (~line 570) — `AREAS` dict (6 areas), `QUESTIONS` dict (24 questions under "clbh" module), `RISK_DESCRIPTIONS` dict
6. **Scoring Functions** (~line 950) — `calculate_score_and_risks()`, `calculate_area_risk_level()`, `generate_action_plan()`
7. **API Routes** (~line 1180+) — FastAPI endpoints

### Frontend — React 19 + Tailwind + shadcn/ui
- Built with **Craco** (CRA override), path alias `@/` maps to `src/`
- **5 pages** in `frontend/src/pages/`: LandingPage, ModuleSelection, AssessmentWizard, ResultsPage, AdminDashboard
- **UI components** in `frontend/src/components/ui/` — shadcn/ui (Radix primitives)
- API calls use **axios** with base URL from `REACT_APP_BACKEND_URL`
- No global state management — all state is component-level `useState`

### Database — MongoDB 7 (Motor async driver)
Two collections:
- `assessments` — quiz sessions with answers, scores, risk breakdowns
- `leads` — contact info linked to assessment IDs

### External Services
- **SMTP** (Proofpoint Essentials, `outbound-us1.ppe-hosted.com:587`) — sends the results email and Eric's intake summary. Sender login: `SMTP_USER` / `SMTP_PASSWORD` (intended: noreply@jeppsonlaw.com); if unset, falls back to `ERIC_EMAIL` / `ERIC_EMAIL_PASSWORD`. `ERIC_EMAIL` is also where intake summaries go and the Reply-To on results emails when the sender differs.
- **ConvertKit (Kit)** — subscribes leads to marketing list. Env vars: `KIT_V4_API_KEY` (preferred), `KIT_API_KEY` (legacy V3 fallback; must hold the V3 API *Secret*), `KIT_FORM_ID`, `KIT_TAG_ID`. With `KIT_V4_API_KEY` set, `subscribe_to_kit()` upserts the subscriber via `POST /v4/subscribers` and then adds them to the form via `POST /v4/forms/{id}/subscribers`. Custom fields sent per subscriber:
  - `last_name` — subscriber's last name
  - `risk_level` — overall result: "green", "yellow", or "red"
  - `score` — percentage string, e.g. "62.5%"
  - `top_risks` — comma-separated risk titles, e.g. "No Change Order Process, No Operating Agreement"

### Home checkup in Kit
Home leads (module `home`) skip the business form. They are upserted, tagged `KIT_HOME_TAG_ID` (default 25393196, "home: checkup completed") and added to `KIT_HOME_SEQUENCE_ID` (default 2956462, "CLBH Home Checkup Follow-Up"). Email 1 links the two free crisis guides at `/guides/` (static files in `frontend/public/guides/`).

### Deployment — Railway.app
Auto-deploys from `main` branch. Config in `railway.json` (Nixpacks builder). Pushing to `main` triggers deploys for both services.

| Railway Service | Role | Domain |
|----------------|------|--------|
| **selfless-adaptation** | Frontend (React) | `checkup.jeppsonlaw.com` (checkup.cleanlegalbillofhealth.com, quiz.cleanlegalbillofhealth.com and assessment.jeppsonlaw.com redirect here via index.html). Kristin's rule (Nov 2026): never print checkup.cleanlegalbillofhealth.com in any copy |
| **CLBH-Jeppson-Law-app** | Backend (FastAPI) | `clbh-jeppson-law-app-prod...railway.app` |

Backend runs via `Procfile`: `uvicorn server:app --host 0.0.0.0 --port ${PORT:-8000}`

## Key Patterns

- **Scoring**: GREEN=3pts, YELLOW=2pts, RED=1pt per question. Per area (2 questions, max 6): 5-6=GREEN, 4=YELLOW, 2-3=RED (percentage cut points of 80% and 58%, same as the old 12-point bands). Overall uses percentage thresholds (max 36).
- **Risk data flow**: `calculate_score_and_risks()` produces `red_flag_details`, `yellow_flag_details`, `green_flag_details` — each item has `title`, `description`, `area`, `area_name`. These get stored in the assessment document and passed to the email template.
- **Lead capture flow**: Email capture is a required final step of the quiz (in `AssessmentWizard.jsx`): after the last question, the assessment is submitted (`POST /api/assessments/submit`), then a first name + email form is shown. Submitting it calls `POST /api/leads` (saves to MongoDB, sends results email via SMTP in a background thread, subscribes to ConvertKit which starts the Kit sequence) and then navigates to the results page. `last_name` is optional in `LeadCreate`.
- **Admin auth**: `X-Admin-Key` header or `?admin_key=` query param, checked against `ADMIN_KEY` env var.

## Environment Variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `MONGO_URL` | Backend | MongoDB connection string |
| `DB_NAME` | Backend | Database name (default: "clbh") |
| `CORS_ORIGINS` | Backend | Allowed CORS origins |
| `ADMIN_KEY` | Backend | Protects admin endpoints |
| `SMTP_USER` | Backend | Sending account login and From address (e.g. noreply@jeppsonlaw.com) |
| `SMTP_PASSWORD` | Backend | Password for `SMTP_USER` |
| `SMTP_HOST` | Backend | Mail server (default `outbound-us1.ppe-hosted.com`; `smtp.office365.com` sends via Microsoft 365) |
| `SMTP_PORT` | Backend | Mail server port (default 587) |
| `ERIC_EMAIL` | Backend | Receives intake summaries; Reply-To on results emails; fallback sender |
| `ERIC_EMAIL_PASSWORD` | Backend | Fallback SMTP password, used only if `SMTP_PASSWORD` is unset |
| `KIT_V4_API_KEY` | Backend | Kit V4 API key (preferred) |
| `KIT_API_KEY` | Backend | Legacy: Kit V3 API Secret, used only if `KIT_V4_API_KEY` is unset |
| `KIT_FORM_ID` | Backend | ConvertKit form ID |
| `KIT_TAG_ID` | Backend | ConvertKit tag ID |
| `RESULTS_EMAIL_VIA` | Backend | `kit`: the Home results email is sent by Kit (Home sequence email 1, from the `results_url`, `result_label` and `top_gaps` custom fields) and no SMTP results email is sent. `kit-all`: the business results email is skipped too, and so is Eric's SMTP intake email (Zapier zap "Business checkup intake email to Eric" sends it from Kit's form subscriber event). Default `smtp` |
| `CHECKUP_BASE_URL` | Backend | Base for `results_url` (default https://checkup.jeppsonlaw.com) |
| `REACT_APP_BACKEND_URL` | Frontend | Backend API base URL |
