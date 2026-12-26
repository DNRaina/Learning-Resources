# Production RAG & Enterprise Search (15-Day Sprint)

[<- Return to Main Directory](../../README.md)

[![YouTube Channel](https://img.shields.io/badge/YouTube-@dhruvnarayanraina-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@dhruvnarayanraina)
[![Instagram](https://img.shields.io/badge/Instagram-@dhruvtalkstech-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/dhruvtalkstech/)
[![1-on-1 Classes](https://img.shields.io/badge/Personalized%201--on--1%20Classes-Book%20Now-8A2BE2?style=for-the-badge&logo=googleforms&logoColor=white)](https://forms.gle/NWaoUy4F8yxRHh5B7)

Most RAG tutorials stop at `chunk -> embed -> cosine similarity -> prompt`. In enterprise production, that breaks on day one: multi-column PDFs shred tables mid-row, exact product codes and acronyms miss dense vector search, unindexed queries crawl at scale, and users leak restricted documents across permission boundaries.

This **15-day (3-week, 5 days/week)** curriculum bridges the gap from toy demos to **production search & retrieval engineering**—covering layout-aware parsing, contextual chunking, BM25 + dense hybrid search with Reciprocal Rank Fusion (RRF), HNSW/IVF tuning in `pgvector` and Qdrant, cross-encoder reranking, multimodal retrieval, ACL security filtering, and retrieval-first evaluations.

---

## Production Search & Retrieval Pipeline

```mermaid
flowchart LR
    A["1. Messy Docs<br>(PDFs, Tables, Charts)"] --> B["2. Layout Parsing & Chunking<br>(Docling, Contextual Retrieval)"]
    B --> C["3. Dual Indexing<br>(Dense Vectors + BM25 Sparse)"]
    C --> D["4. Hybrid Retrieval + ACL Filter<br>(HNSW / RRF + RBAC Pre-Filter)"]
    D --> E["5. Cross-Encoder Rerank<br>(Top-50 -> Top-5 Precision)"]
    E --> F["6. Grounded Generation & Eval<br>(Citations + Recall@K / Context Precision)"]
```

---

## The 100% Free Curated Vault

### Verified Free YouTube Playlists & Walkthroughs

| Resource | Creator | Focus | Link |
| :--- | :--- | :--- | :--- |
| **RAG From Scratch (14 Videos)** | **LangChain** | Indexing, query translation, routing, multi-representation & retrieval fundamentals | [Watch Playlist](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x) |
| **RAG Playlist** | **CampusX** | Practical RAG architecture, chunking, retrievers, and end-to-end Python builds | [Watch Playlist](https://www.youtube.com/playlist?list=PLKnIA16_Rmva0dRLWEHLznSHKbFD_RJfX) |
| **Complete RAG Playlist** | **Krish Naik** | Vector DBs, hybrid retrieval, multimodal RAG, and production patterns | [Watch Playlist](https://www.youtube.com/playlist?list=PLZoTAELRMXVM8Pf4U67L4UuDRgV4TNX9D) |
| **HNSW Vector Search Explained** | **YouTube** | Visual intuition for Hierarchical Navigable Small World graph traversal & tuning | [Watch Video](https://www.youtube.com/watch?v=77QH0Y2PYKg) |
| **Hybrid Search in RAG (BM25 + Vectors + Rerank)** | **YouTube** | Combining lexical sparse search, dense embeddings, and cross-encoder rerankers | [Watch Video](https://www.youtube.com/watch?v=Bd_O2S_XzhQ) |

### Essential Written Engineering Blogs & Docs

| Topic | Title | Author / Source |
| :--- | :--- | :--- |
| **Contextual Chunking** | [Contextual Retrieval in AI Systems](https://www.anthropic.com/research/contextual-retrieval) | Anthropic |
| **Search Foundations** | [Search: Query Matching via Lexical, Graph, and Embedding Methods](https://eugeneyan.com/writing/search-query-matching/) | Eugene Yan |
| **Embeddings** | [What Are Embeddings?](https://vickiboykis.com/what_are_embeddings/) | Vicki Boykis |
| **Chunking** | [Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies/) | Pinecone |
| **HNSW & Indexing** | [Hierarchical Navigable Small Worlds (HNSW)](https://www.pinecone.io/learn/series/faiss/hnsw/) · [Qdrant Indexing Docs](https://qdrant.tech/documentation/concepts/indexing/) | Pinecone · Qdrant |
| **Hybrid Search** | [Hybrid Search in Qdrant](https://qdrant.tech/articles/hybrid-search/) | Qdrant |
| **ACL & Multi-Tenancy** | [Multitenancy & Payload Filtering](https://qdrant.tech/documentation/guides/multitenancy/) | Qdrant |
| **Multimodal PDFs** | [ColPali: Efficient Document Retrieval with Vision Language Models](https://huggingface.co/blog/manu/colpali) | Hugging Face |

---

## 15-Day Intensive Curriculum (3 Weeks x 5 Days)

### Week 1 (Days 1–5): Layout-Aware Parsing, Chunking & Embeddings

#### Days 1–2: Layout-Aware Document Parsing (PDFs, Tables, OCR)
If your parser mangles a financial table or two-column research paper into scrambled text, no downstream model can rescue it.
- **Explore & Read:**
  - [Docling GitHub](https://github.com/docling-project/docling) · [Docling Documentation](https://docling-project.github.io/docling/) *(Layout analysis, table structure recovery, and clean Markdown/JSON export).*
- **Watch:**
  - [LangChain RAG From Scratch (Parts 1–4)](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x)
- **Drill:** Parse 3 complex PDFs (multi-column, embedded tables, scanned pages) with Docling into structured Markdown while preserving table rows and section headers.

#### Days 3–4: Chunking Strategies & Contextual Retrieval
Fixed 500-character splits destroy context ("*it increased by 14%*"—what increased, and in which quarter?).
- **Read:**
  - [Chunking Strategies for LLM Applications — Pinecone](https://www.pinecone.io/learn/chunking-strategies/)
  - [Contextual Retrieval in AI Systems — Anthropic](https://www.anthropic.com/research/contextual-retrieval) *(Prepending short document/section context to each chunk before embedding + BM25 indexing).*
- **Drill:** Compare naive fixed-size chunking vs. header-aware + contextualized chunks on 10 tricky table/section queries.

#### Day 5: Embedding Trade-Offs (Dimensions, Context Length & MTEB)
- **Read:**
  - [What Are Embeddings? — Vicki Boykis](https://vickiboykis.com/what_are_embeddings/)
  - [SentenceTransformers Documentation](https://www.sbert.net/)
- **Drill:** Benchmark a lightweight local embedding model vs. a larger model on latency, RAM footprint, and retrieval quality (including Matryoshka dimension truncation if supported).

---

### Week 2 (Days 6–10): Hybrid Search, Indexing & Cross-Encoder Reranking

#### Days 6–7: BM25 + Dense Vectors & Reciprocal Rank Fusion (RRF)
Dense embeddings capture meaning ("*car*" ~ "*automobile*"), but fail on exact SKUs, error codes (`ERR_409`), and rare names. Hybrid search combines both.
- **Read:**
  - [Search: Query Matching via Lexical, Graph, and Embedding Methods — Eugene Yan](https://eugeneyan.com/writing/search-query-matching/)
  - [Hybrid Search in Qdrant](https://qdrant.tech/articles/hybrid-search/)
- **Watch:**
  - [The Complete Guide to Hybrid Search in RAG (BM25 + Embeddings + Reranker)](https://www.youtube.com/watch?v=Bd_O2S_XzhQ)
  - [Advanced RAG: Hybrid Search BM25 & Ensembles](https://www.youtube.com/watch?v=lYxGYXjfrNI)
- **Drill:** Implement BM25 + dense retrieval combined with Reciprocal Rank Fusion (`1 / (k + rank)`) and test queries containing exact IDs/acronyms.

#### Days 8–9: HNSW / IVF Index Tuning (`pgvector` & Qdrant)
Brute-force cosine scan dies past ~100k chunks. Learn how approximate nearest neighbor (ANN) indexes trade recall, RAM, and P99 latency.
- **Read & Explore:**
  - [Hierarchical Navigable Small Worlds (HNSW) — Pinecone](https://www.pinecone.io/learn/series/faiss/hnsw/)
  - [Qdrant Indexing Docs](https://qdrant.tech/documentation/concepts/indexing/) *(Understanding `m`, `ef_construct`, `ef`, and scalar/binary quantization).*
  - [pgvector GitHub](https://github.com/pgvector/pgvector) *(HNSW vs. IVFFlat in PostgreSQL, `lists`, `probes`, and `iterative_scan`).*
- **Watch:**
  - [Vector Database Search: HNSW Explained](https://www.youtube.com/watch?v=77QH0Y2PYKg)

#### Day 10: Two-Stage Retrieval & Cross-Encoder Reranking
Bi-encoders are fast (`O(1)` vector lookup) but lose fine-grained query-document token interaction. Fetch Top-50 fast, then rerank to Top-5 with a cross-encoder.
- **Read:**
  - [Cross-Encoders — SentenceTransformers](https://www.sbert.net/examples/cross_encoder/applications/README.html)
- **Drill:** Add a local cross-encoder reranker on top of your hybrid retriever and measure Top-5 relevance + added milliseconds of latency.

---

### Week 3 (Days 11–15): Multimodal Retrieval, ACL Security & Retrieval Evals

#### Days 11–12: Multimodal Document Retrieval (Charts, Diagrams & Visual PDFs)
Text-only OCR pipelines miss charts, flowcharts, and scanned forms. Vision-Language retrievers index page images directly.
- **Read & Explore:**
  - [ColPali: Efficient Document Retrieval with Vision Language Models — Hugging Face](https://huggingface.co/blog/manu/colpali)
  - [ColPali GitHub](https://github.com/illuin-tech/colpali)
- **Watch:**
  - [Krish Naik: Complete RAG Playlist (Multimodal RAG)](https://www.youtube.com/playlist?list=PLZoTAELRMXVM8Pf4U67L4UuDRgV4TNX9D)

#### Day 13: Role-Based Access Control (ACL Metadata Pre-Filtering)
In enterprise search, a user must *never* retrieve chunks from a document they lack permission to view—and **post-filtering breaks Top-K** (returning 0 results when top hits are filtered out).
- **Read:**
  - [Multitenancy & Payload Filtering — Qdrant](https://qdrant.tech/documentation/guides/multitenancy/)
- **Drill:** Tag chunks with `tenant_id` and `allowed_roles` metadata; implement strict **pre-filtering** inside the vector/hybrid query and verify zero unauthorized leakage across two test roles.

#### Day 14: Retrieval-Specific Evaluations (`Recall@K`, `MRR`, `NDCG`, RAGAS)
Never debug generation before checking whether retrieval actually found the right context.
- **Read & Explore:**
  - [BEIR Information Retrieval Benchmark](https://github.com/beir-cellar/beir) *(Standard IR metrics: `NDCG@10`, `Recall@K`, `MRR`).*
  - [RAGAS Documentation](https://docs.ragas.io/en/stable/) *(Context Precision & Context Recall).*
- **Drill:** Build a 30-query golden retrieval dataset (`query -> expected_doc_ids`) and benchmark **Dense-only vs. Hybrid vs. Hybrid + Rerank** on `Recall@5` and `MRR@10`.

#### Day 15: Capstone — Enterprise Hybrid Search & RAG Service
- **Ship Your Capstone:** Build an end-to-end search & QA service over messy PDFs:
  1. **Ingestion:** Docling layout parsing + contextualized chunking.
  2. **Retrieval:** Hybrid search (BM25 + dense in Qdrant or `pgvector`) with RRF, cross-encoder reranking, and strict ACL pre-filtering.
  3. **Eval Report:** A reproducible benchmark table in your repo README comparing `Recall@5`, `MRR`, and P95 latency across retrieval stages.

---

## Quick Copy-Paste 15-Day Checklist

| Days | Focus Area | Deliverable / Verification |
| :---: | :--- | :--- |
| **Days 1–2** | **Layout-Aware Parsing** | Parse messy PDFs & tables cleanly with Docling |
| **Days 3–4** | **Chunking & Contextual Retrieval** | Header-aware + contextualized chunks tested on table queries |
| **Day 5** | **Embedding Trade-Offs** | Local vs. larger embedding benchmark (latency & quality) |
| **Days 6–7** | **Hybrid Search (BM25 + RRF)** | Exact-match + semantic fusion retriever |
| **Days 8–9** | **HNSW / IVF Index Tuning** | Tuned `pgvector` or Qdrant index with payload indexes |
| **Day 10** | **Cross-Encoder Reranking** | Top-50 -> Top-5 reranker with latency measurement |
| **Days 11–12** | **Multimodal Retrieval** | ColPali / VLM retrieval notes or prototype over visual PDFs |
| **Day 13** | **ACL Security Pre-Filtering** | Zero cross-tenant / unauthorized chunk leakage verified |
| **Day 14** | **Retrieval Evals** | 30-query golden set measuring `Recall@5`, `MRR` & Context Precision |
| **Day 15** | **Capstone Ship** | Enterprise Hybrid RAG repo with benchmark comparison table |

---

<div align="center">

Maintained by [DNRaina](https://github.com/DNRaina)

</div>
