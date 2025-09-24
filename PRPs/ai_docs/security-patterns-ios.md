# iOS Security Patterns for Self-Hosted Sync

## Overview
This guide covers secure credential storage, certificate pinning, and security best practices for self-hosted Swift/iOS applications, with specific focus on emulator sync implementations.

## Secure Credential Storage with iOS Keychain

### Keychain Fundamentals
The iOS Keychain provides hardware-backed secure storage using the Secure Enclave on supported devices. All sensitive data should be stored in Keychain rather than UserDefaults or file storage.

### Swift Keychain Helper Library
**Repository**: [evgenyneu/keychain-swift](https://github.com/evgenyneu/keychain-swift)
**Support**: iOS, macOS, tvOS, watchOS

```swift
import KeychainSwift

let keychain = KeychainSwift()

// Store sensitive data
keychain.set("user_token_value", forKey: "sync_auth_token")
keychain.set("server_password", forKey: "server_credentials")

// Retrieve sensitive data
if let token = keychain.get("sync_auth_token") {
    // Use token for authentication
}

// Configure access control
keychain.accessGroup = "group.com.yourapp.shared" // For app groups
keychain.synchronizable = false // Disable iCloud sync for sensitive data
```

### Custom Keychain Implementation
```swift
import Security

class SecureStorage {
    enum KeychainError: Error {
        case itemNotFound
        case duplicateItem
        case invalidData
        case unexpectedStatus(OSStatus)
    }

    static func store(data: Data, forKey key: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
        ]

        let status = SecItemAdd(query as CFDictionary, nil)

        if status == errSecDuplicateItem {
            // Update existing item
            let updateQuery: [String: Any] = [
                kSecClass as String: kSecClassGenericPassword,
                kSecAttrAccount as String: key
            ]

            let updateData: [String: Any] = [
                kSecValueData as String: data
            ]

            let updateStatus = SecItemUpdate(updateQuery as CFDictionary, updateData as CFDictionary)
            guard updateStatus == errSecSuccess else {
                throw KeychainError.unexpectedStatus(updateStatus)
            }
        } else if status != errSecSuccess {
            throw KeychainError.unexpectedStatus(status)
        }
    }

    static func retrieve(key: String) throws -> Data {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne
        ]

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        guard status == errSecSuccess else {
            if status == errSecItemNotFound {
                throw KeychainError.itemNotFound
            }
            throw KeychainError.unexpectedStatus(status)
        }

        guard let data = result as? Data else {
            throw KeychainError.invalidData
        }

        return data
    }

    static func delete(key: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key
        ]

        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError.unexpectedStatus(status)
        }
    }
}
```

## Certificate Pinning Implementation

### URLSession Certificate Pinning
```swift
class PinnedURLSessionDelegate: NSObject, URLSessionDelegate {
    private let pinnedCertificates: [SecCertificate]

    init(certificateNames: [String]) {
        self.pinnedCertificates = certificateNames.compactMap { name in
            guard let certificatePath = Bundle.main.path(forResource: name, ofType: "cer"),
                  let certificateData = NSData(contentsOfFile: certificatePath),
                  let certificate = SecCertificateCreateWithData(nil, certificateData) else {
                return nil
            }
            return certificate
        }
    }

    func urlSession(_ session: URLSession, didReceive challenge: URLAuthenticationChallenge, completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) {

        // Only handle server trust challenges
        guard challenge.protectionSpace.authenticationMethod == NSURLAuthenticationMethodServerTrust else {
            completionHandler(.performDefaultHandling, nil)
            return
        }

        guard let serverTrust = challenge.protectionSpace.serverTrust else {
            completionHandler(.cancelAuthenticationChallenge, nil)
            return
        }

        // Validate certificate chain
        if validateCertificateChain(serverTrust: serverTrust) {
            let credential = URLCredential(trust: serverTrust)
            completionHandler(.useCredential, credential)
        } else {
            completionHandler(.cancelAuthenticationChallenge, nil)
        }
    }

    private func validateCertificateChain(serverTrust: SecTrust) -> Bool {
        // Set anchor certificates
        let status = SecTrustSetAnchorCertificates(serverTrust, pinnedCertificates as CFArray)
        guard status == errSecSuccess else { return false }

        // Evaluate trust
        var result: SecTrustResultType = .invalid
        let evaluateStatus = SecTrustEvaluate(serverTrust, &result)

        return evaluateStatus == errSecSuccess &&
               (result == .unspecified || result == .proceed)
    }
}

// Usage
class SecureNetworkManager {
    private let session: URLSession

    init(pinnedCertificates: [String]) {
        let delegate = PinnedURLSessionDelegate(certificateNames: pinnedCertificates)
        self.session = URLSession(
            configuration: .default,
            delegate: delegate,
            delegateQueue: nil
        )
    }

    func secureRequest(url: URL) async throws -> Data {
        let (data, response) = try await session.data(from: url)

        guard let httpResponse = response as? HTTPURLResponse,
              (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.invalidResponse
        }

        return data
    }
}
```

### TrustKit Integration
**Repository**: iOS SSL pinning with TrustKit
**Advantages**: Simplified pinning, HPKP support, reporting capabilities

```swift
import TrustKit

class TrustKitManager {
    static let shared = TrustKitManager()

    private init() {
        let trustKitConfig = [
            kTSKSwizzleNetworkDelegates: false,
            kTSKPinnedDomains: [
                "your-server.com": [
                    kTSKPublicKeyHashes: [
                        "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=", // Your server's public key hash
                        "BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB="  // Backup key hash
                    ],
                    kTSKEnforcePinning: true,
                    kTSKReportUris: ["https://your-server.com/tsk-report"],
                    kTSKIncludeSubdomains: true
                ]
            ]
        ] as [String: Any]

        TrustKit.initSharedInstance(withConfiguration: trustKitConfig)
    }

    func createPinnedSession() -> URLSession {
        let delegate = TrustKitURLSessionDelegate()
        return URLSession(
            configuration: .default,
            delegate: delegate,
            delegateQueue: nil
        )
    }
}

class TrustKitURLSessionDelegate: NSObject, URLSessionDelegate {
    func urlSession(_ session: URLSession, didReceive challenge: URLAuthenticationChallenge, completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) {

        if TrustKit.sharedInstance().pinningValidator.handle(challenge, completionHandler: completionHandler) == false {
            // TrustKit didn't handle the challenge, use default handling
            completionHandler(.performDefaultHandling, nil)
        }
    }
}
```

### Self-Signed Certificate Support
```swift
class SelfSignedCertificateManager {
    private let allowedCertificateHashes: Set<String>

    init(allowedHashes: [String]) {
        self.allowedCertificateHashes = Set(allowedHashes)
    }

    func validateSelfSignedCertificate(challenge: URLAuthenticationChallenge) -> Bool {
        guard let serverTrust = challenge.protectionSpace.serverTrust,
              let certificate = SecTrustGetCertificateAtIndex(serverTrust, 0) else {
            return false
        }

        let certificateData = SecCertificateCopyData(certificate)
        let data = Data(CFDataGetBytePtr(certificateData), count: CFDataGetLength(certificateData))

        // Calculate SHA-256 hash
        let hash = data.sha256
        return allowedCertificateHashes.contains(hash)
    }
}

extension Data {
    var sha256: String {
        let digest = SHA256.hash(data: self)
        return digest.compactMap { String(format: "%02x", $0) }.joined()
    }
}
```

## Authentication Token Management

### Secure Token Storage and Refresh
```swift
class AuthenticationManager {
    private let keychain = KeychainSwift()
    private let tokenRefreshThreshold: TimeInterval = 300 // 5 minutes

    struct AuthToken: Codable {
        let accessToken: String
        let refreshToken: String
        let expiresAt: Date
        let tokenType: String

        var isExpired: Bool {
            Date() >= expiresAt
        }

        var needsRefresh: Bool {
            Date().addingTimeInterval(tokenRefreshThreshold) >= expiresAt
        }
    }

    func storeAuthToken(_ token: AuthToken) throws {
        let tokenData = try JSONEncoder().encode(token)
        keychain.set(tokenData, forKey: "auth_token")
    }

    func getValidToken() async throws -> String {
        guard let tokenData = keychain.getData("auth_token"),
              let token = try? JSONDecoder().decode(AuthToken.self, from: tokenData) else {
            throw AuthError.noTokenStored
        }

        if token.isExpired {
            let newToken = try await refreshToken(token.refreshToken)
            try storeAuthToken(newToken)
            return newToken.accessToken
        }

        if token.needsRefresh {
            Task {
                // Proactively refresh in background
                try? await refreshToken(token.refreshToken)
            }
        }

        return token.accessToken
    }

    private func refreshToken(_ refreshToken: String) async throws -> AuthToken {
        // Implement token refresh logic
        let refreshRequest = TokenRefreshRequest(refreshToken: refreshToken)
        let response = try await performTokenRefresh(refreshRequest)
        return response
    }

    func clearToken() {
        keychain.delete("auth_token")
    }
}

enum AuthError: Error {
    case noTokenStored
    case tokenRefreshFailed
    case invalidToken
}
```

### Biometric Authentication
```swift
import LocalAuthentication

class BiometricAuthManager {
    enum BiometricType {
        case none
        case touchID
        case faceID
    }

    func getBiometricType() -> BiometricType {
        let context = LAContext()
        var error: NSError?

        guard context.canEvaluatePolicy(.biometricAuthentication, error: &error) else {
            return .none
        }

        switch context.biometryType {
        case .none:
            return .none
        case .touchID:
            return .touchID
        case .faceID:
            return .faceID
        @unknown default:
            return .none
        }
    }

    func authenticateUser(reason: String) async throws -> Bool {
        let context = LAContext()
        context.localizedFallbackTitle = "Use Passcode"

        do {
            let success = try await context.evaluatePolicy(
                .biometricAuthentication,
                localizedReason: reason
            )
            return success
        } catch {
            throw BiometricError.authenticationFailed(error)
        }
    }

    func storeBiometricProtectedData(_ data: Data, forKey key: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: data,
            kSecAttrAccessControl as String: SecAccessControlCreateWithFlags(
                nil,
                kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
                .biometryAny,
                nil
            )!
        ]

        let status = SecItemAdd(query as CFDictionary, nil)
        guard status == errSecSuccess else {
            throw BiometricError.storageError(status)
        }
    }
}

enum BiometricError: Error {
    case authenticationFailed(Error)
    case storageError(OSStatus)
    case notAvailable
}
```

## Code Obfuscation and String Protection

### Swift String Obfuscation
```swift
class ObfuscatedStrings {
    // Use compile-time string obfuscation for sensitive constants
    private static let obfuscatedAPIKey = [UInt8]([
        0x41, 0x42, 0x43, 0x44, 0x45, 0x46, 0x47, 0x48
    ]).map { $0 ^ 0x42 } // XOR with key

    static var apiKey: String {
        let deobfuscated = obfuscatedAPIKey.map { $0 ^ 0x42 }
        return String(bytes: deobfuscated, encoding: .utf8) ?? ""
    }

    // Runtime string obfuscation
    static func deobfuscate(_ obfuscated: [UInt8], key: UInt8) -> String {
        let deobfuscated = obfuscated.map { $0 ^ key }
        return String(bytes: deobfuscated, encoding: .utf8) ?? ""
    }
}

// Usage
class SecureConfig {
    private static let serverURLBytes: [UInt8] = [
        // Obfuscated "https://sync.example.com"
        0x68, 0x74, 0x74, 0x70, 0x73, 0x3a, 0x2f, 0x2f,
        0x73, 0x79, 0x6e, 0x63, 0x2e, 0x65, 0x78, 0x61,
        0x6d, 0x70, 0x6c, 0x65, 0x2e, 0x63, 0x6f, 0x6d
    ]

    static var serverURL: String {
        return ObfuscatedStrings.deobfuscate(serverURLBytes, key: 0x00)
    }
}
```

### Swift Confidential Integration
For production apps, consider using Swift Confidential tool for advanced obfuscation:
- Composable obfuscation techniques
- SwiftPM build tool plugin integration
- Different algorithms per build environment
- Automatic obfuscation of string literals

## Common Security Pitfalls and Solutions

### 1. Certificate Expiration Management
```swift
class CertificateExpirationManager {
    private let notificationThreshold: TimeInterval = 30 * 24 * 60 * 60 // 30 days

    func checkCertificateExpiration(for domain: String) async throws {
        let url = URL(string: "https://\(domain)")!
        let (_, response) = try await URLSession.shared.data(from: url)

        guard let httpResponse = response as? HTTPURLResponse,
              let serverTrust = httpResponse.value(forHTTPHeaderField: "Server-Trust") else {
            return
        }

        // Check certificate validity period
        // Implementation would parse certificate and check expiration
        // Notify user if certificate expires soon
    }

    func scheduleExpirationCheck() {
        // Use BGTaskScheduler to periodically check certificate expiration
        // Implement user notification for upcoming expiration
    }
}
```

### 2. Preventing SSL Kill Switch Bypass
```swift
class AntiTamperingManager {
    static func detectSSLKillSwitch() -> Bool {
        // Check for common SSL Kill Switch methods
        let suspiciousFrameworks = [
            "SSLKillSwitch2",
            "SSLKillSwitch",
            "NoSSL"
        ]

        for framework in suspiciousFrameworks {
            if Bundle.main.path(forResource: framework, ofType: "dylib") != nil {
                return true
            }
        }

        return false
    }

    static func detectJailbreak() -> Bool {
        let jailbreakPaths = [
            "/Applications/Cydia.app",
            "/Library/MobileSubstrate/MobileSubstrate.dylib",
            "/bin/bash",
            "/usr/sbin/sshd",
            "/etc/apt"
        ]

        for path in jailbreakPaths {
            if FileManager.default.fileExists(atPath: path) {
                return true
            }
        }

        return false
    }
}
```

### 3. Secure Network Request Implementation
```swift
class SecureNetworkClient {
    private let session: URLSession
    private let authManager: AuthenticationManager
    private let certificateManager: SelfSignedCertificateManager?

    init(certificateHashes: [String]? = nil) {
        self.authManager = AuthenticationManager()

        if let hashes = certificateHashes {
            self.certificateManager = SelfSignedCertificateManager(allowedHashes: hashes)
        } else {
            self.certificateManager = nil
        }

        // Configure session with security headers
        let config = URLSessionConfiguration.default
        config.httpAdditionalHeaders = [
            "User-Agent": "Provenance-Sync/1.0",
            "Accept": "application/json",
            "Content-Type": "application/json"
        ]

        self.session = URLSession(
            configuration: config,
            delegate: self,
            delegateQueue: nil
        )
    }

    func performSecureRequest<T: Decodable>(
        _ request: URLRequest,
        responseType: T.Type
    ) async throws -> T {
        // Add authentication header
        var secureRequest = request
        let token = try await authManager.getValidToken()
        secureRequest.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")

        // Perform request with security validations
        let (data, response) = try await session.data(for: secureRequest)

        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkSecurityError.invalidResponse
        }

        // Validate response headers
        try validateSecurityHeaders(httpResponse)

        // Decode response
        return try JSONDecoder().decode(T.self, from: data)
    }

    private func validateSecurityHeaders(_ response: HTTPURLResponse) throws {
        // Check for required security headers
        let requiredHeaders = [
            "Content-Security-Policy",
            "X-Content-Type-Options",
            "X-Frame-Options"
        ]

        for header in requiredHeaders {
            guard response.value(forHTTPHeaderField: header) != nil else {
                print("Warning: Missing security header: \(header)")
                break // Don't fail request, but log warning
            }
        }
    }
}

extension SecureNetworkClient: URLSessionDelegate {
    func urlSession(_ session: URLSession, didReceive challenge: URLAuthenticationChallenge, completionHandler: @escaping (URLSession.AuthChallengeDisposition, URLCredential?) -> Void) {

        // Handle self-signed certificates if configured
        if let certificateManager = certificateManager,
           certificateManager.validateSelfSignedCertificate(challenge: challenge) {
            let credential = URLCredential(trust: challenge.protectionSpace.serverTrust!)
            completionHandler(.useCredential, credential)
            return
        }

        // Default handling for CA-signed certificates
        completionHandler(.performDefaultHandling, nil)
    }
}

enum NetworkSecurityError: Error {
    case invalidResponse
    case missingSecurityHeaders
    case certificateValidationFailed
}
```

## Best Practices Summary

### For Provenance Implementation:
1. **Store all credentials in Keychain** with appropriate access controls
2. **Implement certificate pinning** for self-hosted servers
3. **Use biometric authentication** for accessing sync settings
4. **Obfuscate sensitive strings** and configuration
5. **Validate security headers** in server responses
6. **Implement anti-tampering detection** for production builds
7. **Plan certificate rotation strategy** before expiration
8. **Test security measures** on both jailbroken and normal devices
9. **Use secure defaults** - fail closed on security validation errors
10. **Log security events** for monitoring and incident response