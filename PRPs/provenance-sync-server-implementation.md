# Provenance Sync Server Implementation PRP

## Goal

**Feature Goal**: Implement a complete Go-based backend server for ProvenanceSync that provides REST API endpoints, WebSocket real-time communication, file storage, and conflict resolution to enable seamless multi-device sync for Provenance emulator users.

**Deliverable**: Production-ready Go server with SQLite/PostgreSQL support, Docker deployment, comprehensive API endpoints matching the existing Swift client implementation, and WebSocket-based real-time synchronization capabilities.

**Success Definition**: Server handles 100 families (2-6 devices each), achieves <100ms API response times, maintains 99.9% sync success rate, supports concurrent WebSocket connections, and provides zero-downtime deployment with automatic service discovery.

## User Persona

**Target User**: Self-hosting family administrators setting up ProvenanceSync server for household multi-device gaming

**Use Case**:
- Family admin deploys server via Docker on home network or VPS
- Multiple iOS/tvOS devices automatically discover and connect to server
- Game saves sync instantly across all family devices
- Apple TV maintains game progress despite cache purging
- BIOS files are distributed once and available to all devices

**User Journey**:
1. Admin runs `docker-compose up` to deploy server
2. Server advertises via mDNS for automatic discovery
3. Provenance apps on each device register with server
4. Game launches trigger real-time sync validation
5. Background sync maintains consistency across devices
6. Conflict resolution handles simultaneous play scenarios

**Pain Points Addressed**:
- Eliminates manual server configuration through automatic discovery
- Prevents Apple TV data loss through persistent server storage
- Enables family sharing without Apple ID dependencies
- Provides real-time coordination for active gaming sessions

## Why

- **Complete the Ecosystem**: Swift client is 100% implemented but requires server backend
- **Family Independence**: Self-hosted solution removes cloud service dependencies
- **Apple TV Reliability**: Server persistence solves tvOS cache purging issues
- **Real-time Coordination**: WebSocket communication prevents save conflicts
- **Production Ready**: Docker deployment enables easy home network installation

## What

A comprehensive Go server implementation that complements the existing Swift client architecture with:

### Core Server Functionality
- **REST API Endpoints**: Battery state CRUD, BIOS distribution, file operations, lock management
- **WebSocket Communication**: Real-time events, device presence, heartbeat management
- **File Storage System**: Versioned file storage with integrity validation and cleanup
- **Conflict Resolution**: CRDT-based resolution with vector clock ordering
- **Authentication**: JWT device tokens with family group management
- **Background Services**: Lock cleanup, file versioning, statistics tracking

### Success Criteria
- [ ] All 15+ REST API endpoints implemented and tested
- [ ] WebSocket hub supports 100+ concurrent connections
- [ ] File storage handles 5GB per family with version history
- [ ] Database schema supports SQLite and PostgreSQL
- [ ] Docker deployment with docker-compose configuration
- [ ] mDNS service discovery for automatic client connection
- [ ] 99.9% API uptime with comprehensive error handling
- [ ] <100ms response times for all API endpoints

## All Needed Context

### Context Completeness Check

_Validated: This PRP provides comprehensive server implementation guidance matching the complete Swift client architecture, with no prior Go server knowledge required._

### Documentation & References

```yaml
# MUST READ - Include these in your context window
- url: https://gin-gonic.com/en/docs/
  why: Primary web framework - routing, middleware, JSON handling patterns
  critical: Use gin.Default() setup, middleware registration order, context handling

- url: https://pkg.go.dev/github.com/gorilla/websocket
  why: WebSocket implementation patterns for real-time sync communication
  critical: Connection upgrading, message handling loops, graceful shutdown

- url: https://gorm.io/docs/
  why: Database ORM for SQLite/PostgreSQL with auto-migrations
  critical: Model definitions, relationship patterns, transaction handling

- url: https://pkg.go.dev/github.com/golang-jwt/jwt/v5
  why: JWT authentication for device token management
  critical: Signing methods, claims validation, security best practices

- file: /docs/SELF_HOSTED_SYNC_SERVER_REQUIREMENTS.md
  why: Complete API specification with Go struct definitions and database schema
  pattern: All endpoints, data models, WebSocket events, deployment requirements
  gotcha: Must match exactly with Swift client expectations in protocol/types

- file: /PRPs/self-hosted-sync-implementation.md
  why: Swift client architecture patterns and integration points
  pattern: Error handling, configuration management, sync orchestration
  gotcha: Server responses must match Swift client's expected JSON structures

- file: /Users/beardedwonder/Development/BeardedWonder/Provenance/ProvenanceApp/PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Core/PVSyncError.swift
  why: 65+ error types that server must return in compatible format
  pattern: Error code mapping, localized descriptions, structured error responses
  gotcha: Server HTTP status codes must align with Swift client error expectations

- file: /Users/beardedwonder/Development/BeardedWonder/Provenance/ProvenanceApp/PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Networking/PVSyncNetworkClient.swift
  why: HTTP client patterns and expected response formats
  pattern: Request/response structures, authentication headers, timeout handling
  gotcha: All JSON responses must match Swift Codable model expectations
```

### Current Codebase Tree
```bash
ProvenanceSync/
├── docs/                                    # Complete requirements documentation
│   ├── SELF_HOSTED_SYNC_SERVER_REQUIREMENTS.md  # Comprehensive server spec
│   ├── SELF_HOSTED_SYNC.md                     # Overall project plan
│   └── SELF_HOSTED_SYNC_IMPLEMENTATION_STATUS.md # Implementation status
├── PRPs/
│   ├── self-hosted-sync-implementation.md       # Swift client PRP (completed)
│   └── templates/prp_base.md                   # PRP template structure
└── [No existing Go server code]                # Clean slate implementation
```

### Desired Codebase Tree with Go Server
```bash
ProvenanceSync/
├── cmd/
│   └── server/
│       └── main.go                   # Server entry point with graceful shutdown
├── internal/
│   ├── api/
│   │   ├── handlers/
│   │   │   ├── battery.go           # Battery state CRUD endpoints
│   │   │   ├── bios.go              # BIOS file distribution endpoints
│   │   │   ├── health.go            # Health check and status endpoints
│   │   │   └── websocket.go         # WebSocket upgrade and hub management
│   │   ├── middleware/
│   │   │   ├── auth.go              # JWT authentication middleware
│   │   │   ├── cors.go              # CORS configuration for web UI
│   │   │   └── logging.go           # Request/response logging
│   │   └── router.go                # Route registration and middleware setup
│   ├── auth/
│   │   ├── device.go                # Device registration and JWT management
│   │   ├── family.go                # Family group management
│   │   └── tokens.go                # Token validation and renewal
│   ├── config/
│   │   └── config.go                # Viper-based configuration management
│   ├── models/
│   │   ├── battery.go               # Battery state database models
│   │   ├── device.go                # Device and family models
│   │   ├── bios.go                  # BIOS file metadata models
│   │   └── stats.go                 # Sync statistics models
│   ├── services/
│   │   ├── battery.go               # Battery state business logic
│   │   ├── bios.go                  # BIOS file management service
│   │   ├── conflict.go              # CRDT-based conflict resolution
│   │   ├── discovery.go             # mDNS service discovery
│   │   ├── locks.go                 # Game locking mechanism
│   │   └── cleanup.go               # Background cleanup tasks
│   ├── storage/
│   │   ├── files.go                 # File storage interface and local implementation
│   │   ├── database.go              # Database connection and migration
│   │   └── cache.go                 # In-memory caching layer
│   └── websocket/
│       ├── hub.go                   # WebSocket connection management
│       ├── client.go                # Individual client connection handling
│       └── messages.go              # Message types and event broadcasting
├── pkg/
│   ├── protocol/
│   │   ├── types.go                 # Shared type definitions matching Swift client
│   │   ├── messages.go              # WebSocket message structures
│   │   └── errors.go                # Error response structures
│   └── utils/
│       ├── hash.go                  # MD5/SHA256 file integrity utilities
│       ├── compress.go              # File compression utilities
│       └── validation.go           # Request validation utilities
├── configs/
│   ├── default.yaml                 # Default server configuration
│   ├── docker.yaml                  # Docker-specific configuration
│   └── development.yaml             # Development environment config
├── deployments/
│   ├── docker/
│   │   ├── Dockerfile               # Multi-stage production build
│   │   ├── docker-compose.yml       # Complete deployment stack
│   │   └── .dockerignore           # Docker build optimization
│   └── systemd/
│       └── provenance-sync.service  # Linux systemd service configuration
├── tests/
│   ├── integration/
│   │   ├── api_test.go              # End-to-end API testing
│   │   └── websocket_test.go        # WebSocket integration testing
│   └── unit/
│       ├── services_test.go         # Business logic unit tests
│       └── handlers_test.go         # HTTP handler unit tests
├── go.mod                           # Go module definition
├── go.sum                           # Dependency checksums
├── Makefile                         # Build and deployment scripts
└── README.md                        # Server deployment and configuration guide
```

### Known Gotchas & Library Quirks

```go
// CRITICAL: Swift client expects exact JSON response formats
type BatteryStateResponse struct {
    GameID    string    `json:"gameID"`     // Must match Swift's gameID casing
    MD5       string    `json:"md5"`        // Uppercase MD5, not "hash"
    Data      []byte    `json:"data"`       // Base64 encoded by Gin automatically
    Version   int       `json:"version"`    // Integer, not string
    Timestamp time.Time `json:"timestamp"`  // RFC3339 format required
    IsLocked  bool      `json:"isLocked"`   // Camel case boolean
}

// CRITICAL: Gin requires specific middleware order
func setupRoutes(router *gin.Engine) {
    // CORS must come before auth middleware
    router.Use(corsMiddleware())
    router.Use(authMiddleware())
    // Logging should be first or second
}

// CRITICAL: GORM auto-migrations need specific struct tags
type BatteryState struct {
    ID        uint      `gorm:"primaryKey" json:"-"`
    GameID    string    `gorm:"index;not null" json:"gameID"`
    Version   int       `gorm:"not null" json:"version"`
    CreatedAt time.Time `gorm:"autoCreateTime" json:"timestamp"`
    // GORM requires CreatedAt/UpdatedAt naming for auto-timestamps
}

// CRITICAL: gorilla/websocket requires origin checking for security
var upgrader = websocket.Upgrader{
    CheckOrigin: func(r *http.Request) bool {
        // Allow all origins for local network deployment
        return true
    },
    // Must set buffer sizes to prevent memory issues
    ReadBufferSize:  1024,
    WriteBufferSize: 1024,
}

// CRITICAL: JWT v5 requires explicit algorithm specification for security
token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
// Never use jwt.SigningMethodNone - security vulnerability

// CRITICAL: Graceful shutdown for WebSocket connections
func gracefulShutdown(hub *websocket.Hub, server *http.Server) {
    c := make(chan os.Signal, 1)
    signal.Notify(c, os.Interrupt, syscall.SIGTERM)
    <-c

    // Close all WebSocket connections first
    hub.CloseAll()

    // Then shutdown HTTP server
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    server.Shutdown(ctx)
}
```

## Implementation Blueprint

### Data Models and Structure

Create comprehensive data models ensuring type safety and database consistency.

```go
// Core database models matching Swift client expectations
type Device struct {
    ID        string    `gorm:"primaryKey" json:"id"`
    Nickname  string    `gorm:"not null" json:"nickname"`
    FamilyID  string    `gorm:"index;not null" json:"familyID"`
    Token     string    `gorm:"unique;not null" json:"-"`
    Platform  string    `gorm:"check:platform IN ('iOS','tvOS')" json:"platform"`
    CreatedAt time.Time `gorm:"autoCreateTime" json:"createdAt"`
    LastSeen  time.Time `json:"lastSeen"`
}

type BatteryState struct {
    ID          uint              `gorm:"primaryKey" json:"-"`
    GameID      string            `gorm:"index;not null" json:"gameID"`
    DeviceID    string            `gorm:"not null" json:"deviceID"`
    Data        []byte            `gorm:"not null" json:"data"`
    MD5         string            `gorm:"not null" json:"md5"`
    Version     int               `gorm:"not null" json:"version"`
    VectorClock map[string]uint64 `gorm:"type:json" json:"vectorClock"`
    CreatedAt   time.Time         `gorm:"autoCreateTime" json:"timestamp"`
    Device      Device            `gorm:"foreignKey:DeviceID" json:"-"`
}

type GameLock struct {
    GameID    string    `gorm:"primaryKey" json:"gameID"`
    DeviceID  string    `gorm:"not null" json:"deviceID"`
    LockID    string    `gorm:"unique;not null" json:"lockID"`
    ExpiresAt time.Time `gorm:"not null" json:"expiresAt"`
    CreatedAt time.Time `gorm:"autoCreateTime" json:"createdAt"`
    Device    Device    `gorm:"foreignKey:DeviceID" json:"-"`
}
```

### Implementation Tasks (ordered by dependencies)

```yaml
Task 1: CREATE cmd/server/main.go
  - IMPLEMENT: Server entry point with graceful shutdown handling
  - FOLLOW pattern: Standard Go HTTP server with signal handling
  - NAMING: Use standard main() function with init() for configuration
  - PLACEMENT: cmd/server/main.go following Go project layout

Task 2: CREATE internal/config/config.go
  - IMPLEMENT: Viper-based configuration management with YAML/env support
  - FOLLOW pattern: Viper AutomaticEnv() with struct binding
  - NAMING: Config struct with yaml/mapstructure tags
  - DEPENDENCIES: github.com/spf13/viper
  - PLACEMENT: internal/config/ for internal configuration logic

Task 3: CREATE internal/models/*.go (device.go, battery.go, bios.go)
  - IMPLEMENT: GORM database models with proper struct tags and relationships
  - FOLLOW pattern: GORM conventions with json/gorm struct tags
  - NAMING: Singular model names (Device, BatteryState, GameLock)
  - DEPENDENCIES: gorm.io/gorm, time package
  - PLACEMENT: internal/models/ for all database entity definitions

Task 4: CREATE internal/storage/database.go
  - IMPLEMENT: GORM database connection with auto-migration support
  - FOLLOW pattern: Database interface with SQLite/PostgreSQL drivers
  - NAMING: InitDB() function returning *gorm.DB connection
  - DEPENDENCIES: gorm.io/driver/sqlite, gorm.io/driver/postgres
  - PLACEMENT: internal/storage/ for data persistence layer

Task 5: CREATE pkg/protocol/types.go
  - IMPLEMENT: Shared request/response types matching Swift client expectations
  - FOLLOW pattern: JSON struct tags matching Swift Codable property names
  - NAMING: Request/Response suffix convention (BatteryStateRequest)
  - DEPENDENCIES: time package, encoding/json
  - PLACEMENT: pkg/protocol/ for shared type definitions

Task 6: CREATE internal/auth/device.go
  - IMPLEMENT: Device registration and JWT token management
  - FOLLOW pattern: golang-jwt/jwt v5 with HS256 signing method
  - NAMING: RegisterDevice(), ValidateToken(), RefreshToken() functions
  - DEPENDENCIES: github.com/golang-jwt/jwt/v5
  - PLACEMENT: internal/auth/ for authentication logic

Task 7: CREATE internal/services/battery.go
  - IMPLEMENT: Battery state business logic with conflict resolution
  - FOLLOW pattern: Service layer with database abstraction
  - NAMING: BatteryService struct with CRUD methods
  - DEPENDENCIES: internal/models, internal/storage, vector clock logic
  - PLACEMENT: internal/services/ for business logic layer

Task 8: CREATE internal/websocket/hub.go
  - IMPLEMENT: WebSocket connection hub with client management
  - FOLLOW pattern: gorilla/websocket with concurrent connection handling
  - NAMING: Hub struct with Register/Unregister channels
  - DEPENDENCIES: github.com/gorilla/websocket
  - PLACEMENT: internal/websocket/ for real-time communication

Task 9: CREATE internal/api/handlers/battery.go
  - IMPLEMENT: REST API handlers for battery state endpoints
  - FOLLOW pattern: Gin handler functions with proper error responses
  - NAMING: GetBatteryState(), PostBatteryState(), etc.
  - DEPENDENCIES: github.com/gin-gonic/gin, internal/services
  - PLACEMENT: internal/api/handlers/ organized by domain

Task 10: CREATE internal/api/router.go
  - IMPLEMENT: Gin router setup with middleware registration
  - FOLLOW pattern: Route grouping with version prefixes (/api/v1)
  - NAMING: SetupRoutes() function returning *gin.Engine
  - DEPENDENCIES: github.com/gin-gonic/gin, handlers, middleware
  - PLACEMENT: internal/api/ for HTTP routing configuration

Task 11: CREATE internal/api/middleware/auth.go
  - IMPLEMENT: JWT authentication middleware with device validation
  - FOLLOW pattern: Gin middleware function returning gin.HandlerFunc
  - NAMING: AuthMiddleware() function with token extraction
  - DEPENDENCIES: internal/auth, gin context
  - PLACEMENT: internal/api/middleware/ for HTTP middleware

Task 12: CREATE internal/services/discovery.go
  - IMPLEMENT: mDNS service discovery for automatic client connection
  - FOLLOW pattern: Standard library net/dns or third-party mDNS library
  - NAMING: StartDiscovery(), StopDiscovery() with service registration
  - DEPENDENCIES: mDNS library or net package
  - PLACEMENT: internal/services/ for network service logic

Task 13: CREATE deployments/docker/Dockerfile + docker-compose.yml
  - IMPLEMENT: Multi-stage Docker build with Alpine runtime
  - FOLLOW pattern: Go builder stage + minimal runtime image
  - NAMING: Standard Dockerfile with provenance-sync binary
  - DEPENDENCIES: golang:1.21-alpine, alpine:latest
  - PLACEMENT: deployments/docker/ for containerization

Task 14: CREATE tests/integration/api_test.go
  - IMPLEMENT: End-to-end API testing with real database
  - FOLLOW pattern: Go testing package with httptest for HTTP testing
  - NAMING: TestBatteryStateAPI(), TestWebSocketHub() functions
  - DEPENDENCIES: testing package, net/http/httptest
  - PLACEMENT: tests/ directory for all test files

Task 15: CREATE Makefile + configs/*.yaml
  - IMPLEMENT: Build automation and environment-specific configuration
  - FOLLOW pattern: Standard make targets (build, test, docker)
  - NAMING: Makefile with conventional targets
  - DEPENDENCIES: Make, YAML configuration files
  - PLACEMENT: Root directory for build automation
```

### Implementation Patterns & Key Details

```go
// Server setup pattern with graceful shutdown
func main() {
    // Load configuration
    cfg := config.LoadConfig()

    // Initialize database
    db := storage.InitDB(cfg.Database)

    // Start background services
    hub := websocket.NewHub()
    go hub.Run()

    // Setup HTTP server
    router := api.SetupRoutes(db, hub, cfg)
    server := &http.Server{
        Addr:    fmt.Sprintf(":%d", cfg.Server.Port),
        Handler: router,
    }

    // Graceful shutdown handling
    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("Server failed: %v", err)
        }
    }()

    // Wait for interrupt signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    // Shutdown sequence
    hub.Close()
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    server.Shutdown(ctx)
}

// WebSocket hub pattern for connection management
type Hub struct {
    clients    map[string]*Client
    broadcast  chan []byte
    register   chan *Client
    unregister chan *Client
    mu         sync.RWMutex
}

func (h *Hub) Run() {
    for {
        select {
        case client := <-h.register:
            h.mu.Lock()
            h.clients[client.deviceID] = client
            h.mu.Unlock()

        case client := <-h.unregister:
            h.mu.Lock()
            delete(h.clients, client.deviceID)
            close(client.send)
            h.mu.Unlock()

        case message := <-h.broadcast:
            h.mu.RLock()
            for _, client := range h.clients {
                select {
                case client.send <- message:
                default:
                    close(client.send)
                    delete(h.clients, client.deviceID)
                }
            }
            h.mu.RUnlock()
        }
    }
}

// CRDT conflict resolution pattern
type ConflictResolver struct {
    strategy ResolutionStrategy
}

func (cr *ConflictResolver) ResolveConflict(local, remote *BatteryState) (*BatteryState, error) {
    switch cr.strategy {
    case VectorClockOrdering:
        if cr.isAfter(local.VectorClock, remote.VectorClock) {
            return local, nil
        } else if cr.isAfter(remote.VectorClock, local.VectorClock) {
            return remote, nil
        }
        // Concurrent updates - use timestamp
        fallthrough
    case LastWriteWins:
        if local.CreatedAt.After(remote.CreatedAt) {
            return local, nil
        }
        return remote, nil
    }
}
```

### Integration Points

```yaml
DATABASE:
  - migrations: "Auto-migrate GORM models on startup"
  - indexing: "CREATE INDEX idx_battery_game_version ON battery_states(game_id, version)"
  - cleanup: "Scheduled cleanup of old versions keeping last 10"

WEBSOCKET:
  - events: "Broadcast battery.updated, device.online, lock.acquired events"
  - heartbeat: "30-second ping/pong to maintain connections"
  - reconnection: "Client-side exponential backoff handled by Swift client"

FILE_STORAGE:
  - organization: "files/{familyID}/{deviceID}/{gameID}/{version}.sav"
  - integrity: "MD5 validation on upload/download with database storage"
  - cleanup: "Remove files older than 30 days or after 10 versions"

DISCOVERY:
  - mdns: "Advertise _provenance-sync._tcp service on port 8080"
  - txt_records: "version=1.0.0,families=100,ssl=false"
  - network: "Support both IPv4 and IPv6 for dual-stack networks"
```

## Validation Loop

### Level 1: Syntax & Style (Immediate Feedback)

```bash
# Run after each Go file creation - fix before proceeding
go fmt ./...                              # Automatic code formatting
go vet ./...                             # Static analysis for common errors
golangci-lint run                        # Comprehensive linting (if available)

# Module and dependency validation
go mod tidy                              # Clean up module dependencies
go mod verify                            # Verify module checksums

# Build validation
go build -v ./...                        # Compile all packages
go build -o provenance-sync cmd/server/main.go  # Build main binary

# Expected: Zero errors. If errors exist, READ output and fix before proceeding.
```

### Level 2: Unit Tests (Component Validation)

```bash
# Test each component as it's created
go test ./internal/models -v             # Database model tests
go test ./internal/services -v           # Business logic tests
go test ./internal/api/handlers -v       # HTTP handler tests
go test ./pkg/protocol -v                # Protocol type tests

# Full test suite with coverage
go test ./... -v -race                   # All tests with race detection
go test ./... -cover                     # Coverage analysis
go test ./... -coverprofile=coverage.out # Coverage report generation

# Benchmark critical paths
go test -bench=. ./internal/services     # Service layer benchmarks

# Expected: All tests pass with >80% coverage. If failing, debug and fix.
```

### Level 3: Integration Testing (System Validation)

```bash
# Database integration testing
docker run -d --name test-postgres -e POSTGRES_PASSWORD=test postgres:15
export DATABASE_URL="postgres://postgres:test@localhost/provenance_test?sslmode=disable"
go test ./tests/integration -v

# Server startup validation
go build -o provenance-sync cmd/server/main.go
./provenance-sync --config configs/development.yaml &
SERVER_PID=$!
sleep 3  # Allow startup time

# Health check validation
curl -f http://localhost:8080/health || echo "Health check failed"
curl -f http://localhost:8080/ready || echo "Readiness check failed"

# API endpoint testing
curl -X POST http://localhost:8080/api/v1/devices \
  -H "Content-Type: application/json" \
  -d '{"deviceID":"test-device","nickname":"Test","familyID":"test-family","platform":"iOS"}' \
  | jq .  # Device registration test

# WebSocket connection testing
wscat -c ws://localhost:8080/ws -H "Authorization: Bearer test-token" || echo "WebSocket failed"

# Database validation
psql $DATABASE_URL -c "SELECT COUNT(*) FROM devices;" || echo "Database query failed"

# Cleanup
kill $SERVER_PID
docker stop test-postgres && docker rm test-postgres

# Expected: All endpoints responding, WebSocket connections working, database accessible
```

### Level 4: Creative & Domain-Specific Validation

```bash
# Load Testing with concurrent connections
go test -bench=BenchmarkWebSocketConnections ./tests/integration
go test -bench=BenchmarkBatteryStateAPI ./tests/integration

# Docker deployment validation
docker build -t provenance-sync:test -f deployments/docker/Dockerfile .
docker-compose -f deployments/docker/docker-compose.yml up -d
sleep 10
curl -f http://localhost:8080/health || echo "Docker deployment failed"
docker-compose -f deployments/docker/docker-compose.yml down

# Service discovery testing
# Test mDNS advertisement
dig @224.0.0.251 -p 5353 _provenance-sync._tcp.local PTR

# Multi-device simulation
for i in {1..5}; do
  curl -X POST http://localhost:8080/api/v1/devices \
    -H "Content-Type: application/json" \
    -d "{\"deviceID\":\"device-$i\",\"nickname\":\"Device $i\",\"familyID\":\"family-1\",\"platform\":\"iOS\"}" &
done
wait

# Swift client compatibility testing
# Run against actual iOS simulator if available
xcodebuild test -project Provenance.xcodeproj -scheme Provenance -destination 'platform=iOS Simulator,name=iPhone 15'

# Performance profiling
go test -bench=. -cpuprofile=cpu.prof ./internal/services
go tool pprof cpu.prof

# Security scanning
gosec ./...                              # Security vulnerability scanning

# Expected: All load tests pass, Docker deployment successful, security scan clean
```

## Final Validation Checklist

### Technical Validation

- [ ] All 4 validation levels completed successfully
- [ ] All tests pass: `go test ./... -v`
- [ ] No linting errors: `go vet ./... && golangci-lint run`
- [ ] No security issues: `gosec ./...`
- [ ] Clean build: `go build -o provenance-sync cmd/server/main.go`
- [ ] Docker image builds: `docker build -t provenance-sync .`

### Feature Validation

- [ ] All 15+ API endpoints implemented and responding correctly
- [ ] WebSocket connections maintain stable communication
- [ ] Battery state sync with conflict resolution working
- [ ] BIOS file distribution functional
- [ ] Game locking mechanism prevents conflicts
- [ ] Device registration and JWT authentication working
- [ ] Database migrations execute without errors
- [ ] File storage with integrity validation operational

### Integration Validation

- [ ] Swift client can connect and authenticate successfully
- [ ] All JSON responses match Swift Codable model expectations
- [ ] WebSocket events trigger appropriate client-side actions
- [ ] Database schema supports both SQLite and PostgreSQL
- [ ] Docker deployment runs without configuration changes
- [ ] Service discovery advertises correctly via mDNS
- [ ] Background cleanup services run on schedule

### Production Readiness

- [ ] Graceful shutdown handling with connection draining
- [ ] Comprehensive error responses with proper HTTP status codes
- [ ] Request/response logging for debugging and monitoring
- [ ] Configuration management supports multiple environments
- [ ] Performance meets targets: <100ms API response, 100+ WebSocket connections
- [ ] Security: JWT validation, CORS configuration, input sanitization
- [ ] Documentation: API docs, deployment guide, configuration reference

---

## Anti-Patterns to Avoid

- ❌ Don't implement custom JSON marshaling - use struct tags with Gin
- ❌ Don't skip graceful shutdown - WebSocket connections need proper cleanup
- ❌ Don't use deprecated jwt-go library - use golang-jwt/jwt v5
- ❌ Don't hardcode configuration values - use Viper with environment variables
- ❌ Don't ignore CORS for local network deployment
- ❌ Don't implement custom WebSocket protocol - follow existing patterns
- ❌ Don't skip database migrations - use GORM AutoMigrate for development
- ❌ Don't use sync functions in HTTP handlers - leverage Gin's async capabilities