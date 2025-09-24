# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ProvenanceSync is a Go-based backend service that provides self-hosted synchronization for the Provenance iOS/tvOS emulator. The service addresses critical data persistence issues on Apple TV (where cache purging causes save loss) and enables family-friendly sync without iCloud dependency.

## Development Commands

### Building and Running
```bash
# Build the main server binary
go build -o provenance-sync cmd/server/main.go

# Run the development server
./provenance-sync

# Install development dependencies
go mod download
make dev-deps

# Run tests
make test

# Run with hot reload
make dev
```

### Docker Development
```bash
# Build and run with Docker Compose
docker-compose up -d

# Server endpoints:
# HTTP API: http://localhost:8080
# WebSocket: ws://localhost:8081
```

## Architecture

### Planned Go Server Structure
```
provenance-sync-server/
├── cmd/
│   └── server/
│       └── main.go              // Server entry point
├── internal/
│   ├── api/
│   │   ├── handlers.go          // HTTP handlers
│   │   └── websocket.go         // WebSocket handlers
│   ├── storage/
│   │   ├── files.go             // File storage interface
│   │   └── metadata.go          // Metadata database
│   └── sync/
│       ├── battery.go           // Battery state sync logic
│       ├── bios.go              // BIOS distribution
│       └── conflicts.go         // Conflict resolution
└── pkg/
    └── protocol/
        └── types.go              // Shared type definitions
```

### Core Components

**Sync Architecture**: Client-server model with REST API and WebSocket real-time updates
- Battery state synchronization with conflict resolution
- BIOS distribution with MD5 verification
- Family room management for shared libraries
- Apple TV cache persistence optimization

**API Design**: RESTful endpoints for file operations + WebSocket for real-time updates
- `/api/v1/battery/{gameID}` - Battery state CRUD operations
- `/api/v1/bios/{system}/{filename}` - BIOS distribution
- WebSocket events for device presence and sync notifications

**Storage Strategy**: File-based storage with SQLite metadata
- Conflict resolution using timestamps and locks
- Version history tracking
- Selective sync preferences per game/system

## Development Phases

**Phase 1**: Core infrastructure (Go server, REST API, file storage, WebSocket)
**Phase 2**: Battery state sync (upload/download, locks, conflict detection)
**Phase 3**: BIOS distribution (repository management, MD5 verification)
**Phase 4**: Apple TV optimization (cache persistence, background refresh)
**Phase 5**: Advanced features (family rooms, ROM sharing, analytics)

## Key Technical Considerations

- **Apple TV Focus**: Primary motivation is solving tvOS cache purging that causes data loss
- **Family Usage**: Multi-device households sharing saves without Apple ID sharing
- **Conflict Resolution**: Lock-based system during active play, timestamp-based resolution
- **Real-time Updates**: WebSocket notifications for coordinated play sessions
- **Self-hosted**: Complete data ownership, no external dependencies beyond local network