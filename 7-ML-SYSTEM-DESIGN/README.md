# ⚙️ Machine Learning System Design

[⬅️ Return to Main Directory](../README.md)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@dhruvnarayanraina-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@dhruvnarayanraina)
[![Instagram](https://img.shields.io/badge/Instagram-@dhruvtalkstech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dhruvtalkstech/)
[![1-on-1 Classes](https://img.shields.io/badge/Personalized%201--on--1%20Classes-Book%20Now-8A2BE2?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/NWaoUy4F8yxRHh5B7)
[![Cost](https://img.shields.io/badge/100%25%20Free-Verified%20Open%20Resources-brightgreen?style=for-the-badge)](#-part-i--free-video-courses--youtube-playlists)
[![Focus](https://img.shields.io/badge/Focus-Production%20ML%20%26%20Architecture-blue?style=for-the-badge)](#-the-anatomy-of-a-production-ml-system)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](../LICENSE)

Most machine learning models fail long before gradient descent begins—and the ones that survive training usually break in production. In a notebook, accuracy is a static score on a clean CSV. In the real world, accuracy is a moving target negotiated under strict latency budgets, skewed feature pipelines, silent data drift, and shifting user feedback loops.

**ML System Design** is the discipline of bridging that gap. It is not about memorizing neural architectures; it is about knowing when a simple heuristic beats a transformer, how to narrow ten million items down to ten in fifty milliseconds, why offline metrics lie, and how to build pipelines that heal when the world changes underneath them.

Every resource below—lectures, playlists, and engineering essays—is **100% free** and **live-verified**.

---

## 🧭 The Anatomy of a Production ML System

```mermaid
flowchart LR
    A["1. Problem Framing<br>Objective, Constraints & Heuristics"] --> B["2. Data & Feature Layer<br>Batch Pipelines, Streaming & Feature Stores"]
    B --> C["3. Retrieval & Ranking<br>Candidate Generation -> Scoring -> Re-ranking"]
    C --> D["4. Model Serving<br>Latency Budgets, Batching & Fallbacks"]
    D --> E["5. Validation & Rollout<br>Offline Evals, Shadow Mode & A/B Tests"]
    E --> F["6. Observability & Drift<br>Covariate Shift, Label Delay & Retraining"]
    F -.-> B
```

---

## 🎬 Part I — Free Video Courses & YouTube Playlists

If you want structured instruction before diving into architectural essays, start with these five free playlists. Together they cover the full arc: academic systems research, end-to-end MLOps, real-world interview walkthroughs, and modern LLM infrastructure.

| Playlist / Series | Creator | Why Watch It | Link |
| :--- | :--- | :--- | :--- |
| **Full Stack Deep Learning (2022)** | **The Full Stack** | The gold-standard course on lifecycle thinking: when to use ML, data management, troubleshooting, testing, and deployment (18 videos) | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL1T8fO7ArWleMMI8KPJ_5D5XSlovTW_Ur) |
| **MLOps Zoomcamp** | **DataTalks.Club** | Hands-on engineering from scratch: experiment tracking (MLflow), orchestration, model registries, deployment, and drift monitoring (43 videos) | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL3MmuxUbc_hIUISrluw_A7wDSmfOhErJK) |
| **ML System Design Walkthroughs** | **Hello Interview** | Sharp, interview-ready architectural breakdowns of real problems—Bot Detection, Harmful Content Moderation, and Embeddings | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL5q3E8eRUieVx_cUnx-pFiIi4b04RvKgB) |
| **Stanford MLSys Seminars** | **Stanford University** | Nearly 100 talks by infrastructure pioneers (Chip Huyen, Matei Zaharia, Marco Tulio Ribeiro) on scaling, serving, and reliability | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PLSrTvUm384I9PV10koj_cqit9OfbJXEkq) |
| **LLM Bootcamp (Spring 2023)** | **The Full Stack** | Bridges classic ML systems into modern GenAI: LLMOps, retrieval, evaluation, and user-facing language architectures (11 videos) | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL1T8fO7ArWleyIqOy37OVXsP4hFXymdOZ) |

### 🎯 Targeted Video Deep Dives Worth Bookmarking
- **System Design Case Studies:** [Bot Detection Walkthrough](https://www.youtube.com/watch?v=wI4L11EoW3I) · [Harmful Content Detection & Moderation](https://www.youtube.com/watch?v=9KUC_nHydZg) · [Embeddings for ML Interviews](https://www.youtube.com/watch?v=zColCgWc3NY) *(Hello Interview)*
- **First-Principles Systems Talk:** [Chip Huyen on ML Systems Design (Stanford MLSys)](https://www.youtube.com/watch?v=A-XzM9tbcY0)
- **Visual System Architecture:** [ByteByteGo AI & Systems Playlist](https://www.youtube.com/playlist?list=PLCRMIe5FDPse83estfxg_d6bF5ALh77Yq) *(10 concise visual breakdowns)*
- **CI/CD & Pipelines:** [Krish Naik MLOps Pipelines](https://www.youtube.com/playlist?list=PLZoTAELRMXVOjS7KXQK3DAj7ER6LT2fEO) & [DataTalks.Club MLOps Zoomcamp Repo](https://github.com/DataTalksClub/mlops-zoomcamp)

---

## ✍️ Part II — The Written Canon (Engineering Blogs & Open Guides)

Great ML systems engineers read more than they watch. These essays are dense, battle-tested, and free of hype. Read them slowly—each one compresses years of production scars into a single sitting.

### 1. Framing, Simplicity & First Principles
Before choosing a loss function or provisioning GPUs, learn how to decide whether a problem needs machine learning at all—and how to design the simplest system that compounds over time.

- 📄 [**Rules of Machine Learning**](https://developers.google.com/machine-learning/guides/rules-of-ml) — *Google Developers (Martin Zinkevich)*  
  Forty-three timeless engineering rules. Rule #1 still catches half the industry off-guard: *Don't be afraid to launch a product without machine learning.*
- 📖 [**Stanford CS 329S: Machine Learning Systems Design**](https://stanford-cs329s.github.io/) — *Chip Huyen*  
  The complete syllabus and lecture notes behind the modern ML systems curriculum, paired with her free open-source [ML Systems Design Booklet](https://github.com/chiphuyen/machine-learning-systems-design) and [DMLS Companion Resources](https://github.com/chiphuyen/dmls-book).
- 📖 [**Made With ML**](https://madewithml.com/) — *Goku Mohandas*  
  A clean, code-first blueprint covering the entire production lifecycle: product design, data validation, distributed training, testing, and CI/CD.
- 📖 [**ML Ops: Machine Learning Operations**](https://ml-ops.org/) — *INNOQ*  
  A crisp reference on end-to-end ML architecture, separating data pipelines, model training, serving infrastructure, and governance.

---

### 2. Discovery, Retrieval & Two-Stage Ranking
Search, feeds, and recommender systems are the backbone of consumer ML—and the most common interview domain. They almost always converge on the same pattern: a fast, coarse **retrieval** funnel followed by a rich, precision-focused **ranking** stack.

- 📄 [**System Design for Recommendations and Search**](https://eugeneyan.com/writing/system-design-for-discovery/) — *Eugene Yan*  
  The clearest mental model on the internet for large-scale discovery: the 2×2 matrix of *online vs. offline* and *candidate retrieval vs. ranking*.
- 📄 [**Search: Query Matching via Lexical, Graph, and Embedding Methods**](https://eugeneyan.com/writing/search-query-matching/) — *Eugene Yan*  
  How production search engines bridge the vocabulary gap between messy user queries and structured catalogs.
- 📄 [**Patterns for Personalization in Recommendations and Search**](https://eugeneyan.com/writing/patterns-for-personalization/) — *Eugene Yan*  
  A comparative tour from multi-armed bandits and two-tower embeddings to sequence models and graph personalization.
- 📄 [**Real-Time Machine Learning for Recommendations**](https://eugeneyan.com/writing/real-time-recommendations/) — *Eugene Yan*  
  When batch recommendations go stale, how real-time session signals close the loop—and how to build an MVP without over-engineering.
- 📖 [**Recommendation Systems Guide**](https://developers.google.com/machine-learning/recommendation) — *Google Developers*  
  A structured walkthrough of candidate generation, matrix factorization, deep retrieval, and re-ranking objectives.
- 📄 [**What Are Embeddings?**](https://vickiboykis.com/what_are_embeddings/) — *Vicki Boykis*  
  An accessible, technically honest deep dive into the representation layer powering almost every modern retrieval system.

---

### 3. Real-Time ML, Streaming & Feature Platforms
Batch predictions are easy until user intent expires in thirty seconds. Moving to real-time inference forces you to solve **training-serving skew**, feature freshness, and streaming state.

- 📄 [**Real-Time Machine Learning: Challenges and Solutions**](https://huyenchip.com/2022/01/02/real-time-machine-learning-challenges-and-solutions.html) — *Chip Huyen*  
  Separates the two halves of real-time ML—online predictions vs. continual learning—and maps out the infrastructure needed for each.
- 📄 [**Introduction to Streaming for Data Scientists**](https://huyenchip.com/2022/08/03/stream-processing-for-data-scientists.html) — *Chip Huyen*  
  Why event streams, tumbling/sliding windows, and Kafka-style backbones matter when static SQL tables can no longer keep up.
- 📄 [**Self-Serve Feature Platforms: Architectures and APIs**](https://huyenchip.com/2023/01/08/self-serve-feature-platforms.html) — *Chip Huyen*  
  How mature teams unify offline training features and low-latency online feature stores without duplicating feature logic.
- 📄 [**Why Data Scientists Shouldn't Need to Know Kubernetes**](https://huyenchip.com/2021/09/13/data-science-infrastructure.html) — *Chip Huyen*  
  A sharp perspective on platform abstractions: where data science ends and infrastructure should take over.

---

### 4. Production Case Studies from Tech Engineering Blogs
Theory settles once you see how real teams handle billions of daily predictions, cold-start items, and multi-objective trade-offs.

- 📄 [**Powered by AI: Instagram's Explore Recommender System**](https://ai.meta.com/blog/powered-by-ai-instagrams-explore-recommender-system/) — *Meta AI*  
  A textbook walkthrough of a three-stage industrial funnel: two-tower candidate generation, multi-task neural ranking, and diversity/integrity re-ranking.
- 📄 [**News Feed Ranking, Powered by Machine Learning**](https://engineering.fb.com/2021/01/26/ml-applications/news-feed-ranking/) — *Engineering at Meta*  
  How a multi-billion-user feed balances engagement signals, explicit surveys, and real-time latency constraints.
- 📄 [**How We Built It: Stripe Radar**](https://stripe.com/blog/how-we-built-it-stripe-radar) — *Stripe Engineering*  
  An iconic case study in real-time fraud detection under millisecond latency budgets, delayed labels, and adversarial shift.
- 📄 [**Netflix Research — Machine Learning & Recommendations**](https://research.netflix.com/research-area/machine-learning) — *Netflix Research*  
  Papers and systems architecture on personalization, bandits, causal inference, and large-scale ranking.
- 📚 [**Applied ML: Papers & Engineering Blogs Archive**](https://github.com/eugeneyan/applied-ml) — *Eugene Yan*  
  The single best curated index of production ML engineering posts from Netflix, Airbnb, DoorDash, LinkedIn, Uber, and Spotify, sorted by domain.

---

### 5. Reliability, Drift, Testing & GenAI System Design
Deployment is day one, not the finish line. Models rot quietly when data shifts—and modern LLM applications introduce an entirely new layer of latency, cost, and evaluation constraints.

- 📄 [**Data Distribution Shifts and Monitoring**](https://huyenchip.com/2022/02/07/data-distribution-shifts-and-monitoring.html) — *Chip Huyen*  
  Covariate shift, label shift, concept drift, and how to separate genuine world changes from silent upstream data bugs.
- 📖 [**Testing and Debugging in Machine Learning**](https://developers.google.com/machine-learning/testing-debugging) — *Google Developers*  
  Practical checklists for isolating silent gradient bugs, data leakage, and production regressions.
- 📄 [**Building a Generative AI Platform**](https://huyenchip.com/2024/07/25/genai-platform.html) — *Chip Huyen*  
  The reference architecture for production LLM systems: context construction, guardrails, model routers, caching, and observability.
- 📄 [**Common Pitfalls When Building Generative AI Applications**](https://huyenchip.com/2025/01/16/ai-engineering-pitfalls.html) — *Chip Huyen*  
  Why demos mislead, where latency hides, and how evaluation discipline separates toys from products.
- 📄 [**Patterns for Building LLM-Based Systems & Products**](https://eugeneyan.com/writing/llm-patterns/) — *Eugene Yan*  
  Seven battle-tested engineering patterns: evals, RAG, fine-tuning, caching, guardrails, defensive UX, and user feedback collection.
- 📄 [**Improving Recommendation Systems & Search in the Age of LLMs**](https://eugeneyan.com/writing/recsys-llm/) — *Eugene Yan*  
  Where classic two-tower retrieval meets semantic IDs, multimodal understanding, and LLM-powered ranking.

---

## 🧩 Part III — The 6-Step Framework (For Production & Interviews)

Whether you are scoping a new product at work or standing in front of a whiteboard during a staff ML interview, structure every design around these six decisions in order:

```
Clarify & Frame  ──▶  Metrics (Offline + Online)  ──▶  Data & Features  ──▶  Model & Loss  ──▶  Serving & Scale  ──▶  Monitor & Iterate
```

| Step | Key Questions to Answer Clearly |
| :--- | :--- |
| **1. Problem Framing** | What is the business objective? What are the latency, throughput, and privacy constraints? Can a rule-based baseline ship first? |
| **2. ML Formulation & Metrics** | Classification, ranking, or regression? What offline proxy metric (AUC, NDCG, Recall@K) aligns with the online business KPI (CTR, retention, revenue)? |
| **3. Data & Feature Engineering** | Where do labels come from (explicit vs. implicit, delayed labels, negative sampling)? Which features are batch vs. real-time, and how do you avoid leakage? |
| **4. Modeling & Loss Design** | Start with a strong baseline (logistic regression / GBDT / two-tower) before complex deep architectures. What is the exact training objective? |
| **5. Serving & Scalability** | Batch pre-computation vs. real-time inference? How do you hit P99 latency (ANN vector search, caching, quantization, distillation, fallback models)? |
| **6. Evaluation, Rollout & Drift** | How do you validate safely (shadow deployment, interleaving, A/B testing)? How do you detect drift and trigger retraining? |

### 📚 Free Open-Source Interview Practice Vaults
- 💻 [**Machine Learning Interviews Book**](https://github.com/chiphuyen/ml-interviews-book) — *Chip Huyen* *(Free open-source guide to ML roles, fundamentals, and open-ended system design prompts)*
- 💻 [**Machine Learning Interview Prep (FAANG)**](https://github.com/khangich/machine-learning-interview) — *Khang Pham* *(Structured study notes and system design checklists)*

---

<div align="center">

Maintained by [DNRaina](https://github.com/DNRaina)

</div>
