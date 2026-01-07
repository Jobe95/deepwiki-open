# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DeepWiki-Open generates interactive wikis for GitHub/GitLab/Bitbucket repositories using AI. It analyzes code, generates documentation, creates Mermaid diagrams, and provides RAG-powered Q&A.

## Commands

### Backend (Python/FastAPI)
```bash
# Install dependencies
python -m pip install poetry==2.0.1 && poetry install -C api

# Run API server (port 8001)
python -m api.main

# Run tests
poetry run -C api pytest api/
```

### Frontend (Next.js)
```bash
# Install dependencies
yarn install

# Dev server (port 3000)
yarn dev

# Build
yarn build

# Lint
yarn lint
```

### Docker
```bash
docker-compose up
```

## Architecture

### Backend (`api/`)
- **api.py**: FastAPI app with endpoints for wiki cache, model config, export, health checks
- **rag.py**: RAG component using AdalFlow. Contains `Memory` class for conversation history, `RAG` class for retrieval with FAISS
- **data_pipeline.py**: Repository cloning (`download_repo`), document reading (`read_all_documents`), embedding generation (`transform_documents_and_save_to_db`), `DatabaseManager` class
- **config.py**: Loads JSON configs from `api/config/`, manages providers (Google, OpenAI, OpenRouter, Ollama, Bedrock, Azure, Dashscope), embedder type selection via `DEEPWIKI_EMBEDDER_TYPE` env var
- **simple_chat.py**: Streaming chat completions endpoint
- **websocket_wiki.py**: WebSocket handler for wiki generation chat

### Frontend (`src/`)
- **src/app/page.tsx**: Home page with repo input, model selection, wiki generation
- **src/app/[owner]/[repo]/page.tsx**: Wiki display page
- **src/components/**: Mermaid.tsx (diagram rendering), Ask.tsx (RAG chat), ConfigurationModal.tsx

### Config Files (`api/config/`)
- **generator.json**: LLM providers and models for text generation
- **embedder.json**: Embedding model configs (OpenAI, Google, Ollama, Bedrock)
- **repo.json**: File filters (excluded dirs/files)
- **lang.json**: Supported languages

### Data Storage (default: `~/.adalflow/`)
- `repos/`: Cloned repositories
- `databases/`: Embedding databases (.pkl)
- `wikicache/`: Generated wiki cache

## Key Patterns

### Provider System
Models configured in `generator.json`, accessed via `get_model_config(provider, model)`. Supported: google, openai, openrouter, ollama, bedrock, azure, dashscope.

### Embedder Selection
Set `DEEPWIKI_EMBEDDER_TYPE` env var to: `openai` (default), `google`, `ollama`, or `bedrock`. Config loaded from corresponding `embedder_*` key in `embedder.json`.

### File Filtering
`read_all_documents()` supports inclusion/exclusion modes:
- Exclusion (default): Uses `DEFAULT_EXCLUDED_DIRS`/`DEFAULT_EXCLUDED_FILES` from config.py
- Inclusion: When `included_dirs`/`included_files` provided, only those are processed

### Wiki Cache
Cache path format: `~/.adalflow/wikicache/deepwiki_cache_{repo_type}_{owner}_{repo}_{language}.json`

## Environment Variables

Required (at least one):
- `GOOGLE_API_KEY` - For Gemini models and Google embeddings
- `OPENAI_API_KEY` - For OpenAI models and embeddings

Optional:
- `OPENROUTER_API_KEY`, `AZURE_OPENAI_*`, `AWS_*` (for Bedrock)
- `OLLAMA_HOST` - Default: http://localhost:11434
- `DEEPWIKI_EMBEDDER_TYPE` - openai/google/ollama/bedrock
- `DEEPWIKI_CONFIG_DIR` - Custom config directory
- `PORT` - API port (default: 8001)
- `LOG_LEVEL`, `LOG_FILE_PATH` - Logging config

## Commit/PR Guidelines

Do not include Claude attribution in commit messages or PRs (no "Generated with Claude Code", no Co-Authored-By).
