# Hi, I'm Aobo Han (Phoenix) 👋

Computer Science undergraduate at **Fudan University** (拔尖强基班), focused on **LLM Agent Engineering** and **Full-Stack Software Systems**.

I care about building AI applications that are **testable, observable, and honest about their boundaries** — backed by reproducible benchmarks, automated CI, and clean engineering trade-offs.

---

## Selected Projects

### 1. [cat-cat-cat](https://github.com/54123-phoenix/cat-cat-cat) — Fudan Campus Cat Archive, Community & Open-Set AI Platform
> Team Lead & Core Full-Stack Developer · 5-person team · Finals Entry

- **Architecture**: `React / Vite` Web + `FastAPI / SQLAlchemy` Backend + `Taro` WeChat Mini-Program + `YOLOv8m / DINOv3` open-set visual recognition.
- **Engineering & Verification**: Automated CI quality gates, Playwright E2E scenarios, `-48.3%` Web main bundle reduction (`509.79 kB → 263.55 kB`), controlled preprocessing ablations, and holdout evaluation with explicit scope boundaries.
- **Demo**: [1080p Finals Showcase Release](https://github.com/54123-phoenix/cat-cat-cat/releases/tag/v2026.12.13-finals-demo)

### 2. [agent-loop-lab](https://github.com/54123-phoenix/agent-loop-lab) — Framework-Free, Testable Python Agent Loop (`V0.1 → V0.10`)
> Independent Project · Python · FastAPI · SQLite · Docker · CI

- Built from scratch without LangChain/LangGraph across 10 incremental, documented layers:
  - Deterministic loop & explicit stop conditions (`V0.1`)
  - OpenAI Responses adapter & strict JSON Schema tool validation (`V0.2`)
  - JSONL evaluation suite, async timeouts/retries & tracing (`V0.3–V0.4`)
  - FastAPI service, SQLite append-only event history & token-budgeted `ContextManager` (`V0.5–V0.6`)
  - Session coordination, idempotency journal, side-effect-safe retries, parallel guarded tool batches, approval budgets & explicit long-term memory (`V0.7–V0.10`)

### 3. [bidding-game](https://github.com/54123-phoenix/bidding-game) — Rule-First Multi-Agent Salary Negotiation Coach
> Competition Prototype · Python · Deterministic Simulation · CI

- Multi-agent HR negotiation simulator prioritizing deterministic game state, strategy trees, and what-if analysis, with optional LLM parsing and recap generation.

### 4. [agent-collab-protocol](https://github.com/54123-phoenix/agent-collab-protocol) — Public RFC for Human–Agent Shared State
> Bilingual RFC (`EN / 简体中文`) · MIT

- Explores a minimal structured protocol (`facts`, `assumptions`, `decisions`, `open questions`, `risks`) for sharing project state across humans and multiple AI agents without dumping raw chat transcripts.

---

## Core Tech Stack

- **LLM & Agents**: Agent Loop, Tool Calling, Evaluation, Structured Memory, Multi-Agent Workflows, MCP
- **Backend & Data**: Python, FastAPI, Flask, SQLAlchemy, Pydantic, SQLite, PostgreSQL, Redis, SSE, pytest
- **Frontend & Cross-Platform**: TypeScript, React, Vite, Taro (WeChat Mini-Program), Playwright
- **Engineering**: Git, GitHub Actions CI, Docker, Linux / WSL2

---

## Current Focus

```text
Agent Loop & Guardrails → Deterministic & Live Evals → MCP / RAG → Observability → Production Deployment
```