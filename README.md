# Aritra Das

**Generative AI · Python Backend Engineering · Full-Stack AI · RAG & Multi-Agent Systems**  
`Howrah, West Bengal, India` · [LinkedIn](https://www.linkedin.com/in/aritra-das-a180b4251/) · [GitHub](https://github.com/Aritrraa) · [Email](mailto:aritradas405@gmail.com)

Early-career Computer Science & Engineering graduate from KIIT, Bhubaneswar (**B.Tech CSE, 2026 · CGPA: 8.70 / 10.0**) building Python backend services, retrieval-augmented generation (RAG) pipelines, and structured multi-step AI workflows with FastAPI, Django, Flask, and React.

---

## Technical Focus

- **Generative AI & Hybrid RAG:** Combining dense vector retrieval (`pgvector`, `ChromaDB`, `LlamaIndex` `VectorStoreIndex`) with keyword search (`rank-bm25`), `NetworkX` knowledge graphs, and multi-format ingestion (`PDF`, `DOCX`, `XLSX`, `CSV`).
- **Structured Multi-Agent & AI Workflows:** Building bounded `asyncio` orchestrators with human-in-the-loop gates and stateful `LangGraph` `StateGraph` workflows across research, operations, and BI use cases.
- **Python Backend & Full-Stack Engineering:** Designing REST and SSE/WebSocket APIs (`FastAPI`, `Django REST Framework`, `Flask`), SQLAlchemy + Alembic migrations, JWT/RBAC/ABAC access control, Docker packaging, and React + TypeScript/Vite interfaces.
- **Testing & Code Quality:** Writing unit and API tests with `Pytest`, Django `TestCase`, and `Vitest`, plus GitHub Actions CI (`ruff`, automated tests) and deterministic Python AST security checks.

---

## Technology Stack

| Category | Used in Public Repositories | Active Local Development & Learning Direction |
| :--- | :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL | C |
| **Backend Engineering** | FastAPI, Django, Django REST Framework, Flask, SQLAlchemy, Alembic, WebSockets, Pydantic | — |
| **Frontend Engineering** | React, Vite, HTML5, CSS3, Leaflet, Tailwind CSS | Zustand, Recharts, Chart.js |
| **GenAI & Agent Orchestration** | LangGraph, LangChain, LlamaIndex, Sentence-Transformers, Groq, Gemini, OpenAI API | Structured BI multi-agent synthesis, ReportLab PDF & `python-pptx` generation |
| **ML, Retrieval & Analysis** | PostgreSQL, `pgvector`, ChromaDB, LlamaIndex `StorageContext`, `rank-bm25`, NetworkX, PyTorch, Hugging Face, `pylint` | XGBoost, LightGBM, Scikit-learn (`IsolationForest`), Radon, TreeSHAP, Graph Attention Networks |
| **Tools, Storage & Testing** | Git, GitHub Actions, Docker, Pytest, Django TestCase, Ruff, OpenAPI, Postman, Supabase Storage | Vitest, Cloud Architecture & DevOps fundamentals (learning direction) |

---

## Featured Projects

### 1. [ProcessPilot AI](https://github.com/Aritrraa/Process_pilot_AI) · [Live Frontend](https://process-pilot-ai-lac.vercel.app)
> Enterprise knowledge and operations copilot combining hybrid retrieval, department-scoped security, and bounded `asyncio` multi-agent routing.

- **Stack:** `Python` · `FastAPI` · `React 19` · `Vite` · `PostgreSQL` · `pgvector` · `ChromaDB` · `rank-bm25` · `NetworkX` · `SQLAlchemy` · `Alembic` · `Supabase`
- **Implemented Engineering Work:** Architected a React + FastAPI platform where `CEOAgent` dispatches 6 specialist agents concurrently via custom `asyncio` orchestration under a 10-turn loop cap and human-in-the-loop confirmation (without LangGraph or unattended autonomous loops). Implemented semantic + BM25 hybrid search, NetworkX knowledge graph traversal, JWT authentication, RBAC/ABAC department scoping, PII redaction, per-session encrypted API keys, and offline fallback.
- **Planned / Unverified:** Live Render backend availability timed out (`HTTP 000`) during verification; live cloud database/WebSocket load testing remains unverified.
- **Testing & Status:** **`195 passed, 1 skipped`** backend tests in isolated verification + GitHub Actions CI (`ruff` + `pytest`); Vercel frontend live (`HTTP 200`).

### 2. [BookIQ](https://github.com/Aritrraa/BookIq)
> Full-stack Django + React book discovery platform powered by a 5-node LangGraph RAG pipeline and ChromaDB semantic search.

- **Stack:** `Python` · `Django 4.2` · `Django REST Framework` · `React 18` · `Vite` · `LangGraph` · `ChromaDB` · `Sentence-Transformers` · `Groq` · `BeautifulSoup4`
- **Implemented Public Work (`main`):** Built book catalog CRUD and recommendation REST endpoints, automated web scraping (`requests` + `BeautifulSoup4`), 3-tier chunking into persistent `ChromaDB` (`all-MiniLM-L6-v2`), user auth settings, and a stateful 5-node `LangGraph` RAG workflow (`Classify -> Search -> Evaluate -> Enrich -> Generate`) with 6 UI screenshots.
- **Planned / Unverified:** Automated test suite and CI workflow are not yet committed on GitHub `main` (experimental CRAG/GraphRAG additions remain local and unpublished).
- **Testing & Status:** Public 5-node RAG pipeline verified via code review; **`0` automated tests** on GitHub `main`.

### 3. [QUALEX.AI](https://github.com/Aritrraa/CODE-REVIEW) *(GitHub Repo: `CODE-REVIEW` — Earlier v1 Prototype; Newer v2.5/v3.0 Active Locally)*
> AI code review, static quality analysis, and deterministic Python AST security intelligence platform (formerly CodeGauge / `CODE-REVIEW`).

- **Stack (Public `v1`):** `Python` · `Flask` · `CodeBERT` · `PyTorch` · `scikit-learn` · `pylint` · HTML/CSS/JS  
- **Stack (Active Local `v2.5/v3.0`):** Adds `LightGBM` · `XGBoost` · `ExtraTrees` · `SHAP` (`TreeSHAP`) · `Radon` · deterministic Python `ast` taint engine (`requirements/local.txt`)
- **Public vs. Local Implementation:** The public `Aritrraa/CODE-REVIEW` repository (`ce976116`) contains an **earlier v1 prototype** combining Flask, `pylint` extraction, and a CodeBERT + Logistic Regression notebook trained on synthetic alternating labels (no verified accuracy metric is claimed). Active local development expands this into **QUALEX.AI** with an **`18`-rule Python AST security & taint engine** (`17` CWEs across `6` OWASP Top 10 categories, backed by **`23` security corpus test files**), Radon complexity/Halstead metrics, PEP-8 refactoring, and `QualexV3Intelligence` scoring.
- **Planned:** Sync cleaned local QUALEX.AI v2.5/v3.0 codebase to GitHub (excluding heavy model checkpoints) and add multi-language AST support.
- **Testing & Status:** **`0` tests** on public `CODE-REVIEW`; **`100 passed in 0.41s`** on the local security-engine test subset in an isolated copy (`test_app_e2e.py` / ML pipeline tests not executed).

### 4. InsightForge AI *(In Development — Local Workspace; Public [Aritrraa/InsightForge](https://github.com/Aritrraa/InsightForge) Currently Empty & Awaiting Initial Release)*
> Multi-agent business intelligence and investigation platform uniting NL-to-SQL analytics, document RAG, forecasting, anomaly detection, and automated report generation *(code exists locally only; public repository link currently holds `0` files until initial push)*.

- **Stack (Implemented Locally):** `Python 3.12` · `FastAPI` · `React 18` · `Vite` · `Tailwind CSS` · `LangGraph` · `PostgreSQL` · `pgvector` · `ChromaDB` · `SQLite` · `XGBoost` · `scikit-learn` (`IsolationForest`) · `Groq` · `Gemini` · `ReportLab` · `python-pptx`
- **Implemented Locally:** Built a React + FastAPI investigation workspace with CSV/Excel/PDF/DOCX ingestion, read-only SQLite URI NL-to-SQL (`mode=ro`, table allowlists, 5s timeout), a 5-node `LangGraph` `StateGraph` (`route -> plan -> execute_tools -> assemble_context -> synthesize`) with bounded `Semaphore(3)` execution and SSE streaming, `XGBoost` forecasting, `IsolationForest` anomaly detection, Groq-based sentiment endpoint, and PDF (`ReportLab`) / `.pptx` (`python-pptx`) / `.xlsx` / `.csv` exports.
- **Planned / In Progress (`InsightForge AI 2.0` Roadmap):** Initial code push to empty `Aritrraa/InsightForge`, live AI evaluation once valid Groq/Gemini keys are provisioned, Playwright E2E CI, and background task queues (*InsightForge AI 2.0* is the next-stage evolution roadmap, not a separate completed product).
- **Testing & Status:** **`19` backend unit tests passed** (`70.52s`) and **`17` frontend Vitest component tests passed** (`6` files, mocked API/SSE) locally; `11` backend integration tests not run; live LLM synthesis gated on API credentials; `0` files on GitHub yet.

### 5. [Fuel Route Optimizer](https://github.com/Aritrraa/fuel-route-optimizer)
> Containerized Django highway routing and fuel-stop planning API bounded to a single external routing request per uncached trip.

- **Stack:** `Python` · `Django 6.1` · `NumPy` · `SQLite` · `OSRM / ORS` · `Leaflet` · `Docker` · `OpenAPI` · `Postman` · `GitHub Actions`
- **Engineering Contribution:** Implemented offline US city geocoding, SQL bounding-box prefiltering, NumPy equirectangular corridor snapping, and a greedy 1D gas-station solver along one OSRM/ORS route (no graph shortest-path fuel routing or AI optimization), with Docker Compose, OpenAPI 3, Postman collection, Leaflet map UI, and GitHub Actions CI.
- **Testing & Status:** **`9/9` Django unit and mocked-API tests passing** (`1.421s`); Docker image build and live OSRM browser E2E not verified.

### 6. [AI Resume Screening & Ranking System](https://github.com/Aritrraa/SDE_Intern_AI_Resume_Assignment)
> Modular Python CLI and Streamlit candidate screening pipeline combining deterministic skill scoring with optional LLM review.

- **Stack:** `Python` · `Streamlit` · `Pytest` · `GitHub API` · `Gemini / OpenAI (optional)`
- **Engineering Contribution:** Built structured resume extraction, configurable skill/experience scoring, GitHub profile enrichment, and separated CLI + Streamlit presentation modules.
- **Testing & Status:** **`53/53` unit tests passing** in isolated verification; no CI workflow configured.

### 7. [Social-to-Lead Agentic Workflow](https://github.com/Aritrraa/Social-to-Lead-Agentic-Workflow)
> Stateful LangGraph conversational agent for SaaS intent routing, local JSON RAG Q&A, and gated lead qualification.

- **Stack:** `Python` · `LangGraph` · `LangChain` · `ChatGroq` · `FastAPI` · `Pytest`
- **Engineering Contribution:** Modeled a multi-turn funnel in `LangGraph` `StateGraph` enforcing `name -> email -> platform` validation before `mock_lead_capture`, exposed via FastAPI (`POST /api/chat`), web UI, and CLI.
- **Testing & Status:** **`17/19` unit tests passing** in isolated verification (`2` test assertions currently failing on `pro` category lookup and `@nodomain.com` regex).

### 8. [QueryNest — Document RAG AI Assistant](https://github.com/Aritrraa/Query-Nest---Document-RAG_AI-Assistant)
> Multi-format document Q&A and summarization web app built with Flask, LlamaIndex `VectorStoreIndex`, and Google Gemini.

- **Stack:** `Python` · `Flask` · `LlamaIndex` (`llama-index-core`) · `Gemini Embeddings & LLM` · `PyPDF` · `python-docx` · `pandas` · `HTML / CSS / JS`
- **Engineering Contribution:** Built PDF/DOCX/XLSX parsing, `GeminiEmbedding` (`models/embedding-001`) indexing into a persisted LlamaIndex `VectorStoreIndex` (`StorageContext`), top-5 retrieval, and `Gemini 1.5 Flash` Q&A/summarization with 7 UI screenshots.
- **Testing & Status:** Verified code and screenshots; **`0` automated tests** committed.

### 9. [VoiceXChange](https://github.com/Aritrraa/AI-VOICE_TRANSLATOR) · [Live App](https://ai-voice-translator-3.onrender.com/)
> Real-time browser speech-to-speech translator supporting 9 languages via Flask, AssemblyAI, Google Translate API, and gTTS.

- **Stack:** `Python` · `Flask` · `AssemblyAI` · `deep-translator` · `gTTS` · `JavaScript` · `Web Audio API`
- **Engineering Contribution:** Implemented browser `MediaRecorder` audio upload, cloud ASR transcription (`AssemblyAI`), translation from `1` selected source language into `8` remaining target languages, and `gTTS` audio playback across 4 UI screenshots.
- **Testing & Security Status:** Live on Render (`HTTP 200`); **`0` automated tests**; `.env.local` has been untracked from `HEAD`, while prior commit history retains the historically exposed `.env.local` credential file.

---

## Experience

**AI Intern** — *Baby Dino Zenith (Remote)* · `June 2025 – August 2025`
- Fine-tuned 5+ transformer-based NLP models using Hugging Face.

**Front-End Developer Intern** — *Techplement (Remote)* · `June 2024` *(Certificate ID: `TPFED-062024260`)*
- Completed a 1-month Front-End Developer internship (`1 June 2024 – 30 June 2024`, verified via completion certificate `TPFED-062024260`).

---

## Education, Research & Certifications

- **B.Tech in Computer Science & Engineering** — Kalinga Institute of Industrial Technology (KIIT), Bhubaneswar (`2022 – 2026` · **CGPA: 8.70 / 10.0**)
- **Research Publication:** Das, A. et al. (Nov 2025). *"Crime Hotspot Prediction in Indian Districts Using Graph Attention Networks."* *Proceedings of the 26th Odisha Bigyan O Paribesh Congress*, p. 220 (Mentor: Dr. Mainak Biswas, KIIT). The paper reports 98% accuracy and 0.996 AUC compared against Random Forest and XGBoost baselines *(published conference paper only; source code is not part of public GitHub repositories and results were not independently reproduced in this audit)*.
- **Certifications:** *Generative AI Fundamentals* (IBM, Coursera) · *Machine Learning with Python* (IBM, Coursera)

---

## Contact

- **GitHub:** https://github.com/Aritrraa
- **LinkedIn:** https://www.linkedin.com/in/aritra-das-a180b4251/
- **Email:** aritradas405@gmail.com
