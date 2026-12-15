# Alireza Madadi

**AI engineer building production LLM systems, agent platforms, and applied machine-learning products.**

I have **7+ years of programming experience**. I started in backend development (Django and Django REST Framework) and algorithmic trading bots (MQL5), then moved my focus to machine learning, deep learning, and large language models. Today I build complete AI products end to end: agent runtimes, retrieval and memory, document and speech pipelines, billing and payments, and the operational layer that keeps them running reliably.

I design the interfaces I own to be **accessibility-first**: keyboard-only operation, semantic structure, and a text equivalent for every visual or spatial state.

---

## What I'm building now

### Pishkar — production Telegram AI assistant platform

**I am the founder of Pishkar**, a private, production-used platform that turns Telegram into a workspace for AI assistants. Each assistant is its own Telegram bot with its own persona, model, tools, workspace, and memory; the main bot manages accounts, credits, plans, OCR, speech, and support. I have designed and built the product end to end, from the turn engine and data model to payments, deployment, and security isolation.

**Selected engineering highlights**

- **Multi-tenant agent runtime:** dedicated agent bots managed by one supervisor bot; per-owner workspaces, encrypted bot tokens, per-conversation session locks, and strict user/agent scoping in every query.
- **LLM orchestration:** provider-pinned OpenRouter routing and prompt caching, segmented long runs with compact hand-offs, token/dollar budgets checked before requests, live mid-run message queues, stop controls, and a single classified turn engine used by chat, schedules, and background jobs.
- **Memory and retrieval:** three-tier scoped memory with model-assisted selection, hybrid document retrieval on PostgreSQL/pgvector (vectors + Persian-normalized trigram search, fused by rank) with HyDE query expansion and per-agent access gates, full-text history search, and rolling session compaction.
- **Document and OCR pipeline:** scanned PDF and book ingestion, Persian text layout and spread handling, per-page resumable OCR with checkpointed billing, page/confidence reports, and structured Word/PDF/book exports.
- **Speech services:** speech-to-text, transcription and class/meeting notes with resumable checkpoints, and text-to-speech, all metered through the same wallet and quota system.
- **Wallet, plans, and payments:** grain-based billing ledger, subscription plans, payment rails for card-to-card (bank-SMS verification) and USDT (TRC20/BEP20), invoices, manual review flows, referrals, and promotional codes.
- **Learning tools:** file/source-based exam generation, interactive quizzes, shareable quiz links with immutable snapshots, flashcards, and study-plan skills.
- **Sandboxed tools and MCP:** native tools, skills and domain packs, MCP registry discovery with explicit approval and probing, per-user OS accounts for shell execution, authenticated egress proxy, and a per-user network kill switch.
- **Operations:** async workers on Redis/ARQ, Alembic migrations, Docker Compose stacks, health checks and alerts, encrypted backups, rate-limited webhooks, structured redacted logs, and a 1,300+ case non-live automated test suite.

**Stack:** Python 3.12, Pydantic-AI, aiogram, SQLAlchemy, Alembic, PostgreSQL + pgvector, Redis + ARQ, aiohttp, Docker, OpenRouter.

**Try Pishkar on Telegram:** [@pishkar_cloud_bot](https://t.me/pishkar_cloud_bot)

**Consulting for individuals and organizations**

We are ready to advise individuals as well as small and large businesses on improving their personal and organizational productivity with AI — from choosing the right use cases to implementing and maintaining practical systems.

*(Private commercial repository; the source code is not public.)*

### Pishkar Labs — open-source, accessibility-first living worlds

An open-source TypeScript engine (**AGPL-3.0-or-later**, v0.1 in active development) that lets an AI agent build, run, and remember living 3D worlds from a natural-language description. It is designed so screen-reader and keyboard users can do everything without a mouse, with graphics and sound as optional enhancements rather than requirements.

**Selected engineering highlights**

- **Agent-authored, rule-checked worlds:** a model proposes a strict JSON chapter; schemas, rule checks, and deterministic simulation decide what actually happens. The model never executes code or fetches arbitrary URLs.
- **Deterministic core:** a browser-independent engine for movement, collision, reach, ownership, carried tools, doors, seats, altitude, timed beats, character paths, effects, and replayable saves. Replaying a save never calls the model.
- **Accessible interface:** semantic landmarks, live-region announcements, alert errors, focus management, full keyboard play, slash commands, a text status line, and a guaranteed non-visual path through every flow.
- **3D and spatial audio:** Three.js/WebGL rendering with a software 2D fallback, Web Audio HRTF spatial cues, locally synthesized signal visualization, reduced-motion support, and optional local speech or server-side narration.
- **Verified teaching solvers:** free fall and projectile motion, Ohm's law and resistor networks, heat and phase change, pH, surface runoff, plant growth, and race dynamics, each with explicit input domains and reference tests.
- **Safety and cost boundaries:** server-only credentials, loopback-only paid routes, strict input/output validation, request deduplication, shared trial-credit ledger with atomic reservations, and a Content Security Policy.
- **Accounts and external agents:** optional local accounts and Telegram OpenID Connect, PostgreSQL world storage, optimistic revisions, and short-lived scoped grants that let an external agent observe a world or submit reviewed proposals.
- **Verified test stack:** strict TypeScript, Vitest unit/integration tests, Playwright browser and built-artifact tests, axe-core accessibility checks, and GitHub Actions CI.

**Stack:** TypeScript, React 19, Vite, Three.js, Web Audio API, Fastify, PostgreSQL, Ajv, OpenID Connect, Vitest, Playwright, axe-core.

[Explore Pishkar Labs on GitHub](https://github.com/Alireza-Madadi/pishkar_labs)

---

## Core capabilities

- **LLM and agent systems** — tool calling, structured outputs, MCP integration, sub-agents, prompt caching, provider pinning, budget enforcement, durable long-running work, deterministic replay.
- **Retrieval and memory** — hybrid vector + trigram/full-text retrieval (RRF fusion), pgvector, scoped knowledge stores, session compaction, document RAG.
- **Statistics and machine learning** — exploratory data analysis, hypothesis testing, data cleaning and feature engineering, clustering (K-Means, DBSCAN), regression and classification with linear models, tree ensembles, XGBoost, and CatBoost; leakage-safe validation and target encoding.
- **Deep learning and NLP** — PyTorch, TensorFlow/Keras, Hugging Face Transformers, parameter-efficient fine-tuning with LoRA/PEFT, recurrent networks with attention, CNN transfer learning, TF-IDF baselines, and evaluation of text, tabular, and video models.
- **Data engineering** — pandas, NumPy, SciPy, SQLAlchemy, Alembic, PostgreSQL, Redis, geospatial/UTM features, Persian text processing.
- **Backend and platform** — multi-bot services, background queues, multi-tenant ownership, OS-level sandboxing, authenticated egress control, payment ledgers, idempotency, Docker, CI.
- **Accessible product engineering** — accessible, semantic, keyboard-first interfaces with ARIA, focus management, Persian text support, and bilingual Persian/English UX.

## Tech Toolbox

<p align="left">
  <strong>Languages</strong><br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
</p>

<p align="left">
  <strong>AI and Machine Learning</strong><br>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/Transformers-8A2BE2?style=for-the-badge&logo=huggingface&logoColor=white" alt="Transformers">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy">
  <img src="https://img.shields.io/badge/XGBoost-0066FF?style=for-the-badge" alt="XGBoost">
  <img src="https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logoColor=black" alt="CatBoost">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="left">
  <strong>LLM and Agent Engineering</strong><br>
  <img src="https://img.shields.io/badge/OpenRouter-1F2937?style=for-the-badge&logo=openrouter&logoColor=white" alt="OpenRouter">
  <img src="https://img.shields.io/badge/Pydantic--AI-A9203D?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic-AI">
  <img src="https://img.shields.io/badge/MCP-6B4FBB?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol">
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector">
  <img src="https://img.shields.io/badge/aiogram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="aiogram">
  <img src="https://img.shields.io/badge/aiohttp-2C5BB4?style=for-the-badge&logo=aiohttp&logoColor=white" alt="aiohttp">
</p>

<p align="left">
  <strong>Backend and Infrastructure</strong><br>
  <img src="https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white" alt="Fastify">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/Alembic-6BA539?style=for-the-badge" alt="Alembic">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

<p align="left">
  <strong>Testing</strong><br>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright">
</p>

<p align="left">
  <strong>Earlier Experience</strong><br>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/DRF-A30000?style=for-the-badge&logo=django&logoColor=white" alt="Django REST Framework">
  <img src="https://img.shields.io/badge/MQL5-1E3A8A?style=for-the-badge" alt="MQL5">
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium">
  <img src="https://img.shields.io/badge/Pygame-2C2D72?style=for-the-badge" alt="Pygame">
</p>

---

## Background

- **7+ years of programming experience**, moving from backend development and algorithmic trading to production LLM systems and applied machine learning.
- **End-to-end product engineering** — from data pipelines and model evaluation to APIs, bots, deployment, security, and operations.
- **Applied statistics, machine learning, and deep learning** — hands-on experience across the full workflow: exploratory analysis, statistical testing, feature engineering, model training, tuning, and evaluation.
- **Accessibility engineering** — building accessible, semantic, keyboard-first interfaces and text-first experiences.
- **Accessibility consulting — Fidibo:** collaborated voluntarily with Fidibo as an accessibility consultant for their app.
- **Founder of Pishkar** — designing, building, and operating a production Telegram AI assistant platform.
- **Current status:** available for requests from companies, organizations, and individuals for consulting, implementation, or improvement of AI-based systems.

---

## Contact

- **LinkedIn:** [linkedin.com/in/madadi-alireza](https://www.linkedin.com/in/madadi-alireza)
- **Email:** [alireza0x07@gmail.com](mailto:alireza0x07@gmail.com)
