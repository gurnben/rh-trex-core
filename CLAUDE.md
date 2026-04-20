# CLAUDE.md

<!-- Canonical source: AGENTS.md. This file is auto-generated for Claude Code compatibility. -->

This file provides guidance to AI coding assistants when working with this repository.

## Project Overview

TRex Core Library — reusable patterns and frameworks for building REST API microservices in Go. Extracted from the rh-trex template project, providing database access, controllers, error handling, service patterns, and code generation.

## Build & Test Commands

```bash
go build ./...       # Build all packages
go test ./...        # Run all tests
```

## Architecture

- **api/**: Core API model types and metadata
- **controllers/**: Event-driven controller framework
- **dao/**: Data Access Object pattern implementation
- **db/**: Database connection and migration support (GORM + PostgreSQL)
- **errors/**: Standardized service error types
- **generator/**: Code generator for new API entities
- **logger/**: Structured logging utilities
- **services/**: Service layer patterns and interfaces
- **template/**: Go templates for code generation
- **test/**: Test utilities, factories, and helpers

## Key Conventions

- Module path: `github.com/openshift-online/rh-trex-core`
- Pure library — consumed by services built on the TRex pattern
- DAO + Service + Handler layered architecture
- Event-driven controller pattern for async processing
- PostgreSQL with GORM for persistence
