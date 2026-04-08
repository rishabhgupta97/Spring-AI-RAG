# Spring AI RAG Backend (Java + Spring Boot + Redis + PostgreSQL)

A hands-on Retrieval Augmented Generation (RAG) backend built with Spring Boot and Spring AI.

This project ingests knowledge from multiple sources (PDF, Wiki markdown, PostgreSQL), chunks it by source strategy, stores embeddings in Redis Vector Store, retrieves relevant context with semantic search + metadata rules, and generates grounded answers using an LLM.

## What This Project Does

- Ingests documents from:
  - `data/pdfs` (PDF files)
  - `data/wiki` (Markdown wiki files)
  - PostgreSQL tables (`faqs`, `release_notes`, `announcements`)
- Applies source-specific chunking:
  - PDF: fixed-size chunking with overlap
  - Wiki: heading-based semantic sections
  - DB: one row-level chunk per record
- Stores chunks and metadata in Redis vector store
- Uses semantic retrieval (`similaritySearch`) + metadata filtering/ranking
- Builds grounded prompts with citations and asks the chat model for final answers

## Tech Stack

- Java 17
- Spring Boot 3.5.x (snapshot in this repo)
- Spring AI 1.1.2
- OpenAI Embeddings + Chat Model via Spring AI starter
- Redis Stack (vector search)
- PostgreSQL
- PDFBox (PDF parsing)
- Gradle
- Docker Desktop
- Redis Insight (optional UI)
- DBeaver (optional DB UI)

## High-Level Architecture

```mermaid
flowchart LR
  A[PDF files data/pdfs] --> I[IngestionOrchestrator]
  B[Wiki files data/wiki] --> I
  C[(PostgreSQL)] --> I

  I --> D[IngestedDocument]
  D --> E[ChunkingOrchestrator]

  E --> F[PDF Pragmatic Chunker]
  E --> G[Wiki Semantic Chunker]
  E --> H[Database Chunker]

  F --> J[ChunkVectorStoreService]
  G --> J
  H --> J

  J --> K[(Redis Vector Store)]

  Q[User Question] --> R[PromptOrchestrator]
  R --> S[RetrievalService]
  S --> K
  K --> S
  S --> T[ContextBuilder + GroundingPolicy]
  T --> U[ChatService]
  U --> V[ChatClient / LLM]
  V --> W[Grounded Answer with Citations]
```

## Project Structure

```text
src/main/java/com/nexacorp/ai/
  config/                 # Chat client and Redis vector store config
  controller/             # REST APIs
  ingestion/              # PDF/Wiki/DB ingestion + orchestrator
  chunking/               # Chunking strategies + orchestrator
  vectorstore/            # Add/delete chunks in Redis vector store
  retrieval/              # Similarity search + metadata filters
  prompt/                 # Context builder, system prompt loader, grounding policy
  service/                # Chat orchestration

src/main/resources/
  application.properties
  prompts/system-prompt.st

data/
  db/schema.sql
  db/data.sql
  pdfs/
  wiki/
```

## End-to-End Flow

1. Ingestion
- `KnowledgeLifecycleService` triggers ingest/delete operations.
- `IngestionOrchestrator` reads from PDF/Wiki/DB.

2. Chunking
- `ChunkingOrchestrator` routes by source:
  - `PDF` -> `PdfPragmaticChunker`
  - `WIKI` -> `WikiSemanticChunker`
  - `DB` -> `DatabaseChunker`

3. Vector Storage
- `ChunkVectorStoreService.store(...)` converts chunks to Spring AI `Document` and calls `vectorStore.add(...)`.
- `RedisVectorStore` internally uses the configured `EmbeddingModel` to create embeddings and stores vectors + metadata in Redis.

4. Retrieval
- `RetrievalService.retrieve(query)` performs vector similarity search.
- Applies domain filters (for example DB visibility and effective date checks).

5. Prompting and Answer
- `PromptOrchestrator` builds context + grounding rules + system instructions.
- `ChatService` sends final prompt to LLM via `ChatClient`.
- Response is returned by `/api/chat`.

## Local Setup (Docker Desktop)

### 1. Prerequisites

- Docker Desktop running
- Java 17+
- Gradle wrapper (`./gradlew`)
- OpenAI API key

### 2. Start Redis Stack and PostgreSQL

```bash
docker run -d --name rag-redis \
  -p 6379:6379 \
  -p 8001:8001 \
  redis/redis-stack:latest

docker run -d --name rag-postgres \
  -e POSTGRES_USER=nexa \
  -e POSTGRES_PASSWORD=nexa \
  -e POSTGRES_DB=nexacorp_knowledge \
  -p 5432:5432 \
  postgres:16
```

### 3. Load schema and seed data into PostgreSQL

Run from repo root:

```bash
cat data/db/schema.sql | docker exec -i rag-postgres psql -U nexa -d nexacorp_knowledge
cat data/db/data.sql | docker exec -i rag-postgres psql -U nexa -d nexacorp_knowledge
```

### 4. Configure environment variables

```bash
export OPENAI_API_KEY="your_openai_key"
```

Application defaults in `src/main/resources/application.properties`:
- PostgreSQL: `localhost:5432`, DB `nexacorp_knowledge`, user/pass `nexa/nexa`
- Redis: `localhost:6379`

### 5. Run the application

```bash
chmod +x gradlew
./gradlew bootRun
```

Health check:

```bash
curl http://localhost:8080/health
```

## API Endpoints

Base URL: `http://localhost:8080`

### 1. Ingest all sources

```bash
curl -X POST http://localhost:8080/api/admin/lifecycle/ingest-all
```

### 2. Delete all vectors

```bash
curl -X DELETE http://localhost:8080/api/admin/lifecycle/delete-all
```

### 3. Ingest one source entity

```bash
curl -X POST http://localhost:8080/api/admin/lifecycle/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "sourceType": "WIKI",
    "name": "platform-overview.md"
  }'
```

Examples for `sourceType`:
- `PDF` with file name from `data/pdfs`
- `WIKI` with file name from `data/wiki`
- `DATABASE` with table name: `faqs` or `release_notes` or `announcements`

### 4. Delete one source identity

```bash
curl -X DELETE http://localhost:8080/api/admin/lifecycle/delete \
  -H "Content-Type: application/json" \
  -d '{
    "sourceType": "PDF",
    "name": "sample.pdf"
  }'
```

### 5. Ask a question

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What is the current work from home policy?"
  }'
```

## Redis Insight + Redis Commands

### Option A: Use Redis Insight in browser (from Redis Stack)

- Open: `http://localhost:8001`
- Add Redis database connection:
  - Host: `localhost`
  - Port: `6379`

### Option B: Desktop Redis Insight app

- Install Redis Insight desktop app and connect to `localhost:6379`.

### Useful Redis commands (vector/index inspection)

```bash
docker exec -it rag-redis redis-cli
```

Inside `redis-cli`:

```text
FT._LIST
FT.INFO nexacorp_index
KEYS *
```

If keys are many, prefer scan:

```text
SCAN 0 MATCH * COUNT 100
```

## DBeaver Setup for PostgreSQL

1. Open DBeaver -> New Database Connection -> PostgreSQL
2. Connection details:
- Host: `localhost`
- Port: `5432`
- Database: `nexacorp_knowledge`
- Username: `nexa`
- Password: `nexa`
3. Test Connection -> Finish
4. Verify tables:
- `faqs`
- `release_notes`
- `announcements`

## Testing

Run tests:

```bash
./gradlew test --no-daemon
```

Current Gradle test memory config in this project:
- `-Xmx1g`
- `-Xms512m`

## Learnings from This Build

- RAG quality depends heavily on chunking strategy per source type.
- Metadata design is crucial for safe and relevant retrieval.
- Retrieval is not only vector similarity; post-filtering rules improve trust.
- Prompt grounding policies and citation instructions reduce hallucinations.
- Operational details (SSL certificates, Docker services, schema bootstrap) matter as much as model calls.

## Common Issues

### 1. SSL handshake error to model provider

Symptom:
- `SSLHandshakeException`
- `PKIX path building failed`

Typical cause:
- Missing corporate proxy/root CA in JVM truststore.

### 2. Redis index/schema concerns

- Ensure Redis Stack image is used (`redis/redis-stack`).
- This project initializes vector schema in `VectorStoreConfig`.

### 3. Empty retrieval results

- Run ingest endpoint first.
- Validate source files in `data/pdfs` and `data/wiki`.
- Verify DB data is loaded.

## Notes

- The default domain and sample data are intentionally enterprise-style for learning.
- You can replace company names, source docs, and DB seed data with your own domain data for portfolio use.
