# Knowledge System Architecture & Design Decisions

This document describes the Huf knowledge (retrieval) system as of `v1.0.0-beta.12`. Paths are relative to the `huf/ai/knowledge/` package in the Huf repository.

## Overview

The knowledge system lets agents retrieve relevant text chunks from content you load into **Knowledge Sources**. A source stores its text as chunks in a **backend**. The default backend, `sqlite_fts`, is a local SQLite full-text index (keyword search with BM25 ranking) that needs no extra services. Vector and hybrid backends, which need an embedding model, are also built in.

LlamaIndex is used as an integration layer (sentence chunking and vector store adapters), not as the architecture owner. Huf owns the lifecycle, permissions, agent binding and prompt injection.

## Core Principles

### 1. Abstraction Over Implementation

**Decision**: Agents bind to **Knowledge Sources**, not databases or files.

**Rationale**:
- Backends can be switched without changing agents
- The same approach as the LiteLLM provider abstraction
- New backends can be added without refactoring agents

**Implementation**:
- `KnowledgeBackend` (an ABC in `backends/__init__.py`) defines the contract
- A source's **Knowledge Type** field selects the backend
- Agents search through `knowledge_search`, never through backend SQL

### 2. Frappe DB = Source of Truth for Metadata

**Decision**: Source configuration, input records, permissions and file references live in the Frappe database.

**Rationale**:
- Reuses Frappe permissions and audit trails
- Supports rebuilding an index from its inputs

**Implementation**:
- `Knowledge Source` stores configuration and status
- `Knowledge Input` tracks each file, text or URL that was ingested, with a status of `Pending`, `Processing`, `Indexed`, `Error` or `Skipped`
- `Agent Knowledge` (a child table on Agent) binds a source to an agent
- `Knowledge Retrieval Log` records retrievals on a best-effort basis
- For `sqlite_fts`, the SQLite file is a derived artifact stored under the site's private files

### 3. Pluggable Storage Backends

**Decision**: The index lives in a backend chosen per source. SQLite files are only one option.

Built-in backend types (the `_BUILTIN_BACKENDS` registry):

| Type | Kind |
|---|---|
| `sqlite_fts` | Keyword (BM25), local file |
| `sqlite_vec` | Vector, local file |
| `sqlite_hybrid` | Keyword plus vector, fused with reciprocal rank fusion |
| `chroma`, `pgvector`, `zvec`, `weaviate`, `faiss`, `pinecone`, `qdrant`, `couchbase`, `elasticsearch`, `opensearch` | Vector stores (some local, some external services) |
| `external_http`, `external_mcp` | Query an external retrieval service over HTTP or MCP |

That makes 15 built-in backends. A 16th, `redis`, is registered through the `huf_knowledge_backends` hook in `hooks.py` rather than the built-in registry. Some backends need optional extras or an external server; check the backend's configuration schema (`get_advanced_config_schema`) before choosing one.

Each backend declares what its scores mean (`bm25`, `cosine`, `distance`, `rrf`, `rerank`, or `unknown`), and results carry a normalized `norm_score` when one can be computed, so thresholds can be applied consistently.

### 4. LlamaIndex as Integration Layer

**What LlamaIndex provides**:
- `SentenceSplitter` for sentence-aware chunking (with a simple fallback when it is not usable)
- Vector store adapters used by several backends

**What Huf owns**:
- Knowledge lifecycle management
- Permissions and access control
- Agent binding and configuration
- Ingestion orchestration
- Prompt injection policy and citations

## Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│                      Agent Layer                         │
│  Mandatory sources injected into the prompt, optional    │
│  sources reached through the knowledge_search tool       │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              Retrieval Layer (retriever.py)              │
│  Scope and permission checks, search mode, min score,    │
│  optional reranking and parent expansion, citations      │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│              Backend Abstraction Layer                   │
│  KnowledgeBackend: initialize, add_chunks, delete_chunks │
│  search, clear, get_stats                                │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────┐
│                  Storage Backends                        │
│  sqlite_fts, sqlite_vec, sqlite_hybrid, chroma, pgvector,│
│  qdrant, weaviate, pinecone, redis, ...                  │
└─────────────────────────────────────────────────────────┘
```

## Component Design

### Backend Abstraction

**Design**: An abstract base class with concrete implementations per backend.

**Interface** (abridged):
```python
class KnowledgeBackend(ABC):
    def initialize(knowledge_source, config)
    def add_chunks(chunks) -> int
    def delete_chunks(input_id) -> int
    def search(query, top_k, filters) -> list[ChunkResult]
    def clear()
    def get_stats() -> dict
```

Optional methods cover filter capabilities, hybrid search support, listing chunks and advanced configuration schemas. See `backends/BACKEND_CONTRACT.md` in the Huf repository for the full contract.

### Text Extraction

**Design**: Extractors chosen by file type, with a plain-text fallback.

| Type | Extractor |
|---|---|
| PDF | `pdf` |
| DOCX | `docx` |
| XLSX | `xlsx` |
| PPTX | `pptx` |
| CSV | `csv` |
| HTML | `html` |
| TXT / Markdown | `text` |
| URL | `url` (fetches the page; the URL is validated first) |
| Images | Need an enabled `extract_ocr` or `extract_vision` pipeline stage on the source |

If extraction fails, the input is marked `Error` or `Skipped` with a reason (for example `Unsupported`, `Too Large`, `No Text`, `Duplicate`, `Unsafe`, `Quarantined`); it does not crash the system.

### Ingestion Pipeline Stages

A source can run configurable pipeline stages (`pipeline/stages/`) around extraction and chunking. The built-in stages are:

`extract_ocr`, `extract_vision`, `normalize_whitespace`, `strip_headers_footers`, `table_to_markdown`, `language_detect`, `doc_type`, `dedupe_chunks`, `enrich_questions`, `image_index` and `pii_mask`.

`pii_mask` is a best-effort regular-expression masker. It is not a guarantee that personal data is removed.

### Chunking Strategy

**Design**: Sentence-aware chunking by default, with an optional parent-child strategy.

**Configuration** (per Knowledge Source):
- `chunking_strategy`: `Sentence` (default) or `Parent-Child`
- `chunk_size`: default 512
- `chunk_overlap`: default 50
- `parent_chunk_size` (default 2048) and `child_chunk_size` (default 512) for Parent-Child

### Ingestion Flow

**Design**: Background jobs with a per-source Redis lock.

**Flow**:
1. A user creates a Knowledge Input (status `Pending`)
2. A background job runs `process_knowledge_input`
3. The job takes a lock on the source (`knowledge_index_<source>`, expiring after 300 seconds; bulk batches use 600 seconds)
4. Extract text, run pipeline stages, chunk, embed when the backend needs vectors, write to the backend
5. Update the input status (`Indexed`, `Error` or `Skipped`) and the source statistics
6. Release the lock; a busy lock returns "busy" without marking the input as failed

Bulk ingestion from external sources (SFTP, S3 and similar) goes through the bulk runner (`bulk_*.py`), which can recover interrupted batches.

### Retrieval

**Design**: Search through the backend, then merge, threshold and optionally rerank.

**Search modes** (per Agent Knowledge row): `Keyword`, `Vector` or `Hybrid`, limited by what the backend supports.

**Steps**:
1. The agent run calls `knowledge_search` (optional sources) or the mandatory-source context builder
2. Each source's backend searches (BM25, vector similarity or fused)
3. Scores below the configured minimum are dropped (`min_score`, with a `raw` or `normalized` threshold mode)
4. Optional reranking (`bge_local`, a LiteLLM reranker, or a hook-registered reranker). Sending chunks to an external reranker requires an explicit per-source setting
5. Optional parent expansion for Parent-Child sources
6. Results from several sources are merged and ordered, with source `priority` and `max_chunks` applied

### Knowledge Modes

**Mandatory**: knowledge is retrieved and injected into the prompt before the model call, up to the row's `token_budget`.

**Optional**: the agent receives a `knowledge_search` tool and decides when to search.

**Why two modes**: some content is always relevant (policies), some is reference material consulted on demand (FAQs). Mandatory sources have token budgets so they cannot crowd out the conversation.

## Data Flow

### Ingestion Flow

```
User uploads file / pastes text / adds URL
       │
       ▼
Knowledge Input created (Status: Pending)
       │
       ▼
Background job queued
       │
       ▼
Acquire per-source Redis lock
       │
       ▼
Extract text -> pipeline stages -> chunk
       │
       ▼
Embed (vector backends) -> write chunks to the backend
       │
       ▼
Update input status and source statistics
       │
       ▼
Release lock
```

### Retrieval Flow (Mandatory)

```
Agent run starts
       │
       ▼
Build knowledge context for each Mandatory source
       │
       ▼
Search -> threshold -> optional rerank
       │
       ▼
Inject chunks into the prompt (within the token budget)
       │
       ▼
Call the LLM provider
       │
       ▼
Record knowledge usage on the Agent Run
```

### Retrieval Flow (Optional)

```
Model decides to search
       │
       ▼
Calls the knowledge_search tool
       │
       ▼
Search the agent's Optional sources
       │
       ▼
Formatted results returned to the model
```

## Design Decisions

### Why Keep a Keyword Backend as the Default?

`sqlite_fts` needs no embedding model, no embedding API cost and no external service. It is portable (one file per source) and fast for keyword matching. It cannot match by meaning, so pick `sqlite_vec`, `sqlite_hybrid` or an external vector store when you need semantic search.

**Data and privacy note**: vector backends need an **embedding provider** and model, configured on the Knowledge Source. Embedding requests send chunk text to that provider, and external vector stores and rerankers receive chunks as well. Using a local embedding model keeps this on your infrastructure, but that is a separate choice from the chat model's provider.

### Why Background Jobs?

Indexing is slow for large files, so it runs in the background. Users get immediate feedback, failed inputs can be reprocessed, and several inputs can be processed in parallel (one writer per source at a time).

### Why Redis Locking?

A per-source lock in the Frappe cache (Redis) lets multiple workers share a source safely, and it expires on its own if a worker dies.

### Why BM25 for the Keyword Backend?

SQLite FTS5 supports BM25 ranking natively, and BM25 handles term frequency saturation better than plain TF-IDF.

### Why Sentence-Aware Chunking?

Chunks that follow sentence boundaries read better in results and give the model more coherent context. A simple fallback chunker is used if the LlamaIndex splitter cannot run.

### Why Two Knowledge Modes?

Mandatory and Optional cover different access patterns and keep token use predictable.

## Extensibility

### Adding New Backends

1. Create a class implementing `KnowledgeBackend`
2. Register it from your app's `hooks.py`: `huf_knowledge_backends = {"my_backend": "my_app.knowledge.MyBackend"}` (built-in keys cannot be overridden)
3. Declare its `score_kind` and advanced config schema as described in `backends/BACKEND_CONTRACT.md`

### Adding Extractors, Chunkers, Rerankers and Pipeline Stages

Chunkers, rerankers and pipeline stages are registered through the `huf_knowledge_chunkers`, `huf_knowledge_rerankers` and `huf_knowledge_pipeline_stages` hooks. Extractors are selected in `extractors/__init__.py` by file type.

## Security Considerations

- File and input access respects Frappe permissions on Knowledge Source and Knowledge Input
- URL inputs are validated before they are fetched, and redirects are re-validated
- Uploaded files are checked for type and size, and a malware scan stage can quarantine suspicious files (`scan_status`: Not Scanned, Clean, Suspicious, Scan Error)
- Duplicate content is detected through a source hash
- Agents can only search the sources linked to them through Agent Knowledge
- Retrievals are logged in Knowledge Retrieval Log on a best-effort basis, and usage is recorded on the Agent Run
- Secrets in external backend configuration are stored and masked by the knowledge API

## Evaluating Retrieval Quality

The `eval/` package provides datasets, metrics and a runner so you can measure retrieval quality on your own content before relying on it. There is also a Playground and an Insights overview in the frontend.

## Related Documents

See the testing guide for a step-by-step walkthrough, or open an issue on GitHub.
