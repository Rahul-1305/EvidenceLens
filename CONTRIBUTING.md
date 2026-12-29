# Contributing to EvidenceLens

EvidenceLens is a local RAG portfolio project designed to make retrieval and evidence-grounding behavior transparent.

## Development setup

1. Install Python 3.12.
2. Create a virtual environment and install requirements: `python -m pip install -r requirements.txt`.
3. Start the local application: `python -m uvicorn app:app --host 127.0.0.1 --port 8001`.
4. Use only the synthetic examples or documents you have permission to use.

## Quality checks

Run these before opening a pull request:

```sh
python -m unittest discover -s tests -v
python scripts/live_smoke.py
python benchmark.py --suite both --output benchmark-results.json
node --check web/app.js
```

Do not commit `.env`, API keys, local database files, virtual environments or uploaded private documents. Test provider integrations with deterministic test doubles where possible; explicitly distinguish external integration tests from actual model-quality evaluation.

## Change guidelines

- Keep document citations and provenance intact when modifying retrieval.
- Include tests for changes to ingestion, storage lifecycle, retrieval, or claim validation.
- Describe the tradeoff or limitation introduced by each change.
- Never report benchmark improvements without reproducible test data.
- Follow the repository's applicable license terms. Public visibility alone does not grant permission to redistribute or modify code.
