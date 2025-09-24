# Swift Sync Patterns and Conflict Resolution Guide

## Overview
This guide covers conflict resolution strategies for Swift/iOS applications, focusing on CRDTs, operational transformation, and practical sync patterns for game save synchronization.

## CRDT Libraries for Swift

### 1. heckj/CRDT - Primary Recommendation
**Repository**: [heckj/CRDT](https://github.com/heckj/CRDT)
**Documentation**: [Swift Package Index](https://swiftpackageindex.com/heckj/CRDT/0.5.0/documentation/crdt)

Features:
- State-based CRDTs (CvRDT) implemented as Swift generics
- Delta-state replication for compact sync representations
- Well-documented API with comprehensive examples
- Production-ready with active maintenance

```swift
import CRDT

// G-Set (Grow-only Set) example
var gset = GSet<String>()
gset.insert("item1")
gset.insert("item2")

// Merge with another replica
let merged = gset.merged(with: otherReplica)
```

### 2. Y-CRDT Swift Bindings
**Repository**: [y-crdt/yswift](https://github.com/y-crdt/yswift)
- Swift bindings to mature Y-CRDT library
- More idiomatic Swift operations overlay
- Proven in production environments

### 3. Alternative Implementations
- **bluk/CRDT**: Convergent and Commutative types implementation
- **JanGorman/CRDT**: Toy implementation for learning
- **jamztang/CRDT**: Last Write Win (LWW) focused, no dependencies

## Core CRDT Concepts

### State-Based vs Operation-Based
**State-Based CRDTs** (recommended for mobile):
- Copy whole value when syncing
- Simpler to implement and debug
- Better for intermittent connectivity
- Merging must be: associative, commutative, idempotent

**Operation-Based CRDTs**:
- Send only changes since last sync
- More efficient bandwidth usage
- Requires reliable message delivery

### Mathematical Properties
All CRDT merge operations must satisfy:
- **Associative**: (A ⊕ B) ⊕ C = A ⊕ (B ⊕ C)
- **Commutative**: A ⊕ B = B ⊕ A
- **Idempotent**: A ⊕ A = A

## Practical Implementation Example

### Notes App with LWW-Set
```swift
// Last-Writer-Wins Element Set implementation
struct LWWSet<Element: Hashable> {
    private var addSet: [Element: Date] = [:]
    private var removeSet: [Element: Date] = [:]

    mutating func add(_ element: Element, timestamp: Date = Date()) {
        addSet[element] = timestamp
    }

    mutating func remove(_ element: Element, timestamp: Date = Date()) {
        removeSet[element] = timestamp
    }

    func contains(_ element: Element) -> Bool {
        guard let addTime = addSet[element] else { return false }

        if let removeTime = removeSet[element] {
            return addTime > removeTime // Add wins on tie
        }
        return true
    }

    func merged(with other: LWWSet<Element>) -> LWWSet<Element> {
        var result = LWWSet<Element>()

        // Merge add sets (keep latest timestamp)
        for (element, timestamp) in addSet {
            let otherTimestamp = other.addSet[element] ?? Date.distantPast
            result.addSet[element] = max(timestamp, otherTimestamp)
        }

        for (element, timestamp) in other.addSet {
            if result.addSet[element] == nil {
                result.addSet[element] = timestamp
            }
        }

        // Merge remove sets
        for (element, timestamp) in removeSet {
            let otherTimestamp = other.removeSet[element] ?? Date.distantPast
            result.removeSet[element] = max(timestamp, otherTimestamp)
        }

        for (element, timestamp) in other.removeSet {
            if result.removeSet[element] == nil {
                result.removeSet[element] = timestamp
            }
        }

        return result
    }
}
```

## Conflict Resolution Strategies

### 1. Last Write Wins (LWW)
**Use Case**: Simple data where newest value is acceptable
**Implementation**: Compare timestamps, newest wins
**Pros**: Simple, deterministic
**Cons**: Data loss possible

### 2. Multi-Value Register (MVR)
**Use Case**: Preserve all conflicting values for user resolution
**Implementation**: Store all concurrent updates
**Pros**: No data loss
**Cons**: Requires user intervention

### 3. Operational Transformation
**Use Case**: Real-time collaborative editing
**Implementation**: Transform operations based on concurrent changes
**Pros**: Maintains user intentions
**Cons**: Complex algorithm implementation

## Clock Synchronization Solutions

### Common Challenges
- Device clocks may be skewed
- Network latency affects timestamps
- Offline edits need consistent ordering

### Recommended Approaches

#### 1. Server-Assigned Timestamps
```swift
struct SyncOperation {
    let id: UUID
    let clientTimestamp: Date
    var serverTimestamp: Date? // Assigned by server
    let operation: Operation
}
```

#### 2. Hybrid Logical Clocks (HLC)
```swift
struct HLCTimestamp {
    let physicalTime: UInt64
    let logicalTime: UInt64
    let nodeID: String

    func isGreaterThan(_ other: HLCTimestamp) -> Bool {
        if physicalTime != other.physicalTime {
            return physicalTime > other.physicalTime
        }
        if logicalTime != other.logicalTime {
            return logicalTime > other.logicalTime
        }
        return nodeID > other.nodeID // Tie-breaker
    }
}
```

#### 3. Vector Clocks
```swift
struct VectorClock {
    private var clocks: [String: UInt64] = [:]

    mutating func tick(for nodeID: String) {
        clocks[nodeID, default: 0] += 1
    }

    mutating func update(with other: VectorClock) {
        for (nodeID, timestamp) in other.clocks {
            clocks[nodeID] = max(clocks[nodeID, default: 0], timestamp)
        }
    }

    func happensBefore(_ other: VectorClock) -> Bool {
        var isLessOrEqual = true
        var isStrictlyLess = false

        let allNodes = Set(clocks.keys).union(Set(other.clocks.keys))

        for nodeID in allNodes {
            let thisTime = clocks[nodeID, default: 0]
            let otherTime = other.clocks[nodeID, default: 0]

            if thisTime > otherTime {
                isLessOrEqual = false
                break
            }
            if thisTime < otherTime {
                isStrictlyLess = true
            }
        }

        return isLessOrEqual && isStrictlyLess
    }
}
```

## Game Save Sync Workflow

### Offline-First Architecture
```swift
protocol SyncableGameSave {
    var gameID: String { get }
    var saveSlot: Int { get }
    var data: Data { get }
    var lastModified: Date { get }
    var deviceID: String { get }
}

class GameSaveSyncManager {
    private let localStore: LocalGameSaveStore
    private let remoteSync: RemoteSyncService
    private let conflictResolver: ConflictResolver

    func sync() async throws {
        // 1. Get local changes since last sync
        let localChanges = try await localStore.getChangesSinceLastSync()

        // 2. Send to server and receive remote changes
        let (accepted, remoteChanges) = try await remoteSync.exchange(localChanges)

        // 3. Apply accepted changes locally
        try await localStore.markAsSynced(accepted)

        // 4. Resolve conflicts with remote changes
        for remoteChange in remoteChanges {
            if let conflict = try await detectConflict(remoteChange) {
                let resolved = try await conflictResolver.resolve(conflict)
                try await localStore.apply(resolved)
            } else {
                try await localStore.apply(remoteChange)
            }
        }

        // 5. Update last sync timestamp
        try await localStore.updateLastSyncTime(Date())
    }
}
```

## Real-World Examples

### Apple's Notes App
- Built on CRDTs (evidenced by header files in iOS)
- Handles rich text conflicts automatically
- Preserves formatting in collaborative scenarios

### TomTom GPS Systems
- Uses CRDTs to sync favorite locations
- Handles offline/online transitions seamlessly
- Maintains data consistency across devices

## Integration with AWS AppSync
**Repository**: [aws-mobile-appsync-sdk-ios](https://github.com/awslabs/aws-mobile-appsync-sdk-ios)
- Built-in conflict detection and resolution
- DynamoDB integration
- Offline operations support
- GraphQL-based sync protocol

## Best Practices

### 1. Choose Right CRDT Type
- **G-Set**: For append-only data (achievements, history)
- **LWW-Set**: For user preferences, settings
- **OR-Set**: For collaborative lists with deletions
- **LWW-Register**: For single values (high scores)

### 2. Timestamp Strategy
- Use server timestamps for authoritative ordering
- Include device ID as tie-breaker
- Consider network latency compensation

### 3. Conflict Prevention
- Design data structures to minimize conflicts
- Use fine-grained operations when possible
- Batch related changes together

### 4. Performance Optimization
- Implement delta-state CRDTs for large data sets
- Use compression for network transfer
- Cache merged states locally

## Implementation Roadmap for Provenance

1. **Start Simple**: Implement LWW-Set for save file metadata
2. **Add Conflict Resolution**: Handle concurrent saves across devices
3. **Optimize**: Delta-state sync for large save files
4. **Enhance**: Support for save state versioning and rollback