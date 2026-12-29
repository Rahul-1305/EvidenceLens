# EvidenceLens 2.0 — Project brief

**Problem:** Knowledge assistants can return plausible but unsupported answers from disconnected documents.

**Solution:** EvidenceLens ingests PDF, DOCX, Markdown and text into a versioned knowledge base. It retrieves relevant chunks and returns either a verbatim extract or optional structured LLM claims, preserving page and section evidence.

**Engineering contribution:** The project exposes retrieval, cache invalidation, provenance, validation and evaluation explicitly rather than hiding all behavior behind a chatbot abstraction.

- Ingestion: bounded uploads, content hash deduplication, page/section-aware chunking.
- Retrieval: BM25, local hybrid scoring, cached dense embeddings and rank fusion.
- Grounding: checked citation IDs, source quotes and selected numeric consistency checks.
- Lifecycle: collections, revisions, deletion, history and feedback.
- Evaluation: 52 synthetic cases; 34 automated tests; live HTTP workflow smoke test.

**Scope:** Single-workspace local portfolio app. Optional LLM modes require an actual configured provider and have only been contract-tested using a deterministic HTTP test double. Benchmarks were used in tuning and are in-sample; they cannot support universal accuracy claims. Docker and browser visual verification remain untested.

**Demo:** Use the starter launcher, load demo documents, query incident acknowledgement timing, ask an unsupported question, upload the example PDF and inspect a page-specific citation. Run evaluation and show the actual test report.

See [architecture](../ARCHITECTURE.md), [demo](../DEMO.md) and [validation](../VALIDATION.md) for details.
