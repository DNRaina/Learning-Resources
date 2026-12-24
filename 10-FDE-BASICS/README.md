# 🧭 Forward Deployed Engineer (FDE) Basics (2-Week Sprint)

[⬅️ Return to Main Directory](../README.md)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@dhruvnarayanraina-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@dhruvnarayanraina)
[![Instagram](https://img.shields.io/badge/Instagram-@dhruvtalkstech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dhruvtalkstech/)
[![1-on-1 Classes](https://img.shields.io/badge/Personalized%201--on--1%20Classes-Book%20Now-8A2BE2?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/NWaoUy4F8yxRHh5B7)
[![Cost](https://img.shields.io/badge/100%25%20Free-Verified%20Open%20Resources-brightgreen?style=for-the-badge)](#-the-100-free-curated-vault)
[![Sprint](https://img.shields.io/badge/Sprint-2%20Weeks%20(14%20Days)-blue?style=for-the-badge)](#-2-week-intensive-sprint-days-114)
[![Focus](https://img.shields.io/badge/Focus-Decomposition%20%7C%20Integrations%20%7C%20Shipping-orange?style=for-the-badge)](#-the-fde-operating-loop)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](../LICENSE)

Most software engineers work behind a clean ticket queue: well-defined specs, staged test databases, and internal teammates. **Forward Deployed Engineers (FDEs)** work at the exact opposite end of the spectrum—embedded directly with customers where requirements are vague, legacy data is broken, auth is undocumented, and a working solution matters more than an elegant abstraction.

Pioneered by Palantir ("Deltas") and now central to AI labs and high-growth startups (OpenAI, Anthropic, LangChain, YC companies), the FDE sits at the intersection of **systems engineering, product discovery, and customer execution**. This **2-week sprint** teaches the core habits, technical skills, and decomposition frameworks needed to operate like an FDE from day one—using only **100% free, live-verified** essays, docs, talks, and playlists.

> [!IMPORTANT]
> **Prerequisites:** Assumes basic **Python, SQL, REST APIs, and Git** (covered in `3-GIT-GITHUB` and `8-FASTAPI-BACKEND-FOR-AI`). FDE is not a standalone coding skill you learn from zero in 2 weeks—this sprint is the **field-execution layer** on top of your existing engineering base (problem decomposition, messy integrations, rapid prototyping, and customer delivery).

---

## 🧭 The FDE Operating Loop

```mermaid
flowchart LR
    A["1. Ambiguous Pain<br>(Vague Stakeholder Ask)"] --> B["2. Decomposition<br>(Scope, Users & Constraints)"]
    B --> C["3. 48-Hour Vertical Slice<br>(Working End-to-End Prototype)"]
    C --> D["4. Messy Integration<br>(Dirty Data, SQL, APIs & Auth)"]
    D --> E["5. Production Hardening<br>(12-Factor, Retries & Evals)"]
    E --> F["6. Core Product Loop<br>(Abstract Field Wins Back to Core)"]
    F -.-> A
```

---

## 🏛️ The 100% Free Curated Vault

### 📺 Verified Free YouTube Talks, Mock Interviews & Playlists

| Resource | Creator / Channel | What It Teaches | Direct Link |
| :--- | :--- | :--- | :--- |
| **The FDE Playbook for AI Startups (Bob McGrew)** | **Y Combinator** | How Palantir & AI startups use FDEs to do things that don't scale and turn field wins into core products | [▶️ Watch Video](https://www.youtube.com/watch?v=Zyw-YA0k3xo) |
| **FDE Technical Decomposition Mock (Full Answer)** | **YouTube** | Live walkthrough of breaking down a vague, open-ended operational problem into a buildable plan | [▶️ Watch Video](https://www.youtube.com/watch?v=rF21wyuFIkM) |
| **FDE Mock: Decomposition & The Angry Client** | **YouTube** | Handling ambiguous specs, stakeholder pushback, and rapid scoping under pressure | [▶️ Watch Video](https://www.youtube.com/watch?v=knEiqlfpV5k) |
| **What FDE Interviews Actually Test** | **YouTube** | How FDE loops differ from pure LeetCode or textbook system design | [▶️ Watch Video](https://www.youtube.com/watch?v=0DeNgIJxa_Y) |
| **Forward Deployed Engineer Interviews at LangChain** | **YouTube** | What modern AI-native companies look for in customer-facing engineers | [▶️ Watch Video](https://www.youtube.com/watch?v=rGBE-noOcIA) |
| **System Design Walkthroughs** | **Hello Interview** | Crisp architectural breakdowns for translating requirements into scalable services | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL5q3E8eRUieWtYLmRU3z94-vGRcwKr9tM) |
| **System Design Interview & Fundamentals** | **ByteByteGo** · **Gaurav Sen** | Visual distributed systems patterns (queues, caching, API gateways, rate limiting) | [▶️ ByteByteGo](https://www.youtube.com/playlist?list=PLCRMIe5FDPseVvwzRiCQBmNOVUIZSSkP8) · [▶️ Gaurav Sen](https://www.youtube.com/playlist?list=PLMCXHnjXnTnvo6alSjVkgxV-VH6EPyvoX) |
| **FastAPI for ML & Data Engineering** | **CampusX** · **DataTalks.Club** | Rapid Python API building, Docker, and real-world data pipelines | [▶️ FastAPI](https://www.youtube.com/playlist?list=PLKnIA16_RmvZ41tjbKB2ZnwchfniNsMuQ) · [▶️ Data Eng](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb) |

### ✍️ Essential Written Essays & Technical References

| Topic | Title | Author / Source |
| :--- | :--- | :--- |
| **FDE Culture & Reality** | [Understanding Forward Deployed Engineering](https://www.barry.ooo/posts/fde-culture) | Barry McCardel |
| **Working with Customers** | [Design Partners](https://www.barry.ooo/posts/design-partners) | Barry McCardel |
| **Industry Demand** | [What Are Forward Deployed Engineers, and Why Are They So in Demand?](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers) | The Pragmatic Engineer |
| **Scoping & Design Docs** | [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) | Malte Ubl |
| **Production Hygiene** | [The Twelve-Factor App](https://12factor.net/) | Heroku / Open Standard |
| **Auth & Integrations** | [OAuth 2.0 Specification & Guides](https://oauth.net/2/) | OAuth.net |
| **Fast Local Data Wrangling** | [DuckDB Documentation](https://duckdb.org/docs/stable/) · [Pydantic v2 Docs](https://docs.pydantic.dev/latest/) | DuckDB · Pydantic |
| **System Design Reference** | [The System Design Primer](https://github.com/donnemartin/system-design-primer) | Donne Martin |
| **AI Field Execution** | [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) · [Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) | Anthropic · Hamel Husain |

---

## 🗓️ 2-Week Intensive Sprint (Days 1–14)

> **Daily Commitment (~2.5 hours/day):** An FDE wins on **speed to clarity** and **reliability under messy conditions**. Do not spend two weeks reading—scope a real problem on Day 3 and ship working code against it every day.

### 🚀 Week 1: Mindset, Problem Decomposition & Messy Integrations

#### 📅 Days 1–2: The FDE Model — "Devs vs. Deltas" & Design Partners
Understand why FDEs are *not* slide-deck consultants and *not* traditional ticket-takers—and why customer proximity is an unfair product advantage.
- **Read:**
  - 📄 [Understanding Forward Deployed Engineering — Barry McCardel](https://www.barry.ooo/posts/fde-culture)
  - 📄 [Design Partners — Barry McCardel](https://www.barry.ooo/posts/design-partners)
  - 📄 [What Are Forward Deployed Engineers, and Why Are They So in Demand? — Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers)
- **Watch:**
  - 🎥 [The FDE Playbook for AI Startups with Bob McGrew — Y Combinator](https://www.youtube.com/watch?v=Zyw-YA0k3xo)
  - 🎥 [What FDE Interviews Actually Test](https://www.youtube.com/watch?v=0DeNgIJxa_Y)

#### 📅 Days 3–4: Ambiguity-to-Spec — Technical Decomposition & 1-Page RFCs
A customer never asks for *"a two-stage retrieval pipeline with async webhook ingestion."* They say: *"Our support team spends 4 hours a day digging through PDFs and tickets."* Your job is to decompose that sentence into users, data sources, constraints, and a **Week-1 deliverable**.
- **Read:**
  - 📄 [Design Docs at Google — Malte Ubl](https://www.industrialempathy.com/posts/design-docs-at-google/) *(Focus on Goals, Non-Goals, Context, and Trade-offs—keep it to 1 page).*
- **Watch:**
  - 🎥 [FDE Technical Decomposition Mock (Full Answer)](https://www.youtube.com/watch?v=rF21wyuFIkM)
  - 🎥 [The FDE Mock Interview — Decomposition & Angry Client](https://www.youtube.com/watch?v=knEiqlfpV5k)
- **Drill:** Pick a messy operational scenario (e.g., hospital bed triage, logistics ETA delays, or insurance claims). Write a 1-page RFC defining: (1) target persona, (2) exact data inputs, (3) non-goals, and (4) the smallest vertical slice you can ship in 48 hours.

#### 📅 Days 5–6: Messy Data Wrangling, Schemas & Enterprise Auth
Customer data arrives as malformed CSVs, inconsistent JSON webhooks, and undocumented REST APIs behind OAuth 2.0 or expiring API tokens.
- **Read & Practice:**
  - 📖 [DuckDB Docs](https://duckdb.org/docs/stable/) *(Query dirty CSVs, Parquet, and JSON directly with SQL in milliseconds—no heavy warehouse setup).*
  - 📖 [Pydantic v2 Validation](https://docs.pydantic.dev/latest/) *(Enforce strict schemas at ingestion boundaries so bad upstream rows fail loudly with clear errors).*
  - 📖 [OAuth 2.0 Basics](https://oauth.net/2/) *(Authorization Code, Client Credentials for machine-to-machine sync, and token refresh flows).*
- **Watch:**
  - 🎥 [DataTalks.Club: Data Engineering Zoomcamp (Ingestion & SQL Modules)](https://www.youtube.com/playlist?list=PL3MmuxUbc_hJed7dXYoJw8DoCuVHhGEQb)

#### 📅 Day 7: Week 1 Checkpoint — The 48-Hour Vertical Slice
- **🛠️ Build:** Take your Day 3–4 RFC and ship an ugly-but-working **end-to-end vertical slice** using FastAPI + DuckDB/SQLite:
  - Ingests a real messy public dataset (CSV/JSON with nulls and bad types).
  - Validates and cleans it with Pydantic.
  - Exposes 2 working endpoints (`/ingest`, `/query`) with interactive `/docs` ready to demo to a non-technical stakeholder.

---

### ⚡ Week 2: Production Hardening, AI Deployment & Customer Execution

#### 📅 Days 8–9: 12-Factor Hygiene, Retries & System Design Under Constraints
Prototypes die in customer environments due to hardcoded secrets, silent timeouts, and unretried network blips.
- **Read:**
  - 📖 [The Twelve-Factor App](https://12factor.net/) *(Config in env vars, stateless processes, logs as event streams, dev/prod parity).*
  - 💻 [The System Design Primer](https://github.com/donnemartin/system-design-primer)
- **Watch:**
  - 🎥 [Hello Interview: System Design Walkthroughs](https://www.youtube.com/playlist?list=PL5q3E8eRUieWtYLmRU3z94-vGRcwKr9tM)
  - 🎥 [CampusX: FastAPI for Machine Learning (Docker & Deployment)](https://www.youtube.com/playlist?list=PLKnIA16_RmvZ41tjbKB2ZnwchfniNsMuQ)
- **Drill:** Containerize your Day 7 app with Docker, move all secrets to `.env`, add exponential-backoff retries + idempotency keys on `/ingest`, and return structured error payloads.

#### 📅 Days 10–11: Deploying AI Workflows in Customer Environments
Enterprise AI deployments rarely fail because the LLM is weak—they fail because retrieval is noisy, latency is too high, or nobody measured accuracy before launch.
- **Read:**
  - 📄 [Building Effective AI Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents) *(Why simple workflows beat over-engineered agent loops in customer deployments).*
  - 📄 [A Field Guide to Rapidly Improving AI Products — Hamel Husain](https://hamel.dev/blog/posts/field-guide/) *(Error analysis and logging real user traces).*
- **Watch:**
  - 🎥 [Forward Deployed Engineer Interviews at LangChain](https://www.youtube.com/watch?v=rGBE-noOcIA)

#### 📅 Days 12–13: Live Demos, Stakeholder Pushback & Product Feedback Loops
An FDE's leverage comes from two conversations: showing a customer something concrete early, and telling the core engineering team which custom hack should become a first-class platform feature.
- **Drill 1 (Mock Decomposition):** Time yourself for 30 minutes on a fresh prompt (*"A regional bank wants to automate compliance document review"*). Practice asking 5–7 sharp clarifying questions before drawing a single box.
- **Drill 2 (Core Product Memo):** Write a half-page "Field-to-Core" memo from your Week 1–2 project identifying what was *customer-specific config* vs. what *reusable primitive* belongs in the core product.

#### 📅 Day 14: Final Capstone — Customer-Ready Field Deployment
- **🎓 Ship Your Capstone:** Package your work into a clean GitHub repo structured like a real field engagement:
  1. **`docs/RFC.md`:** 1-page decomposition of the operational problem, constraints, and non-goals.
  2. **Working Integration + API:** Clean ingestion of messy data, Pydantic validation, Dockerized FastAPI service, and a minimal UI or CLI demo script.
  3. **`docs/FIELD_TO_CORE.md`:** Post-deployment memo detailing metrics, edge cases discovered, and reusable abstractions to feed back into core engineering.

---

## 📋 Quick Copy-Paste 14-Day Checklist

| Days | Focus Area | Deliverable / Verification |
| :---: | :--- | :--- |
| **Days 1–2** | **FDE Mindset & Model** | Understand Devs vs. Deltas, Design Partners & AI field loops |
| **Days 3–4** | **Decomposition & RFCs** | 1-page RFC turning a vague business problem into a 48h scope |
| **Days 5–6** | **Messy Data & Auth** | DuckDB + Pydantic ingestion pipeline + OAuth 2.0 flow notes |
| **Day 7** | **Vertical Slice Demo** | Working end-to-end prototype on real dirty data |
| **Days 8–9** | **12-Factor & System Design** | Dockerized app with env config, retries, and clean error handling |
| **Days 10–11** | **AI Field Deployment** | Simple workflow/RAG layer + trace logging & error analysis |
| **Days 12–13** | **Mocks & Feedback Loop** | Timed 30-min decomposition drill + Field-to-Core memo |
| **Day 14** | **Capstone Ship** | GitHub repo with `RFC.md`, Dockerized demo & `FIELD_TO_CORE.md` |

---

<div align="center">

Maintained by [DNRaina](https://github.com/DNRaina)

</div>
