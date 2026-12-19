# Hi, I'm Charlie Wong

Software & AI Engineer based in **Hong Kong** (`BEng Information Engineering`, City University of Hong Kong).

I come from a day-to-day software engineering background (~1.5 years shipping features, debugging production issues, and hardening enterprise repositories) and now focus on building **practical on-premise AI systems** — local LLM deployment, hybrid RAG, multi-class email classification, and the evaluation loops that verify whether they actually work on real hardware.

---

### Selected Public Projects

| Project | What It Does | Stack |
| --- | --- | --- |
| **[MarketPulse](https://github.com/charliewwww/Financial_analysis_fyp)** | Multi-agent financial intelligence & evaluation platform — 4 specialist LangGraph analysts, ticker-scoped ChromaDB RAG, server-side parallel batch engine (`24` model slots / `512` I/O threads), numerical anti-hallucination validator, and point-in-time US (`SPY`) & HK (`.HK` / `^HSI`) outcome resolution. | `Python` · `FastAPI` · `Next.js 16` · `LangGraph` · `ChromaDB` · `SQLAlchemy` |
| **[DESK](https://github.com/charliewwww/desk-news)** | Zero-dependency, local-first bilingual (`EN / 繁體中文`) magazine news front page with deterministic geo-affinity ranking, URL/image normalization, and a grounded plain-language summary schema. | `Python stdlib` · `HTML / CSS` |

### Recent Production Work *(Closed Source)*
- **On-Premise Bilingual Email Classification & Hybrid RAG:** Built, shipped to production (Sep 2026), and actively maintain a locally hosted email triage system for a Hong Kong government department — **>84% F1 across 33 subject-matter classes** and **>94% accuracy on email-nature prediction**, guided by run-statistics evaluation loops and local model/inference-engine benchmarking.
- **Enterprise Security Remediation:** Cleared all critical and high-severity findings across **20+ repositories** for a major Hong Kong NGO across **Aqua** (container scanning), **Black Duck** (SCA), and **Fortify** (SAST), using AI agents to assist with test generation and dependency upgrades.

---

### Core Stack

- **Languages:** Python, TypeScript / JavaScript, SQL, Java
- **Applied AI & Evals:** Hybrid RAG (sparse + dense retrieval), On-Premise Model Deployment, Multi-Class Text Classification, LangGraph, ChromaDB, Ollama / OpenRouter, LLM-as-Judge & Point-in-Time Evaluation
- **Backend & Infra:** FastAPI, Pydantic v2, SQLAlchemy (async), PostgreSQL, SQLite (WAL), Docker, GitLab CI/CD
- **Security Tooling:** Aqua, Black Duck (SCA), Fortify (SAST)
- **Spoken Languages:** Cantonese (native) · English (professional) · Mandarin (business) · Japanese (elementary)

---

[LinkedIn](https://www.linkedin.com/in/thcharlie23/) · Hong Kong
