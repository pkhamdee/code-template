# Progress

Track your progress through the modules. Update this file as you complete tasks - Claude Code reads this to understand where you are in the project.

## Convention
- `[ ]` = Not started
- `[-]` = In progress
- `[x]` = Completed

## Modules

### Module 1: App Shell + Observability
- [ ] Supabase project setup (Auth, database)
- [ ] Frontend shell: auth flow + chat UI
- [ ] Backend: FastAPI + OpenAI Responses API (managed threads + file_search)
- [ ] Streaming responses via SSE
- [ ] LangSmith tracing

### Module 2: BYO Retrieval + Memory
- [ ] Architectural decision: replace or keep Responses API (see PRD)
- [ ] Ingestion UI: drag-and-drop upload + file storage
- [ ] Pipeline: chunking → embedding → pgvector
- [ ] Retrieval tool wired into chat
- [ ] Chat Completions API integration (OpenRouter/Ollama/LM Studio)
- [ ] Chat history storage (stateless API - you manage memory)
- [ ] Realtime ingestion status

### Module 3: Record Manager
- [ ] Content hashing
- [ ] Change detection - only process new/modified files

### Module 4: Metadata Extraction
- [ ] LLM-extracted structured metadata
- [ ] Filtered retrieval by metadata

### Module 5: Multi-Format Support
- [ ] PDF/DOCX/HTML/Markdown via Docling
- [ ] Cascade deletes

### Module 6: Hybrid Search & Reranking
- [ ] Keyword + vector search
- [ ] RRF combination
- [ ] Reranking

### Module 7: Additional Tools
- [ ] Text-to-SQL tool
- [ ] Web search fallback

### Module 8: Sub-Agents
- [ ] Full-document scenario detection
- [ ] Isolated sub-agent with its own tools
- [ ] Nested tool call display in UI
- [ ] Reasoning shown from main agent and sub-agents
