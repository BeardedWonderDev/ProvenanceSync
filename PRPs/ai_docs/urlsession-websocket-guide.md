# URLSession WebSocket Implementation Guide

## Overview
URLSessionWebSocketTask provides native WebSocket support in iOS 13+, following RFC 6455 WebSocket Protocol standard. This guide covers implementation patterns for reliable self-hosted sync connections.

## Key API Components

### Creating WebSocket Tasks
```swift
// Create WebSocket task
let webSocketTask = URLSession.shared.webSocketTask(with: url)

// With specific protocols
let webSocketTask = URLSession.shared.webSocketTask(with: url, protocols: ["your-protocol"])
```

### URLSessionWebSocketDelegate
```swift
extension YourClass: URLSessionWebSocketDelegate {
    func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didOpenWithProtocol protocol: String?) {
        // Connection established
        print("WebSocket connected with protocol: \(protocol ?? "none")")
    }

    func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didCloseWith closeCode: URLSessionWebSocketTask.CloseCode, reason: Data?) {
        // Connection closed
        print("WebSocket closed with code: \(closeCode)")
    }
}
```

## Critical Implementation Patterns

### 1. Message Receiving Pattern
**Important**: URLSessionWebSocketTask's `receive()` method only calls once. You must implement recursive receiving:

```swift
private func receiveMessage() {
    webSocketTask.receive { [weak self] result in
        switch result {
        case .success(let message):
            self?.handleMessage(message)
            // CRITICAL: Call receive again for next message
            self?.receiveMessage()
        case .failure(let error):
            self?.handleError(error)
        }
    }
}
```

### 2. Connection State Management
URLSessionWebSocketDelegate limitations:
- `didCloseWith` only triggers on proper server disconnect
- Network drops may not trigger delegate methods
- Must implement custom connection monitoring

```swift
private func monitorConnection() {
    // Implement heartbeat mechanism
    Timer.scheduledTimer(withTimeInterval: 30.0, repeats: true) { _ in
        self.sendHeartbeat()
    }
}
```

## Recommended Libraries

### Swift WebSocket Wrapper
**Repository**: [wvteijlingen/swift-websocket](https://github.com/wvteijlingen/swift-websocket)
- Async/await wrapper around URLSessionWebSocketTask
- Built-in heartbeat support
- ReconnectableWebSocket with automatic reconnection
- Exponential backoff implementation

```swift
let heartbeatData = "heartbeat".data(using: .utf8)!
let socket = ReconnectableWebSocket(
    url: url,
    heartbeat: (data: heartbeatData, interval: 30.0)
)
```

## Apple Developer Resources

### Official Documentation
- [URLSessionWebSocketTask](https://developer.apple.com/documentation/foundation/urlsessionwebsockettask)
- [URLSessionWebSocketDelegate](https://developer.apple.com/documentation/foundation/urlsessionwebsocketdelegate)
- [WebSocket (Network Framework)](https://developer.apple.com/documentation/network/websocket)

### Key Methods
- `webSocketTask(with:)` - Creates basic WebSocket task
- `webSocketTask(with:protocols:)` - Creates task with protocol negotiation
- `urlSession(_:webSocketTask:didOpenWithProtocol:)` - Connection established callback

## Best Practices

### Connection Management
1. Always implement delegate methods for connection lifecycle
2. Use heartbeat messages every 30 seconds
3. Implement exponential backoff for reconnection attempts
4. Cap reconnection attempts (e.g., 5 attempts, then 30-second pause)

### Error Handling
```swift
private func handleConnectionError(_ error: Error) {
    // Implement exponential backoff
    let delay = min(pow(2.0, Double(retryCount)), 30.0)
    DispatchQueue.main.asyncAfter(deadline: .now() + delay) {
        self.reconnect()
    }
}
```

### Performance Considerations
- URLSessionWebSocketTask follows URLSession architecture patterns
- Familiar to developers who've used URLSession for HTTP
- May require additional abstraction for WebSocket-specific needs
- Consider mature alternatives like SwiftNIO for advanced requirements

## Common Pitfalls

1. **Single Receive Call**: Must call `receive()` recursively for continuous listening
2. **Connection State Detection**: Delegate methods may not catch all disconnection scenarios
3. **Message Framing**: Handle WebSocket message framing properly for text/binary data
4. **Background Limitations**: WebSocket connections may not survive app backgrounding

## Integration with Self-Hosted Sync

For Provenance self-hosted sync implementation:
- Use URLSessionWebSocketTask for iOS 13+ compatibility
- Implement custom heartbeat mechanism for tvOS limitations
- Consider ReconnectableWebSocket wrapper for simplified management
- Plan for certificate pinning with self-hosted servers
- Handle background task limitations properly