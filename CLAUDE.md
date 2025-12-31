# CLAUDE.md

_Guidance for Claude Code (claude.ai/code) when working in this repository. If it's also useful to humans (probably most things!), put the instructions in README.md instead._

Import @README.md

## Quick Reference

```bash
# Essential commands
make dev-compose          # Start full dev environment with Docker
make check                # Run lint, validate schemas, and all tests
make build                # Build the registry binary
make publisher            # Build the publisher CLI tool

# Testing
make test                 # Run unit tests only
make test-all             # Run unit + integration tests
make lint                 # Run golangci-lint
make lint-fix             # Run golangci-lint with auto-fix
```

## Project Structure

```
├── cmd/                     # Application entry points
│   ├── publisher/           # CLI tool for publishing servers
│   └── registry/            # Main registry server application
├── internal/                # Private application code
│   ├── api/                 # HTTP handlers, routing, and middleware
│   │   ├── handlers/v0/     # Versioned API handlers (servers, publish, auth, etc.)
│   │   └── router/          # Huma API router setup
│   ├── auth/                # JWT token handling and namespace blocking
│   ├── config/              # Configuration via env vars (MCP_REGISTRY_* prefix)
│   ├── database/            # Database interface + PostgreSQL/in-memory implementations
│   ├── importer/            # Seed data import functionality
│   ├── service/             # Business logic layer (RegistryService)
│   ├── telemetry/           # Prometheus metrics and OpenTelemetry
│   └── validators/          # Input validation including package registry validators
│       └── registries/      # Package registry validators (npm, pypi, oci, nuget, mcpb)
├── pkg/                     # Public packages (importable by external code)
│   ├── api/v0/              # API request/response types (ServerJSON, etc.)
│   └── model/               # Core data models (Package, Transport, Repository)
├── tests/integration/       # Integration tests with Docker Compose
├── tools/                   # Schema validation tools
├── deploy/                  # Pulumi deployment (GCP, local Kubernetes)
└── docs/                    # Documentation (Diátaxis structure)
```

## Code Conventions

### Go Patterns

- **Go version**: 1.24.x required
- **Module path**: `github.com/modelcontextprotocol/registry`
- **HTTP Framework**: [huma/v2](https://github.com/danielgtaylor/huma) for OpenAPI-first API design
- **Database**: Interface-based (`database.Database`) with PostgreSQL and in-memory implementations
- **Configuration**: Environment variables via `caarlos0/env/v11` with `MCP_REGISTRY_` prefix
- **Testing**: `testify` for assertions; table-driven tests preferred
- **Linting**: golangci-lint v2.4.0 with extensive linter set (see `.golangci.yml`)

### Package Organization

- `internal/` for private implementation code
- `pkg/` for types that may be imported by external tools
- Handlers in `internal/api/handlers/v0/` follow pattern: register endpoints with `Register*Endpoints(api, service)`
- Services are interface-based for testability

### Test Conventions

- Tests use `_test` package suffix (e.g., `package v0_test`)
- In-memory database (`database.NewMemoryDB()`) for unit tests
- Table-driven tests with descriptive `name` fields
- Integration tests require Docker and run via `make test-integration`
- Use `httptest.NewRecorder()` and `httptest.NewRequest()` for handler tests

### API Conventions

- All API endpoints are versioned under `/v0/`
- Request/response types in `pkg/api/v0/types.go`
- Use huma's `huma.Error*` functions for error responses (e.g., `huma.Error400BadRequest`)
- JSON responses use snake_case field names
- Server names use reverse-DNS format: `com.example/server-name`

### Error Handling

- Define sentinel errors in `database/database.go` (e.g., `ErrNotFound`, `ErrInvalidVersion`)
- Wrap errors with context using `fmt.Errorf("context: %w", err)`
- Validation errors in `validators/` use custom error types

## Development Workflow

### Local Development

```bash
# Option 1: Full Docker environment (recommended)
make dev-compose
# Starts PostgreSQL + registry at localhost:8080 with seed data

# Option 2: Local Go with external PostgreSQL
make dev-local
# Requires PostgreSQL running; configure via .env (copy from .env.example)
```

### Running Tests

```bash
make test           # Unit tests only (fast, no Docker)
make test-all       # Unit + integration tests (requires Docker)
make lint           # Lint check
make check          # Full CI check: lint + validate + test-all
```

### Publishing a Server (Testing)

```bash
make publisher                    # Build CLI
./bin/mcp-publisher login none   # Enable anonymous auth for testing
./bin/mcp-publisher publish server.json
```

## Key Files to Know

| File | Purpose |
|------|---------|
| `internal/api/server.go` | HTTP server setup and middleware |
| `internal/api/handlers/v0/servers.go` | List/Get server endpoints |
| `internal/api/handlers/v0/publish.go` | Publish endpoint with auth |
| `internal/service/registry_service.go` | Core business logic |
| `internal/database/database.go` | Database interface definition |
| `internal/validators/validators.go` | Server JSON validation |
| `pkg/api/v0/types.go` | API types (ServerJSON, Metadata, etc.) |
| `pkg/model/types.go` | Core model types (Package, Transport) |
| `.golangci.yml` | Linter configuration |

## Common Tasks

### Adding a New API Endpoint

1. Define input/output types in the handler file or `pkg/api/v0/types.go`
2. Create handler function in `internal/api/handlers/v0/`
3. Register with `huma.Register()` in a `Register*Endpoints` function
4. Add to router in `internal/api/router/v0.go` if new handler file
5. Write tests using table-driven pattern with in-memory database

### Adding a New Package Registry Validator

1. Create new file in `internal/validators/registries/` (e.g., `newregistry.go`)
2. Implement validation logic following existing patterns (npm, pypi, etc.)
3. Add to registry type switch in `internal/validators/package.go`
4. Write tests in corresponding `*_test.go` file
5. See `docs/guides/contributing/add-package-registry.md` for detailed guide

### Modifying Database Schema

1. Update the relevant model types in `pkg/model/` or `pkg/api/v0/`
2. Update `internal/database/postgres.go` queries
3. Add migration if needed via `internal/database/migrate.go`
4. Update seed data in `data/seed.json` if relevant
5. Ensure in-memory implementation stays in sync

## CI/CD

- **CI Pipeline** (`.github/workflows/ci.yml`): Runs on PRs to main
  - Build, lint, validate schemas
  - Run all tests with coverage
  - Check for vulnerabilities with `govulncheck`
- **Release** (`.github/workflows/release.yml`): Creates releases via goreleaser
- **Deploy** (`.github/workflows/deploy.yml`): Deploys to GCP via Pulumi

## Environment Variables

Key configuration (see `.env.example` for complete list):

| Variable | Description |
|----------|-------------|
| `MCP_REGISTRY_SERVER_ADDRESS` | Server bind address (default: `:8080`) |
| `MCP_REGISTRY_DATABASE_TYPE` | `postgresql` or `memory` |
| `MCP_REGISTRY_DATABASE_URL` | PostgreSQL connection string |
| `MCP_REGISTRY_SEED_FROM` | Path/URL for seed data |
| `MCP_REGISTRY_ENABLE_REGISTRY_VALIDATION` | Validate packages against registries |
| `MCP_REGISTRY_GITHUB_CLIENT_ID/SECRET` | GitHub OAuth credentials |
| `MCP_REGISTRY_JWT_PRIVATE_KEY` | Ed25519 seed for JWT signing |

## Gotchas

- Always run `make lint` before committing; CI will fail on lint errors
- Integration tests require Docker Compose and take ~1 min to run
- Server names must be in reverse-DNS format (`com.example/name`)
- Remote URLs must match the publisher's namespace domain
- Version string "latest" is reserved and cannot be used
- Maximum 10,000 versions per server name
