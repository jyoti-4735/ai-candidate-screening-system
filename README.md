Your existing `README.md` is already very strong—it has real engineering depth, specific module names (`resume_parser.py`, `question_generator.py`, `retriever.py`), and a compelling real-world testing story about surviving model deprecations and `429` rate limits.

Below is an upgraded, polished version that keeps **100% of your technical accuracy, real-world verification details, and setup commands**, while fixing the Markdown formatting (wrapping code blocks and directory trees in triple backticks so GitHub renders them cleanly) and adding badges and a recruiter-friendly executive flow:

```markdown
# AI-Powered Candidate Screening System

A role-based technical screening system that simulates a structured interview. Instead of pulling questions from a static bank, it generates them live using a **Retrieval-Augmented Generation (RAG)** pipeline over a role-specific knowledge base, dynamically steered by the candidate's own resume.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_3.6_Flash-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

> *Built for the PGAGI AI/ML & Backend Engineering Intern assignment.*

---

## 1. Quick Start

> **Zero-Setup Demo:** No API key is required to run and demo the full system (see [Dual-Mode Operation](#41-dual-mode-operation-offline--gemini)). To enable Gemini mode, generate a free key at [Google AI Studio](https://aistudio.google.com/apikey) and add it to `GEMINI_API_KEY` in `backend/.env`.

### Backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate          # On macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env        # On macOS/Linux: cp .env.example .env
uvicorn app.main:app --reload --reload-dir app

```

### Frontend

```bash
cd frontend
npm install
copy .env.example .env        # On macOS/Linux: cp .env.example .env
npm run dev

```

Open **`http://localhost:5173`** in your browser (ensure the backend is running on port **`8000`**).

---

## 2. System Flow

1. **Candidate Entry:** Upload a resume (`.pdf` or `.txt`) and select a target role (`AI/ML Engineer` or `Backend Engineer`).
2. **Resume Processing:** `resume_parser.py` extracts skills, technologies, domain exposure, and an experience-level heuristic.
3. **Context Construction:** For each turn, `build_query()` in `question_generator.py` combines the current topic with the candidate's extracted skills so retrieval is resume-influenced rather than generic.
4. **Knowledge Retrieval (RAG):** `retriever.py` retrieves the most relevant chunks from the role knowledge base.
5. **Question Generation:** Retrieved chunks are synthesized into a single grounded interview question calibrated to the active difficulty level.
6. **Interactive Interview:** The frontend presents one question at a time, captures the candidate's response, and ties the exchange together in a session.
7. **Response Persistence:** Every question, its retrieval source chunks, and the candidate's answer are stored in SQLite.
8. **Final Evaluation Summary:** Outputs a structured report with per-topic scores, strengths, growth areas, and the detected resume skill set.

---

## 3. Architecture

```text
frontend/ (React + Vite)
└── ResumeUpload ──► Interview ──► Summary
         │
         ▼  REST API (multipart upload, JSON)
backend/ (FastAPI)
├── routers/          # HTTP layer — validation, request/response schemas
├── services/         # Business logic — interview_service, analysis_service
├── rag/              # Retrieval + question generation pipeline
├── resume_parser.py  # Resume -> structured skills/technologies/domains
└── models.py         # SQLAlchemy ORM (SQLite by default)

```

**Strict Separation of Concerns:** Routers never touch the database or RAG pipeline directly—they call into `services/`, which coordinate `rag/` and `models.py`. Swapping SQLite for PostgreSQL, or replacing the vector retrieval store, requires zero changes to router or frontend code.

---

## 4. Key Design Decisions

### 4.1 Dual-Mode Operation (Offline / Gemini)

Every AI-dependent component implements two execution paths:

| Component | Offline Mode (Default, No API Key) | Gemini Mode (`GEMINI_API_KEY` Set) |
| --- | --- | --- |
| **Retrieval** | TF-IDF + cosine similarity | Dense semantic re-ranking blended with TF-IDF shortlist |
| **Resume Parsing** | Keyword-taxonomy extraction | LLM-based structured profile extraction |
| **Question Generation** | Template-filled questions grounded in retrieved chunks | Context-aware LLM question synthesis (`gemini-3.6-flash`) |
| **Answer Scoring** | Lexical-overlap + response-length heuristic | LLM-based rubric evaluation (`gemini-3.6-flash`) |

Every function attempts Gemini first and silently falls back to offline mode on any error or missing key—making the system demoable with zero setup cost while upgrading in quality when a key is provided.

> **Field-Verified Resilience:** During live testing, a single session hit three separate external failures: two Gemini model deprecations within hours (`gemini-1.5-flash` and `gemini-2.5-flash`) followed by a free-tier `429` rate limit on a preview model. In every case, the interview continued end-to-end via automatic offline fallback with zero crashes or broken UI states.

### 4.2 Hybrid Retrieval: TF-IDF Baseline + Semantic Rerank

TF-IDF provides a deterministic, dependency-light lexical baseline. When a Gemini key is active, shortlisted chunks are re-scored using dense embeddings and blended with the lexical score—mirroring production hybrid retrieval pipelines.

### 4.3 Section-Aware Chunking

The knowledge base is split along Markdown `##` section headers first (preserving natural topic boundaries) and only subdivides via a sliding window with overlap if a section exceeds the target chunk size. As a result, chunks rarely straddle unrelated concepts.

### 4.4 Adaptive Difficulty Calibration

After each answer is scored, `next_difficulty()` dynamically adjusts the next question's level—escalating difficulty on strong answers (`>= 0.75`) and easing off on weak responses (`< 0.35`). Verified live: detailed, on-topic responses progressed difficulty from **Medium** to **Hard**, while brief or off-target answers stepped it back down.

### 4.5 End-to-End Traceability

Each persisted `Question` record stores `source_chunk_ids` and `source_excerpt`. The UI exposes this via a **"Why this question?"** toggle so every score is fully auditable:
`Context ──► Question ──► Answer ──► Score`

### 4.6 Resume-Driven Topic Rotation

Topics follow a per-role rotation, while each retrieval query is biased toward the candidate's parsed skills. Two candidates interviewing for the same role with different backgrounds receive distinctly grounded questions on the same core topic.

---

## 5. Tech Stack

* **Backend:** Python, FastAPI, SQLAlchemy, `scikit-learn` (TF-IDF retrieval), `pypdf` (resume parsing), `google-generativeai` (`gemini-3.6-flash`)
* **Frontend:** React, Vite, Plain CSS
* **Database:** SQLite (default); configurable to PostgreSQL via `DATABASE_URL` in `.env` with no code changes

---

## 6. Extending the System

* **Add a New Role:** Drop a `<role_name>.md` file (structured with `##` section headers) into `backend/app/knowledge_base/seed_data/`, then register the role in `ROLE_TOPIC_ROTATION` and `ROLE_LABELS`.
* **Swap the Vector Layer:** `retriever.py` encapsulates all TF-IDF/embedding logic—the rest of the codebase interacts exclusively through `retrieve()`.
* **Update the Gemini Model:** The model identifier is configured in `resume_parser.py`, `rag/question_generator.py`, and `services/analysis_service.py` (check the [Gemini Models Docs](https://ai.google.dev/gemini-api/docs/models) if a `NotFound` error occurs).
