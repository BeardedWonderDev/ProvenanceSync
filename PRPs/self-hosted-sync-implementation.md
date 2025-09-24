# Self-Hosted Sync Implementation PRP

## Goal

**Feature Goal**: Implement a comprehensive self-hosted synchronization system for Provenance that enables families and users with multiple devices to share game saves, BIOS files, and ROMs across iOS and tvOS devices without relying on iCloud.

**Deliverable**: Complete Swift client-side sync implementation with REST API + WebSocket communication, automatic conflict resolution, background sync capabilities, and tvOS cache persistence optimization.

**Success Definition**: Battery saves sync automatically across devices with <1s sync time, Apple TV maintains 95% cache retention with automatic recovery, zero data loss incidents, and seamless family sharing without Apple ID requirements.

## User Persona

**Target User**: Multi-device households with family members sharing games across iOS devices and Apple TV

**Use Case**:
- Family member starts playing a game on iPhone during commute
- Continues playing on Apple TV at home from exact save point
- Another family member can access shared BIOS files automatically
- Game progress never lost due to tvOS cache purging

**User Journey**:
1. User launches game → sync client validates latest save state
2. User plays game → periodic background sync queued
3. User exits game → immediate save state sync triggered
4. User switches devices → automatic restore from sync server
5. Conflict detected → intelligent merge or user prompt for resolution

**Pain Points Addressed**:
- Eliminates iCloud/Apple ID sharing requirement
- Prevents Apple TV data loss from cache purging
- Automates BIOS distribution across devices
- Handles simultaneous play conflicts intelligently

## Why

- **Family Independence**: Removes dependency on shared Apple IDs or family sharing configurations
- **Apple TV Reliability**: Solves critical data persistence issues unique to tvOS platform limitations
- **Automatic Distribution**: BIOS files uploaded once, available everywhere automatically
- **Real-time Coordination**: WebSocket connectivity prevents save conflicts during active gameplay
- **Network Resilience**: Works reliably with home networks, handles interruptions gracefully

## What

A production-ready self-hosted sync client integrated into Provenance's existing architecture that provides:

### Core Functionality
- **Bidirectional Save Sync**: Battery states and save states synchronized with intelligent conflict resolution
- **BIOS Distribution**: Centralized BIOS repository with automatic download and MD5 verification
- **Apple TV Optimization**: Cache persistence strategies and background refresh to prevent data loss
- **Real-time Locking**: WebSocket-based play session coordination to prevent conflicts
- **Offline Resilience**: Persistent task queues and retry mechanisms for network interruptions

### Success Criteria

- [ ] Sync latency <1 second for battery save files
- [ ] 99.9% sync success rate under normal network conditions
- [ ] Apple TV cache retention >95% with automatic recovery
- [ ] Zero manual intervention required for conflict resolution in 90% of cases
- [ ] Background sync operates within platform limitations (30s max execution)
- [ ] Family setup completed in <5 minutes with server autodiscovery
- [ ] Support for 2-6 family devices per household
- [ ] Compatible with existing CloudKit users (migration path available)

## All Needed Context

### Context Completeness Check

_This PRP provides complete implementation guidance for developers unfamiliar with the Provenance codebase through comprehensive analysis of existing sync patterns, networking implementations, concurrency usage, and external best practices research._

### Documentation & References

```yaml
# MUST READ - External research documentation
- docfile: PRPs/ai_docs/README.md
  why: Master implementation roadmap with 5-phase development plan
  section: Implementation Roadmap & Key Libraries
  critical: Contains production-ready library recommendations and common pitfalls

- docfile: PRPs/ai_docs/urlsession-websocket-guide.md
  why: WebSocket implementation patterns with heartbeat and reconnection logic
  critical: URLSessionWebSocketTask requires recursive message receiving pattern

- docfile: PRPs/ai_docs/sync-patterns-conflict-resolution.md
  why: CRDT implementation patterns for conflict-free synchronization
  section: Last-Write-Wins with Vector Clocks
  critical: Game save sync requires proper vector clock ordering, not simple timestamps

- docfile: PRPs/ai_docs/background-tasks-tvos-guide.md
  why: Platform-specific background task limitations and workarounds
  critical: tvOS limited to 30-second execution with 15-minute intervals

- docfile: PRPs/ai_docs/security-patterns-ios.md
  why: Keychain secure storage and certificate pinning for self-hosted servers
  section: Self-Hosted Server Security
  critical: Certificate pinning required for self-signed certificates

- docfile: PRPs/ai_docs/similar-projects-analysis.md
  why: Learn from Delta Emulator's comprehensive sync architecture
  section: Delta Emulator Analysis
  pattern: Multi-cloud sync with storage-agnostic design

# MUST READ - Codebase patterns for integration
- file: PVUI/Sources/PVUIBase/GameLaunching/GameLaunchingViewController.swift
  why: Primary integration point for pre/post game launch sync operations
  pattern: async load() method at line 298-484 for sync triggers
  gotcha: Must call try await canLoad(game) before sync operations

- file: PVUI/Sources/PVUIBase/PVEmulatorVC/PVEmulatorViewController.swift
  why: Save state sync integration and app lifecycle hooks
  pattern: appWillResignActive() at line 1787-1805 for background sync triggers
  gotcha: autoSaveState() has built-in eligibility checks that must pass

- file: PVUI/Sources/PVSwiftUI/App Delegate/PVAppDelegate+CloudKit.swift
  why: Background task registration and execution patterns
  pattern: BGTaskScheduler registration at line 365-379
  gotcha: Must schedule next task before starting work, use background assertions

- file: PVLibrary/Sources/PVLibrary/Cloud Sync/iCloud/CloudKit/CloudKitSyncer.swift
  why: Comprehensive sync orchestration patterns and conflict resolution
  pattern: Batch processing with adaptive batch sizes (lines 218-295)
  gotcha: Directory-based grouping for efficiency, retry strategies implemented

- file: PVCheevos/Sources/PVCheevos/Network/RetroNetworkClient.swift
  why: Modern actor-based networking client with comprehensive error handling
  pattern: Actor-based URLSession wrapper with protocol dependency injection
  gotcha: Use URLSessionProtocol for testable networking, implement proper retry logic

- file: PVLibrary/Sources/PVFileSystem/Paths.swift
  why: Complex path resolution for cross-platform compatibility
  pattern: Dual path resolution based on sync mode and platform (lines 83-112)
  gotcha: tvOS uses caches directory, not documents; App Groups support required

- file: PVLibrary/Sources/PVRealm/RealmPlatform/Entities/Files/PVFile.swift
  why: File abstraction layer with sync metadata integration
  pattern: cloudRecordID, isDownloaded, lastCloudSyncDate fields for sync state
  gotcha: MD5 hash used as primary key, cached to avoid file system hits

- url: https://developer.apple.com/documentation/foundation/urlsessionwebsockettask
  why: Official WebSocket API documentation with message handling patterns
  section: Receiving Messages
  critical: receive() method must be called recursively for continuous listening

- url: https://github.com/heckj/CRDT#lww-register
  why: Production-ready CRDT implementation for conflict-free synchronization
  section: Last-Write-Wins Register
  critical: Provides vector clock ordering essential for multi-device game saves

- url: https://github.com/evgenyneu/keychain-swift#usage
  why: Simplified Keychain access for secure credential storage
  section: Basic Usage
  critical: Hardware-backed security with biometric protection support
```

### Current Codebase Tree (Key Components)

```bash
Provenance/
├── PVLibrary/Sources/
│   ├── PVLibrary/
│   │   ├── Cloud Sync/iCloud/CloudKit/     # Existing sync patterns
│   │   ├── Importer/                        # File import system
│   │   └── Services/                        # Location for new sync client
│   ├── PVFileSystem/                        # Path resolution and file management
│   └── PVRealm/RealmPlatform/Entities/     # Data models with sync metadata
├── PVUI/Sources/
│   ├── PVUIBase/
│   │   ├── GameLaunching/                   # Game launch integration points
│   │   └── PVEmulatorVC/                    # Emulator lifecycle hooks
│   └── PVSwiftUI/App Delegate/              # Background task management
├── PVCheevos/Sources/PVCheevos/Network/     # Modern networking patterns
├── PVSettings/Sources/PVSettings/           # Configuration management
└── PRPs/ai_docs/                            # Implementation research docs
```

### Desired Codebase Tree with Files to be Added

```bash
PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/
├── Core/
│   ├── PVSyncClient.swift                   # Main sync orchestrator (actor-based)
│   ├── PVSyncConfiguration.swift            # Settings and server configuration
│   ├── PVSyncState.swift                    # Sync state management and queuing
│   └── PVSyncError.swift                    # Comprehensive error types
├── Networking/
│   ├── PVSyncNetworkClient.swift           # HTTP/REST API client (URLSession-based)
│   ├── PVSyncWebSocketClient.swift         # Real-time WebSocket communication
│   ├── PVSyncRetryManager.swift            # Network resilience and retry logic
│   └── PVSyncAuthManager.swift             # Authentication and credential management
├── FileOperations/
│   ├── PVSyncFileManager.swift             # File transfer and integrity validation
│   ├── PVSyncBatteryManager.swift          # Battery save synchronization
│   ├── PVSyncBIOSManager.swift             # BIOS distribution and caching
│   └── PVSyncConflictResolver.swift        # CRDT-based conflict resolution
├── Background/
│   ├── PVSyncBackgroundTasks.swift         # BGTaskScheduler integration
│   └── PVSyncCachePersistence.swift        # tvOS cache persistence strategies
└── Integration/
    ├── PVSyncSettingsView.swift            # SwiftUI settings interface
    └── PVSyncCoordinator.swift             # Game launch/exit coordination

# Settings Integration
PVSettings/Sources/PVSettings/Settings/Model/
└── PVSelfHostedSyncSettings.swift          # User preferences and server config
```

### Known Gotchas of our Codebase & Library Quirks

```swift
// CRITICAL: URLSessionWebSocketTask requires recursive message receiving
func startReceiving() {
    webSocketTask.receive { [weak self] result in
        switch result {
        case .success(let message):
            self?.handleMessage(message)
            self?.startReceiving() // MUST call recursively
        case .failure(let error):
            self?.handleError(error)
        }
    }
}

// CRITICAL: Realm primary keys cannot be modified after creation
// PVGame uses MD5 hash as primary key, sync metadata added as additional fields
@Persisted public var cloudRecordID: String?  // Add, don't modify existing keys

// CRITICAL: tvOS uses caches directory, not documents (data can be purged)
#if os(tvOS)
let basePath = RelativeRoot.cachesDirectory  // Temporary storage
#else
let basePath = RelativeRoot.documentsDirectory  // Persistent storage
#endif

// CRITICAL: Background tasks on tvOS limited to 30 seconds maximum
let request = BGProcessingTaskRequest(identifier: "sync-task")
request.requiresExternalPower = true  // tvOS power management
// Must use time-boxed operations with persistent queues

// CRITICAL: Actor isolation required for URLSession networking
@available(iOS 15.0, tvOS 15.0, *)
public actor SyncClient: Sendable {
    private let urlSession: URLSessionProtocol  // Protocol for testing
}

// CRITICAL: App Groups required for shared container access between extensions
#if USE_APP_GROUPS
let containerURL = FileManager.default.containerURL(
    forSecurityApplicationGroupIdentifier: PVAppGroupId
)
#endif

// CRITICAL: GameLaunchingViewController.canLoad() must pass before sync
guard let system = game.system else {
    throw GameLaunchingError.systemNotFound  // Blocks sync if no system
}
```

## Implementation Blueprint

### Data Models and Structure

Create sync-specific data models to ensure type safety and consistency:

```swift
// Core sync protocol definitions
public protocol SyncableEntity {
    var syncID: String { get }
    var lastModified: Date { get }
    var syncMetadata: SyncMetadata? { get set }
}

// Sync state tracking
public struct SyncMetadata: Codable, Sendable {
    let serverVersion: Int
    let lastSyncDate: Date
    let syncStatus: SyncStatus
    let conflictResolutionRequired: Bool
}

// Server communication models
public struct BatteryStateSyncRequest: Codable, Sendable {
    let gameID: String
    let batteryData: Data
    let version: Int
    let timestamp: Date
    let deviceID: String
}

// WebSocket message types
public enum SyncMessage: Codable, Sendable {
    case batteryStateUpdated(gameID: String, deviceID: String)
    case batteryStateLocked(gameID: String, deviceID: String, duration: TimeInterval)
    case batteryStateUnlocked(gameID: String, deviceID: String)
    case deviceOnline(deviceID: String, nickname: String)
}
```

### Implementation Tasks (ordered by dependencies)

```yaml
Task 1: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Core/PVSyncError.swift
  - IMPLEMENT: Comprehensive error types matching existing CloudKit error patterns
  - FOLLOW pattern: PVCheevos/Sources/PVCheevos/Models/RetroError.swift (lines 12-25)
  - NAMING: SyncError enum with network, unauthorized, conflict, serverError cases
  - PLACEMENT: Core module as foundation for all sync components

Task 2: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Core/PVSyncConfiguration.swift
  - IMPLEMENT: Server URL, authentication, and sync preferences management
  - FOLLOW pattern: PVSettings/Sources/PVSettings/Settings/Model/PVSettingsModel.swift (Defaults key pattern)
  - NAMING: SyncConfiguration struct with serverURL, familyID, syncEnabled properties
  - DEPENDENCIES: Import PVSettings for Defaults integration
  - PLACEMENT: Core configuration accessible to all sync components

Task 3: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Networking/PVSyncNetworkClient.swift
  - IMPLEMENT: Actor-based HTTP client with comprehensive error handling
  - FOLLOW pattern: PVCheevos/Sources/PVCheevos/Network/RetroNetworkClient.swift (actor structure, protocol injection)
  - NAMING: SyncNetworkClient actor with async performRequest<T: Codable> methods
  - DEPENDENCIES: Import from Task 1 (PVSyncError), Task 2 (PVSyncConfiguration)
  - PLACEMENT: Networking layer foundation for REST API communication

Task 4: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Networking/PVSyncWebSocketClient.swift
  - IMPLEMENT: URLSessionWebSocketTask wrapper with heartbeat and reconnection
  - FOLLOW pattern: PRPs/ai_docs/urlsession-websocket-guide.md (recursive receive pattern)
  - NAMING: SyncWebSocketClient actor with startListening(), sendMessage() methods
  - DEPENDENCIES: Import PVSyncError, PVSyncConfiguration from previous tasks
  - PLACEMENT: Real-time communication component for game session coordination

Task 5: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/FileOperations/PVSyncFileManager.swift
  - IMPLEMENT: File transfer operations with integrity validation and progress tracking
  - FOLLOW pattern: PVUI/Sources/PVUIBase/SwiftUI/FreeROMs/Managers/ROMDownloadManager.swift (concurrent downloads, progress tracking)
  - NAMING: SyncFileManager class with downloadFile(), uploadFile(), validateIntegrity() methods
  - DEPENDENCIES: Import PVSyncNetworkClient, use existing path resolution from PVFileSystem
  - PLACEMENT: File operations layer handling all sync file transfers

Task 6: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/FileOperations/PVSyncConflictResolver.swift
  - IMPLEMENT: CRDT-based conflict resolution using vector clocks
  - FOLLOW pattern: PRPs/ai_docs/sync-patterns-conflict-resolution.md (LWW-Set implementation)
  - NAMING: SyncConflictResolver class with resolveBatteryConflict(), mergeStates() methods
  - DEPENDENCIES: Import CRDT library (heckj/CRDT), use existing conflict resolution patterns from CloudKit
  - PLACEMENT: Conflict resolution logic for intelligent merge operations

Task 7: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Core/PVSyncClient.swift
  - IMPLEMENT: Main sync orchestrator coordinating all sync operations
  - FOLLOW pattern: PVLibrary/Sources/PVLibrary/Cloud Sync/iCloud/CloudKit/CloudKitSyncer.swift (sync orchestration, batch processing)
  - NAMING: SyncClient actor with syncBatteryState(), syncBIOSFiles(), performBackgroundSync() methods
  - DEPENDENCIES: Import all previous networking and file operation components
  - PLACEMENT: Central coordinator for all sync functionality

Task 8: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Background/PVSyncBackgroundTasks.swift
  - IMPLEMENT: BGTaskScheduler integration with platform-specific optimizations
  - FOLLOW pattern: PVUI/Sources/PVSwiftUI/App Delegate/PVAppDelegate+CloudKit.swift (background task registration and handling)
  - NAMING: SyncBackgroundTasks class with registerTasks(), handleSyncTask() methods
  - DEPENDENCIES: Import BackgroundTasks framework, use PVSyncClient for actual sync operations
  - PLACEMENT: Background processing integration for automatic sync

Task 9: MODIFY PVUI/Sources/PVUIBase/GameLaunching/GameLaunchingViewController.swift
  - INTEGRATE: Add sync operations to existing game launch flow
  - FIND pattern: async load() method at lines 298-484 for integration point
  - ADD: Pre-launch sync validation after line 369 (try await canLoad(game))
  - PRESERVE: All existing game launch logic, error handling, and UI flow

Task 10: MODIFY PVUI/Sources/PVUIBase/PVEmulatorVC/PVEmulatorViewController.swift
  - INTEGRATE: Add battery save sync to app lifecycle hooks
  - FIND pattern: appWillResignActive() method at lines 1787-1805
  - ADD: Post-save sync trigger after autoSaveState() success
  - PRESERVE: Existing auto-save eligibility checks and error handling

Task 11: CREATE PVSettings/Sources/PVSettings/Settings/Model/PVSelfHostedSyncSettings.swift
  - IMPLEMENT: User settings integration following existing patterns
  - FOLLOW pattern: PVSettings/Sources/PVSettings/Settings/Model/PVSettingsModel.swift (Defaults key definitions)
  - NAMING: Settings keys with selfHostedSync prefix for namespacing
  - DEPENDENCIES: Import existing settings framework
  - PLACEMENT: Settings layer for user configuration

Task 12: CREATE PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/Integration/PVSyncSettingsView.swift
  - IMPLEMENT: SwiftUI settings interface for sync configuration
  - FOLLOW pattern: Existing settings views in PVUI for consistency
  - NAMING: SyncSettingsView SwiftUI view with server setup and status display
  - DEPENDENCIES: Import PVSyncConfiguration, PVSelfHostedSyncSettings
  - PLACEMENT: User interface component for sync setup and management
```

### Implementation Patterns & Key Details

```swift
// Main sync client pattern - Actor-based with comprehensive error handling
@available(iOS 15.0, tvOS 15.0, macOS 12.0, *)
public actor SyncClient: Sendable {
    private let networkClient: SyncNetworkClient
    private let webSocketClient: SyncWebSocketClient
    private let configuration: SyncConfiguration

    // PATTERN: Pre-flight validation before sync operations
    public func syncBatteryState(for game: PVGame) async throws {
        // Validate game eligibility and network connectivity
        guard configuration.syncEnabled && networkClient.isConnected else {
            throw SyncError.syncDisabled
        }

        // CRITICAL: Check for active play lock to prevent conflicts
        let lockStatus = try await networkClient.checkLock(gameID: game.md5Hash)
        guard !lockStatus.isLocked else {
            throw SyncError.gameCurrentlyLocked(by: lockStatus.ownerDevice)
        }

        // PATTERN: Atomic sync operation with automatic cleanup
        let operationID = UUID().uuidString
        defer { Task { await cleanupOperation(operationID) } }

        try await performSyncOperation(game: game, operationID: operationID)
    }
}

// WebSocket pattern - Recursive message receiving with heartbeat
public actor SyncWebSocketClient: Sendable {
    private var webSocketTask: URLSessionWebSocketTask?
    private var heartbeatTimer: Timer?

    // CRITICAL: Must implement recursive receiving pattern
    private func startReceiving() {
        webSocketTask?.receive { [weak self] result in
            switch result {
            case .success(let message):
                Task { await self?.handleMessage(message) }
                self?.startReceiving() // MUST call recursively for continuous listening
            case .failure(let error):
                Task { await self?.handleConnectionError(error) }
            }
        }
    }

    // PATTERN: Automatic reconnection with exponential backoff
    private func reconnectWithBackoff() async {
        let backoffDelay = min(maxBackoffDelay, baseBackoffDelay * pow(2.0, Double(reconnectAttempts)))
        try? await Task.sleep(nanoseconds: UInt64(backoffDelay * 1_000_000_000))
        await connect()
    }
}

// Background task pattern - Platform-specific with time boxing
public class SyncBackgroundTasks {
    public func handleSyncTask(_ task: BGProcessingTask) {
        // CRITICAL: Schedule next task BEFORE starting work
        scheduleNextSyncTask()

        // PATTERN: Background task assertion with proper cleanup
        let taskAssertionID = UIApplication.shared.beginBackgroundTask {
            task.setTaskCompleted(success: false)
        }

        // TIME-BOXED: tvOS limited to 30 seconds maximum
        let timeLimit: TimeInterval = 25.0 // 5-second buffer
        let workItem = DispatchWorkItem {
            Task {
                await self.performIncrementalSync()
                task.setTaskCompleted(success: true)
                if taskAssertionID != .invalid {
                    UIApplication.shared.endBackgroundTask(taskAssertionID)
                }
            }
        }

        DispatchQueue.global(qos: .utility).async(execute: workItem)
        DispatchQueue.global(qos: .utility).asyncAfter(deadline: .now() + timeLimit) {
            workItem.cancel()
            task.setTaskCompleted(success: false)
        }
    }
}
```

### Integration Points

```yaml
GAME_LAUNCH_INTEGRATION:
  - file: PVUI/Sources/PVUIBase/GameLaunching/GameLaunchingViewController.swift
  - method: "async func load(_ game: PVGame, sender: Any?, core: PVCore?, saveState: PVSaveState?) at line 298"
  - integration: "Insert sync validation after line 369: try await syncClient.validateGameSync(game)"

SAVE_STATE_INTEGRATION:
  - file: PVUI/Sources/PVUIBase/PVEmulatorVC/PVEmulatorViewController.swift
  - method: "@objc func appWillResignActive(_: Notification?) at line 1787"
  - integration: "Add sync trigger after line 1794: try await syncClient.syncBatteryState(for: game)"

BACKGROUND_SYNC_INTEGRATION:
  - file: PVUI/Sources/PVSwiftUI/App Delegate/PVAppDelegate+CloudKit.swift
  - method: "private func registerBGTaskSchedulerHandlers() at line 365"
  - integration: "Replace CloudKit with self-hosted sync task registration"

SETTINGS_INTEGRATION:
  - file: PVSettings/Sources/PVSettings/Settings/Model/PVSettingsModel.swift
  - pattern: "Add sync settings following existing Defaults key pattern"
  - integration: "static let selfHostedSyncEnabled = Key<Bool>('selfHostedSyncEnabled', default: false)"

REALM_INTEGRATION:
  - file: PVLibrary/Sources/PVRealm/RealmPlatform/Entities/Games/PVGame.swift
  - pattern: "Add sync metadata fields to existing entities"
  - integration: "@Persisted public var selfHostedSyncVersion: Int = 0"
```

## Validation Loop

### Level 1: Syntax & Style (Immediate Feedback)

```bash
# Run after each file creation - fix before proceeding
swift build --target PVLibrary          # Build sync components
swiftlint lint --path PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/ --fix
swiftformat PVLibrary/Sources/PVLibrary/Services/SelfHostedSync/ --config .swiftformat

# Project-wide validation
swift build --target PVUI               # Build UI integration
swift test --parallel                   # Run existing test suite

# Expected: Zero build errors, passing tests. Fix any issues before proceeding.
```

### Level 2: Unit Tests (Component Validation)

```bash
# Test each sync component as created
swift test --filter PVSyncNetworkClientTests
swift test --filter PVSyncWebSocketClientTests
swift test --filter PVSyncConflictResolverTests
swift test --filter PVSyncFileManagerTests

# Integration testing with mocked dependencies
swift test --filter PVSyncClientIntegrationTests

# Background task testing (simulator required)
xcrun simctl spawn booted launchctl debug system/com.apple.backgroundtaskmanagementd --simulate com.provenance-emu.provenance.sync

# Expected: All tests pass with >90% code coverage for sync components
```

### Level 3: Integration Testing (System Validation)

```bash
# End-to-end sync testing with local test server
cd test-server && go run main.go &  # Start test sync server
sleep 3

# Test basic connectivity and authentication
curl -f http://localhost:8080/health || echo "Server health check failed"

# Test WebSocket connectivity
wscat -c ws://localhost:8080/ws || echo "WebSocket connection failed"

# Test file operations
curl -X POST http://localhost:8080/api/v1/battery/test-game \
  -H "Content-Type: application/json" \
  -d '{"data": "dGVzdA==", "version": 1, "timestamp": "2024-09-23T12:00:00Z"}' \
  | jq .

# Test iOS Simulator sync operations
xcrun simctl launch booted com.provenance-emu.provenance
# Manual testing: Launch game, create save, exit, verify sync

# Expected: All network operations succeed, sync completes within SLA (<1s for battery saves)
```

### Level 4: Creative & Domain-Specific Validation

```bash
# Apple TV Simulator Testing
xcrun simctl boot "Apple TV"
xcrun simctl launch "Apple TV" com.provenance-emu.provenance
# Test: Cache persistence during simulated memory pressure

# Multi-device Sync Testing
# Start multiple iOS Simulators and test concurrent sync
for device in "iPhone 15" "iPad Pro"; do
  xcrun simctl boot "$device"
  xcrun simctl launch "$device" com.provenance-emu.provenance &
done
# Test: Conflict resolution with simultaneous saves

# Network Resilience Testing
# Simulate network interruptions during sync
sudo pfctl -e && sudo pfctl -f /dev/stdin <<< "block out proto tcp from any to localhost port 8080"
sleep 10
sudo pfctl -d  # Re-enable networking
# Test: Retry logic and queue persistence

# Performance Testing
# Test sync performance under load
ab -n 100 -c 10 http://localhost:8080/api/v1/battery/load-test
# Expected: <100ms average response time, 0% error rate

# Security Testing
# Test certificate pinning with self-signed certificate
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes
# Test: Proper certificate validation and pinning enforcement

# Background Task Validation
# Test background sync within time constraints
xcrun simctl spawn booted launchctl submit -l test.background.sync -- /usr/bin/sleep 30
# Expected: Sync completes within 25-second time box
```

## Final Validation Checklist

### Technical Validation

- [ ] All 4 validation levels completed successfully
- [ ] All tests pass: `swift test`
- [ ] No build errors: `swift build`
- [ ] WebSocket heartbeat maintains connection >1 hour
- [ ] Battery save sync completes <1 second consistently
- [ ] Background sync operates within tvOS 30-second limit
- [ ] CRDT conflict resolution handles concurrent edits correctly

### Feature Validation

- [ ] Game launch triggers pre-sync validation automatically
- [ ] Save state changes trigger immediate sync to server
- [ ] Apple TV cache persistence prevents data loss during purges
- [ ] BIOS files download automatically on first game launch
- [ ] WebSocket locking prevents concurrent play conflicts
- [ ] Family setup completes in <5 minutes with autodiscovery
- [ ] Migration from existing CloudKit sync works seamlessly
- [ ] Settings UI allows server configuration and sync status monitoring

### Code Quality Validation

- [ ] Follows existing Provenance patterns (actor-based networking, Realm integration)
- [ ] File placement matches desired codebase structure
- [ ] Error handling comprehensive with user-friendly messages
- [ ] Thread safety maintained with proper actor isolation
- [ ] Memory management optimized for mobile device constraints
- [ ] Background operations respect platform power management

### Documentation & Deployment

- [ ] Code self-documenting with clear method signatures and property names
- [ ] Integration points preserve existing game launch and save flows
- [ ] Background task scheduling follows Apple best practices
- [ ] Certificate pinning configured for production self-hosted servers
- [ ] Keychain storage uses hardware-backed security when available

---

## Anti-Patterns to Avoid

- ❌ Don't implement sync without proper conflict resolution - causes data loss
- ❌ Don't rely solely on background tasks for critical sync - use foreground opportunities
- ❌ Don't use simple timestamps for conflict resolution - implement vector clocks
- ❌ Don't store credentials in UserDefaults - use Keychain with hardware backing
- ❌ Don't assume WebSocket connections persist - implement heartbeat and reconnection
- ❌ Don't ignore tvOS platform limitations - design for 30-second time constraints
- ❌ Don't skip certificate pinning for self-hosted servers - critical for security
- ❌ Don't modify existing Realm primary keys - add sync metadata as additional fields
- ❌ Don't break existing CloudKit sync users - provide migration path and compatibility
- ❌ Don't implement sync without comprehensive error handling and user feedback