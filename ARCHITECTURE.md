# FAB Multi-Agent Financial Analysis System - Architecture Document

**Classification: Internal**  
**Date: November 17, 2025**

---

## 1. Executive Summary

The FAB Multi-Agent Financial Analysis System is a retrieval-augmented generation (RAG) platform designed to answer financial queries over FAB (First Abu Dhabi Bank) earnings reports, quarterly statements, and related documents. The system orchestrates multiple agents (Retrieval, Analysis, Reporting) to provide accurate, cited financial answers with temporal comparisons and percentage change calculations.

---

## 2. System Architecture Overview

### 2.1 High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                        Gradio Web UI (app.py)                    │
│         [User Query] → [From Filter] → [To Filter]               │
└─────────────────────┬────────────────────────────────────────────┘
                      │
                      ↓
┌──────────────────────────────────────────────────────────────────┐
│                    Query Orchestrator (app.py)                   │
│  Receives user query + filters, coordinates agent pipeline      │
└────┬─────────────────────────┬──────────────────────┬────────────┘
     │                         │                      │
     ↓                         ↓                      ↓
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ Retrieval Agent  │  │ Analysis Agent   │  │ Reporting Agent  │
│ (retrieval_      │  │ (analysis_       │  │ (reporting_      │
│  agent.py)       │  │  agent.py)       │  │  agent.py)       │
│                  │  │                  │  │                  │
│ • Embed query    │  │ • Extract        │  │ • Synthesis      │
│ • Search Chroma  │  │   numeric        │  │ • Citation       │
│ • Filter by      │  │   values         │  │   formatting     │
│   source         │  │ • Calculate      │  │ • LLM fallback   │
│ • Return cited   │  │   % change       │  │   template       │
│   documents      │  │ • Parse units    │  │                  │
└────┬─────────────┘  └──────────────────┘  └────────┬──────────┘
     │                                                │
     ↓                                                ↓
┌────────────────────────────────────────────────────────────────┐
│                   Vector Database (ChromaDB)                   │
│                                                                │
│  • 1644 document chunks from ~34 FAB PDF reports              │
│  • Embeddings: Sentence-Transformers (all-MiniLM-L6-v2)      │
│  • Persistence: ./chroma_db/                                 │
│  • Metadata: source, year, quarter, report_type              │
└────────────────────────────────────────────────────────────────┘

External Dependencies:
  • Google Generative AI (optional, fallback available)
  • LangChain ecosystem (text splitting, retrieval)
  • Sentence Transformers (embeddings)
```

### 2.2 Data Flow

1. **User Input**: Query + optional source filters (from/to)
2. **Retrieval**: Query is embedded and 12 nearest documents retrieved from ChromaDB
3. **Filtering**: Documents filtered by source substring if provided
4. **Number Extraction**: First numeric value extracted from each result using regex
5. **Calculation**: Percentage change computed: `pct = ((to - from) / from) * 100`
6. **Report Generation**: Fallback template or LLM synthesizes explanation with citations
7. **Output**: Answer + numeric table + citation snippets rendered in Gradio UI

---

## 3. Technology Stack Justification

| Component | Technology | Justification |
|-----------|-----------|------------------|
| **Vector DB** | ChromaDB | Lightweight, file-based, supports source metadata filtering, easy local setup |
| **Embeddings** | Sentence-Transformers (all-MiniLM-L6-v2) | 384-dim, multilingual, 33M params; excellent retrieval precision/recall trade-off |
| **Text Splitting** | LangChain RecursiveCharacterTextSplitter | Respects document boundaries; 2000 token chunks with 200 token overlap |
| **PDF Parsing** | Unstructured + PyMuPDF | Table extraction, layout-aware parsing; handles complex financial PDFs |
| **LLM** | Google Generative AI (Gemini) | Free tier, fast inference; fallback template for robustness |
| **Web UI** | Gradio | Low-code, browser-based, easy iteration; no frontend build required |
| **Language** | Python 3.11 | Ecosystem maturity; LangChain, PyTorch, TensorFlow compatibility |

---

## 4. Design Decisions and Trade-offs

### 4.1 Retrieval Strategy: Dense Vector Search

**Decision**: Use semantic similarity (FAISS-style ChromaDB) instead of sparse keyword search.

**Rationale**:
- Financial queries are often paraphrased (e.g., "how much did earnings grow?" vs. "net income increase")
- Dense embeddings capture semantic relationships better than TF-IDF
- Covers cross-quarter temporal reasoning when combined with source filters

**Trade-off**:
- Vector search adds ~500ms latency per query (embedding + search)
- No explainability for why a document was retrieved (vs. keyword matches)
- Requires embedding model to fit in memory (384M for sentence-transformers)

**Mitigation**: Source filters allow users to guide retrieval; we show top-K snippets for transparency.

### 4.2 Number Extraction: Regex + Context Heuristics

**Decision**: Extract first numeric value from retrieved documents with simple regex patterns.

**Rationale**:
- Fast and deterministic (no LLM overhead)
- Financial documents follow conventions (currency, decimals, thousands separators)
- Reduces hallucination vs. asking LLM to extract figures

**Trade-off**:
- May extract wrong number if document contains multiple metrics
- Doesn't understand units (currency, percentage, millions)

**Mitigation**: Show full context snippet to user; multi-hop queries may require clarification.

### 4.3 Report Synthesis: Fallback Template

**Decision**: LLM fallback to deterministic template if Google GenAI unavailable.

**Rationale**:
- Ensures app stays functional without API key or network
- GenAI API quotas/pricing unpredictable; local backup reduces operational risk
- Template is lightweight for CI/CD and offline demos

**Trade-off**:
- Fallback report less polished than LLM-synthesized explanations
- No natural language flexibility

**Mitigation**: Template clearly marks itself as fallback; users can set `GEMINI_API_KEY` for full LLM mode.

### 4.4 Metadata Storage: Simple Key-Value in ChromaDB

**Decision**: Store year, quarter, report_type in chunk metadata rather than separate SQL DB.

**Rationale**:
- Single source of truth; ChromaDB handles persistence
- Metadata filters (source substring) enable temporal reasoning
- Scales well for <100k documents

**Trade-off**:
- No full-text search or complex queries (e.g., "reports with >5% margin change")
- Metadata extraction at ingest time is brittle (filename parsing)

**Mitigation**: Filenames follow strict convention (e.g., `FAB-FS-Q1-2024-English.pdf`); validation at ingest.

---

## 5. Cost Estimation

### 5.1 API Costs (Google Generative AI)

| Operation | Cost | Frequency | Monthly |
|-----------|------|-----------|---------|
| **Embedding** (via Sentence-Transformers, local) | $0 | Per query | $0 |
| **Gemini Text Generation** (fallback only) | ~$0.01 per 1k tokens | ~50 queries/day | ~$15 |
| **Total (usage-based)** | — | — | **~$15–30** |

*Note: Sentence-Transformers embeddings run locally (no API call); Gemini fallback only triggered if LLM mode enabled.*

### 5.2 Infrastructure Costs (AWS/Cloud Estimate)

| Resource | Specs | Monthly |
|----------|-------|---------|
| **Compute** (App Server) | t3.small (~1 vCPU, 2GB RAM) | ~$20 |
| **Vector DB** (S3 storage) | ~100MB (chroma_db) | ~$2 |
| **Bandwidth** | <100GB outbound | ~$10 |
| **Monitoring / Logging** | CloudWatch, logs | ~$5 |
| **Total Infrastructure** | — | **~$37/month** |

### 5.3 Development & Operations Costs

- **Initial Build**: ~40–60 eng-hours (architecture, agents, UI)
- **Ongoing Maintenance**: ~5 eng-hours/month (updates, monitoring)
- **Data Refresh**: ~2 hours/quarter (re-ingest new FAB reports)

**ROI**: Cost savings justify if >3 FTE hours/month spent answering financial queries manually.

---

## 6. Scalability Considerations

### 6.1 Current Limits

| Aspect | Limit | Notes |
|--------|-------|-------|
| **Document Count** | 1644 chunks (~34 PDFs) | Query latency <1s |
| **Query Concurrency** | 1–5 users | Single-threaded Gradio |
| **Memory** | ~2–3GB (embeddings + ChromaDB) | Fits on commodity hardware |
| **Storage** | ~100MB | chroma_db persistent dir |

### 6.2 Scaling to 100k+ Documents

**Bottleneck**: Vector search latency (O(n) for brute-force, O(log n) with HNSW index).

**Solution**:
1. **Upgrade Vector DB**: Use Pinecone, Weaviate, or Milvus with HNSW indexing → O(log n) search
2. **Distribute Embeddings**: Batch embed 100k docs in parallel (AWS SageMaker, Ray)
3. **Cache Frequent Queries**: Redis cache for common "YoY Q3 2023 vs Q3 2024" queries
4. **Async API**: Replace Gradio with FastAPI + task queue (Celery/RQ) for concurrent queries

**Estimated Time to Scale**: 1–2 weeks engineering.

### 6.3 Multi-Region Deployment

- Host ChromaDB in cloud (e.g., GCP Cloud SQL or S3)
- Deploy Gradio app to multiple regions (GCP Cloud Run, auto-scaling)
- Use CDN for static assets; APIs cached globally

---

## 7. Known Limitations

### 7.1 Retrieval Limitations

- **Dense retrieval misses**: Paraphrased queries may fail if semantic space poorly aligned
- **Metadata filtering fragile**: Depends on consistent filename conventions
- **No cross-reference resolution**: Doesn't follow "see page X" references in PDFs

### 7.2 Number Extraction Limitations

- **Ambiguous metrics**: First number extracted may not be the queried metric
- **Unit confusion**: Doesn't distinguish "5M" (millions) from "5" (units)
- **Complex calculations**: Only supports basic YoY %; multi-step math requires LLM

### 7.3 Temporal Reasoning

- **No document dating**: Infers quarter/year only from filename, not content
- **Sparse data**: Only 1–4 quarters per year → limited trend analysis
- **Missing context**: Can't explain *why* metrics changed (e.g., market conditions, one-time charges)

### 7.4 Hallucination Risk

- **LLM synthesis**: Fallback template is accurate; full LLM mode may invent explanations
- **Citation accuracy**: URLs/page numbers not tracked; citations are text snippets only

---

## 8. Future Improvements

### 8.1 Short-term (1–3 months)

1. **Structured Metadata**: Parse PDF headers/footers for automatic date extraction
2. **Multi-hop Reasoning**: Chain agents for "What was Q1 2024 vs Q1 2023?" queries
3. **Unit Parsing**: Normalize "5M" → 5,000,000 using regex + domain lexicon
4. **Caching**: Redis cache for repeated queries (YoY comparisons are common)
5. **Error Recovery**: Better fallback messages when retrieval fails

### 8.2 Medium-term (3–6 months)

1. **Fine-tuned LLM**: Train domain-specific model on FAB reports for better synthesis
2. **Graph DB**: Represent relationships (Q1 2024 earnings → revenue, cost-of-goods) for explainability
3. **Web UI Overhaul**: Charts, time-series plots, export to PDF
4. **API Gateway**: RESTful API for integration with downstream tools
5. **Monitoring Dashboard**: Query latency, cache hit rate, cost tracking

### 8.3 Long-term (6–12 months)

1. **Multi-source Expansion**: Ingest competitor reports (ADIB, Emirates NBD) for comparative analysis
2. **Regulatory Compliance**: Audit trails, data retention policies for financial regulation
3. **Real-time Updates**: Integrate with financial data feeds (Bloomberg, eSpeed) for live metrics
4. **Conversational UI**: Turn-based chat with context memory (vs. stateless queries)
5. **Mobile App**: Native mobile interface with offline capability

---

## 9. Dependencies and Deployment

### 9.1 Required Packages

```
langchain>=0.0.300
langchain-core>=0.1
langchain-community
langchain-chroma
sentence-transformers>=2.2.2
chromadb>=0.3.22
unstructured[pdf]  # PDF parsing
google-generativeai  # Optional for LLM mode
gradio>=0.100.0
python-dotenv>=1.0.0
```

### 9.2 Environment Variables

```bash
# Optional: Enable LLM synthesis
GEMINI_API_KEY=your-api-key-here

# Optional: Custom data paths
DATA_DIR=./data
CHROMA_PATH=./chroma_db
```

### 9.3 Deployment Checklist

- [ ] Run `ingest.py` to build ChromaDB from PDFs
- [ ] Test retrieval with sample queries
- [ ] Validate number extraction accuracy
- [ ] Set up Gradio logging / monitoring
- [ ] Configure reverse proxy (nginx) for production
- [ ] Enable HTTPS and authentication if exposing externally

---

## 10. References

- [LangChain Documentation](https://python.langchain.com/)
- [ChromaDB Docs](https://docs.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [Unstructured Library](https://unstructured.io/)
- [Gradio Guide](https://gradio.app/)

---

**Document Version**: 1.0  
**Last Updated**: November 17, 2025  
**Maintained by**: Development Team
