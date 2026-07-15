# RAG ChatBot

A fully local chatbot that runs open-source LLMs on your own machine with llama.cpp and Chroma. It works in two modes:

- **Chat** — a conversation-aware assistant (ChatGPT-like).
- **RAG** — answers questions using your own Markdown documents as context.

> [!WARNING]
> LLMs can hallucinate. Don't trust answers blindly.

## How it works

1. Your Markdown files are split into chunks, embedded, and stored in Chroma.
2. When you ask a question, the most relevant chunks are retrieved.
3. The LLM uses those chunks as context to write the answer.
4. Chat history is remembered so follow-up questions stay in context.

The index updates incrementally: when a document changes, only its chunks are re-processed instead of rebuilding everything.

## Prerequisites

- Python 3.12+ and Poetry 2.3+
- A GPU with CUDA 12.4+ or Apple Silicon (M-series)
- Docker + Docker Compose
- Node 22+ and Yarn (for the UI)

## Setup

Copy the example env files and fill them in:

```shell
cp .env.example .env
cp frontend/.env.example frontend/.env
```

Install everything and start the llama.cpp server (pick one):

```shell
make setup_cuda     # NVIDIA GPU
make setup_metal    # Apple Silicon
```

Install the UI dependencies:

```shell
cd frontend && nvm use && yarn
```

## Configuration

Set these in `.env`:

| Variable | What it does | Example |
|---|---|---|
| `MODEL` | Name of the GGUF model to load | `Meta-Llama-3.1-8B-Instruct-Q4_K_M` |
| `MODEL_URL` | URL of the GGUF file on HuggingFace | (the `.gguf` download URL) |
| `EMBEDDING_MODEL` | Sentence-Transformers model for retrieval | `all-MiniLM-L6-v2` |
| `SYNTHESIS_STRATEGY` | How context is combined | `tree-summarization` |

The model is downloaded automatically to `/models` on first run. Restart the chatbot after changing the model.

> [!IMPORTANT]
> If you change the embedding model, rebuild the index from scratch — old and new embeddings aren't compatible.

## Build the index

Put your Markdown files in `docs/`, then run:

```shell
make migrate_db
cd scripts && PYTHONPATH=.:../backend python memory_builder.py --chunk-size 1000 --chunk-overlap 50
```

## Run

```shell
make start
```

- UI: localhost port 5173
- API: localhost port 8000

Toggle **RAG mode** in the UI to ask questions about your documents, or upload a Markdown file directly — it's chunked, embedded, and indexed automatically.

## Useful make commands

| Command | Description |
|---|---|
| `make start` | Start backend + frontend |
| `make test` | Run tests |
| `make tidy` | Format and lint (Ruff) |
| `make stop_llama_server` | Stop the llama.cpp server |
| `make clean` | Remove the environment and caches |

## Tech stack

FastAPI · llama.cpp · Chroma · Sentence Transformers · SQLite + Alembic · React + Vite + TypeScript
