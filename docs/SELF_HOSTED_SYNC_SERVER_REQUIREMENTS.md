# Self-Hosted Sync Server Implementation Requirements

## Overview

This document details the complete server implementation requirements for the Provenance self-hosted sync system. While the Swift client is 100% complete, the entire server backend remains unimplemented. This document serves as the technical specification for building the Go server component.

## Server Architecture Overview

### Technology Stack
- **Language**: Go 1.21+
- **Database**: SQLite (embedded) or PostgreSQL (production)
- **File Storage**: Local filesystem with optional S3 compatibility
- **WebSocket**: gorilla/websocket or standard library
- **Authentication**: Device-based token system
- **Deployment**: Docker container with compose support

### Core Components Required

```
provenance-sync-server/
├── cmd/
│   └── server/
│       └── main.go                    # Entry point and server initialization
├── internal/
│   ├── api/
│   │   ├── handlers.go               # REST API endpoint handlers
│   │   ├── middleware.go             # Auth, logging, CORS middleware
│   │   ├── websocket.go              # WebSocket connection manager
│   │   └── router.go                 # HTTP route configuration
│   ├── auth/
│   │   ├── device.go                 # Device registration/authentication
│   │   ├── tokens.go                 # JWT or session token management
│   │   └── family.go                 # Family group management
│   ├── storage/
│   │   ├── files.go                  # File storage abstraction
│   │   ├── metadata.go               # Database models and queries
│   │   ├── migrations.go             # Database schema migrations
│   │   └── cache.go                  # In-memory caching layer
│   ├── sync/
│   │   ├── battery.go                # Battery save sync logic
│   │   ├── bios.go                   # BIOS file distribution
│   │   ├── conflicts.go              # Conflict resolution engine
│   │   ├── locks.go                  # Game locking mechanism
│   │   └── roms.go                   # ROM sharing (optional)
│   └── services/
│       ├── discovery.go              # mDNS/Bonjour service discovery
│       └── cleanup.go                # Expired lock/file cleanup
├── pkg/
│   ├── protocol/
│   │   ├── types.go                  # Shared type definitions
│   │   └── messages.go               # WebSocket message types
│   └── utils/
│       ├── hash.go                   # MD5/SHA256 utilities
│       └── compress.go               # Compression utilities
├── configs/
│   ├── default.yaml                  # Default configuration
│   └── docker.yaml                   # Docker-specific config
├── deployments/
│   ├── docker/
│   │   ├── Dockerfile                # Multi-stage build
│   │   └── docker-compose.yml        # Complete stack
│   └── systemd/
│       └── provenance-sync.service   # Systemd service file
└── docs/
    ├── API.md                         # API documentation
    ├── DEPLOYMENT.md                  # Deployment guide
    └── CONFIGURATION.md               # Configuration reference
```

## API Implementation Requirements

### 1. Battery State Endpoints

#### GET /api/v1/battery/:gameID
```go
type BatteryStateResponse struct {
    GameID      string    `json:"gameID"`
    MD5         string    `json:"md5"`
    Data        []byte    `json:"data"`
    Version     int       `json:"version"`
    Timestamp   time.Time `json:"timestamp"`
    DeviceID    string    `json:"deviceID"`
    IsLocked    bool      `json:"isLocked"`
    LockOwner   string    `json:"lockOwner,omitempty"`
    LockExpiry  time.Time `json:"lockExpiry,omitempty"`
}
```

**Implementation Requirements**:
- Validate gameID format (MD5 hash)
- Check device authentication
- Return 404 if no battery state exists
- Include lock status in response
- Support ETag for caching

#### POST /api/v1/battery/:gameID
```go
type BatteryStateUpload struct {
    Data        []byte    `json:"data"`
    MD5         string    `json:"md5"`
    Version     int       `json:"version"`
    DeviceID    string    `json:"deviceID"`
    VectorClock map[string]uint64 `json:"vectorClock"`
}
```

**Implementation Requirements**:
- Validate MD5 matches data
- Check for conflicts using vector clock
- Increment version number
- Store with timestamp
- Broadcast update via WebSocket
- Return conflict if detected

#### POST /api/v1/battery/:gameID/lock
```go
type LockRequest struct {
    DeviceID string        `json:"deviceID"`
    Duration time.Duration `json:"duration"`
}

type LockResponse struct {
    LockID     string    `json:"lockID"`
    ExpiresAt  time.Time `json:"expiresAt"`
    DeviceID   string    `json:"deviceID"`
}
```

**Implementation Requirements**:
- Maximum lock duration: 4 hours
- Check for existing locks
- Auto-release on timeout
- Store lock in database
- Broadcast lock event via WebSocket

#### DELETE /api/v1/battery/:gameID/lock
**Implementation Requirements**:
- Verify lock ownership
- Release lock immediately
- Broadcast unlock event
- Clean up database entry

#### GET /api/v1/battery/:gameID/history
```go
type VersionHistory struct {
    Versions []BatteryVersion `json:"versions"`
    Count    int             `json:"count"`
}

type BatteryVersion struct {
    Version   int       `json:"version"`
    DeviceID  string    `json:"deviceID"`
    Timestamp time.Time `json:"timestamp"`
    Size      int64     `json:"size"`
}
```

**Implementation Requirements**:
- Return last 10 versions by default
- Support pagination
- Include device nicknames
- Sort by timestamp descending

### 2. BIOS Distribution Endpoints

#### GET /api/v1/bios
```go
type BIOSList struct {
    Files []BIOSFile `json:"files"`
    Count int        `json:"count"`
}

type BIOSFile struct {
    System   string `json:"system"`
    Filename string `json:"filename"`
    MD5      string `json:"md5"`
    Size     int64  `json:"size"`
    Required bool   `json:"required"`
}
```

**Implementation Requirements**:
- Cache list in memory
- Group by system
- Include MD5 for validation
- Mark required vs optional BIOS

#### GET /api/v1/bios/:system/:filename
**Implementation Requirements**:
- Stream file to client
- Support range requests for resume
- Validate MD5 on server side
- Track download statistics
- Cache frequently accessed files

#### POST /api/v1/bios/:system
**Implementation Requirements**:
- Admin authentication required
- Validate BIOS file format
- Calculate and store MD5
- Update BIOS list cache
- Broadcast availability via WebSocket

### 3. WebSocket Implementation

#### Connection Management
```go
type WSHub struct {
    clients    map[string]*WSClient
    broadcast  chan Message
    register   chan *WSClient
    unregister chan *WSClient
}

type WSClient struct {
    deviceID string
    conn     *websocket.Conn
    send     chan Message
    family   string
}

type Message struct {
    Type      string          `json:"type"`
    Payload   json.RawMessage `json:"payload"`
    DeviceID  string          `json:"deviceID"`
    Timestamp time.Time       `json:"timestamp"`
}
```

#### Event Types
```go
const (
    EventBatteryUpdated  = "battery.updated"
    EventBatteryLocked   = "battery.locked"
    EventBatteryUnlocked = "battery.unlocked"
    EventBIOSAvailable   = "bios.available"
    EventDeviceOnline    = "device.online"
    EventDeviceOffline   = "device.offline"
    EventHeartbeat       = "heartbeat"
)
```

**Implementation Requirements**:
- Maintain persistent connections
- Implement heartbeat every 30 seconds
- Auto-reconnect handling
- Family-scoped message broadcasting
- Connection limit per device (max 2)
- Graceful shutdown handling

### 4. Database Schema

#### SQLite Schema
```sql
-- Devices table
CREATE TABLE devices (
    id TEXT PRIMARY KEY,
    nickname TEXT NOT NULL,
    family_id TEXT NOT NULL,
    token TEXT UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP,
    platform TEXT CHECK(platform IN ('iOS', 'tvOS'))
);

-- Battery states table
CREATE TABLE battery_states (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    game_id TEXT NOT NULL,
    device_id TEXT NOT NULL,
    data BLOB NOT NULL,
    md5 TEXT NOT NULL,
    version INTEGER NOT NULL,
    vector_clock JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id),
    UNIQUE(game_id, version)
);

-- Game locks table
CREATE TABLE game_locks (
    game_id TEXT PRIMARY KEY,
    device_id TEXT NOT NULL,
    lock_id TEXT UNIQUE NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id)
);

-- BIOS files table
CREATE TABLE bios_files (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    system TEXT NOT NULL,
    filename TEXT NOT NULL,
    md5 TEXT NOT NULL,
    size INTEGER NOT NULL,
    data BLOB NOT NULL,
    required BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(system, filename)
);

-- Sync statistics table
CREATE TABLE sync_stats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    device_id TEXT NOT NULL,
    game_id TEXT,
    action TEXT NOT NULL,
    bytes_transferred INTEGER,
    duration_ms INTEGER,
    success BOOLEAN,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (device_id) REFERENCES devices(id)
);
```

### 5. Authentication & Security

#### Device Registration Flow
```go
type DeviceRegistration struct {
    DeviceID  string `json:"deviceID"`
    Nickname  string `json:"nickname"`
    FamilyID  string `json:"familyID"`
    Platform  string `json:"platform"`
    PublicKey string `json:"publicKey,omitempty"`
}

type RegistrationResponse struct {
    Token     string    `json:"token"`
    ExpiresAt time.Time `json:"expiresAt"`
    ServerKey string    `json:"serverKey,omitempty"`
}
```

**Security Requirements**:
- JWT tokens with 1-year expiration
- Optional certificate pinning support
- Rate limiting (100 req/min per device)
- CORS configuration for web UI
- TLS 1.3 support required
- Optional mTLS for enhanced security

### 6. File Storage Implementation

#### Storage Interface
```go
type FileStorage interface {
    Store(path string, data []byte) error
    Retrieve(path string) ([]byte, error)
    Delete(path string) error
    Exists(path string) bool
    List(prefix string) ([]string, error)
}

type LocalFileStorage struct {
    basePath string
    maxSize  int64
}

type S3Storage struct {
    bucket string
    client *s3.Client
}
```

**Storage Requirements**:
- Organize files by family/device/game hierarchy
- Implement cleanup for old versions (keep last 10)
- Support compression for large files
- Calculate storage quotas per family
- Implement file integrity checks

### 7. Conflict Resolution Engine

#### CRDT Implementation
```go
type VectorClock map[string]uint64

type ConflictResolver struct {
    strategy ResolutionStrategy
}

type ResolutionStrategy int

const (
    LastWriteWins ResolutionStrategy = iota
    VectorClockOrdering
    LargestFile
    Manual
)

func (cr *ConflictResolver) Resolve(
    local, remote BatteryState,
) (*BatteryState, error) {
    // Implement CRDT-based resolution
    // Check vector clocks for ordering
    // Apply selected strategy
    // Return winning state or conflict
}
```

### 8. Service Discovery

#### mDNS/Bonjour Implementation
```go
type DiscoveryService struct {
    serviceName string
    serviceType string
    port        int
}

func (ds *DiscoveryService) Advertise() error {
    // Register service with mDNS
    // Broadcast availability on network
    // Handle service updates
}
```

**Discovery Requirements**:
- Service type: `_provenance-sync._tcp`
- Include server version in TXT records
- Support both IPv4 and IPv6
- Graceful handling of network changes

### 9. Background Services

#### Cleanup Service
```go
func StartCleanupService(interval time.Duration) {
    ticker := time.NewTicker(interval)
    for range ticker.C {
        // Clean expired locks
        // Remove old file versions
        // Purge inactive devices
        // Compact database
    }
}
```

**Cleanup Tasks**:
- Release expired game locks (every 5 minutes)
- Remove old battery state versions (daily)
- Purge inactive devices (after 90 days)
- Database vacuum/optimization (weekly)

### 10. Configuration Management

#### Configuration Structure
```yaml
server:
  host: "0.0.0.0"
  port: 8080
  tls:
    enabled: false
    cert: "/path/to/cert.pem"
    key: "/path/to/key.pem"

database:
  type: "sqlite"  # or "postgres"
  path: "./data/provenance.db"
  # connection_string: "postgres://..."

storage:
  type: "local"  # or "s3"
  path: "./data/files"
  max_file_size: 104857600  # 100MB
  quota_per_family: 5368709120  # 5GB

sync:
  max_lock_duration: "4h"
  version_history_limit: 10
  heartbeat_interval: "30s"
  conflict_strategy: "vector_clock"

security:
  token_expiration: "8760h"  # 1 year
  rate_limit: 100
  cors_origins: ["*"]
  require_tls: false

discovery:
  enabled: true
  service_name: "Provenance Sync"
  service_type: "_provenance-sync._tcp"
```

## Deployment Requirements

### Docker Container
```dockerfile
# Multi-stage build
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY . .
RUN go mod download
RUN go build -o server cmd/server/main.go

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
COPY configs/docker.yaml ./config.yaml
EXPOSE 8080
CMD ["./server"]
```

### Docker Compose
```yaml
version: '3.8'

services:
  sync-server:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./data:/data
      - ./config.yaml:/root/config.yaml
    environment:
      - SERVER_ENV=production
    restart: unless-stopped
    networks:
      - provenance-net

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: provenance
      POSTGRES_USER: provenance
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - provenance-net

networks:
  provenance-net:
    driver: bridge

volumes:
  postgres-data:
```

## Testing Requirements

### Unit Tests
- All API endpoints with mocked storage
- Conflict resolution algorithms
- Vector clock operations
- File storage operations
- Authentication flows

### Integration Tests
- End-to-end sync scenarios
- WebSocket connection handling
- Lock acquisition and release
- Conflict resolution with real data
- Service discovery

### Load Tests
- Support 100 concurrent devices
- Handle 1000 req/sec
- WebSocket connection limits
- Storage quota enforcement
- Database connection pooling

## Performance Requirements

### Latency Targets
- API response time: < 100ms (p95)
- WebSocket message delivery: < 50ms
- File upload/download: Network limited
- Lock acquisition: < 10ms
- Conflict resolution: < 100ms

### Scalability
- Support 2-6 devices per family (initial)
- Handle 100 families per server
- Store 5GB per family
- Maintain 10 versions per game
- Support 100 concurrent WebSocket connections

## Migration Path

### From CloudKit
1. Export tool to extract CloudKit data
2. Transform to server format
3. Bulk import endpoint
4. Verification tools
5. Rollback capability

### Server Updates
1. Database migration support
2. Zero-downtime deployments
3. Backward compatibility for 2 versions
4. Configuration hot-reload
5. Graceful shutdown with connection draining

## Monitoring & Observability

### Metrics to Track
- Sync success/failure rates
- Average sync latency
- Storage usage per family
- Active device count
- WebSocket connection count
- Lock contention rate
- Conflict resolution outcomes

### Logging
- Structured JSON logs
- Log levels: DEBUG, INFO, WARN, ERROR
- Request/response logging
- WebSocket event logging
- Error tracking with context

### Health Checks
- `/health` - Basic liveness check
- `/ready` - Readiness with dependencies
- `/metrics` - Prometheus metrics
- Database connectivity
- Storage availability

## Documentation Requirements

### API Documentation
- OpenAPI 3.0 specification
- Interactive Swagger UI
- Authentication examples
- Error response catalog
- Rate limit documentation

### User Documentation
- Installation guide
- Configuration reference
- Troubleshooting guide
- Migration instructions
- Security best practices

### Developer Documentation
- Architecture overview
- Database schema
- Contributing guidelines
- Testing procedures
- Release process

## Implementation Priority

### Phase 1: Core Server (Week 1-2)
1. Basic HTTP server with routing
2. SQLite database setup
3. Device registration/auth
4. Battery state CRUD operations
5. Basic conflict detection

### Phase 2: WebSocket & Locks (Week 2-3)
1. WebSocket connection management
2. Event broadcasting system
3. Game locking mechanism
4. Heartbeat implementation
5. Connection recovery

### Phase 3: File Storage & BIOS (Week 3-4)
1. File storage abstraction
2. BIOS file management
3. Version history tracking
4. Storage quota enforcement
5. Cleanup services

### Phase 4: Advanced Features (Week 4-5)
1. CRDT conflict resolution
2. Service discovery (mDNS)
3. Migration tools
4. Monitoring/metrics
5. Docker deployment

### Phase 5: Testing & Documentation (Week 5-6)
1. Comprehensive test suite
2. Load testing
3. API documentation
4. User guides
5. Deployment documentation

## Success Criteria

### Functional Requirements
- [ ] All API endpoints functional
- [ ] WebSocket events working
- [ ] Conflict resolution accurate
- [ ] Lock mechanism reliable
- [ ] BIOS distribution working

### Performance Requirements
- [ ] < 1 second sync latency
- [ ] 99.9% sync success rate
- [ ] Support 100 concurrent devices
- [ ] Handle 1000 req/sec
- [ ] < 100ms API response time

### Quality Requirements
- [ ] 80% test coverage
- [ ] No critical security issues
- [ ] Complete API documentation
- [ ] Docker deployment ready
- [ ] Migration tools tested

## Risk Mitigation

### Technical Risks
1. **WebSocket scalability**: Use connection pooling and load balancing
2. **Storage growth**: Implement quotas and cleanup policies
3. **Conflict resolution accuracy**: Extensive testing with real scenarios
4. **Lock contention**: Timeout mechanisms and monitoring
5. **Database performance**: Indexing and query optimization

### Operational Risks
1. **Data loss**: Regular backups and version history
2. **Service availability**: Health checks and auto-restart
3. **Security breaches**: Authentication, encryption, rate limiting
4. **Migration failures**: Validation and rollback procedures
5. **Update complications**: Versioning and backward compatibility

---

*Document created: 2025-09-23*
*Status: Requirements Complete - Ready for Implementation*
*Next Step: Create Go server implementation PRP*