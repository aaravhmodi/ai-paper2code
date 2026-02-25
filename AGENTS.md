# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

AI Paper-to-Code Generator — a RAG system that retrieves arXiv paper embeddings from ChromaDB and generates code using Mistral-7B. See `README.md` for architecture details.

### Services

| Service | Command | Port |
|---|---|---|
| FastAPI backend | `uvicorn src.server:app --host 0.0.0.0 --port 8000` | 8000 |
| Streamlit frontend | `streamlit run src/frontend.py --server.port 8501 --server.headless true` | 8501 |

### Key Caveats

- **PATH**: Pip installs scripts to `~/.local/bin`. Ensure `export PATH="$HOME/.local/bin:$PATH"` is in your shell before running `uvicorn` or `streamlit`.
- **Mistral-7B model**: The generation step uses `mistralai/Mistral-7B-v0.1` (gated, ~14GB). Without a GPU and `HF_TOKEN` env var (or `.env` file), generation will return a graceful error. The retrieval step (ChromaDB + sentence-transformers) works independently.
- **ChromaDB**: Pre-populated at `db/chroma_db/` with 80 paper embeddings. No separate database server needed — it runs embedded in-process.
- **No automated tests or linter config**: The repository has no `tests/` directory, no `pytest` config, and no linting configuration (no `.flake8`, `pyproject.toml [tool.ruff]`, etc.).
- **Import style**: Source files use `from src.X import ...` — run all commands from the workspace root (`/workspace`).
