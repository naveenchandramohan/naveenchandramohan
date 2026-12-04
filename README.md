<h1 align="center">Hi, I'm Naveen Chandramohan 👋</h1>

<p align="center">
  <a href="https://github.com/naveenchandramohan">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=560&lines=AI+%2F+LLM+Engineer;Building+Multi-Agent+RAG+Systems;Python+Backend+Developer;ML+Engineer+%E2%80%94+Embeddings+%26+Tokenizers" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=naveenchandramohan&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
</p>

---

### 🧠 About Me

- 🤖 I build **multi-agent LLM systems** for high-stakes documents: audit, compliance, legal and financial.
- 🔎 I specialise in **hybrid retrieval** (pgvector HNSW + BM25 + RRF fusion + reranking) and **evidence-grounded generation**.
- 🧮 My design principle is that *code makes every number and the model only reads text*: answers pass deterministic verifiers and evidence gates before anyone sees them.
- 🧪 I also work below the application layer: **embedding-model fine-tuning**, **tokenizer training** and **LLM data distillation**.
- ⚙️ I ship it as production Python: FastAPI services, self-hosted models on vLLM, Docker Compose.

### 🚀 Selected Work

> Most of this is in private repositories. Descriptions are kept generic.

#### 📑 Financial-Statement Analysis & Audit Assistant
A multi-agent system over corporate filings that answers financial-statement questions and writes statement reports, trial-balance analysis and audit reports, with an orchestrator, a rewriter, a composer and a **deterministic verifier**. A model claim is accepted only if its verbatim quote and numbers check out. Reports are exported to PDF and Word. A later rebuild added a 9-step pipeline, an evidence ledger, chat memory and scripted eval suites.
`FastAPI` `PostgreSQL` `Redis` `MinIO` `Docling` `PyMuPDF` `Tesseract` `Gemma` `React` `Docker`

#### 🏗️ Engineering Contract-Compliance Agent
A skill-driven agent system that checks tenders and bills of quantities against engineering rule books. It uses **hybrid retrieval** (HNSW + BM25 with glossary expansion, RRF and a reranker) and a **clause relationship graph** that tracks when a corrigendum supersedes a clause. Verdicts are recomputed in code with Decimal arithmetic and must pass six evidence gates. Model-call caps and token-reduction work keep it cheap to run.
`pgvector` `pg_search / BM25` `vLLM` `FastAPI` `SSE`

#### 🗂️ Audit Research & Drafting Assistant
Orchestrator, Researcher and Drafter agents work over an inspection-report corpus and a rules corpus. Code-enforced gates guarantee both corpora are searched when needed, and a validator checks generated audit design matrices. An earlier version gave tender documents and BOQs a chat interface with intent routing and a verifier agent.
`Multi-agent` `Prompt skills` `Opik tracing` `FastAPI`

#### ⚖️ Legal Petition Scrutiny
Processes scanned court filings with OCR and layout parsing that reads the filing's own index. An LLM proposes section-heading regexes, which run under a whitelisted grammar, and a **dynamic-programming resolver** picks the page boundaries. A vision auditor then flags filing defects behind mutation-tested code gates.
`OCR` `Layout parsing` `Vision LLM` `React + TypeScript`

#### 🧬 Embedding-Model Fine-Tuning (bge-m3)
A pipeline that turns about 740k multilingual report chunks into training triplets. An LLM generates questions and hard negatives, which are kept only if their score margin shows they are genuinely hard, and parity with the production index is checked. bge-m3 is then fine-tuned with FlagEmbedding (full or LoRA), with MLflow tracking and evaluation.
`FlagEmbedding` `sentence-transformers` `LoRA` `MLflow` `PyTorch / CUDA`

#### 🔤 Tokenizer Research & Training
A "Token Census" compares 7 production tokenizers (Gemma, Mistral, DeepSeek, OpenAI, Llama, Qwen, MiniMax) on English word coverage, with an interactive dashboard. I then trained **32k byte-level BPE tokenizers** with corpus cleaning, ASCII folding and a token-length cap.
`HF tokenizers` `transformers` `pandas` `matplotlib`

#### 📚 Legal Q&A Data Distillation
Turned LLM conversation exports on four statutes into a deduplicated Parquet Q&A dataset, then batch-generated about 1,000 evaluation questions.
`pyarrow / Parquet` `pandas`

#### 🛠️ Agentic Developer Workflow
A Claude Code and Obsidian setup in which hooks log every edit and session. A team of agents (orchestrator, backend, frontend, reviewer and contract-keeper) works from task, ADR and contract templates.

### 🛠️ Tech Stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**LLMs & ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge&logoColor=white)
![Gemma](https://img.shields.io/badge/Gemma-4285F4?style=for-the-badge&logo=google&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

**Retrieval & Documents**<br/>
![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![BM25](https://img.shields.io/badge/BM25_Hybrid_Search-555555?style=for-the-badge)
![Docling](https://img.shields.io/badge/Docling-0F62FE?style=for-the-badge)
![Tesseract](https://img.shields.io/badge/Tesseract_OCR-3C8D2F?style=for-the-badge)

**Backend & Frontend**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**DevOps & Tools**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_%2F_WSL2-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)

### 📈 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=naveenchandramohan&show_icons=true&count_private=true&include_all_commits=true&theme=github_dark&hide_border=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=naveenchandramohan&layout=compact&theme=github_dark&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=naveenchandramohan&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
</p>

---

<p align="center"><i>Most of my work lives in private repositories. Happy to talk about it!</i></p>
