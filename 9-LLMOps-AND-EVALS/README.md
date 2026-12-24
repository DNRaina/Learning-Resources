# 📊 LLMOps & Evals: Evaluation, Observability & Serving (2-Week Sprint)

[⬅️ Return to Main Directory](../README.md)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@dhruvnarayanraina-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@dhruvnarayanraina)
[![Instagram](https://img.shields.io/badge/Instagram-@dhruvtalkstech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dhruvtalkstech/)
[![1-on-1 Classes](https://img.shields.io/badge/Personalized%201--on--1%20Classes-Book%20Now-8A2BE2?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/NWaoUy4F8yxRHh5B7)
[![Cost](https://img.shields.io/badge/100%25%20Free-Verified%20Open%20Resources-brightgreen?style=for-the-badge)](#-the-100-free-curated-vault)
[![Sprint](https://img.shields.io/badge/Sprint-2%20Weeks%20(14%20Days)-blue?style=for-the-badge)](#-2-week-intensive-sprint-days-114)
[![Stack](https://img.shields.io/badge/Stack-Evals%20%7C%20Langfuse%20%7C%20vLLM%20%7C%20GGUF-8A2BE2?style=for-the-badge)](#-the-llmops-production-loop)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](../LICENSE)

Building an LLM demo takes an afternoon. Making it reliable in production—without silently regressing on edge cases, hallucinating on retrieval, or burning your inference budget—is a different discipline entirely.

This **2-week sprint** is the production bridge between **LLMs from Scratch (`5`)**, **Agentic AI (`6`)**, and **ML System Design (`7`)**. It focuses strictly on the three pillars that separate prototypes from durable AI products: **systematic evaluation** (golden datasets, LLM-as-a-judge, RAGAS/DeepEval), **observability** (tracing, token/latency budgets with Langfuse & LangSmith), and **efficient serving** (KV-caching, PagedAttention/vLLM, Ollama, GGUF/AWQ quantization, and constrained structured outputs).

---

## 🧭 The LLMOps Production Loop

```mermaid
flowchart LR
    A["1. Ship Prompt / Agent"] --> B["2. Trace & Log<br>(Langfuse / LangSmith)"]
    B --> C["3. Error Analysis<br>(Inspect Failure Modes)"]
    C --> D["4. Curate Golden Dataset<br>& Assertions"]
    D --> E["5. Automated Evals<br>(Code + LLM-as-a-Judge + RAGAS)"]
    E --> F["6. Optimize Serving<br>(vLLM, Quantization & Latency Budgets)"]
    F -.-> A
```

---

## 🏛️ The 100% Free Curated Vault

### 📺 Verified Free YouTube Courses & Walkthroughs

| Resource | Creator | Focus | Link |
| :--- | :--- | :--- | :--- |
| **LLM Zoomcamp (Complete Course)** | **DataTalks.Club** | End-to-end free course covering RAG evaluation, LLM-as-a-judge, open-source serving & monitoring | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL3MmuxUbc_hLZFNgSad56pDBKK8KO0XIv) · [💻 Repo](https://github.com/DataTalksClub/llm-zoomcamp) |
| **LLM Bootcamp — LLMOps & Production** | **The Full Stack** | Practical production concerns: LLMOps, prompt testing, latency, cost & evaluation | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PL1T8fO7ArWleyIqOy37OVXsP4hFXymdOZ) · [▶️ LLMOps Lecture](https://www.youtube.com/watch?v=Fquj2u7ay40) |
| **LangSmith Crash Course & Observability** | **CampusX** | Hands-on tracing, latency/token tracking, datasets & debugging LangGraph agents | [▶️ Crash Course](https://www.youtube.com/watch?v=4FFspU4riHk) · [▶️ LangGraph Tracing](https://www.youtube.com/watch?v=ikzN6byFNWw) |
| **Introduction to LangSmith (Full Course)** | **LangChain Academy** | Official walkthroughs on tracing, prompt hub, online/offline evals & datasets | [▶️ Watch Playlist](https://www.youtube.com/playlist?list=PLdFlSlnk1J2Q) |
| **Langfuse Channel** | **Langfuse** | Open-source LLM observability, prompt management, trace scoring & evals | [▶️ Watch Channel](https://www.youtube.com/@langfuse/playlists) |
| **Hamel Husain Channel** | **Hamel Husain** | Live error analysis, building custom eval tools & LLM-as-a-judge workshops | [▶️ Watch Channel](https://www.youtube.com/@hamelhusain7140/playlists) |

### ✍️ Must-Read Engineering Blogs & Technical Guides

| Topic | Title | Author / Source |
| :--- | :--- | :--- |
| **Eval Foundations** | [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) | Hamel Husain |
| **Error Analysis** | [A Field Guide to Rapidly Improving AI Products](https://hamel.dev/blog/posts/field-guide/) | Hamel Husain |
| **LLM-as-a-Judge** | [Using LLM-as-a-Judge For Evaluation: A Complete Guide](https://hamel.dev/blog/posts/llm-judge/) | Hamel Husain |
| **LLM-as-a-Judge** | [Evaluating the Effectiveness of LLM-Evaluators](https://eugeneyan.com/writing/llm-evaluators/) | Eugene Yan |
| **Task Metrics** | [Task-Specific LLM Evals that Do & Don't Work](https://eugeneyan.com/writing/evals/) | Eugene Yan |
| **Process & Discipline** | [Product Evals in Three Simple Steps](https://eugeneyan.com/writing/product-evals/) · [Fixing Your Eval Process](https://eugeneyan.com/writing/eval-process/) | Eugene Yan |
| **Agent & Long-Context Evals** | [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · [Evaluating Long-Context Q&A](https://eugeneyan.com/writing/qa-evals/) | Anthropic · Eugene Yan |
| **Serving & PagedAttention** | [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html) | vLLM Team |
| **Quantization** | [A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization) | Maarten Grootendorst |

---

## 🗓️ 2-Week Intensive Sprint (Days 1–14)

> **Daily Pace (~2.5–3 hours/day):** Week 1 is about **measuring and seeing** what your LLM or agent actually does. Week 2 is about **serving it fast, cheap, and predictably**.

### 🚀 Week 1: Evals, Error Analysis & Observability

#### 📅 Days 1–2: Error Analysis & Designing Golden Datasets
Most teams skip straight to generic 1–5 dashboards and learn nothing. Start by reading real failure traces and turning them into binary pass/fail assertions.
- **Read:**
  - 📄 [Your AI Product Needs Evals — Hamel Husain](https://hamel.dev/blog/posts/evals/)
  - 📄 [A Field Guide to Rapidly Improving AI Products — Hamel Husain](https://hamel.dev/blog/posts/field-guide/)
  - 📄 [Product Evals in Three Simple Steps — Eugene Yan](https://eugeneyan.com/writing/product-evals/)
- **Drill:** Collect 30–50 real or realistic edge-case inputs for a RAG or agent task, inspect every failure manually, categorize the failure modes, and write deterministic code assertions (regex, JSON schema, length, tool-call checks) first.

#### 📅 Days 3–4: LLM-as-a-Judge & Aligning Evaluators
Deterministic checks can't grade tone, faithfulness, or reasoning quality. Learn how to build calibrated LLM judges—and validate them against human labels.
- **Read:**
  - 📄 [Using LLM-as-a-Judge For Evaluation: A Complete Guide — Hamel Husain](https://hamel.dev/blog/posts/llm-judge/)
  - 📄 [Evaluating the Effectiveness of LLM-Evaluators — Eugene Yan](https://eugeneyan.com/writing/llm-evaluators/)
  - 📄 [Task-Specific LLM Evals that Do & Don't Work — Eugene Yan](https://eugeneyan.com/writing/evals/)
  - 📄 [An LLM-as-Judge Won't Save The Product—Fixing Your Process Will — Eugene Yan](https://eugeneyan.com/writing/eval-process/)
- **Drill:** Label 30 outputs yourself (binary `PASS` / `FAIL`), write a judge prompt with a concrete rubric and few-shot critiques, and measure judge-human agreement (precision/recall / Cohen's $\kappa$).

#### 📅 Days 5–6: RAG & Agent Evaluation Frameworks (RAGAS & DeepEval)
- **Read & Explore:**
  - 📖 [RAGAS Official Documentation](https://docs.ragas.io/en/stable/) *(Faithfulness, Answer Relevancy, Context Precision & Context Recall).*
  - 📖 [DeepEval Quickstart](https://docs.confident-ai.com/docs/getting-started) · [DeepEval GitHub](https://github.com/confident-ai/deepeval) *(Pytest-style unit testing for LLMs).*
  - 📄 [Demystifying Evals for AI Agents — Anthropic](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
  - 📄 [Evaluating Long-Context Question & Answer Systems — Eugene Yan](https://eugeneyan.com/writing/qa-evals/)
- **Watch:**
  - 🎥 [DataTalks.Club: LLM Zoomcamp (Evaluation & Monitoring Modules)](https://www.youtube.com/playlist?list=PL3MmuxUbc_hLZFNgSad56pDBKK8KO0XIv)

#### 📅 Day 7: Tracing, Observability & Latency/Cost Budgets (Langfuse & LangSmith)
You cannot optimize what you cannot see. Instrument every LLM call, retrieval step, and tool invocation with nested traces.
- **Explore & Watch:**
  - 📖 [Langfuse Open-Source Docs](https://langfuse.com/docs) · [Langfuse GitHub](https://github.com/langfuse/langfuse)
  - 🎥 [CampusX: LangSmith Crash Course](https://www.youtube.com/watch?v=4FFspU4riHk) & [Observability in LangGraph](https://www.youtube.com/watch?v=ikzN6byFNWw)
  - 🎥 [LangChain Academy: Introduction to LangSmith](https://www.youtube.com/playlist?list=PLdFlSlnk1J2Q)
- **🛠️ Week 1 Checkpoint:** Hook your Week 1 RAG/agent script to **Langfuse** (self-hosted via Docker or free cloud tier) or **LangSmith**, log 20 traced runs, and inspect TTFT (Time To First Token), total latency, and token cost per trace.

---

### ⚡ Week 2: High-Throughput Serving, Quantization & Structured Outputs

#### 📅 Days 8–9: KV-Caching, Continuous Batching & vLLM (PagedAttention)
Understand why naive Hugging Face `.generate()` bottlenecks in production—and how vLLM solves memory fragmentation and throughput.
- **Read:**
  - 📄 [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://blog.vllm.ai/2023/06/20/vllm.html)
  - 📖 [vLLM Official Documentation](https://docs.vllm.ai/en/latest/) · [vLLM GitHub](https://github.com/vllm-project/vllm)
  - 📖 [Modal GPU Glossary](https://modal.com/gpu-glossary) *(Quick reference on KV cache, arithmetic intensity, and GPU memory bandwidth).*
- **Watch:**
  - 🎥 [Full Stack DL: LLMOps Lecture](https://www.youtube.com/watch?v=Fquj2u7ay40)

#### 📅 Days 10–11: Quantization (GGUF, AWQ, GPTQ) & Local Serving with Ollama
Run capable 3B–14B models locally or on modest GPUs without blowing up VRAM or destroying output quality.
- **Read & Explore:**
  - 📄 [A Visual Guide to Quantization — Maarten Grootendorst](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization)
  - 📖 [Hugging Face Quantization Overview](https://huggingface.co/docs/transformers/main/en/quantization/overview)
  - 💻 [Ollama GitHub](https://github.com/ollama/ollama)
- **Drill:** Pull two quantizations of the same model in Ollama (e.g., `Q4_K_M` vs. `Q8_0`), run your Day 1–4 eval suite against both, and compare **tokens/sec**, **VRAM footprint**, and **pass rate**.

#### 📅 Days 12–13: Constrained Generation, Structured Outputs & Guardrails
Never rely on *"please output valid JSON"* in production. Enforce schemas at the logit/grammar level and add fallback/retry policies.
- **Read & Explore:**
  - 💻 [Outlines — Structured Text Generation](https://github.com/dottxt-ai/outlines) *(Finite-state machines and regex/JSON-schema logit masking).*
  - 📄 [Patterns for Building LLM-Based Systems & Products — Eugene Yan](https://eugeneyan.com/writing/llm-patterns/) *(Caching, guardrails, rate limits & fallback routing).*
- **Drill:** Enforce a strict Pydantic schema on an open-weight model output, then benchmark structured-output validity across 50 adversarial inputs.

#### 📅 Day 14: Final Capstone — Evaluated, Traced & Served AI Pipeline
- **🎓 Ship Your Capstone:** Wrap an existing RAG or Agent project (from `6-AGENTIC-AI` or `8-FASTAPI-BACKEND-FOR-AI`) with full LLMOps rigor:
  1. **Serving Layer:** Open-weight model served via **Ollama** or **vLLM** with an OpenAI-compatible endpoint and latency/token budget guards.
  2. **Observability:** Full request/tool/retrieval tracing in **Langfuse** or **LangSmith**.
  3. **Automated Eval Gate:** A `pytest` + **DeepEval / RAGAS** + custom **LLM-as-a-Judge** script over a 30+ item golden dataset that fails CI if pass rate drops below threshold.

---

## 📋 Quick Copy-Paste 14-Day Checklist

| Days | Focus Area | Deliverable / Verification |
| :---: | :--- | :--- |
| **Days 1–2** | **Error Analysis & Golden Datasets** | 30–50 curated cases + deterministic code assertions |
| **Days 3–4** | **LLM-as-a-Judge** | Calibrated binary judge validated against human labels |
| **Days 5–6** | **RAGAS & DeepEval** | Automated faithfulness, relevancy & unit-test eval suite |
| **Day 7** | **Tracing & Observability** | End-to-end traces with TTFT & token cost in Langfuse/LangSmith |
| **Days 8–9** | **vLLM & PagedAttention** | Understanding KV-cache, continuous batching & throughput |
| **Days 10–11** | **Quantization & Ollama** | GGUF/AWQ benchmark comparing speed, VRAM & eval pass rate |
| **Days 12–13** | **Structured Outputs & Guardrails** | 100% schema-valid JSON generation + fallback handling |
| **Day 14** | **Capstone Eval Gate** | Traced, served AI endpoint gated by automated evals |

---

<div align="center">

Maintained by [DNRaina](https://github.com/DNRaina)

</div>
