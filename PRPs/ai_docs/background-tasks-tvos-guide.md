# Background Tasks and tvOS Limitations Guide

## BGTaskScheduler Overview

### Platform Availability
- **iOS**: 13.0+
- **iPadOS**: 13.0+
- **tvOS**: 13.0+ (with limitations)
- **macOS**: Not available
- **watchOS**: Not available

**Key Point**: BGTaskScheduler is available on tvOS 13.0+, but with significant operational differences compared to iOS.

## Background Task Types

### 1. BGAppRefreshTask
- **Purpose**: Keep app data up-to-date throughout the day
- **Duration**: Short bursts for data refresh
- **Use Case**: Sync save files, check for updates
- **tvOS Consideration**: Less frequent execution due to tvOS power management

```swift
// Register for app refresh
BGTaskScheduler.shared.register(forTaskWithIdentifier: "com.yourapp.refresh") { task in
    handleAppRefresh(task as! BGAppRefreshTask)
}
```

### 2. BGProcessingTask
- **Purpose**: Long-running maintenance tasks
- **Duration**: Extended background time
- **Use Case**: Large file sync, backup operations, cleanup
- **tvOS Consideration**: Severely limited or unavailable

```swift
// Register for processing task
BGTaskScheduler.shared.register(forTaskWithIdentifier: "com.yourapp.processing") { task in
    handleProcessing(task as! BGProcessingTask)
}
```

## Configuration Requirements

### Info.plist Configuration
```xml
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
    <string>com.yourapp.refresh</string>
    <string>com.yourapp.processing</string>
</array>

<key>UIBackgroundModes</key>
<array>
    <string>background-processing</string>
    <string>background-fetch</string>
</array>
```

### Registration During App Launch
```swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {

    // CRITICAL: Register before app launch sequence ends
    BGTaskScheduler.shared.register(forTaskWithIdentifier: "com.provenance.sync") { task in
        self.handleSyncTask(task as! BGAppRefreshTask)
    }

    return true
}
```

## iOS Background Execution Limitations

### Strict Execution Constraints
- **Minimum Interval**: 15 minutes between executions
- **Maximum Duration**: 30 seconds per background session
- **System Controlled**: iOS decides when tasks actually run
- **Battery Dependent**: Reduced frequency on low battery

### Critical Limitations
1. **Manual Kill**: Tasks cannot run after app is manually terminated
2. **Device Restart**: No execution until app is launched again
3. **Finite Time**: System allocates limited time per launch
4. **User Behavior**: Frequency based on app usage patterns

```swift
private func handleSyncTask(_ task: BGAppRefreshTask) {
    // Set expiration handler
    task.expirationHandler = {
        task.setTaskCompleted(success: false)
    }

    // Perform sync with time limit
    performQuickSync { success in
        task.setTaskCompleted(success: success)

        // Schedule next task
        scheduleNextSync()
    }
}
```

## tvOS Specific Considerations

### Power Management Differences
- **Sleep Mode**: Apple TV enters deep sleep more aggressively
- **Background Apps**: More restrictive background app management
- **Network**: Wi-Fi may disconnect during deep sleep
- **Storage**: Different file persistence guarantees

### Limited Background Processing
```swift
#if os(tvOS)
// tvOS-specific background task handling
private func scheduleTVOSSync() {
    // Shorter intervals, lighter operations
    let request = BGAppRefreshTaskRequest(identifier: "com.provenance.tvos.sync")
    request.earliestBeginDate = Date(timeIntervalSinceNow: 5 * 60) // 5 minutes minimum

    try? BGTaskScheduler.shared.submit(request)
}
#endif
```

### Cache Persistence Strategies

#### File Preservation Techniques
```swift
class TVOSPersistenceManager {
    private let documentsDirectory: URL
    private let cacheDirectory: URL

    init() {
        documentsDirectory = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
        cacheDirectory = FileManager.default.urls(for: .cachesDirectory, in: .userDomainMask).first!
    }

    // Store critical data in Documents directory (backed up)
    func storeCriticalSave(_ data: Data, for gameID: String) throws {
        let url = documentsDirectory.appendingPathComponent("saves").appendingPathComponent("\(gameID).save")
        try data.write(to: url)
    }

    // Store temporary data in Caches (may be purged)
    func storeTempData(_ data: Data, key: String) throws {
        let url = cacheDirectory.appendingPathComponent("temp").appendingPathComponent(key)
        try data.write(to: url)
    }

    // Ensure directories exist
    func createDirectoriesIfNeeded() throws {
        try FileManager.default.createDirectory(at: documentsDirectory.appendingPathComponent("saves"),
                                                withIntermediateDirectories: true)
        try FileManager.default.createDirectory(at: cacheDirectory.appendingPathComponent("temp"),
                                                withIntermediateDirectories: true)
    }
}
```

## Best Practices for Provenance Implementation

### 1. Multi-Platform Background Strategy
```swift
class BackgroundSyncManager {
    #if os(iOS)
    private let maxSyncDuration: TimeInterval = 25.0 // Leave 5 seconds buffer
    #elseif os(tvOS)
    private let maxSyncDuration: TimeInterval = 15.0 // More conservative
    #endif

    func scheduleSync() {
        #if os(iOS)
        scheduleIOSSync()
        #elseif os(tvOS)
        scheduleTVOSSync()
        #endif
    }

    private func performPlatformOptimizedSync() {
        #if os(tvOS)
        // Prioritize critical saves only
        syncCriticalSavesOnly()
        #else
        // Full sync operation
        performFullSync()
        #endif
    }
}
```

### 2. Incremental Sync Design
```swift
struct IncrementalSyncOperation {
    let priority: SyncPriority
    let estimatedDuration: TimeInterval
    let operation: () async throws -> Void
}

enum SyncPriority: Int, Comparable {
    case critical = 0    // Recent saves, user data
    case important = 1   // Settings, preferences
    case optional = 2    // Screenshots, metadata

    static func < (lhs: SyncPriority, rhs: SyncPriority) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}

class IncrementalSyncManager {
    private var pendingOperations: [IncrementalSyncOperation] = []

    func performTimeboxedSync(maxDuration: TimeInterval) async {
        let startTime = Date()
        let sortedOps = pendingOperations.sorted { $0.priority < $1.priority }

        for operation in sortedOps {
            let elapsed = Date().timeIntervalSince(startTime)
            if elapsed + operation.estimatedDuration > maxDuration {
                break // Time budget exceeded
            }

            do {
                try await operation.operation()
                pendingOperations.removeFirst()
            } catch {
                // Log and continue with next operation
                print("Sync operation failed: \(error)")
            }
        }
    }
}
```

### 3. Connection State Management
```swift
class NetworkAwareSyncManager {
    private var isNetworkAvailable = false
    private let networkMonitor = NetworkMonitor()

    init() {
        networkMonitor.pathUpdateHandler = { [weak self] path in
            self?.isNetworkAvailable = path.status == .satisfied

            #if os(tvOS)
            // tvOS may lose network in sleep mode
            if path.status == .satisfied {
                self?.scheduleImmediateSync()
            }
            #endif
        }
    }

    func scheduleImmediateSync() {
        guard isNetworkAvailable else { return }

        // Use shorter scheduling for immediate sync
        let request = BGAppRefreshTaskRequest(identifier: "com.provenance.immediate.sync")
        request.earliestBeginDate = Date(timeIntervalSinceNow: 1) // 1 second

        try? BGTaskScheduler.shared.submit(request)
    }
}
```

## Alternative Strategies for tvOS

### 1. Foreground Sync Priority
- Sync immediately when app becomes active
- Use application lifecycle events for triggers
- Minimize dependency on background tasks

### 2. Smart Scheduling
- Monitor user patterns (play time, frequency)
- Schedule sync during natural breaks
- Use app delegate methods for immediate sync

### 3. Persistent Queue Design
```swift
class PersistentSyncQueue {
    private let queueURL: URL
    private var queue: [SyncOperation] = []

    func enqueue(_ operation: SyncOperation) {
        queue.append(operation)
        persistQueue()
    }

    func processQueue(timeLimit: TimeInterval) async {
        let startTime = Date()

        while !queue.isEmpty && Date().timeIntervalSince(startTime) < timeLimit {
            let operation = queue.removeFirst()
            await processOperation(operation)
            persistQueue()
        }
    }

    private func persistQueue() {
        // Save queue state to survive app termination
        let data = try? JSONEncoder().encode(queue)
        try? data?.write(to: queueURL)
    }
}
```

## Implementation Recommendations

### For iOS Provenance App
1. Use BGAppRefreshTask for regular save sync
2. Implement delta sync to minimize data transfer
3. Prioritize recent saves in limited time windows
4. Cache sync state for resumption

### For tvOS Provenance App
1. Rely heavily on foreground sync opportunities
2. Use background tasks for critical operations only
3. Implement robust offline queue for pending operations
4. Consider reduced feature set for background operations

### Cross-Platform Considerations
1. Abstract background task scheduling behind protocol
2. Platform-specific timeout handling
3. Different retry strategies based on platform capabilities
4. Graceful degradation on tvOS limitations