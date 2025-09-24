# Similar Projects Analysis for Self-Hosted Sync

## Overview
This document analyzes existing sync implementations from emulator projects, file synchronization clients, and offline-first applications that provide relevant patterns for Provenance's self-hosted sync implementation.

## Emulator Sync Projects

### 1. Delta Emulator - Comprehensive Game Save Sync
**Repository**: [rileytestut/Delta](https://github.com/rileytestut/Delta)
**Key Features**:
- Syncs games, save files, save states, cheats, controller skins, and controller mappings
- Version history viewing and restoration capabilities
- Support for Google Drive and Dropbox
- Uses custom frameworks: Roxas and Harmony

#### Technical Architecture
```swift
// Delta's sync architecture uses two custom frameworks:
// 1. Roxas - Common iOS development tasks
// 2. Harmony - Personal syncing framework for Core Data

// Sync workflow example from Delta:
// 1. User selects cloud service (Google Drive/Dropbox)
// 2. Signs into account through service SDK
// 3. Delta immediately begins syncing data
// 4. Supports both automatic and manual sync triggers
```

**Relevant Patterns for Provenance**:
- **Multi-cloud support**: Abstract cloud provider behind protocol
- **Version control**: Keep history of save file changes
- **Comprehensive sync**: Beyond just save files (settings, artwork, etc.)
- **Immediate sync**: Start syncing as soon as authentication completes

### 2. Sushitrain (Syncthing iOS Client)
**Repository**: [pixelspark/sushitrain](https://github.com/pixelspark/sushitrain)
**License**: MPLv2 open source
**Architecture**: Swift/SwiftUI frontend + Go backend via gomobile

#### Key Technical Implementations
```swift
// Sushitrain bridges Go and Swift using gomobile
// This allows running full Syncthing node in-process

// Key features implemented:
// - On-demand file access (download/stream without VPN)
// - Remote thumbnail generation and sync
// - Photo backup with selective sync
// - Ignore-based selective synchronization

// Bridging pattern:
// Go Syncthing core <-> gomobile bindings <-> Swift UI layer
```

**Relevant Patterns**:
- **On-demand sync**: Don't sync everything, allow selective download
- **Thumbnail generation**: Generate previews without full file transfer
- **In-process architecture**: Embed sync engine directly in app
- **Selective sync**: Use ignore patterns for fine-grained control

### 3. NES Emulator iOS with Save State Management
**Repository**: [tsalvo/nes-emu-ios](https://github.com/tsalvo/nes-emu-ios)
**Features**: CoreData save state persistence, autosave on exit

#### Save State Architecture
```swift
// CoreData model for save states
@NSManaged public var saveStateData: Data
@NSManaged public var timestamp: Date
@NSManaged public var gameIdentifier: String
@NSManaged public var thumbnailData: Data?

// Autosave pattern
func applicationWillTerminate(_ application: UIApplication) {
    // Automatically save current state
    createSaveState(isAutoSave: true)
}

func applicationDidBecomeActive(_ application: UIApplication) {
    // Load most recent save state if autosave enabled
    loadMostRecentSaveState()
}
```

**Relevant Patterns**:
- **Automatic save state creation**: Reduce user friction
- **CoreData for local persistence**: Structured storage with relationships
- **Thumbnail generation**: Visual identification of save states

## File Synchronization Projects

### 4. Apple Family Framework
**Repository**: [kirankunigiri/Apple-Family](https://github.com/kirankunigiri/Apple-Family)
**Purpose**: Device-to-device communication using Bluetooth, Wi-Fi, or USB

#### Device Discovery Pattern
```swift
// Family framework automatic device discovery
class DeviceManager {
    func startAdvertising() {
        // Advertise service over Bonjour/mDNS
        // Support multiple connection types
    }

    func discoverDevices() {
        // Scan for compatible devices
        // Handle connection priority (USB > Wi-Fi > Bluetooth)
    }

    func establishConnection(with device: Device) {
        // Negotiate best available connection method
        // Handle fallback if preferred method fails
    }
}
```

**Relevant Patterns**:
- **Multi-protocol support**: Try best connection method first
- **Automatic discovery**: Zero-configuration device finding
- **Connection fallback**: Graceful degradation across connection types

### 5. Swift Sharing Library
**Repository**: [pointfreeco/swift-sharing](https://github.com/pointfreeco/swift-sharing)
**Purpose**: Universal persistence and data sharing solution

#### Sharing Architecture
```swift
// Point-Free's approach to shared state management
@Shared(.syncQueue) var pendingSyncOperations: [SyncOperation] = []
@Shared(.userDefaults("lastSyncTime")) var lastSyncTime: Date?
@Shared(.inMemory("connectionState")) var isConnected: Bool = false

// Usage in sync manager
class SyncManager: ObservableObject {
    @Shared(.syncQueue) var pendingOperations: [SyncOperation]

    func enqueueSyncOperation(_ operation: SyncOperation) {
        pendingOperations.append(operation)
        processPendingOperations()
    }
}
```

**Relevant Patterns**:
- **Declarative state sharing**: Use property wrappers for shared state
- **Multiple storage backends**: UserDefaults, Keychain, in-memory, custom
- **Reactive updates**: Automatic UI updates when shared state changes

## Offline-First Architecture Projects

### 6. Wendy-iOS - Offline-First Task Queue
**Repository**: [levibostian/Wendy-iOS](https://github.com/levibostian/Wendy-iOS)
**Purpose**: "Remove loading screens, perform tasks instantly"

#### Task Queue Architecture
```swift
// Wendy's offline-first task management
class WendyTaskManager {
    // FIFO task execution with grouping
    func addTask(_ task: PendingTask) {
        // Tasks execute in exact order when grouped
        taskQueue.append(task)
        processNextTaskIfPossible()
    }

    // Dynamic task filtering
    func canTaskRun(_ task: PendingTask) -> Bool {
        // Runtime determination of task eligibility
        return networkAvailable && !isTaskBlocked(task)
    }

    // Automatic retry with exponential backoff
    func retryFailedTask(_ task: PendingTask) {
        let delay = calculateBackoffDelay(attempt: task.retryCount)
        scheduleTaskRetry(task, after: delay)
    }
}
```

**Key Patterns for Provenance**:
- **Instant task enqueuing**: User actions complete immediately
- **Ordered execution**: Critical for save file consistency
- **Runtime task filtering**: Adapt to network/device conditions
- **Persistent task queue**: Survive app termination

### 7. CloudSyncSession - CloudKit Sync Framework
**Repository**: [ryanashcraft/CloudSyncSession](https://github.com/ryanashcraft/CloudSyncSession)
**Purpose**: Simplified CloudKit sync for offline-capable apps

#### Sync Session Pattern
```swift
// CloudSyncSession abstraction over CloudKit
class CloudSyncSession {
    func startSync() async throws {
        // 1. Fetch remote changes
        let remoteChanges = try await fetchRemoteChanges()

        // 2. Apply remote changes locally
        for change in remoteChanges {
            try await applyRemoteChange(change)
        }

        // 3. Push local changes
        let localChanges = getLocalChanges()
        try await pushLocalChanges(localChanges)

        // 4. Update sync tokens
        updateSyncTokens()
    }

    // Works with any local persistence (not just Core Data)
    func applyRemoteChange(_ change: RemoteChange) async throws {
        // Delegate to custom local storage implementation
        try await localPersistence.apply(change)
    }
}
```

**Relevant Patterns**:
- **Storage-agnostic design**: Works with any local persistence
- **Token-based sync**: Efficient delta synchronization
- **Conflict-free operations**: Use CloudKit's conflict resolution
- **Batch operations**: Group related changes together

### 8. 3lvis/Sync - JSON to Core Data Synchronization
**Repository**: [3lvis/Sync](https://github.com/3lvis/Sync)
**Purpose**: "JSON to Core Data and back" with convention-over-configuration

#### JSON Sync Pattern
```swift
// Sync's approach to JSON-CoreData mapping
extension NSManagedObjectContext {
    func sync(_ objects: [[String: Any]],
              inEntityNamed entityName: String,
              completion: @escaping (NSError?) -> Void) {

        // 1. Parse JSON into managed objects
        // 2. Handle relationships automatically
        // 3. Remove deleted objects
        // 4. Save context

        // Convention-based attribute mapping:
        // "created_at" -> createdAt
        // "user_id" -> userID
        // Foreign keys automatically become relationships
    }
}
```

**Relevant Patterns**:
- **Convention over configuration**: Reduce boilerplate mapping code
- **Automatic relationship handling**: Foreign keys become Core Data relationships
- **Incremental sync**: Only process changed records
- **Lightweight sync protocol**: Simple JSON-based communication

## Cross-Platform Sync Strategies

### Common Patterns Across Projects

#### 1. Universal Sync State Machine
```swift
enum SyncState {
    case idle
    case syncing(progress: Double)
    case conflict(resolutionNeeded: ConflictResolution)
    case error(error: SyncError, retryable: Bool)
    case completed(lastSyncTime: Date)
}

class UniversalSyncManager {
    @Published var state: SyncState = .idle

    func performSync() async {
        state = .syncing(progress: 0.0)

        do {
            // Universal sync steps seen across projects:
            try await fetchRemoteChanges()        // 25%
            try await resolveConflicts()          // 50%
            try await applyChanges()              // 75%
            try await pushLocalChanges()         // 100%

            state = .completed(lastSyncTime: Date())
        } catch {
            state = .error(error: error, retryable: isRetryable(error))
        }
    }
}
```

#### 2. Multi-Device Coordination
```swift
// Pattern seen in Delta, CloudSyncSession, and Family projects
struct DeviceInfo {
    let id: String
    let name: String
    let platform: Platform
    let capabilities: Set<SyncCapability>
    let lastSeen: Date
}

enum SyncCapability {
    case fullSync
    case deltaSync
    case conflictResolution
    case backgroundSync
    case biometricAuth
}

class DeviceCoordinator {
    func negotiateSync(with device: DeviceInfo) -> SyncProtocol {
        let commonCapabilities = localCapabilities.intersection(device.capabilities)
        return selectBestProtocol(for: commonCapabilities)
    }
}
```

#### 3. Progressive Enhancement Pattern
```swift
// Graceful degradation seen across multiple projects
enum SyncMode {
    case offline              // Local only
    case basicSync           // Essential files only
    case fullSync            // All data and metadata
    case enhancedSync        // Includes thumbnails, extras
}

class ProgressiveSync {
    func determineSyncMode() -> SyncMode {
        switch (networkQuality, batteryLevel, storageAvailable) {
        case (.excellent, .high, .abundant):
            return .enhancedSync
        case (.good, .medium, .sufficient):
            return .fullSync
        case (.poor, .low, .limited):
            return .basicSync
        default:
            return .offline
        }
    }
}
```

## Performance Optimizations from Real Projects

### Delta's Sync Efficiency
- **Selective file types**: Only sync changed files, not entire directories
- **Compression**: Compress save states before upload
- **Deduplication**: Hash-based detection of identical files
- **Background sync**: Opportunistic syncing during idle time

### Sushitrain's On-Demand Loading
- **Streaming**: Start using files before complete download
- **Priority queues**: Critical files sync first
- **Partial downloads**: Resume interrupted transfers
- **Cache management**: Intelligently purge old cached files

### Wendy's Task Optimization
- **Task batching**: Group related operations
- **Dependency resolution**: Respect task prerequisites
- **Circuit breakers**: Stop attempting failing operations
- **Adaptive scheduling**: Adjust frequency based on success rate

## Integration Recommendations for Provenance

### Architecture Synthesis
Combining the best patterns from analyzed projects:

```swift
// Recommended architecture for Provenance sync
class ProvenanceSync {
    // From Delta: Multi-provider support
    let syncProvider: SyncProvider // Google Drive, Dropbox, self-hosted

    // From Wendy: Offline-first task queue
    let taskQueue: PersistentTaskQueue

    // From Sushitrain: On-demand file access
    let fileCache: OnDemandFileCache

    // From CloudSyncSession: Storage-agnostic design
    let localStorage: LocalStorageProtocol

    // From 3lvis/Sync: Convention-based mapping
    let modelMapper: ConventionBasedMapper

    func startSync() async {
        // 1. Progressive enhancement based on conditions
        let syncMode = determineSyncMode()

        // 2. Device discovery and capability negotiation
        let availableDevices = await discoverDevices()

        // 3. Prioritized sync with conflict resolution
        try await performPrioritizedSync(mode: syncMode)

        // 4. Background maintenance tasks
        scheduleMaintenanceTasks()
    }
}
```

### Key Takeaways
1. **Start Simple**: Begin with basic file sync, add features incrementally
2. **Offline-First**: Assume network unavailability as default state
3. **Progressive Enhancement**: Adapt sync scope to device conditions
4. **Convention Over Configuration**: Reduce setup complexity
5. **Multi-Device Awareness**: Design for family sharing scenarios
6. **Storage Agnostic**: Don't tie sync logic to specific persistence layer
7. **Conflict Resolution**: Plan for simultaneous edits across devices
8. **Performance Optimization**: Implement caching, compression, and selective sync
9. **User Experience**: Provide clear sync status and progress indication
10. **Security First**: Implement proper authentication and encryption from start

These patterns from successful sync implementations provide a solid foundation for Provenance's self-hosted sync feature while avoiding common pitfalls and reinventing solutions to already-solved problems.