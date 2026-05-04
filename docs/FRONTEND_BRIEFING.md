# RecruteIA — Frontend Developer Briefing

> **Read this alongside the PRD.** This document does not cover pages, layouts, or UX — that's your domain.  
> This document tells you exactly what the backend will expose so you build against reality, not assumptions.  
> Everything described here is **not yet running**. The backend is being built. Treat this as the contract.

---

## 1. Stack Overview

| Layer | Technology | Notes |
|-------|-----------|-------|
| Backend framework | **FastAPI** (Python) | Async, auto-generates OpenAPI docs at `/docs` |
| Database | **PostgreSQL** | UUID PKs, JSONB for list fields, TIMESTAMPTZ for all dates |
| Auth | **JWT** (Bearer token) | Issued on login/register, stored client-side |
| File storage | **Local filesystem** (V1) | Files served via a dedicated endpoint, not public URLs |
| NLP | **spaCy** (local, no API) | `fr_core_news_sm` + `en_core_web_sm` — pre-loaded on startup |
| LLM (optional) | **Groq API** | Used for section parsing in extraction — requires API key on server |
| CORS | Configured for frontend origin | Dev: `http://localhost:3000`, prod: your domain |
| API prefix | `/api` | All endpoints are under `/api/...` |
| Base URL (dev) | `http://localhost:8000` | |

---

## 2. Authentication

### How it works

- Login and register both return a **JWT token** in the response body.
- Store the token client-side (localStorage or httpOnly cookie — your choice).
- **Every protected endpoint** requires the token as a Bearer header:

```http
Authorization: Bearer <jwt-token>
```

- The token encodes `user_id`, `email`, and `role`.
- Token expiry: **24 hours** (configurable). After expiry, server returns `401`. Redirect to login.

### Protected vs public routes

| Endpoint | Auth required |
|----------|---------------|
| `POST /api/auth/register` | ❌ Public |
| `POST /api/auth/login` | ❌ Public |
| Everything else | ✅ Bearer token |

### User roles

Two roles exist in the system: `recruiter` (default) and `admin`. V1 frontend only handles `recruiter`. You don't need to build role-based UI — all users are recruiters.

---

## 3. Universal Response Shape

Every single API response — success or error — follows this envelope:

```json
// Success
{
  "success": true,
  "data": { ... }
}

// Error
{
  "success": false,
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "Un compte existe déjà avec cet email."
  }
}
```

**Never read HTTP status alone.** Always check `success` first, then read `data` or `error`.

### HTTP status codes used

| Code | Meaning |
|------|---------|
| `200` | OK — request processed |
| `201` | Created — resource was created |
| `400` | Bad request — missing or invalid fields |
| `401` | Unauthorized — token missing or expired |
| `403` | Forbidden — authenticated but not allowed |
| `404` | Not found — resource doesn't exist |
| `409` | Conflict — duplicate (e.g., email already used) |
| `413` | Payload too large — file over 5MB |
| `415` | Unsupported media type — non-PDF uploaded |
| `422` | Unprocessable — validation error (e.g., weights ≠ 1.0) |
| `500` | Server error — something broke on the backend |

---

## 4. Database Schema (What Exists Behind the API)

You will never query the database directly. This section exists so you understand the data shapes the API will return — every field name and type maps 1:1 with what you'll receive in JSON.

---

### 4.1 `users`

```
id              UUID        — primary key
full_name       TEXT        — NOT NULL
email           TEXT        — UNIQUE, NOT NULL
password_hash   TEXT        — never returned to frontend
role            TEXT        — 'recruiter' | 'admin'
created_at      TIMESTAMPTZ — ISO 8601 string in responses
last_login_at   TIMESTAMPTZ — nullable
```

The frontend never receives `password_hash`. The user object returned in API responses:
```json
{
  "user_id": "3f2e...",
  "full_name": "Chaimae El Alaoui",
  "email": "chaimae@example.com",
  "role": "recruiter",
  "created_at": "2026-05-01T09:00:00Z"
}
```

---

### 4.2 `job_offers`

```
id                      UUID
user_id                 UUID        — FK → users (owner)
job_title               TEXT        — NOT NULL
company_name            TEXT        — nullable
domain                  TEXT        — e.g. 'logistics' | 'tech' | 'finance'
job_type                TEXT        — 'internship'|'tech'|'management'|'sales'|'logistics'
location                TEXT        — nullable
remote_ok               BOOLEAN     — default false
raw_text                TEXT        — the original pasted job offer text
required_skills         JSONB       — ["Excel", "ERP", "Python"]
critical_skills         JSONB       — ["Excel"] — skills with 2x weight + penalty on miss
required_soft_skills    JSONB       — ["Communication", "Rigueur"]
required_languages      JSONB       — see structure below
experience_required_years INTEGER   — nullable
min_education           TEXT        — 'Bachelor' | 'Master' | 'PhD' | 'Diploma' | null
education_field         TEXT        — nullable
status                  TEXT        — 'open' | 'closed' | 'draft'
created_at              TIMESTAMPTZ
updated_at              TIMESTAMPTZ — nullable, set on PUT
```

**`required_languages` shape:**
```json
[
  { "language": "French",  "min_level": "Fluent",       "weight": 0.5 },
  { "language": "English", "min_level": "Intermediate",  "weight": 0.5 }
]
```

Valid `min_level` values (used for scoring):
`"Native"`, `"Fluent"`, `"Advanced"`, `"Upper-Intermediate"`, `"Intermediate"`, `"Elementary"`, `"Beginner"`

---

### 4.3 `cvs`

This table is populated **entirely by the extraction pipeline**. You never POST structured CV data manually — you POST the PDF file and the pipeline fills these fields.

```
id                  UUID
user_id             UUID        — FK → users
filename            TEXT        — original upload filename
file_path           TEXT        — server-side storage path (not a public URL)
file_size_bytes     INTEGER
extraction_status   TEXT        — 'pending' | 'success' | 'failed'
extraction_error    TEXT        — nullable, error message if failed
language            TEXT        — 'fr' | 'en' (detected by pipeline)

-- Contact info (from regex + Groq)
candidate_name      TEXT        — nullable
candidate_email     TEXT        — nullable
candidate_phone     TEXT        — nullable
candidate_location  TEXT        — nullable
candidate_linkedin  TEXT        — nullable
candidate_github    TEXT        — nullable

-- Text sections (raw blocks parsed by Groq)
profile             TEXT        — summary/objective paragraph
experience          TEXT        — raw experience block
education           TEXT        — raw education block
certifications      TEXT        — nullable
projects            TEXT        — nullable
interests           TEXT        — nullable

-- Structured fields (JSON lists)
skills              JSONB       — ["Python", "Gestion des achats", "ERP"]
soft_skills         JSONB       — ["Communication", "Adaptabilité"]
languages_spoken    JSONB       — see structure below

-- Scoring fields (normalized by pipeline)
experience_years    INTEGER     — nullable
education_level     TEXT        — 'Bachelor'|'Master'|'PhD'|'Diploma'|'None'
industry            TEXT        — 'logistics'|'tech'|'finance'|...

-- Duplicate detection
content_hash        TEXT        — MD5 of raw_text (not exposed in most responses)
is_duplicate        BOOLEAN     — if true, frontend should warn the recruiter
duplicate_of        UUID        — nullable, points to the original CV

raw_text            TEXT        — full extracted text (not sent in list responses)
created_at          TIMESTAMPTZ
```

**`languages_spoken` shape:**
```json
[
  { "language": "Français", "level": "Native" },
  { "language": "English",  "level": "Fluent" },
  { "language": "Arabic",   "level": "Native" }
]
```

**Education level values the pipeline produces** (important for display):
`"PhD"`, `"Master"`, `"Bachelor"`, `"Diploma"`, `"None"`

---

### 4.4 `screening_sessions`

```
id                  UUID
user_id             UUID        — FK → users
offer_id            UUID        — FK → job_offers

-- Weight snapshot (always stored at creation — never changes)
weights_skills      FLOAT       — default 0.35
weights_experience  FLOAT       — default 0.25
weights_education   FLOAT       — default 0.15
weights_language    FLOAT       — default 0.15
weights_location    FLOAT       — default 0.05
weights_soft_skills FLOAT       — default 0.05
-- All 6 weights must sum to 1.0

-- Progress tracking
status              TEXT        — 'pending'|'running'|'completed'|'failed'
total_cvs           INTEGER     — how many CVs are in this session
processed_cvs       INTEGER     — how many have been scored so far

created_at          TIMESTAMPTZ
completed_at        TIMESTAMPTZ — nullable, set when status → 'completed'
```

> **Critical rule**: Weights are **immutable after session creation**. Re-scoring with different weights creates a new session or uses the `/weights` endpoint which updates and re-runs. Old sessions always reflect the weights that were active when they ran.

---

### 4.5 `matching_results`

One row per candidate per session. This is what the ranked results page reads from.

```
id                  UUID
session_id          UUID        — FK → screening_sessions
cv_id               UUID        — FK → cvs
offer_id            UUID        — FK → job_offers

-- Scores (all floats, range 0.0 – 1.0)
total_score         FLOAT       — final weighted score
rank                INTEGER     — 1 = best

skills_score        FLOAT
experience_score    FLOAT
education_score     FLOAT
language_score      FLOAT
location_score      FLOAT
soft_skills_score   FLOAT
semantic_score      FLOAT       — nullable — not yet implemented, will be null in V1

-- Skill match detail
matched_skills      JSONB       — ["Excel", "ERP"]
missing_skills      JSONB       — ["Python", "SAP"]
critical_missing    JSONB       — ["Excel"] — subset of missing that are critical

-- Location detail
location_reason     TEXT        — 'same city'|'same region'|'different region'

-- Language detail
language_details    JSONB       — see structure below

-- Recruiter decision
status              TEXT        — 'pending'|'shortlisted'|'rejected'|'interviewed'
recruiter_note      TEXT        — nullable, free-text note from recruiter

created_at          TIMESTAMPTZ
```

**`language_details` shape:**
```json
[
  {
    "language": "French",
    "found_score": 100,
    "meets_min": true
  },
  {
    "language": "English",
    "found_score": 65,
    "meets_min": false
  }
]
```

> **Score display rule**: All scores are `0.0 – 1.0` floats. To display as a percentage, multiply by 100. To color-code: `≥ 0.80` → green, `0.50 – 0.79` → orange, `< 0.50` → red.

---

## 5. API Endpoints — Full Contract

Base URL: `http://localhost:8000/api` (dev)

---

### 5.1 Auth

#### `POST /api/auth/register`

```json
// Request body
{
  "full_name": "Chaimae El Alaoui",
  "email": "chaimae@example.com",
  "password": "securepass123"
}

// Response 201
{
  "success": true,
  "data": {
    "user_id": "3f2e1d...",
    "full_name": "Chaimae El Alaoui",
    "token": "eyJhbGci..."
  }
}
```

Errors: `400` missing fields · `409` email exists · `422` password < 8 chars

---

#### `POST /api/auth/login`

```json
// Request body
{
  "email": "chaimae@example.com",
  "password": "securepass123"
}

// Response 200
{
  "success": true,
  "data": {
    "user_id": "3f2e1d...",
    "full_name": "Chaimae El Alaoui",
    "token": "eyJhbGci..."
  }
}
```

Errors: `401` invalid credentials

---

#### `GET /api/auth/me`

Returns the currently authenticated user.

```json
// Response 200
{
  "success": true,
  "data": {
    "user_id": "3f2e1d...",
    "full_name": "Chaimae El Alaoui",
    "email": "chaimae@example.com",
    "role": "recruiter",
    "created_at": "2026-05-01T09:00:00Z"
  }
}
```

Errors: `401` no/invalid token

---

### 5.2 Job Offers

#### `POST /api/offers`

Submit raw job offer text for NLP extraction. Backend runs Module 2 synchronously and returns structured fields.

```json
// Request body
{
  "raw_text": "Nous recherchons un Analyste Supply Chain avec 3 ans d'expérience...",
  "job_title": "Analyste Supply Chain",    // optional — overrides extraction
  "company_name": "Maroc Logistics SA"    // optional
}

// Response 201
{
  "success": true,
  "data": {
    "offer_id": "abc123...",
    "job_title": "Analyste Supply Chain",
    "company_name": "Maroc Logistics SA",
    "domain": "logistics",
    "location": "Casablanca",
    "remote_ok": false,
    "required_skills": ["Excel", "ERP", "Gestion des achats", "SAP"],
    "critical_skills": [],
    "required_soft_skills": ["Rigueur", "Communication"],
    "required_languages": [
      { "language": "French", "min_level": "Fluent", "weight": 0.7 },
      { "language": "English", "min_level": "Intermediate", "weight": 0.3 }
    ],
    "experience_required_years": 3,
    "min_education": "Bachelor",
    "education_field": "logistique",
    "status": "open"
  }
}
```

Errors: `400` empty text · `422` text < 50 characters

> **Important**: The response is a preview. The recruiter reviews and edits before proceeding. Call `PUT /api/offers/:id` to save their edits.

---

#### `PUT /api/offers/:id`

Save recruiter edits to the extracted offer fields.

```json
// Request body — send only changed fields
{
  "required_skills": ["Excel", "ERP", "Gestion des achats", "SAP", "PowerBI"],
  "critical_skills": ["Excel", "SAP"],
  "experience_required_years": 3,
  "min_education": "Master",
  "required_languages": [
    { "language": "French", "min_level": "Fluent", "weight": 0.6 },
    { "language": "English", "min_level": "Intermediate", "weight": 0.4 }
  ]
}

// Response 200 — full updated offer object (same shape as POST /offers response data)
```

Errors: `404` offer not found · `403` not your offer

---

#### `GET /api/offers`

List all job offers owned by the authenticated user.

```json
// Response 200
{
  "success": true,
  "data": {
    "offers": [
      {
        "id": "abc123...",
        "job_title": "Analyste Supply Chain",
        "company_name": "Maroc Logistics SA",
        "domain": "logistics",
        "status": "open",
        "created_at": "2026-05-01T09:00:00Z"
      }
    ],
    "total": 1
  }
}
```

---

#### `GET /api/offers/:id`

Full offer object including all extracted structured fields.

```json
// Response 200 — same shape as POST /api/offers response data
```

Errors: `404` not found · `403` not your offer

---

#### `DELETE /api/offers/:id`

Delete an offer. Also cascades to any sessions linked to this offer.

```json
// Response 200
{
  "success": true,
  "data": { "message": "Offre supprimée" }
}
```

---

### 5.3 CV Upload & Extraction

#### `POST /api/cvs/upload`

Upload one or more CV PDF files. **Multipart form data only** — not JSON.

```
Content-Type: multipart/form-data

Fields:
  files      — one or more PDF files (max 50, max 5MB each)
  session_id — UUID string (the session these CVs belong to)
```

> **Order of operations**: You must create the session first (`POST /api/sessions`), then upload CVs referencing that `session_id`. CVs are extracted immediately on upload — not queued.

```json
// Response 200
{
  "success": true,
  "data": {
    "processed": 15,
    "successful": 13,
    "failed": 2,
    "duplicates_detected": 1,
    "results": [
      {
        "cv_id": "cv_uuid_1",
        "filename": "cv_ahmed_benali.pdf",
        "candidate_name": "Ahmed Benali",
        "candidate_email": "ahmed@email.com",
        "skills_count": 12,
        "extraction_status": "success",
        "is_duplicate": false
      },
      {
        "cv_id": "cv_uuid_2",
        "filename": "cv_sara.pdf",
        "candidate_name": "Sara Tazi",
        "candidate_email": "sara@email.com",
        "skills_count": 8,
        "extraction_status": "success",
        "is_duplicate": true,
        "duplicate_of": "cv_uuid_older"
      },
      {
        "cv_id": null,
        "filename": "scanned_cv.pdf",
        "candidate_name": null,
        "extraction_status": "failed",
        "extraction_error": "No extractable text found — possibly a scanned PDF"
      }
    ]
  }
}
```

Errors: `400` no files · `413` file > 5MB · `415` non-PDF file · `422` > 50 files · `404` session_id not found

> **What to show the user after upload**: Build a table with one row per file. Use `extraction_status` to show a green checkmark or red X per row. If `is_duplicate` is `true`, show a warning badge — the CV will still be included in scoring unless the recruiter removes it.

---

#### `GET /api/cvs/:id`

Full extracted data for a single CV. Use this for the expanded candidate row in the results table.

```json
// Response 200
{
  "success": true,
  "data": {
    "cv_id": "cv_uuid_1",
    "filename": "cv_ahmed_benali.pdf",
    "candidate_name": "Ahmed Benali",
    "candidate_email": "ahmed@email.com",
    "candidate_phone": "+212 6XX XXX XXX",
    "candidate_location": "Casablanca",
    "candidate_linkedin": "linkedin.com/in/ahmedbenali",
    "candidate_github": null,
    "profile": "Ingénieur logistique avec 5 ans d'expérience dans la gestion de chaîne d'approvisionnement...",
    "experience": "2021-2026 : Responsable achats chez Maroc Logistics...",
    "education": "2018-2021 : Licence en Logistique, Université Hassan II",
    "certifications": "APICS CSCP — 2023",
    "projects": null,
    "interests": null,
    "skills": ["Excel", "ERP", "Gestion des achats", "SAP", "PowerBI"],
    "soft_skills": ["Communication", "Rigueur", "Travail en équipe"],
    "languages_spoken": [
      { "language": "Français", "level": "Native" },
      { "language": "English",  "level": "Intermediate" }
    ],
    "experience_years": 5,
    "education_level": "Bachelor",
    "industry": "logistics",
    "extraction_status": "success",
    "language": "fr",
    "is_duplicate": false,
    "created_at": "2026-05-01T09:30:00Z"
  }
}
```

Errors: `404` CV not found · `403` not your CV

---

#### `GET /api/cvs/:id/file`

Download or preview the original uploaded PDF. Returns binary PDF.

```
Response headers:
  Content-Type: application/pdf
  Content-Disposition: inline; filename="cv_ahmed_benali.pdf"
```

Errors: `404` file not found on disk

---

#### `DELETE /api/cvs/:id`

Remove a CV from a session (before scoring). Also deletes the file from disk.

```json
// Response 200
{
  "success": true,
  "data": { "message": "CV supprimé" }
}
```

---

### 5.4 Screening Sessions

#### `POST /api/sessions`

Create a new screening session. This links a job offer to a set of weights that will be used for scoring.

> **Workflow**: Create session → upload CVs with this `session_id` → trigger scoring.

```json
// Request body
{
  "offer_id": "abc123...",
  "weights": {
    "skills":      0.35,
    "experience":  0.25,
    "education":   0.15,
    "language":    0.15,
    "location":    0.05,
    "soft_skills": 0.05
  }
}

// Response 201
{
  "success": true,
  "data": {
    "session_id": "sess_uuid_1",
    "offer_id": "abc123...",
    "status": "pending",
    "weights": {
      "skills": 0.35,
      "experience": 0.25,
      "education": 0.15,
      "language": 0.15,
      "location": 0.05,
      "soft_skills": 0.05
    },
    "created_at": "2026-05-01T09:00:00Z"
  }
}
```

Errors: `400` missing offer_id · `404` offer not found · `422` weights don't sum to 1.0

> **Weight validation**: The 6 weight values must sum to exactly 1.0 (±0.001 tolerance). If a user leaves sliders and they don't add up, the backend will reject with `422`. Enforce this client-side too.

---

#### `POST /api/sessions/:id/score`

Trigger Module 3 — runs scoring for all successfully extracted CVs in this session. **Synchronous** — the response comes back when scoring is done (no polling needed in V1).

Expected duration: 2–30 seconds depending on CV count. Show a loading state.

```json
// No request body needed

// Response 200
{
  "success": true,
  "data": {
    "session_id": "sess_uuid_1",
    "status": "completed",
    "total_candidates": 13,
    "processing_time_seconds": 8.3,
    "results": [
      {
        "rank": 1,
        "cv_id": "cv_uuid_1",
        "candidate_name": "Ahmed Benali",
        "candidate_email": "ahmed@email.com",
        "total_score": 0.82,
        "scores": {
          "skills":      0.90,
          "experience":  0.85,
          "education":   0.60,
          "language":    0.75,
          "location":    1.00,
          "soft_skills": 0.50,
          "semantic":    null
        },
        "matched_skills":   ["Excel", "ERP", "Gestion des achats"],
        "missing_skills":   ["SAP", "PowerBI"],
        "critical_missing": [],
        "location_reason":  "same city",
        "language_details": [
          { "language": "French", "found_score": 100, "meets_min": true }
        ],
        "status": "pending",
        "recruiter_note": null
      },
      {
        "rank": 2,
        "cv_id": "cv_uuid_2",
        "candidate_name": "Sara Tazi",
        "candidate_email": "sara@email.com",
        "total_score": 0.74,
        "scores": {
          "skills":      0.70,
          "experience":  0.90,
          "education":   0.85,
          "language":    0.60,
          "location":    0.50,
          "soft_skills": 0.40,
          "semantic":    null
        },
        "matched_skills":   ["Excel", "ERP"],
        "missing_skills":   ["SAP", "PowerBI", "Gestion des achats"],
        "critical_missing": [],
        "location_reason":  "same region",
        "language_details": [
          { "language": "French", "found_score": 85, "meets_min": true }
        ],
        "status": "pending",
        "recruiter_note": null
      }
    ]
  }
}
```

Errors: `404` session not found · `400` no CVs in session · `409` session already scored · `500` scoring pipeline error

---

#### `PUT /api/sessions/:id/weights`

Update weights and re-run scoring without re-uploading CVs.

```json
// Request body
{
  "weights": {
    "skills":      0.50,
    "experience":  0.20,
    "education":   0.15,
    "language":    0.10,
    "location":    0.03,
    "soft_skills": 0.02
  }
}

// Response 200 — same shape as POST /score
```

Errors: `422` weights don't sum to 1.0

> This re-runs Module 3 only (no re-extraction). Old results are overwritten in-place (same session).

---

#### `PATCH /api/sessions/:id/results/:result_id`

Recruiter marks a candidate status or adds a note. Called when recruiter clicks shortlist/reject or writes a note.

```json
// Request body — send only what changed
{
  "status": "shortlisted",
  "recruiter_note": "Profil très intéressant, convoquer en entretien semaine prochaine"
}

// Response 200
{
  "success": true,
  "data": {
    "result_id": "res_uuid",
    "status": "shortlisted",
    "recruiter_note": "Profil très intéressant..."
  }
}
```

Valid `status` values: `"pending"` · `"shortlisted"` · `"rejected"` · `"interviewed"`

---

#### `GET /api/sessions`

List all sessions for the authenticated user (history page).

```json
// Response 200
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "sess_uuid_1",
        "job_title": "Analyste Supply Chain",
        "company_name": "Maroc Logistics SA",
        "total_cvs": 13,
        "processed_cvs": 13,
        "top_score": 0.82,
        "top_candidate": "Ahmed Benali",
        "status": "completed",
        "created_at": "2026-05-01T09:00:00Z",
        "completed_at": "2026-05-01T09:00:08Z"
      }
    ],
    "total": 1
  }
}
```

---

#### `GET /api/sessions/:id`

Full session with results (for loading history detail page).

```json
// Response 200
{
  "success": true,
  "data": {
    "session": {
      "id": "sess_uuid_1",
      "offer_id": "abc123...",
      "job_title": "Analyste Supply Chain",
      "company_name": "Maroc Logistics SA",
      "status": "completed",
      "weights": {
        "skills": 0.35,
        "experience": 0.25,
        "education": 0.15,
        "language": 0.15,
        "location": 0.05,
        "soft_skills": 0.05
      },
      "total_cvs": 13,
      "created_at": "2026-05-01T09:00:00Z",
      "completed_at": "2026-05-01T09:00:08Z"
    },
    "results": [ /* same array shape as POST /score */ ]
  }
}
```

---

#### `DELETE /api/sessions/:id`

Delete session + all matching results. CVs themselves are not deleted (they exist independently).

```json
// Response 200
{
  "success": true,
  "data": { "message": "Session supprimée" }
}
```

---

### 5.5 Export

#### `GET /api/sessions/:id/export/csv`

Download results as CSV. Returns binary file, not JSON.

```
Response headers:
  Content-Type: text/csv; charset=utf-8
  Content-Disposition: attachment; filename="resultats_Analyste_Supply_Chain_2026-05-01.csv"
```

CSV columns (in order):
```
rang, nom, email, localisation, score_global, score_competences, score_experience,
score_formation, score_langue, score_localisation, score_soft_skills,
competences_correspondantes, competences_manquantes, competences_critiques_manquantes,
statut, note_recruteur
```

Score values in the CSV are **percentages (0–100)**, not decimals.

---

### 5.6 Dashboard Stats

#### `GET /api/stats/summary`

Summary numbers for the dashboard.

```json
// Response 200
{
  "success": true,
  "data": {
    "total_sessions": 12,
    "total_cvs_processed": 187,
    "average_top_score": 0.74,
    "shortlisted_candidates": 23
  }
}
```

---

## 6. AI Pipeline Behavior — What the Frontend Must Know

### 6.1 Extraction pipeline (Module 1 — runs on CV upload)

**What it does:**
- Extracts raw text from PDF using `pdfplumber`
- Detects language (`fr` or `en`) via stopword counting
- Runs spaCy NER for person names, organizations, locations
- Runs regex for email, phone number, LinkedIn URL, GitHub URL
- Matches text against a skills dictionary (~200+ skills, FR and EN variants)
- Classifies education level into one of 5 normalized values
- Uses Groq API (if key is set) to parse free-text sections into structured blocks

**What can fail:**
- **Scanned/image-only PDFs** → `extraction_status: "failed"`, `extraction_error: "No extractable text found"` — this is expected and not a bug
- **Password-protected PDFs** → same failure
- **Very short PDFs** (< 100 chars extracted) → `extraction_status: "failed"`, `extraction_error: "Insufficient text extracted"`
- **Name not found** → `candidate_name: null` — CV still included in scoring
- **No skills matched** → `skills: []` — CV gets `skills_score: 0.0`

**Duplicate detection:**
- Backend computes `MD5(raw_text)` and checks for collisions
- If duplicate found → `is_duplicate: true`, `duplicate_of: uuid`
- Duplicate CVs ARE included in scoring unless the recruiter explicitly removes them
- Show a warning badge on duplicate CVs in the upload summary table

### 6.2 Scoring pipeline (Module 3 — runs on `/score` trigger)

**What it computes per candidate:**

| Score field | Algorithm | Range |
|------------|-----------|-------|
| `skills_score` | Substring + fuzzy match against required_skills. Critical skills carry 2× weight and apply a 0.6× penalty if missed | 0.0 – 1.0 |
| `experience_score` | `min(cv_years / required_years, 1.0)` — capped at 1.0 | 0.0 – 1.0 |
| `education_score` | Lookup table comparison. Meeting or exceeding required level → 1.0 | 0.0 – 1.0 |
| `language_score` | Weighted average across required languages — score per language based on level match | 0.0 – 1.0 |
| `location_score` | `same city → 1.0` · `same region → 0.5` · `different → 0.0` | 0.0 – 1.0 |
| `soft_skills_score` | Fuzzy match against required_soft_skills | 0.0 – 1.0 |
| `semantic_score` | **NULL in V1** — future sentence-transformers embedding similarity | null |
| `total_score` | Weighted sum of all 6 active scores (semantic excluded in V1) | 0.0 – 1.0 |

**Critical skills penalty** (important for display):
- If `critical_missing` is not empty, the candidate's score was penalized during computation
- Each missing critical skill multiplied the total by 0.6
- This means a candidate with missing critical skills will always rank lower regardless of other scores
- Surface this clearly to the recruiter — don't just show the final number

**Weight sum note:**
- In V1, the active weight sum = 0.90 (location 0.05 + soft_skills 0.05 = 0.10 are declared but minor)
- The scoring function normalizes by the active weight sum, so the output is always between 0.0 and 1.0

**Ranking:**
- `rank: 1` is the best candidate
- Ties are broken by `skills_score` descending, then `experience_score`
- All candidates in a session are ranked even if they have low scores — the recruiter decides the cutoff

### 6.3 What `semantic_score` means

`semantic_score` in `matching_results` is **always `null` in V1**. The column exists in the schema as a forward-compatible placeholder for when sentence-transformers embedding comparison is added in V2. Do not show a semantic score column if the value is null everywhere — either hide it or show "N/A" for V1.

---

## 7. File Handling

### Upload constraints (enforced by backend)

| Constraint | Limit | HTTP error |
|-----------|-------|-----------|
| File type | PDF only | `415` |
| File size | Max 5 MB per file | `413` |
| Files per session | Max 50 | `422` |
| Job offer text | Max 10,000 characters | `422` |

### How to upload files

Use `FormData`. Do **not** use `Content-Type: application/json` for CV uploads.

```javascript
const formData = new FormData();
files.forEach(file => formData.append('files', file));
formData.append('session_id', sessionId);

fetch('/api/cvs/upload', {
  method: 'POST',
  headers: { 'Authorization': `Bearer ${token}` },
  // Do NOT set Content-Type manually — let the browser set multipart boundary
  body: formData
});
```

### Serving uploaded files

To render a PDF preview or provide a download link, call:
```
GET /api/cvs/:id/file
```

This streams the file. Use it as the `src` of an `<iframe>` or as an anchor `href`. Do not try to construct file paths manually — the server handles storage.

---

## 8. Status Values — Complete Reference

All status fields are plain strings. No enums. These are the only valid values:

### `users.role`
`"recruiter"` · `"admin"`

### `job_offers.status`
`"open"` · `"closed"` · `"draft"`

### `cvs.extraction_status`
`"pending"` · `"success"` · `"failed"`

### `screening_sessions.status`
`"pending"` — created, no scoring yet  
`"running"` — scoring in progress  
`"completed"` — scoring done, results available  
`"failed"` — scoring crashed (rare)

### `matching_results.status`
`"pending"` — recruiter hasn't acted yet (default)  
`"shortlisted"` — recruiter flagged as worth contacting  
`"rejected"` — recruiter dismissed  
`"interviewed"` — candidate has been contacted/interviewed

### `cvs.language`
`"fr"` · `"en"`

### `cvs.education_level` (normalized by pipeline)
`"PhD"` · `"Master"` · `"Bachelor"` · `"Diploma"` · `"None"`

### `matching_results.location_reason`
`"same city"` · `"same region"` · `"different region"` · `null` (if location unknown)

---

## 9. JSONB Fields — Exact Shapes

These are the fields that contain arrays or objects. Know their internal structure.

### `job_offers.required_skills` / `critical_skills` / `required_soft_skills`
```json
["Excel", "ERP", "Gestion des achats", "SAP"]
```
Plain string array. No objects. Values are canonical skill names from the skills dictionary.

### `job_offers.required_languages`
```json
[
  { "language": "French",  "min_level": "Fluent",       "weight": 0.6 },
  { "language": "English", "min_level": "Intermediate",  "weight": 0.4 }
]
```

### `cvs.skills` / `soft_skills`
```json
["Python", "Gestion des achats", "Communication", "Adaptabilité"]
```
Plain string array. Already normalized to canonical names.

### `cvs.languages_spoken`
```json
[
  { "language": "Français", "level": "Native" },
  { "language": "English",  "level": "Fluent" },
  { "language": "Arabic",   "level": "Native" }
]
```

### `matching_results.matched_skills` / `missing_skills` / `critical_missing`
```json
["Excel", "ERP"]
```
Plain string array.

### `matching_results.language_details`
```json
[
  { "language": "French",  "found_score": 100, "meets_min": true },
  { "language": "English", "found_score": 65,  "meets_min": false }
]
```
`found_score` is 0–100. `meets_min` is whether the candidate's detected level meets the job's `min_level`.

---

## 10. Education Level Reference

Used for both offer `min_education` and CV `education_level`. The scoring uses these numeric weights internally — you don't need to show the numbers, but understanding them helps explain rankings to recruiters:

| Level | Internal score |
|-------|---------------|
| `PhD` | 1.00 |
| `Master` | 0.85 |
| `Bachelor` | 0.75 |
| `Diploma` | 0.45 |
| `None` | 0.00 |

> Example: A `Master` candidate applying for a `Bachelor` job gets `education_score = 1.0` (exceeds requirement → capped at 1.0). A `Diploma` candidate applying for a `Master` job gets `0.45 / 0.85 = 0.53`.

---

## 11. Pagination

**V1 does not paginate most endpoints.** Expect full arrays.

| Endpoint | Paginated | Notes |
|----------|-----------|-------|
| `GET /api/sessions` | No | Returns all (max ~100 in realistic use) |
| `GET /api/offers` | No | Returns all |
| `POST /score` results | No | Max 50 candidates per session |
| `GET /api/cvs` (if exists) | Possible | Backend may add `page` + `limit` query params |

If pagination is added, expect this shape in responses:
```json
{
  "data": { "items": [...], "total": 47, "page": 1, "limit": 20 }
}
```

---

## 12. Error Codes Reference

These are the machine-readable `error.code` strings you can match on for custom error messages:

| Code | Trigger |
|------|---------|
| `EMAIL_ALREADY_EXISTS` | Register with duplicate email |
| `INVALID_CREDENTIALS` | Login with wrong email/password |
| `TOKEN_EXPIRED` | JWT expired |
| `TOKEN_MISSING` | Protected endpoint called without Authorization header |
| `OFFER_NOT_FOUND` | offer_id doesn't exist |
| `SESSION_NOT_FOUND` | session_id doesn't exist |
| `CV_NOT_FOUND` | cv_id doesn't exist |
| `INVALID_WEIGHTS` | Weights don't sum to 1.0 |
| `NO_CVS_IN_SESSION` | Score triggered but no CVs uploaded yet |
| `SESSION_ALREADY_SCORED` | Score triggered on a completed session |
| `FILE_TOO_LARGE` | Uploaded file exceeds 5MB |
| `INVALID_FILE_TYPE` | Non-PDF file uploaded |
| `BATCH_LIMIT_EXCEEDED` | > 50 files in one upload |
| `EXTRACTION_FAILED` | Pipeline error during CV extraction |
| `TEXT_TOO_SHORT` | Job offer text < 50 characters |
| `FORBIDDEN` | Accessing another user's resource |

---

## 13. CORS & Headers

The backend will be configured with CORS allowing the frontend's origin. In development, `http://localhost:3000` (or your dev port) will be whitelisted.

Required headers on every protected request:
```http
Authorization: Bearer <jwt-token>
Content-Type: application/json    ← for JSON requests only
                                  ← omit for multipart/form-data
```

The server will also respond with:
```http
Access-Control-Allow-Origin: <your-origin>
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
```

---

## 14. Key Business Rules (Not Obvious from the API)

These are behaviors baked into the backend logic that affect what the frontend should do or show:

1. **Weights are immutable after scoring**: Once `POST /score` runs, the weights on that session are frozen. Re-scoring with different weights goes through `PUT /weights`, which overwrites results in place. History will always show the weights used in the last scoring run.

2. **Failed CVs are excluded from scoring**: CVs with `extraction_status: "failed"` are never scored. They appear in the upload summary but not in the results table.

3. **Duplicate CVs are scored unless removed**: Even if `is_duplicate: true`, the CV is included in scoring by default. Show a warning, give the recruiter a remove button before scoring.

4. **Critical missing skills always suppress the score**: A candidate missing even one critical skill will have their total score multiplied by 0.6 per missing critical skill. A candidate missing 2 critical skills has their score multiplied by 0.36. Surface `critical_missing` prominently.

5. **Location score is 0 when location is unknown**: If `candidate_location` is null or the pipeline can't detect it, `location_score: 0.0`. This is a known gap in extraction, not a bug. Show `location_reason: null` gracefully.

6. **`semantic_score` is always null in V1**: Do not show a "Semantic Score" column if every value in the session is null. Show it only when at least one result has a non-null semantic_score.

7. **Score range is 0.0 – 1.0, display as percentage**: All `*_score` fields are floats from 0 to 1. Multiply by 100 for display. `total_score: 0.82` → "82%".

8. **Session status transitions**: `pending` → `running` → `completed`. If the server crashes mid-scoring, status can be `failed`. Show a retry button if status is `failed`.

9. **The API auto-generates `FastAPI /docs`**: While the backend is in development, you can explore the live API at `http://localhost:8000/docs` — it's auto-generated from the code. Use it to test endpoints directly in the browser.

---

## 15. Summary Cheat Sheet

```
Auth
  POST /api/auth/register          → register + get token
  POST /api/auth/login             → login + get token
  GET  /api/auth/me                → current user info

Job Offers
  POST /api/offers                 → paste text → get extracted fields
  PUT  /api/offers/:id             → save recruiter edits
  GET  /api/offers                 → list offers
  GET  /api/offers/:id             → single offer full data
  DELETE /api/offers/:id           → delete offer

CVs
  POST /api/cvs/upload             → upload PDF(s) → extraction runs
  GET  /api/cvs/:id                → full extracted CV data
  GET  /api/cvs/:id/file           → download original PDF
  DELETE /api/cvs/:id              → remove CV from session

Sessions
  POST /api/sessions               → create session (pick offer + weights)
  POST /api/sessions/:id/score     → run scoring → get ranked results
  PUT  /api/sessions/:id/weights   → change weights + re-score
  PATCH /api/sessions/:id/results/:rid → mark shortlisted/rejected/note
  GET  /api/sessions               → history list
  GET  /api/sessions/:id           → session detail + full results
  DELETE /api/sessions/:id         → delete session

Export & Stats
  GET  /api/sessions/:id/export/csv → download CSV
  GET  /api/stats/summary          → dashboard numbers

All protected routes require:  Authorization: Bearer <token>
All responses wrap in:         { "success": bool, "data": {} }
All errors wrap in:            { "success": false, "error": { "code": "", "message": "" } }
All scores are 0.0–1.0 floats → display ×100 as %
```
