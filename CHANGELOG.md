# Changelog

## 2.0.0 — 2026-12-29

- New standalone, responsive knowledge workspace.
- PDF, DOCX, plain-text and Markdown ingestion with page or heading provenance.
- SQLite FTS5 BM25, local hybrid reranking and optional cached model embeddings with reciprocal rank fusion.
- Optional Ollama and OpenAI-compatible structured LLM output, citation IDs and exact-quote checks.
- Collection-scoped document versioning, deduplication, embedding-cache invalidation, history and feedback.
- Synthetic retrieval evaluation, two corpora and 52 benchmark cases.
- Thirty-four automated tests and a live HTTP smoke test.
- Windows launcher, Docker and GitHub CI configuration, portfolio documentation.

External model inference, Docker runtime and visual browser interactions were not validated in the development environment.

## 1.0.0 — Initial portfolio MVP

- Text document indexing, basic retrieval and extractive answering.
- Optional local-model integration and source citations.
- Initial automated API tests.
