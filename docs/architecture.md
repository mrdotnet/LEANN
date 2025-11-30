# CORTEX Architecture

## Executive Summary

CORTEX is the semantic memory and retrieval layer for the SmartPoints framework. It provides vector-based semantic search, RAG capabilities, and knowledge retrieval through a Go-native implementation with NATS JetStream integration, WASM browser support, and TypeScript/Node.js bindings.

This architecture replaces Python LEANN with a greenfield Go implementation optimized for:

- Single-binary deployment
- Distributed operation via NATS
- Browser embedding via WASM
- Cross-platform consistency

## Project Initialization

```bash
# Create CORTEX repository
mkdir -p cortex
cd cortex
go mod init github.com/smartpoints/cortex

# Initialize directory structure
mkdir -p cmd/cortex cmd/cortex-server cmd/cortex-worker
mkdir -p pkg/{core,index,search,embedding,transport,storage,filter}
mkdir -p internal/{config,testutil}
mkdir -p wasm js/src python/cortex_embed_worker
mkdir -p deploy tests/integration
```

## Decision Summary

| Category | Decision | Version | Affects | Rationale |
|----------|----------|---------|---------|-----------|
| Language | Go | 1.22+ | All | Single binary, WASM support, NATS ecosystem |
| CLI Framework | cobra | v1.8+ | CLI | Industry standard, auto-completions, kubectl/docker use it |
| Vector Index (native) | usearch (CGO) | Latest | Core, Search | Best performance, Go bindings available |
| Vector Index (WASM) | Client to service | N/A | WASM | Browser calls CORTEX service, not local ANN |
| Message Bus | NATS JetStream | 2.10+ | All | Exactly-once semantics, streams, SmartPoints platform |
| Index Storage | NATS Object Store | 2.10+ | Storage | Distributed, no filesystem dependency |
| Embedding Client | Pluggable interface | N/A | Embedding | NATS, HTTP, OpenAI implementations |
| Configuration | Viper | v1.18+ | All | Env vars + config files + flags |
| Logging | log/slog | stdlib | All | Structured logging, zero deps |
| Error Handling | fmt.Errorf + %w | stdlib | All | Simple, traceable, idiomatic |
| Testing | testing + testify | v1.9+ | Tests | Minimal deps, readable assertions |
| Linting | golangci-lint | v1.55+ | CI | Industry standard, strict config |
| Build | Makefile + goreleaser | Latest | CI/CD | Cross-platform builds and releases |

## Project Structure

```text
cortex/
├── cmd/
│   ├── cortex/                     # CLI binary
│   │   └── main.go
│   ├── cortex-server/              # NATS-connected service
│   │   └── main.go
│   └── cortex-worker/              # Embedding worker launcher
│       └── main.go
│
├── pkg/                            # Public packages (importable)
│   ├── core/                       # Core types and interfaces
│   │   ├── types.go               # Document, Passage, SearchResult
│   │   ├── options.go             # Functional options pattern
│   │   └── errors.go              # Error types
│   │
│   ├── index/                      # Index building and management
│   │   ├── builder.go             # IndexBuilder implementation
│   │   ├── format.go              # Index file format
│   │   └── usearch.go             # usearch HNSW wrapper (CGO)
│   │
│   ├── search/                     # Search implementation
│   │   ├── searcher.go            # Searcher implementation
│   │   └── results.go             # Result types and ranking
│   │
│   ├── embedding/                  # Embedding providers
│   │   ├── provider.go            # EmbeddingProvider interface
│   │   ├── nats.go                # NATS-based provider
│   │   ├── http.go                # HTTP/REST provider
│   │   └── openai.go              # OpenAI provider
│   │
│   ├── transport/                  # NATS JetStream transport
│   │   ├── client.go              # NATS client wrapper
│   │   ├── streams.go             # Stream definitions
│   │   └── handlers.go            # Message handlers
│   │
│   ├── storage/                    # Index storage backends
│   │   ├── store.go               # IndexStore interface
│   │   ├── nats_object.go         # NATS Object Store
│   │   ├── filesystem.go          # Local filesystem (dev)
│   │   └── memory.go              # In-memory (testing)
│   │
│   └── filter/                     # Metadata filtering
│       ├── filter.go              # Filter interface
│       └── operators.go           # ==, in, contains, <=, etc.
│
├── internal/                       # Private packages
│   ├── config/                     # Viper configuration
│   │   └── config.go
│   └── testutil/                   # Test utilities
│       ├── fixtures.go
│       └── mocks.go
│
├── wasm/                           # WASM build target
│   ├── main.go                    # WASM entry point
│   ├── client.go                  # CORTEX client for browser
│   └── Makefile                   # WASM build commands
│
├── js/                             # TypeScript/Node.js package
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts               # Package entry
│       ├── client.ts              # NATS/HTTP client
│       └── wasm.ts                # WASM loader
│
├── python/                         # Python embedding worker
│   ├── pyproject.toml
│   └── cortex_embed_worker/
│       ├── __init__.py
│       ├── worker.py              # NATS consumer
│       └── embeddings.py          # sentence-transformers
│
├── deploy/                         # Deployment configurations
│   ├── docker-compose.yml         # Dev environment
│   ├── Dockerfile.server
│   ├── Dockerfile.worker
│   └── nats-server.conf           # JetStream config
│
├── tests/                          # Integration tests
│   └── integration/
│       ├── nats_test.go
│       └── e2e_test.go
│
├── go.mod
├── go.sum
├── Makefile                        # Build commands
├── .golangci.yml                   # Linter config
├── .goreleaser.yml                 # Release config
└── README.md
```

## Functional Requirements to Architecture Mapping

| FR Category | Components | Packages |
|-------------|------------|----------|
| **FR-1: Core API** | Builder, Searcher, Filter | `pkg/core`, `pkg/index`, `pkg/search`, `pkg/filter` |
| **FR-2: CLI Tool** | cortex binary | `cmd/cortex`, `pkg/*` |
| **FR-3: NATS Integration** | Transport, Storage, Streams | `pkg/transport`, `pkg/storage` |
| **FR-4: Multi-Platform** | WASM, JS bindings | `wasm/`, `js/` |
| **FR-5: MCP Integration** | MCP server (future) | `cmd/cortex-mcp` (P2) |

## Technology Stack Details

### Core Technologies

| Technology | Version | Purpose | Documentation |
|------------|---------|---------|---------------|
| **Go** | 1.22+ | Primary language | [go.dev](https://go.dev) |
| **usearch** | Latest | HNSW vector index | [github.com/unum-cloud/usearch](https://github.com/unum-cloud/usearch) |
| **NATS** | 2.10+ | Message bus + Object Store | [nats.io](https://nats.io) |
| **cobra** | v1.8+ | CLI framework | [github.com/spf13/cobra](https://github.com/spf13/cobra) |
| **viper** | v1.18+ | Configuration | [github.com/spf13/viper](https://github.com/spf13/viper) |
| **testify** | v1.9+ | Test assertions | [github.com/stretchr/testify](https://github.com/stretchr/testify) |

### Python Worker Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.11+ | Embedding worker runtime |
| **sentence-transformers** | 3.0+ | Embedding computation |
| **nats-py** | Latest | NATS client for Python |
| **PyTorch** | 2.0+ | ML backend |

### Integration Points

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        CORTEX System Architecture                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                 │
│  │   Browser   │    │   Node.js   │    │  cortex CLI │                 │
│  │   (WASM)    │    │   Client    │    │   (Native)  │                 │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘                 │
│         │                  │                  │                         │
│         └──────────────────┴──────────────────┘                         │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      NATS JetStream                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │ Streams                                                     │ │   │
│  │  │  • CORTEX_EMBED   (embedding requests/responses)           │ │   │
│  │  │  • CORTEX_INDEX   (build jobs, status updates)             │ │   │
│  │  │  • CORTEX_SEARCH  (queries, results)                       │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │ Object Store                                                │ │   │
│  │  │  • cortex-indexes  (index files)                           │ │   │
│  │  │  • cortex-passages (passage data)                          │ │   │
│  │  │  • cortex-meta     (metadata)                              │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│         ┌──────────────────┼──────────────────┐                        │
│         ▼                  ▼                  ▼                        │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                 │
│  │cortex-server│    │ Embedding   │    │   Index     │                 │
│  │   (Go)      │    │   Worker    │    │   Builder   │                 │
│  │             │    │  (Python)   │    │    (Go)     │                 │
│  └─────────────┘    └─────────────┘    └─────────────┘                 │
│         │                  │                                            │
│         ▼                  ▼                                            │
│  ┌─────────────┐    ┌─────────────┐                                    │
│  │   usearch   │    │ sentence-   │                                    │
│  │   (HNSW)    │    │ transformers│                                    │
│  └─────────────┘    └─────────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### NATS Subject Hierarchy

| Subject | Direction | Purpose |
|---------|-----------|---------|
| `cortex.embed.request` | Client → Worker | Request embeddings for texts |
| `cortex.embed.response` | Worker → Client | Return computed embeddings |
| `cortex.index.build` | Client → Server | Trigger index build |
| `cortex.index.status` | Server → Client | Build progress/completion |
| `cortex.search.query` | Client → Server | Search query |
| `cortex.search.results` | Server → Client | Search results |

## Novel Pattern: Hybrid Go/Python Architecture

This architecture introduces a novel pattern for CORTEX: **Language-Bridged ML Services**.

### Pattern Description

**Problem:** Go excels at systems programming but lacks mature ML libraries. Python has the best ML ecosystem but poor deployment characteristics.

**Solution:** Use NATS as a language bridge:

- Go handles: CLI, API, storage, search, transport
- Python handles: Embedding computation only
- NATS provides: Async communication, load balancing, fault tolerance

### Pattern Implementation

```text
┌───────────────────┐         NATS          ┌───────────────────┐
│    Go Service     │◄──────────────────────►│   Python Worker   │
│                   │    cortex.embed.*     │                   │
│  - Receives text  │                       │  - Loads model    │
│  - Sends to NATS  │                       │  - Computes embed │
│  - Gets vectors   │                       │  - Returns vectors│
│  - Builds index   │                       │                   │
└───────────────────┘                       └───────────────────┘
```

### Benefits

1. **Deployment flexibility**: Go binary + Python worker can scale independently
2. **Language-appropriate code**: Each language does what it's best at
3. **Fault isolation**: Worker crash doesn't affect Go service
4. **Load balancing**: Multiple workers can consume from same queue
5. **Future-proof**: Can swap Python worker for Rust/Go ML when ready

## Implementation Patterns

These patterns ensure consistent implementation across all AI agents:

### Interface-First Design

All major components are defined by interfaces before implementation:

```go
// pkg/embedding/provider.go
type EmbeddingProvider interface {
    Embed(ctx context.Context, texts []string) ([][]float32, error)
    Dimension() int
    ModelName() string
}

// pkg/storage/store.go
type IndexStore interface {
    Save(ctx context.Context, name string, data []byte) error
    Load(ctx context.Context, name string) ([]byte, error)
    List(ctx context.Context) ([]string, error)
    Delete(ctx context.Context, name string) error
    Exists(ctx context.Context, name string) (bool, error)
}
```

### Functional Options Pattern

Use functional options for flexible, backwards-compatible APIs:

```go
// pkg/core/options.go
type BuilderOption func(*BuilderConfig)

func WithEmbeddingProvider(p EmbeddingProvider) BuilderOption {
    return func(c *BuilderConfig) { c.EmbeddingProvider = p }
}

func WithStore(s IndexStore) BuilderOption {
    return func(c *BuilderConfig) { c.Store = s }
}

// Usage
builder := NewBuilder(
    WithEmbeddingProvider(natsProvider),
    WithStore(objectStore),
)
```

### Context Propagation

All operations accept `context.Context` as first parameter:

```go
func (b *Builder) Build(ctx context.Context, name string) error
func (s *Searcher) Search(ctx context.Context, query string, opts ...SearchOption) ([]Result, error)
```

## Consistency Rules

### Naming Conventions

| Category | Convention | Example |
|----------|------------|---------|
| **Packages** | lowercase, single word | `embedding`, `storage`, `filter` |
| **Files** | lowercase, underscore | `nats_provider.go`, `object_store.go` |
| **Interfaces** | -er suffix or descriptive | `EmbeddingProvider`, `IndexStore` |
| **Structs** | PascalCase | `SearchResult`, `BuilderConfig` |
| **Methods** | PascalCase (exported) | `Build()`, `Search()` |
| **Variables** | camelCase | `embeddingProvider`, `indexStore` |
| **Constants** | PascalCase or UPPER_SNAKE | `DefaultTimeout`, `MAX_BATCH_SIZE` |
| **NATS Subjects** | dot.separated.lowercase | `cortex.embed.request` |
| **Object Store Buckets** | kebab-case | `cortex-indexes`, `cortex-meta` |

### Code Organization

```go
// File structure within a package:
// 1. Package declaration
// 2. Imports (stdlib, then external, then internal)
// 3. Constants
// 4. Types (interfaces first, then structs)
// 5. Constructor functions (New*)
// 6. Methods
// 7. Private helper functions
```

### Error Handling

```go
// Define package-level error types
var (
    ErrIndexNotFound    = errors.New("index not found")
    ErrEmbeddingFailed  = errors.New("embedding computation failed")
    ErrInvalidQuery     = errors.New("invalid query")
)

// Wrap errors with context
func (s *Searcher) Search(ctx context.Context, query string) ([]Result, error) {
    embeddings, err := s.provider.Embed(ctx, []string{query})
    if err != nil {
        return nil, fmt.Errorf("search failed: %w", err)
    }
    // ...
}

// Check specific errors
if errors.Is(err, ErrIndexNotFound) {
    // handle missing index
}
```

### Logging Strategy

```go
import "log/slog"

// Package-level logger with component context
var logger = slog.Default().With("component", "searcher")

// Structured logging with levels
logger.Info("search started",
    "query", query,
    "index", indexName,
)

logger.Error("search failed",
    "error", err,
    "query", query,
)

// Debug for verbose output
logger.Debug("embedding computed",
    "dimension", len(embedding),
    "latency_ms", latency.Milliseconds(),
)
```

## Data Architecture

### Core Data Types

```go
// pkg/core/types.go

// Document represents a source document before chunking
type Document struct {
    ID       string            `json:"id"`
    Content  string            `json:"content"`
    Metadata map[string]any    `json:"metadata"`
}

// Passage represents a chunk of text with its embedding
type Passage struct {
    ID         string            `json:"id"`
    DocumentID string            `json:"document_id"`
    Text       string            `json:"text"`
    Embedding  []float32         `json:"embedding,omitempty"`
    Metadata   map[string]any    `json:"metadata"`
    StartChar  int               `json:"start_char"`
    EndChar    int               `json:"end_char"`
}

// SearchResult represents a single search result
type SearchResult struct {
    Passage  Passage   `json:"passage"`
    Score    float32   `json:"score"`
    Distance float32   `json:"distance"`
}

// Index represents a searchable index
type Index struct {
    Name       string    `json:"name"`
    Created    time.Time `json:"created"`
    Updated    time.Time `json:"updated"`
    Dimension  int       `json:"dimension"`
    NumVectors int       `json:"num_vectors"`
    Model      string    `json:"model"`
}
```

### Index File Format

```text
cortex-indexes/{name}/
├── index.usearch        # usearch HNSW index binary
├── passages.jsonl       # Passage data (one JSON per line)
└── meta.json           # Index metadata
```

### NATS Message Schemas

```go
// Embedding Request
type EmbedRequest struct {
    RequestID string   `json:"request_id"`
    Texts     []string `json:"texts"`
    Model     string   `json:"model,omitempty"`
}

// Embedding Response
type EmbedResponse struct {
    RequestID  string      `json:"request_id"`
    Embeddings [][]float32 `json:"embeddings"`
    Dimension  int         `json:"dimension"`
    Error      string      `json:"error,omitempty"`
}

// Search Request
type SearchRequest struct {
    RequestID string         `json:"request_id"`
    Index     string         `json:"index"`
    Query     string         `json:"query"`
    TopK      int            `json:"top_k"`
    Filters   map[string]any `json:"filters,omitempty"`
}

// Search Response
type SearchResponse struct {
    RequestID string         `json:"request_id"`
    Results   []SearchResult `json:"results"`
    Error     string         `json:"error,omitempty"`
}
```

## API Contracts

### CLI Commands

```bash
# Build index
cortex build <name> --docs <path> [--model <model>] [--backend <nats|local>]

# Search index
cortex search <name> <query> [--top-k <n>] [--filter <expr>]

# Ask (RAG)
cortex ask <name> <question> [--model <llm>]

# List indexes
cortex list [--backend <nats|local>]

# Delete index
cortex delete <name>

# Server mode
cortex serve [--nats-url <url>] [--port <port>]
```

### Go Library API

```go
import "github.com/smartpoints/cortex/pkg/core"

// Building an index
builder := core.NewBuilder(
    core.WithNATSURL("nats://localhost:4222"),
    core.WithModel("facebook/contriever"),
)
builder.AddDocument(ctx, doc)
err := builder.Build(ctx, "my-index")

// Searching
searcher, _ := core.NewSearcher(ctx, "my-index",
    core.WithNATSURL("nats://localhost:4222"),
)
results, _ := searcher.Search(ctx, "query", core.WithTopK(10))
searcher.Close()
```

## Security Architecture

### Authentication

- NATS connections use token or NKey authentication
- Configuration via environment variables or config file
- No secrets in code or version control

### Authorization

- NATS subjects can be restricted per user/service
- Object Store buckets can have access controls
- CLI respects NATS user permissions

### Data Protection

- TLS for all NATS connections in production
- Embeddings stored without original text (optional)
- Metadata filtering respects access boundaries

```yaml
# Example NATS authorization config
authorization {
  users: [
    {
      user: cortex-server
      permissions: {
        publish: ["cortex.>"]
        subscribe: ["cortex.>"]
      }
    }
    {
      user: cortex-worker
      permissions: {
        subscribe: ["cortex.embed.request"]
        publish: ["cortex.embed.response"]
      }
    }
  ]
}
```

## Performance Considerations

### Embedding Batching

- Batch multiple texts in single embedding request
- Default batch size: 32 texts
- Reduces NATS round-trips

### Index Building

- Parallel document processing
- Streaming writes to Object Store
- Progress reporting via NATS

### Search Optimization

- usearch provides sub-millisecond ANN search
- Metadata filtering applied post-search
- Connection pooling for NATS clients

### Benchmarks (Target)

| Operation | Target Latency | Notes |
|-----------|----------------|-------|
| Embedding (batch 32) | < 500ms | Python worker |
| Search (top-10) | < 50ms | usearch + retrieval |
| Index load | < 1s | From Object Store |

## Deployment Architecture

### Development (Docker Compose)

```yaml
# deploy/docker-compose.yml
version: '3.8'
services:
  nats:
    image: nats:2.10-alpine
    command: ["-js", "-sd", "/data"]
    ports:
      - "4222:4222"
      - "8222:8222"
    volumes:
      - nats-data:/data

  embed-worker:
    build: ./python
    environment:
      - NATS_URL=nats://nats:4222
      - EMBEDDING_MODEL=facebook/contriever
    depends_on:
      - nats

  cortex-server:
    build: .
    command: ["serve"]
    environment:
      - NATS_URL=nats://nats:4222
    depends_on:
      - nats
      - embed-worker

volumes:
  nats-data:
```

### Production

- NATS cluster (3+ nodes) with JetStream
- Multiple embedding workers (GPU-enabled)
- CORTEX server as Kubernetes deployment
- Object Store with replication

## Development Environment

### Prerequisites

- Go 1.22+
- Python 3.11+ (for embedding worker)
- Docker and Docker Compose
- NATS CLI (optional, for debugging)

### Setup Commands

```bash
# Clone repository
git clone https://github.com/smartpoints/cortex.git
cd cortex

# Install Go dependencies
go mod download

# Install Python worker dependencies
cd python && pip install -e . && cd ..

# Start development environment
docker-compose -f deploy/docker-compose.yml up -d

# Run tests
make test

# Build CLI
make build

# Run linter
make lint
```

### Makefile Targets

```makefile
.PHONY: build test lint clean wasm

build:
	go build -o bin/cortex ./cmd/cortex

test:
	go test ./...

test-integration:
	go test -tags=integration ./tests/integration/...

lint:
	golangci-lint run

wasm:
	GOOS=js GOARCH=wasm go build -o wasm/cortex.wasm ./wasm

clean:
	rm -rf bin/ wasm/*.wasm
```

## Architecture Decision Records (ADRs)

### ADR-001: Go as Primary Language

**Decision:** Use Go instead of continuing with Python.

**Context:** Python LEANN works but has deployment complexity (venv, native deps). SmartPoints ecosystem uses NATS which has excellent Go support.

**Consequences:**

- Single binary deployment
- WASM compilation possible
- Must use external service for ML (embedding)

### ADR-002: NATS JetStream for All Communication

**Decision:** Use NATS JetStream as the sole message bus.

**Context:** SmartPoints already uses NATS. Alternatives (Kafka, RabbitMQ) would add operational complexity.

**Consequences:**

- Exactly-once semantics for critical operations
- Built-in persistence and replay
- Object Store for index files
- Tight coupling to NATS ecosystem

### ADR-003: usearch for Vector Index

**Decision:** Use usearch instead of FAISS or pure Go HNSW.

**Context:** Need high-performance ANN with Go bindings. FAISS Go bindings are immature. Pure Go implementations are too slow.

**Consequences:**

- CGO required for native builds
- Excellent performance (C++ core)
- WASM not possible for local search (use service)

### ADR-004: Python Embedding Worker

**Decision:** Keep Python for embedding computation, communicate via NATS.

**Context:** sentence-transformers and PyTorch have no viable Go alternatives. Hybrid architecture allows best of both worlds.

**Consequences:**

- Additional deployment component
- Network latency for embeddings
- Can scale workers independently
- Future: can replace with Go/Rust when ML ecosystem matures

### ADR-005: Interface-Based Extensibility

**Decision:** Define core components as interfaces with multiple implementations.

**Context:** Need flexibility for different environments (local dev, production, testing).

**Consequences:**

- Easy mocking for tests
- Swappable storage backends
- Multiple embedding providers supported
- Slightly more code upfront

---

_Generated by BMAD Decision Architecture Workflow v1.0_
_Date: 2025-11-30_
_For: Philippe_
_Project: CORTEX - SmartPoints Semantic Memory Layer_
