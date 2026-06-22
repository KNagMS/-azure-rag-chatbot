# Azure RAG Chatbot

Enterprise document Q&A system built on Azure — upload documents, ask questions, 
get answers with source citations. Built end-to-end: ingestion pipeline, RAG backend, 
evaluation framework, and a React/TypeScript chat interface.

## Architecture
Documents (PDF/DOCX)

│

▼

┌───────────────┐

│   CHUNKER     │  Semantic chunking · 200-token chunks · 20-token overlap

└───────────────┘

│

▼

┌───────────────┐

│   EMBEDDINGS  │  Azure OpenAI text-embedding-3-large

└───────────────┘

│

▼

┌───────────────┐

│  AZURE AI     │  Vector index · hybrid retrieval · metadata filters

│  SEARCH       │  (dense + sparse BM25)

└───────────────┘

│

▼

┌───────────────┐

│  RAG PIPELINE │  Retrieve top-5 chunks → GPT-4o → answer + citations

└───────────────┘

│

▼

┌───────────────┐

│   GUARDRAILS  │  Topic filter · out-of-scope detection · hallucination guard

└───────────────┘

│

▼

┌───────────────┐

│  CHAT UI      │  React · TypeScript · streaming responses · source citations

└───────────────┘

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | Azure OpenAI (GPT-4o) |
| Embeddings | Azure OpenAI (text-embedding-3-large) |
| Vector Store | Azure AI Search (hybrid retrieval) |
| Backend | Python · FastAPI |
| Frontend | React · TypeScript |
| Infrastructure | Azure Bicep · Azure Static Web Apps |
| Evaluation | LLM-as-judge · faithfulness + relevance scoring |

## Project Structure
azure-rag-chatbot/

├── backend/

│   ├── chunker.py           # Semantic chunking with overlap strategy

│   ├── rag_pipeline.py      # Core RAG: retrieve → augment → generate

│   ├── evaluator.py         # LLM-as-judge: faithfulness + relevance scoring

│   └── guardrails.py        # Topic filter + out-of-scope detection

├── api/

│   └── main.py              # FastAPI: /query + /health endpoints

├── frontend/

│   └── src/

│       └── App.tsx          # React chat UI with streaming + citations

├── infra/

│   └── main.bicep           # Azure resources: OpenAI + AI Search + Static Web Apps

├── notebooks/

│   └── eval_results.ipynb   # 20-question eval run · precision/recall charts

└── README.md

## Key Design Decisions

**Hybrid retrieval** — combines dense vector search (semantic similarity) with 
sparse BM25 (keyword matching) in Azure AI Search. Hybrid consistently outperforms 
pure vector search for enterprise queries with product codes, names, and exact terms.

**Chunking strategy** — 200-token semantic chunks with 20-token overlap. Overlap 
prevents answers being split across chunk boundaries. Metadata (doc_id, page_num, 
chunk_index) stored alongside each vector for source citation.

**Evaluation before deployment** — every change is tested against a 20-question 
golden dataset scored on faithfulness (is the answer grounded in the retrieved context?) 
and relevance (does it answer the question?). Results tracked in the eval notebook.

**Guardrails on both sides** — input filter rejects out-of-scope queries before 
they hit the LLM. Output filter checks groundedness before returning to the user. 
Both layers are needed — one alone is insufficient.

**Access control** — retrieval filtered by user's permitted doc_ids at query time 
via Azure AI Search metadata filters. Filtering happens before retrieval, not after — 
prevents sensitive content appearing in the context window.

## Evaluation Results

| Metric | Score |
|---|---|
| Context Relevance | 🚧 in progress |
| Groundedness | 🚧 in progress |
| Answer Relevance | 🚧 in progress |

*Results updated after each major change.*

## Status

🚧 In progress — backend pipeline and evaluation framework being built.
