# Network Resilience Patterns for iOS Swift

## Overview
This guide covers implementing network resilience patterns including retry logic with exponential backoff, circuit breaker patterns, and request queuing for robust self-hosted sync implementations.

## Circuit Breaker Pattern

### Core Implementation
```swift
enum CircuitBreakerState {
    case closed    // Normal operation
    case open      // Blocking requests
    case halfOpen  // Testing if service recovered
}

class CircuitBreaker {
    private var state: CircuitBreakerState = .closed
    private var failureCount = 0
    private var lastFailureTime: Date?
    private let failureThreshold: Int
    private let recoveryTimeout: TimeInterval

    init(failureThreshold: Int = 5, recoveryTimeout: TimeInterval = 60) {
        self.failureThreshold = failureThreshold
        self.recoveryTimeout = recoveryTimeout
    }

    func call<T>(_ operation: () async throws -> T) async throws -> T {
        switch state {
        case .closed:
            return try await executeOperation(operation)
        case .open:
            if shouldAttemptRecovery() {
                state = .halfOpen
                return try await executeOperation(operation)
            } else {
                throw CircuitBreakerError.circuitOpen
            }
        case .halfOpen:
            return try await executeOperation(operation)
        }
    }

    private func executeOperation<T>(_ operation: () async throws -> T) async throws -> T {
        do {
            let result = try await operation()
            onSuccess()
            return result
        } catch {
            onFailure()
            throw error
        }
    }

    private func onSuccess() {
        failureCount = 0
        state = .closed
        lastFailureTime = nil
    }

    private func onFailure() {
        failureCount += 1
        lastFailureTime = Date()

        if failureCount >= failureThreshold {
            state = .open
        }
    }

    private func shouldAttemptRecovery() -> Bool {
        guard let lastFailure = lastFailureTime else { return false }
        return Date().timeIntervalSince(lastFailure) >= recoveryTimeout
    }
}

enum CircuitBreakerError: Error {
    case circuitOpen
}
```

## Exponential Backoff Implementation

### Basic Exponential Backoff
```swift
struct ExponentialBackoff {
    let baseDelay: TimeInterval
    let maxDelay: TimeInterval
    let maxRetries: Int
    let jitterRange: ClosedRange<Double>

    init(baseDelay: TimeInterval = 1.0,
         maxDelay: TimeInterval = 60.0,
         maxRetries: Int = 5,
         jitterRange: ClosedRange<Double> = 0.0...0.1) {
        self.baseDelay = baseDelay
        self.maxDelay = maxDelay
        self.maxRetries = maxRetries
        self.jitterRange = jitterRange
    }

    func delay(for attempt: Int) -> TimeInterval {
        let exponentialDelay = baseDelay * pow(2.0, Double(attempt))
        let cappedDelay = min(exponentialDelay, maxDelay)

        // Add jitter to prevent thundering herd
        let jitter = Double.random(in: jitterRange) * cappedDelay
        return cappedDelay + jitter
    }

    func execute<T>(_ operation: @escaping () async throws -> T) async throws -> T {
        var lastError: Error?

        for attempt in 0..<maxRetries {
            do {
                return try await operation()
            } catch {
                lastError = error

                // Don't delay on last attempt
                if attempt < maxRetries - 1 {
                    let delayTime = delay(for: attempt)
                    try await Task.sleep(nanoseconds: UInt64(delayTime * 1_000_000_000))
                }
            }
        }

        throw lastError ?? ExponentialBackoffError.maxRetriesExceeded
    }
}

enum ExponentialBackoffError: Error {
    case maxRetriesExceeded
}
```

### Advanced Retry with Condition Checking
```swift
class ConditionalRetryManager {
    struct RetryPolicy {
        let maxRetries: Int
        let baseDelay: TimeInterval
        let maxDelay: TimeInterval
        let retryableErrors: Set<URLError.Code>

        static let networkFailure = RetryPolicy(
            maxRetries: 5,
            baseDelay: 1.0,
            maxDelay: 30.0,
            retryableErrors: [.timedOut, .networkConnectionLost, .notConnectedToInternet]
        )

        static let serverError = RetryPolicy(
            maxRetries: 3,
            baseDelay: 2.0,
            maxDelay: 60.0,
            retryableErrors: [.badServerResponse]
        )
    }

    func executeWithRetry<T>(
        policy: RetryPolicy,
        operation: @escaping () async throws -> T
    ) async throws -> T {
        var lastError: Error?

        for attempt in 0..<policy.maxRetries {
            do {
                return try await operation()
            } catch let error as URLError {
                lastError = error

                // Check if error is retryable
                guard policy.retryableErrors.contains(error.code) else {
                    throw error // Don't retry non-retryable errors
                }

                // Don't delay on last attempt
                if attempt < policy.maxRetries - 1 {
                    let exponentialDelay = policy.baseDelay * pow(2.0, Double(attempt))
                    let delay = min(exponentialDelay, policy.maxDelay)

                    try await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                }
            } catch {
                throw error // Non-URLError, don't retry
            }
        }

        throw lastError ?? ConditionalRetryError.maxRetriesExceeded
    }
}

enum ConditionalRetryError: Error {
    case maxRetriesExceeded
}
```

## Alamofire Integration

### Built-in Retry Support (Alamofire 5+)
```swift
import Alamofire

class NetworkManager {
    private let session: Session

    init() {
        let interceptor = Interceptor(retrier: ExponentialBackoffRetrier())
        self.session = Session(interceptor: interceptor)
    }

    func request<T: Decodable>(_ endpoint: String, type: T.Type) async throws -> T {
        return try await session.request(endpoint)
            .validate()
            .serializingDecodable(T.self)
            .value
    }
}

struct ExponentialBackoffRetrier: RequestRetrier {
    private let maxRetries: Int = 3
    private let baseDelay: TimeInterval = 1.0

    func retry(_ request: Request, for session: Session, dueTo error: Error, completion: @escaping (RetryResult) -> Void) {

        guard request.retryCount < maxRetries else {
            completion(.doNotRetry)
            return
        }

        // Check if error is retryable
        if let urlError = error as? URLError {
            switch urlError.code {
            case .timedOut, .networkConnectionLost, .notConnectedToInternet:
                let delay = baseDelay * pow(2.0, Double(request.retryCount))
                completion(.retryWithDelay(delay))
            default:
                completion(.doNotRetry)
            }
        } else if let afError = error.asAFError {
            switch afError {
            case .responseValidationFailed:
                completion(.doNotRetry)
            default:
                let delay = baseDelay * pow(2.0, Double(request.retryCount))
                completion(.retryWithDelay(delay))
            }
        } else {
            completion(.doNotRetry)
        }
    }
}
```

### Custom Alamofire Retry Implementation
```swift
extension DataRequest {
    func retryWithExponentialBackoff(
        maxRetries: Int = 3,
        baseDelay: TimeInterval = 1.0,
        maxDelay: TimeInterval = 30.0
    ) -> DataRequest {

        return self.validate().response { response in
            guard let error = response.error,
                  response.response?.statusCode == 500,
                  self.retryCount < maxRetries else {
                return
            }

            let delay = min(baseDelay * pow(2.0, Double(self.retryCount)), maxDelay)

            DispatchQueue.global().asyncAfter(deadline: .now() + delay) {
                self.retry()
            }
        }
    }
}
```

## Request Queuing and Batching

### Priority Queue Implementation
```swift
enum RequestPriority: Int, Comparable {
    case low = 0
    case normal = 1
    case high = 2
    case critical = 3

    static func < (lhs: RequestPriority, rhs: RequestPriority) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}

struct QueuedRequest {
    let id: UUID
    let priority: RequestPriority
    let request: () async throws -> Void
    let retryPolicy: ConditionalRetryManager.RetryPolicy?
    let addedAt: Date

    init(priority: RequestPriority,
         retryPolicy: ConditionalRetryManager.RetryPolicy? = nil,
         request: @escaping () async throws -> Void) {
        self.id = UUID()
        self.priority = priority
        self.request = request
        self.retryPolicy = retryPolicy
        self.addedAt = Date()
    }
}

actor RequestQueue {
    private var queue: [QueuedRequest] = []
    private var isProcessing = false
    private let maxConcurrentRequests: Int
    private var activeRequests = 0

    init(maxConcurrentRequests: Int = 3) {
        self.maxConcurrentRequests = maxConcurrentRequests
    }

    func enqueue(_ request: QueuedRequest) {
        queue.append(request)
        queue.sort { $0.priority > $1.priority } // Highest priority first
        Task { await processQueue() }
    }

    private func processQueue() async {
        guard !isProcessing, activeRequests < maxConcurrentRequests, !queue.isEmpty else {
            return
        }

        isProcessing = true
        defer { isProcessing = false }

        while activeRequests < maxConcurrentRequests && !queue.isEmpty {
            let request = queue.removeFirst()
            activeRequests += 1

            Task {
                defer {
                    Task { await self.requestCompleted() }
                }

                do {
                    if let retryPolicy = request.retryPolicy {
                        let retryManager = ConditionalRetryManager()
                        try await retryManager.executeWithRetry(policy: retryPolicy) {
                            try await request.request()
                        }
                    } else {
                        try await request.request()
                    }
                } catch {
                    print("Request \(request.id) failed: \(error)")
                    // Could implement dead letter queue here
                }
            }
        }
    }

    private func requestCompleted() async {
        activeRequests -= 1
        await processQueue()
    }
}
```

### Batch Request Implementation
```swift
class BatchRequestManager {
    private let batchSize: Int
    private let batchTimeout: TimeInterval
    private var pendingRequests: [BatchableRequest] = []
    private var batchTimer: Timer?

    struct BatchableRequest {
        let id: UUID
        let data: Data
        let completion: (Result<Data, Error>) -> Void
    }

    init(batchSize: Int = 10, batchTimeout: TimeInterval = 5.0) {
        self.batchSize = batchSize
        self.batchTimeout = batchTimeout
    }

    func addRequest(_ data: Data) async throws -> Data {
        return try await withCheckedThrowingContinuation { continuation in
            let request = BatchableRequest(
                id: UUID(),
                data: data,
                completion: { result in
                    continuation.resume(with: result)
                }
            )

            pendingRequests.append(request)

            // Start timer if this is first request
            if pendingRequests.count == 1 {
                startBatchTimer()
            }

            // Process immediately if batch is full
            if pendingRequests.count >= batchSize {
                processBatch()
            }
        }
    }

    private func startBatchTimer() {
        batchTimer?.invalidate()
        batchTimer = Timer.scheduledTimer(withTimeInterval: batchTimeout, repeats: false) { _ in
            self.processBatch()
        }
    }

    private func processBatch() {
        batchTimer?.invalidate()
        batchTimer = nil

        guard !pendingRequests.isEmpty else { return }

        let requests = pendingRequests
        pendingRequests.removeAll()

        Task {
            await sendBatchRequest(requests)
        }
    }

    private func sendBatchRequest(_ requests: [BatchableRequest]) async {
        do {
            // Combine all request data
            let batchData = try JSONEncoder().encode(requests.map { $0.data })

            // Send batch request
            let response = try await sendNetworkRequest(batchData)

            // Parse batch response
            let responses = try JSONDecoder().decode([Data].self, from: response)

            // Distribute responses to individual completions
            for (request, responseData) in zip(requests, responses) {
                request.completion(.success(responseData))
            }

        } catch {
            // Fail all requests in batch
            for request in requests {
                request.completion(.failure(error))
            }
        }
    }

    private func sendNetworkRequest(_ data: Data) async throws -> Data {
        // Implement actual network request
        let url = URL(string: "https://your-server.com/batch")!
        let request = URLRequest(url: url)
        let (responseData, _) = try await URLSession.shared.data(for: request)
        return responseData
    }
}
```

## Offline-First Architecture

### Request Persistence
```swift
class OfflineRequestManager {
    private let persistenceURL: URL
    private let networkQueue: RequestQueue
    private var offlineRequests: [PersistedRequest] = []

    struct PersistedRequest: Codable {
        let id: UUID
        let url: String
        let method: String
        let body: Data?
        let headers: [String: String]
        let timestamp: Date
        let retryCount: Int
    }

    init() {
        let documentsPath = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first!
        persistenceURL = documentsPath.appendingPathComponent("offline_requests.json")
        networkQueue = RequestQueue()
        loadPersistedRequests()
    }

    func queueRequest(_ request: URLRequest) async {
        let persistedRequest = PersistedRequest(
            id: UUID(),
            url: request.url?.absoluteString ?? "",
            method: request.httpMethod ?? "GET",
            body: request.httpBody,
            headers: request.allHTTPHeaderFields ?? [:],
            timestamp: Date(),
            retryCount: 0
        )

        if NetworkMonitor.shared.isConnected {
            await executeRequest(persistedRequest)
        } else {
            offlineRequests.append(persistedRequest)
            savePersistedRequests()
        }
    }

    func processOfflineQueue() async {
        guard NetworkMonitor.shared.isConnected else { return }

        for request in offlineRequests {
            await executeRequest(request)
        }

        offlineRequests.removeAll()
        savePersistedRequests()
    }

    private func executeRequest(_ persistedRequest: PersistedRequest) async {
        guard let url = URL(string: persistedRequest.url) else { return }

        var request = URLRequest(url: url)
        request.httpMethod = persistedRequest.method
        request.httpBody = persistedRequest.body
        request.allHTTPHeaderFields = persistedRequest.headers

        let queuedRequest = QueuedRequest(
            priority: .normal,
            retryPolicy: .networkFailure
        ) {
            let (_, response) = try await URLSession.shared.data(for: request)
            if let httpResponse = response as? HTTPURLResponse,
               !(200...299).contains(httpResponse.statusCode) {
                throw URLError(.badServerResponse)
            }
        }

        await networkQueue.enqueue(queuedRequest)
    }

    private func loadPersistedRequests() {
        guard let data = try? Data(contentsOf: persistenceURL),
              let requests = try? JSONDecoder().decode([PersistedRequest].self, from: data) else {
            return
        }
        offlineRequests = requests
    }

    private func savePersistedRequests() {
        guard let data = try? JSONEncoder().encode(offlineRequests) else { return }
        try? data.write(to: persistenceURL)
    }
}
```

## Third-Party Libraries

### ExponentialBackOff CocoaPod
```ruby
# Podfile
pod 'ExponentialBackOff'
```

```swift
import ExponentialBackOff

let backOff = ExponentialBackOff(initialDelay: 1.0, maxDelay: 60.0)

backOff.execute { completion in
    // Your network operation
    performNetworkRequest { result in
        switch result {
        case .success:
            completion(.success)
        case .failure:
            completion(.failure)
        }
    }
} onSuccess: {
    print("Operation succeeded")
} onFailure: {
    print("Operation failed after all retries")
}
```

## Comprehensive Resilience Strategy

### Combined Pattern Implementation
```swift
class ResilientNetworkManager {
    private let circuitBreaker: CircuitBreaker
    private let requestQueue: RequestQueue
    private let batchManager: BatchRequestManager
    private let offlineManager: OfflineRequestManager

    init() {
        self.circuitBreaker = CircuitBreaker(failureThreshold: 5, recoveryTimeout: 60)
        self.requestQueue = RequestQueue(maxConcurrentRequests: 3)
        self.batchManager = BatchRequestManager(batchSize: 10, batchTimeout: 5.0)
        self.offlineManager = OfflineRequestManager()
    }

    func performRequest<T: Decodable>(_ request: URLRequest, type: T.Type) async throws -> T {
        // 1. Check circuit breaker
        return try await circuitBreaker.call {
            // 2. Queue request with retry policy
            return try await withCheckedThrowingContinuation { continuation in
                let queuedRequest = QueuedRequest(
                    priority: .normal,
                    retryPolicy: .networkFailure
                ) {
                    let (data, _) = try await URLSession.shared.data(for: request)
                    let result = try JSONDecoder().decode(T.self, from: data)
                    continuation.resume(returning: result)
                }

                Task {
                    await self.requestQueue.enqueue(queuedRequest)
                }
            }
        }
    }

    func performBatchRequest(_ data: Data) async throws -> Data {
        return try await batchManager.addRequest(data)
    }

    func handleNetworkStateChange(isConnected: Bool) async {
        if isConnected {
            await offlineManager.processOfflineQueue()
        }
    }
}
```

## Best Practices for Provenance Sync

1. **Combine Patterns**: Use circuit breaker + exponential backoff + request queuing
2. **Priority-Based Queuing**: Critical game saves get highest priority
3. **Batch Non-Critical Operations**: Settings, metadata, thumbnails
4. **Offline Queue Persistence**: Survive app termination
5. **Network State Monitoring**: React to connectivity changes
6. **Gradual Degradation**: Reduce sync frequency under poor conditions
7. **User Feedback**: Indicate sync status and retry attempts