# Provenance Self-Hosted Sync Implementation

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Current File System Implementation](#current-file-system-implementation)
3. [Problem Statement](#problem-statement)
4. [Proposed Solution](#proposed-solution)
5. [Implementation Plan](#implementation-plan)
6. [Technical Specifications](#technical-specifications)
7. [Migration Strategy](#migration-strategy)
8. [Testing Plan](#testing-plan)

## Executive Summary

This document outlines the implementation of a self-hosted synchronization system for Provenance, enabling families and users with multiple devices to share game saves, BIOS files, and ROMs across devices without relying on iCloud or sharing Apple IDs.

## Current File System Implementation

### Directory Structure

Provenance currently organizes files in a hierarchical structure within the app's Documents directory (iOS) or Caches directory (tvOS):

```
Documents/ (or App Group Container/Documents/)
├── ROMs/
│   └── com.provenance.[system]/     # System-specific ROM directories
│       └── *.rom, *.iso, *.bin      # Game files
├── BIOS/
│   └── com.provenance.[system]/     # System-specific BIOS files
│       └── *.bin, *.rom             # BIOS files with MD5 validation
├── Battery States/
│   └── [GameName]/                  # Persistent game saves (SRAM/NVRAM)
│       └── *.sav, *.srm            # Battery-backed save files
├── Save States/
│   └── [GameName]/                  # Emulator state snapshots
│       ├── [MD5].[timestamp].svs    # Save state data
│       ├── [MD5].[timestamp].jpg    # Screenshot
│       └── [MD5].[timestamp].json   # Metadata
├── Screenshots/
│   └── [SystemShortName]/
│       └── [GameTitle]/             # Game screenshots
└── Imports/                          # Temporary staging directory
```

### Key Components

#### File Management System

1. **PVFile Entity** (`PVLibrary/Sources/PVRealm/RealmPlatform/Entities/Files/PVFile.swift`)
   - Tracks file locations with relative paths
   - Caches MD5 hashes for integrity verification
   - Supports multiple root directories (documents, caches, iCloud)

2. **Path Resolution** (`PVLibrary/Sources/PVFileSystem/Paths.swift`)
   - Smart path resolution based on platform and settings
   - Handles app groups, iCloud Drive, and local storage
   - Platform-specific defaults (tvOS uses caches due to storage limitations)

3. **Game Import System** (`PVLibrary/Sources/PVLibrary/Importer/`)
   - Monitors Imports directory for new files
   - Identifies file types (ROMs, BIOS, saves)
   - Moves files to appropriate system directories
   - Validates BIOS files against MD5 checksums

### Current Sync Mechanisms

#### iCloud Drive Sync
- Files stored in `iCloud~org~provenance-emu~provenance/Documents/`
- Direct file-based synchronization
- No conflict resolution beyond "last writer wins"

#### CloudKit Sync
- Structured data storage with metadata
- Conflict resolution strategies per record type
- Requires active iCloud account on all devices

### Platform-Specific Challenges

#### Apple TV (tvOS)
- **Critical Issue**: No persistent "Documents" storage
- All user data stored in Caches directory
- System may purge cache at any time
- No backup/restore mechanism
- Files frequently lost during system updates or storage pressure

#### iOS Devices
- App sandboxing prevents direct file system access
- Limited to app's container or shared app group
- Background processing restrictions

## Problem Statement

Current limitations affecting multi-device households:

1. **iCloud Dependency**: Requires all family members to share same Apple ID or have family sharing
2. **Data Loss on Apple TV**: Frequent loss of all game progress due to cache purging
3. **Manual Save Transfer**: No automated way to share battery saves between family members
4. **BIOS Distribution**: Each device must independently acquire BIOS files
5. **Sync Conflicts**: No intelligent conflict resolution for simultaneous play

## Proposed Solution

### Self-Hosted Sync Architecture

Implement a client-server synchronization system with the following components:

#### Server Component (Go)
- REST API for file operations
- WebSocket for real-time updates
- File storage with versioning
- Conflict detection and resolution
- Family/room management

#### Client Component (Swift)
- Integrated sync client in Provenance
- Automatic sync on game launch/exit
- Background sync for idle periods
- Conflict resolution UI
- Settings integration

### Feature Set

#### Core Features
1. **Battery State Sync**
   - Bidirectional synchronization
   - Lock mechanism during active play
   - Automatic conflict resolution
   - Version tracking

2. **BIOS Distribution**
   - Centralized BIOS repository
   - Automatic download on demand
   - MD5 verification
   - One-time upload, available to all devices

3. **Apple TV Persistence**
   - Periodic file refresh to prevent cache purging
   - Priority queue for critical files
   - Automatic restoration after cache clear
   - Background task scheduling

#### Advanced Features
1. **Family Rooms**
   - Shared game libraries
   - Coordinated play sessions
   - Real-time presence indication

2. **Conflict Resolution**
   - Newest timestamp wins (default)
   - Lock protection during active play
   - Manual merge option for complex conflicts
   - Backup of conflicted versions

3. **Selective Sync**
   - Choose which content types to sync
   - Per-game sync preferences
   - Bandwidth management

## Implementation Plan

### Phase 1: Core Infrastructure (Week 1-2)

#### Swift Client Foundation
```swift
// New files to create:
PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/
├── PVSyncClient.swift           // Main sync orchestrator
├── PVSyncConfiguration.swift    // Settings and configuration
├── PVSyncProtocol.swift        // API protocol definitions
├── PVSyncFileManager.swift     // File operations handler
└── PVSyncConflictResolver.swift // Conflict resolution logic
```

#### Integration Points
1. **RomDatabase.swift**: Add sync metadata fields
2. **GameLaunchingViewController.swift**: Hook sync before/after game launch
3. **PVEmulatorViewController.swift**: Battery state sync on save
4. **SettingsView.swift**: Add sync configuration UI

### Phase 2: Server Implementation (Week 2-3)

#### Go Server Structure
```go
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

### Phase 3: Battery State Sync (Week 3-4)

#### Client Implementation
```swift
extension PVSyncClient {
    func syncBatteryState(for game: PVGame) async throws {
        // 1. Check for active lock
        let lock = try await checkLock(gameID: game.md5Hash)
        guard !lock.isActive else { return }

        // 2. Acquire lock for this device
        let myLock = try await acquireLock(gameID: game.md5Hash)
        defer { Task { try? await releaseLock(myLock) } }

        // 3. Pull latest from server
        if let remoteBattery = try await pullBatteryState(gameID: game.md5Hash) {
            try await mergeBatteryState(local: localBattery, remote: remoteBattery)
        }

        // 4. Push local changes
        try await pushBatteryState(gameID: game.md5Hash, data: localData)
    }
}
```

### Phase 4: BIOS Distribution (Week 4)

#### Server BIOS Management
```go
type BIOSManager struct {
    storage FileStorage
    cache   map[string]*BIOSFile
}

func (b *BIOSManager) ServeBIOS(system, filename string) (*BIOSFile, error) {
    // Verify MD5 matches expected
    // Cache frequently requested files
    // Track download statistics
}
```

### Phase 5: Apple TV Optimization (Week 5)

#### Cache Persistence Strategy
```swift
#if os(tvOS)
class TVCachePersistence {
    private let criticalFiles = Set<String>([
        "Battery States",
        "BIOS"
    ])

    func markAsCritical(_ url: URL) {
        var resourceValues = URLResourceValues()
        resourceValues.isExcludedFromBackup = false
        resourceValues.contentAccessDate = Date()
        try? url.setResourceValues(resourceValues)
    }

    func scheduleRefresh() {
        // Background task to "touch" files periodically
        BGTaskScheduler.shared.register(
            forTaskWithIdentifier: "com.provenance.cache.refresh",
            using: nil
        ) { task in
            self.refreshCriticalFiles()
            task.setTaskCompleted(success: true)
        }
    }
}
#endif
```

## Technical Specifications

### API Endpoints

#### Battery State Management
```
GET    /api/v1/battery/:gameID           # Retrieve latest battery state
POST   /api/v1/battery/:gameID           # Upload battery state
POST   /api/v1/battery/:gameID/lock      # Acquire play lock
DELETE /api/v1/battery/:gameID/lock      # Release play lock
GET    /api/v1/battery/:gameID/history   # Get version history
```

#### BIOS Distribution
```
GET    /api/v1/bios                      # List available BIOS files
GET    /api/v1/bios/:system              # List BIOS for specific system
GET    /api/v1/bios/:system/:filename    # Download BIOS file
POST   /api/v1/bios/:system              # Upload new BIOS (admin only)
```

#### ROM Sharing (Optional)
```
GET    /api/v1/roms/:system              # List available ROMs
GET    /api/v1/roms/:system/:md5         # Download ROM by MD5
POST   /api/v1/roms/:system              # Upload ROM (if enabled)
```

#### WebSocket Events
```
ws://server/api/v1/ws

Events:
- battery.updated    { gameID, deviceID, timestamp }
- battery.locked     { gameID, deviceID, duration }
- battery.unlocked   { gameID, deviceID }
- bios.available     { system, filename, md5 }
- device.online      { deviceID, nickname }
- device.offline     { deviceID }
```

### Data Models

#### Battery State
```swift
struct BatteryState: Codable {
    let gameID: String
    let md5: String
    let data: Data
    let version: Int
    let timestamp: Date
    let deviceID: String
    let isLocked: Bool
    let lockOwner: String?
    let lockExpiry: Date?
}
```

#### Sync Metadata
```swift
struct SyncMetadata: Codable {
    let gameID: String
    let systemID: String
    let lastSync: Date
    let syncVersion: Int
    let conflicts: [ConflictRecord]
}
```

### Security Considerations

1. **Authentication**
   - Device registration with unique ID
   - Family ID as shared secret
   - Optional user authentication

2. **Data Protection**
   - TLS for all communications
   - Optional encryption at rest
   - Sanitized file paths

3. **Access Control**
   - Read-only BIOS access
   - Write permissions for battery states
   - Admin role for BIOS uploads

## Migration Strategy

### Gradual Rollout

1. **Phase 1**: Deploy as opt-in feature
   - Hidden behind feature flag
   - Manual enable in settings
   - Coexists with iCloud sync

2. **Phase 2**: Beta testing
   - Enable for beta users
   - Collect telemetry
   - Refine conflict resolution

3. **Phase 3**: General availability
   - Promote in settings
   - Migration wizard for existing users
   - Automatic discovery of local servers

### Backward Compatibility

- Maintain existing iCloud sync code
- Allow switching between sync methods
- Export/import tools for migration
- Fallback to local-only on server failure

## Testing Plan

### Unit Tests

1. **Sync Protocol Tests**
   - API request/response validation
   - WebSocket message handling
   - Error scenarios

2. **Conflict Resolution Tests**
   - Timestamp comparison
   - Lock mechanism
   - Merge strategies

3. **File Operation Tests**
   - Path resolution
   - MD5 calculation
   - Cache management

### Integration Tests

1. **End-to-End Sync**
   - Multiple devices syncing
   - Conflict creation and resolution
   - Network interruption recovery

2. **Apple TV Specific**
   - Cache purge simulation
   - Background refresh
   - File restoration

### Performance Tests

1. **Sync Latency**
   - Time to sync small battery saves
   - Large ROM transfer speeds
   - WebSocket responsiveness

2. **Resource Usage**
   - Memory footprint
   - Network bandwidth
   - Battery impact

## Success Metrics

1. **Reliability**
   - 99.9% sync success rate
   - <1s battery state sync time
   - Zero data loss incidents

2. **User Experience**
   - Automatic sync without user intervention
   - Clear conflict resolution
   - Seamless game switching between devices

3. **Apple TV Specific**
   - 95% cache retention rate
   - Automatic recovery from purges
   - No manual intervention required

## Appendix

### Configuration Example

```swift
// Settings.bundle/Root.plist addition
<dict>
    <key>Type</key>
    <string>PSGroupSpecifier</string>
    <key>Title</key>
    <string>Self-Hosted Sync</string>
</dict>
<dict>
    <key>Type</key>
    <string>PSToggleSwitchSpecifier</string>
    <key>Title</key>
    <string>Enable Sync</string>
    <key>Key</key>
    <string>selfHostedSyncEnabled</string>
    <key>DefaultValue</key>
    <false/>
</dict>
<dict>
    <key>Type</key>
    <string>PSTextFieldSpecifier</string>
    <key>Title</key>
    <string>Server URL</string>
    <key>Key</key>
    <string>selfHostedSyncURL</string>
</dict>
<dict>
    <key>Type</key>
    <string>PSTextFieldSpecifier</string>
    <key>Title</key>
    <string>Family ID</string>
    <key>Key</key>
    <string>selfHostedFamilyID</string>
</dict>
```

### Server Deployment Options

1. **Docker Container**
```dockerfile
FROM golang:1.21-alpine
WORKDIR /app
COPY . .
RUN go build -o sync-server cmd/server/main.go
EXPOSE 8080 8081
CMD ["./sync-server"]
```

2. **Systemd Service**
```ini
[Unit]
Description=Provenance Sync Server
After=network.target

[Service]
Type=simple
User=provenance
ExecStart=/usr/local/bin/provenance-sync
Restart=always

[Install]
WantedBy=multi-user.target
```

3. **Home Assistant Add-on**
```yaml
name: "Provenance Sync"
description: "Self-hosted sync for Provenance emulator"
version: "1.0.0"
slug: "provenance_sync"
arch:
  - aarch64
  - amd64
ports:
  8080/tcp: 8080
  8081/tcp: 8081
```

---

This document serves as the comprehensive guide for implementing self-hosted synchronization in Provenance. Updates will be tracked in this document as implementation progresses.