# LEANN Project Documentation

> **Low-storage Embedding Approximate Nearest Neighbors**
>
> The smallest vector index in the world. RAG Everything with LEANN!

**Version:** 0.3.5 | **License:** MIT | **Python:** 3.9 - 3.13

---

## Quick Reference

| Resource | Location |
|----------|----------|
| Main README | [README.md](../README.md) |
| Installation | `pip install leann` or `uv add leann` |
| CLI Command | `leann build`, `leann search`, `leann ask` |
| MCP Server | `leann_mcp` for Claude Code integration |

---

## 1. Project Overview

LEANN is a Python library for building extremely compact vector indexes that enable Retrieval-Augmented Generation (RAG) workflows. It provides:

- **Tiny indexes** - 10-100x smaller than traditional vector databases
- **Multiple backends** - HNSW (FAISS) and DiskANN (Microsoft)
- **Full RAG pipeline** - Document ingestion, embedding, search, and LLM integration
- **CLI tool** - Build and search indexes from the command line
- **MCP integration** - Use with Claude Code via Model Context Protocol

### Key Use Cases

- Personal knowledge bases (documents, notes, emails)
- Code search and understanding
- Chat history search (ChatGPT, Claude, Slack, iMessage)
- Semantic file search

---

## 2. Architecture

### Repository Structure

```
LEANN/                           # Monorepo with 8 packages
├── packages/
│   ├── leann-core/             # Core API, CLI, embeddings (main package)
│   ├── leann-backend-hnsw/     # FAISS HNSW implementation
│   ├── leann-backend-diskann/  # Microsoft DiskANN implementation
│   ├── leann/                  # Meta package (installs all)
│   ├── leann-mcp/              # MCP server package
│   ├── astchunk-leann/         # AST-aware code chunking
│   └── wechat-exporter/        # WeChat data export
├── apps/                        # Example RAG applications
├── tests/                       # Test suite (17 modules)
├── benchmarks/                  # Performance benchmarks
├── examples/                    # Usage examples
└── docs/                        # Documentation
```

### Core Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         LeannBuilder                             │
│  add_text() → Chunking → Embedding → Vector Index → .leann file │
└─────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────┐
│                        LeannSearcher                             │
│  query → Embedding → ANN Search → Passage Retrieval → Results   │
└─────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────┐
│                         LeannChat                                │
│  question → Search → Context Assembly → LLM → Answer            │
└─────────────────────────────────────────────────────────────────┘
```

### Plugin Architecture

Backends are discovered automatically via the `leann-backend-*` naming convention:

```python
from leann.registry import register_backend

@register_backend("hnsw")
class HNSWBackend(LeannBackendFactoryInterface):
    @staticmethod
    def builder(**kwargs) -> LeannBackendBuilderInterface: ...
    @staticmethod
    def searcher(index_path, **kwargs) -> LeannBackendSearcherInterface: ...
```

---

## 3. Public API

### LeannBuilder

Build vector indexes from text documents.

```python
from leann import LeannBuilder

builder = LeannBuilder(
    backend_name="hnsw",              # or "diskann"
    embedding_model="facebook/contriever",
    embedding_mode="sentence-transformers",  # or "openai", "mlx", "ollama"
)

builder.add_text("Document content", metadata={"source": "file.txt"})
builder.build_index("my_index.leann")
```

**Key Parameters:**
- `backend_name`: `"hnsw"` (default) or `"diskann"`
- `embedding_model`: HuggingFace model name or OpenAI model
- `embedding_mode`: `"sentence-transformers"`, `"openai"`, `"mlx"`, `"ollama"`
- `is_compact`: Use CSR compact storage (default: True)
- `is_recompute`: Enable embedding recomputation during search (default: True)

### LeannSearcher

Search vector indexes.

```python
from leann import LeannSearcher

searcher = LeannSearcher("my_index.leann")
results = searcher.search(
    query="How does authentication work?",
    top_k=5,
    complexity=64,
    metadata_filters={"chapter": {"<=": 5}}
)

for r in results:
    print(f"Score: {r.score:.3f} - {r.text[:100]}")

searcher.cleanup()  # Release resources
```

**Key Parameters:**
- `top_k`: Number of results (default: 5)
- `complexity`: Search depth, higher = more accurate (default: 64)
- `metadata_filters`: Post-search filtering
- `use_grep`: Use grep-based text search instead of semantic

### LeannChat

RAG chat interface with LLM integration.

```python
from leann import LeannChat

chat = LeannChat(
    "my_index.leann",
    llm_config={"provider": "openai", "model": "gpt-4"}
)

answer = chat.ask("What are the main features?")
print(answer)
```

---

## 4. CLI Reference

```bash
# Build index from documents
leann build my-docs --docs ./documents

# Build from multiple sources
leann build my-code --docs ./src ./tests ./config

# Search an index
leann search my-docs "authentication flow"

# Ask questions (RAG)
leann ask my-docs "How does error handling work?"

# List all indexes
leann list

# Remove an index
leann remove my-docs
```

### Build Options

| Flag | Default | Description |
|------|---------|-------------|
| `--backend-name` | hnsw | Backend: hnsw or diskann |
| `--embedding-model` | facebook/contriever | Embedding model |
| `--embedding-mode` | sentence-transformers | Embedding backend |
| `--doc-chunk-size` | 256 | Chunk size in tokens |
| `--doc-chunk-overlap` | 128 | Chunk overlap in tokens |
| `--file-types` | (all supported) | Filter by extension |
| `--compact/--no-compact` | --compact | Use CSR storage |
| `--force` | false | Rebuild existing index |

---

## 5. Technology Stack

| Category | Technology | Version |
|----------|------------|---------|
| Language | Python | 3.9 - 3.13 |
| Package Manager | uv | Latest |
| ML Framework | PyTorch | >= 2.0.0 |
| Embeddings | sentence-transformers | >= 3.0.0 |
| Document Processing | LlamaIndex | >= 0.12.0 |
| Vector Backends | FAISS (HNSW), DiskANN | Custom builds |
| Serialization | msgpack, protobuf | - |
| IPC | ZeroMQ | - |
| Linting | ruff | 0.12.7 |
| Testing | pytest | >= 7.0 |

### Platform Support

| Platform | Architectures | Notes |
|----------|---------------|-------|
| Ubuntu 20.04+ | x86_64, ARM64 | Intel MKL (x86), OpenBLAS (ARM) |
| macOS 13.3+ | Intel, Apple Silicon | Accelerate framework, MLX optional |
| WSL2 | x86_64 | Linux compatibility |

---

## 6. Development

### Setup

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Clone and build
git clone https://github.com/LEANN-RAG/LEANN-RAG.git
cd LEANN-RAG

# Install system deps (Ubuntu)
sudo apt-get install libomp-dev libboost-all-dev protobuf-compiler \
                     libabsl-dev libmkl-full-dev libaio-dev libzmq3-dev

# Build
uv sync
```

### Testing

```bash
# Run all tests
pytest tests/

# With coverage
pytest tests/ --cov=leann --cov-report=html

# Skip slow/integration tests
pytest tests/ -m "not slow and not integration"
```

### Code Quality

```bash
# Format
ruff format

# Lint with auto-fix
ruff check --fix

# Pre-commit hooks
pre-commit run --all-files
```

### Releasing

1. Go to Actions → `release-manual.yml`
2. Click "Run workflow"
3. Enter version (e.g., `0.3.6`)
4. Workflow handles versioning, building, and PyPI upload

---

## 7. Key Files Reference

### Core Source Files

| File | Lines | Description |
|------|-------|-------------|
| [api.py](../packages/leann-core/src/leann/api.py) | 1,307 | Main API: Builder, Searcher, Chat |
| [cli.py](../packages/leann-core/src/leann/cli.py) | ~1,700 | CLI implementation |
| [chat.py](../packages/leann-core/src/leann/chat.py) | ~900 | LLM integration |
| [embedding_compute.py](../packages/leann-core/src/leann/embedding_compute.py) | ~1,200 | Embedding computation |
| [hnsw_backend.py](../packages/leann-backend-hnsw/leann_backend_hnsw/hnsw_backend.py) | ~400 | HNSW implementation |
| [diskann_backend.py](../packages/leann-backend-diskann/leann_backend_diskann/diskann_backend.py) | ~470 | DiskANN implementation |

### Configuration Files

| File | Purpose |
|------|---------|
| [pyproject.toml](../pyproject.toml) | Workspace configuration |
| [.pre-commit-config.yaml](../.pre-commit-config.yaml) | Pre-commit hooks |
| [packages/leann-core/pyproject.toml](../packages/leann-core/pyproject.toml) | Core package config |

---

## 8. Existing Documentation

| Document | Description |
|----------|-------------|
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines |
| [RELEASE.md](RELEASE.md) | Release process |
| [features.md](features.md) | Feature documentation |
| [faq.md](faq.md) | Frequently asked questions |
| [roadmap.md](roadmap.md) | Project roadmap |
| [configuration-guide.md](configuration-guide.md) | Configuration options |
| [ast_chunking_guide.md](ast_chunking_guide.md) | AST-aware code chunking |
| [metadata_filtering.md](metadata_filtering.md) | Metadata filter API |
| [grep_search.md](grep_search.md) | Grep search feature |
| [normalized_embeddings.md](normalized_embeddings.md) | Embedding normalization |
| [slack-setup-guide.md](slack-setup-guide.md) | Slack MCP setup |

---

## 9. Example Applications

The `apps/` directory contains ready-to-use RAG applications:

| Application | Description |
|-------------|-------------|
| `document_rag.py` | Document Q&A |
| `code_rag.py` | Code search |
| `chatgpt_rag.py` | ChatGPT export search |
| `claude_rag.py` | Claude export search |
| `slack_rag.py` | Slack workspace search |
| `email_rag.py` | Email search |
| `browser_rag.py` | Browser history search |

---

## 10. MCP Integration

LEANN includes an MCP server for Claude Code integration:

```json
{
  "mcpServers": {
    "leann": {
      "command": "leann_mcp"
    }
  }
}
```

**Available Tools:**
- `leann_search` - Semantic code search
- `leann_list` - List available indexes

---

*Generated by BMAD Document Project Workflow v1.2.0*
*Scan Date: 2025-11-30 | Scan Level: Exhaustive*
