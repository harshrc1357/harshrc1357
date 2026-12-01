<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,50:1e3a8a,100=0f766e&height=120&section=header&text=&fontSize=0" />

<h1>
  <img src="https://readme-typing-svg.herokuapp.com?font=Sora&weight=700&size=28&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=950&lines=Hi%2C+I'm+Harsh+Chauhan+%F0%9F%91%8B;Agentic+AI+for+Fintech%2C+Healthcare+%26+Beyond;From+Startup+MVPs+to+HIPAA-Compliant+Pipelines;AI+Engineer+Shipping+to+Production%2C+Not+Just+Prototypes" alt="Typing SVG" />
</h1>

<p>
  <a href="https://www.linkedin.com/in/harshrchauhan">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:harshchauhan1357@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://harshrc1357.github.io">
    <img src="https://img.shields.io/badge/Portfolio-38BDF8?style=for-the-badge&logo=githubpages&logoColor=white" />
  </a>
</p>

<a href="https://harshrc1357.github.io">
  <img src="assets/portfolio-preview.png" width="720" alt="Preview of harshrc1357.github.io, Harsh Chauhan's portfolio website" />
</a>
<br />
<sub>Click the preview to open the live portfolio</sub>

<br />

<img src="https://komarev.com/ghpvc/?username=harshrc1357&style=flat-square&color=38bdf8" />

</div>

---

## About Me

```python
class Harsh:
    role     = "AI Engineer | Shipping Production LLM Systems"
    degree   = "M.S. Data Science · Indiana University · GPA 3.8/4.0"
    location = "Austin, TX"

    focus = [
        "Production agentic AI systems (LangChain, LangGraph, CrewAI)",
        "RAG pipelines & multi-stage retrieval (RAGAS-evaluated)",
        "Clinical & applied ML (XGBoost, SHAP, feature engineering)",
        "FastAPI backends, vector databases, cloud deployment",
        "Spec-first work with coding agents (Claude Code, Cursor, Codex) under test-gated human review",
    ]

    currently_building = "Agentic assistants and ML pipelines that hold up in production, plus tools that automate my own job search"
```

> Note: several of my repos are private (client/employer work or research still in progress) and aren't visible on this profile. Reach out if you'd like a walkthrough.

---

## Impact at a Glance

<div align="center">

| 🚀 | Metric |
|:---:|:---|
| **900+** | Active users on a production agentic assistant |
| **97%** | Cross-validated accuracy on a clinical ML model (up from 69%) |
| **89%** | Infra cost reduction from a vector-store migration |
| **0.68 → 0.92** | RAGAS context precision after a multi-stage retrieval upgrade |
| **39K+** | Patient records processed in a HIPAA-compliant pipeline |
| **15%** | Organic traffic lift from an NLP-driven SEO pipeline |

</div>

---

## Selected Private Work

*Code for these lives in private employer/research repos — not publicly linkable, but happy to walk through them.*

<table>
<tr>
<td width="50%" valign="top">

### 💸 Agentic Financial Assistant — Ticker Inc.
> Production LangGraph assistant serving 900+ active users · Founding AI Engineer, Aug 2025 – May 2026

- RAG + tool-calling across news, finance, stock, web search, and crypto data sources
- Multi-stage LangGraph retrieval (MMR, re-ranking) — RAGAS context precision **0.68 → 0.92** on a 60-query set, sub-2s end-to-end latency
- Migrated Qdrant/Cloud SQL → MongoDB Atlas — **89% lower monthly infra cost**
- Semantic chunking + asyncio ingestion cut irrelevant chunk retrieval by 40%; token-bucket rate limiting cut ingestion failures from ~12% to under 1%
- FastAPI + LangGraph on GCP Cloud Run with async REST/SSE endpoints; GitHub Actions CI/CD
- Spec-first, agent-assisted delivery (Cursor, Claude Code), merged only after CI, manual review, and cleanup

`LangGraph` `LangChain` `FastAPI` `MongoDB Atlas` `RAGAS` `GCP Cloud Run` `GitHub Actions`

</td>
<td width="50%" valign="top">

### 🦷 Clinical Caries Risk Model — Indiana University School of Dentistry
> XGBoost classification system on 39K patient records · AI/ML Research Assistant, Jan 2025 – Present

- Cross-validated accuracy improved **69% → 97%** by moving from BioClinicalBERT to XGBoost with SHAP-guided feature selection
- 40+ engineered clinical features; validated with error analysis on edge cases, learning curves, and expert-in-the-loop review
- Streamlit dashboard with real-time risk predictions and patient-level SHAP visualizations for clinicians
- LLM pipeline (Python + Azure OpenAI) for synthetic data, caries-risk classification, and class balancing, with rule-based guardrails, transactional rollback, and audit logging
- Built through a plan-then-delegate workflow with OpenAI Codex, accepted only after manual review and a 30-test suite
- SQL de-identification pipeline masking 18 PHI field types — HIPAA Safe Harbor compliant

`XGBoost` `SHAP` `Streamlit` `Azure OpenAI` `HIPAA-compliant pipelines`

</td>
</tr>
</table>

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🧭 Job Application System
> Self-hosted system that tracks applications, tailors resumes, and autofills forms

- Tracker with a calendar view and one-click AI tailoring: a resume PDF, a cover letter, and a short analysis for each job
- Two-path autofill engine (deterministic mapper first, LLM fallback) for Greenhouse, Lever, Ashby, Workday, and generic ATS forms; you review before you submit
- Chrome extension (MV3) captures postings; a chat assistant handles commands like "tailor all jobs today"
- FastAPI backend with SQLite and a Next.js dashboard, plus analytics on applications and interview rate

`Python` `FastAPI` `Next.js` `React` `SQLite` `Chrome Extension (MV3)` `OpenRouter`

[📂 Repo](https://github.com/harshrc1357/job-app-system)

</td>
<td width="50%" valign="top">

### 📬 Job Tracker
> Gmail-powered application tracker with Telegram reminders

- Reads job-related Gmail (read-only) and filters noise before any model call
- Classifies each message with an LLM (Applied, Screening, Assessment, Interview, Offer, Rejection, and more)
- Three-stage linker (thread, then employer + role, then employer) groups mail into applications and sends unclear matches to a review queue instead of guessing
- Pipeline, Applications, and Inbox screens; Telegram reminders for screening, assessment, interview, and offer mail

`Next.js` `React` `TypeScript` `PostgreSQL` `Drizzle` `Gmail API` `OpenRouter`

[📂 Repo](https://github.com/harshrc1357/job-tracker) · [🌐 Live Demo](https://job-tracker-sage-eta.vercel.app)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Multi-Agent Software Engineering System
> 4-agent CrewAI pipeline that ships working apps

- Lead / Backend / Frontend / Test agents coordinate autonomously
- Converts natural-language requirements into production-ready apps — design docs, Python modules, Gradio UI, unit tests
- Docker-sandboxed execution for safety

`CrewAI` `Python` `Docker` `Gradio` `GPT-4o` `Claude 3 Haiku`

[📂 Repo](https://github.com/harshrc1357/Multi-Agent_Software_Engineering_System)

</td>
<td width="50%" valign="top">

### ⚙️ Coder Crew — AI Code Generation System
> Autonomous multi-agent Python developer

- Architected a multi-agent CrewAI system for autonomous code generation, execution, and validation from natural-language assignments
- Python Developer agent with YAML-based config, retry mechanisms, and 30s execution timeouts
- Docker-based safe code execution end-to-end

`CrewAI` `Python` `Docker` `Gradio` `YAML`

[📂 Repo](https://github.com/harshrc1357/Coder_Crew)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 Financial Researcher — AI-Powered Research Pipeline
> 2-agent automated due diligence workflow

- Researcher + Analyst agents perform web-based company analysis and generate structured reports with executive summaries
- Real-time web data extraction via SerperDevTool, with context-passing between agents to synthesize sources into Markdown reports
- Streamlines research consistency and speed for fintech due diligence

`CrewAI` `Python` `SerperDevTool` `GPT-4o-mini` `Groq Llama 3.3`

[📂 Repo](https://github.com/harshrc1357/Financial_Researcher)

</td>
<td width="50%" valign="top">

### 📈 AI Stock Analysis & Recommendation System
> Hierarchical 4-agent investment research workflow

- Manager + 3 specialist agents identify trending companies, perform deep research, and recommend opportunities with push notifications
- Pydantic-validated structured outputs across the pipeline
- Multi-modal memory (long-term SQLite + short-term RAG + entity memory) via OpenAI embeddings to avoid duplicate recommendations and retain context

`CrewAI` `Python` `Pydantic` `GPT-4o` `RAG Memory`

[📂 Repo](https://github.com/harshrc1357/AI_Stock_Analysis_And_Recommendation_System)

</td>
</tr>
</table>

---

## Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![HTML/CSS](https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Agentic AI & LLM Orchestration**
![LangChain](https://img.shields.io/badge/LangChain-121212?style=flat-square&logo=chainlink&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A1F?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-4B5563?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)
![LangFuse](https://img.shields.io/badge/LangFuse-0A0A0A?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-6366F1?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/Anthropic_Claude-D97757?style=flat-square)

**AI Development Tools**
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square)
![OpenAI Codex](https://img.shields.io/badge/OpenAI_Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)

**ML & NLP**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-016A70?style=flat-square)
![SHAP](https://img.shields.io/badge/SHAP-8A2BE2?style=flat-square)
![SentenceTransformers](https://img.shields.io/badge/SentenceTransformers-4B5563?style=flat-square)
![spaCy](https://img.shields.io/badge/spaCy-09A3D5?style=flat-square&logo=spacy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Backend & APIs**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome_Extension_MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

**Databases & Vector Stores**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square)

**Cloud & MLOps**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Certifications**
AWS Certified Cloud Practitioner · Introduction to Model Context Protocol (Claude Academy) · Natural Language Processing with Python (DataCamp)

---

## GitHub Stats

<div align="center">
  <img src="https://ghstats.dev/api/card?username=harshrc1357&hide_border=true&hide_title=true&border_radius=9&size=compact&compact_count=4&hide=hours%2Cissues%2Cfollowers%2Cgrade%2Cweek%2Cactive_day%2Cavg%2Cprs&order=commits%2Ccontributions%2Cstreak%2Crepos%2Cstars%2Ctrend" alt="GitHub Stats Card" />
</div>


<sub>Stats powered by <a href="https://ghstats.dev">ghstats.dev</a>. PRs, and Issues are hidden since those undercount work done in private/employer repos, which is where most of my code actually lives.</sub>

---

## Let's Connect

Open to full-time roles in **AI/ML engineering** and **backend systems**.

<div align="center">

**[harshchauhan1357@gmail.com](mailto:harshchauhan1357@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/harshrchauhan)**

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,50:1e3a8a,100=0f766e&height=80&section=footer" />
