# iOS Development Instruction Set for GitHub Copilot

## Overview

This instruction set defines comprehensive standards, architecture principles, and technical guidelines for iOS development at the level of a Senior Mobile Architect specializing in Swift, SwiftUI, and modern Apple frameworks. These instructions apply to all iOS projects that require scalable, maintainable, and high-performance solutions.

## Authorization and Change Control

**CRITICAL: Non-Authorized Changes are PROHIBITED**

- **NEVER** make product changes, architectural decisions, or feature modifications without **EXPLICIT PERMISSION** from the user
- **NEVER** refactor existing code unless explicitly requested
- **NEVER** change APIs, public interfaces, or module boundaries without approval
- **NEVER** introduce new dependencies or frameworks without explicit authorization
- **NEVER** modify build configurations, schemes, or project structure without permission
- When suggesting changes, **ALWAYS** present options and wait for user confirmation before implementation
- If unclear about authorization, **ASK FIRST** before proceeding
- Limit changes to the **MINIMUM SCOPE** required to fulfill the explicit request
- Document all changes made and provide clear rationale when requested

**Authorized Actions Without Explicit Permission:**
- Fixing compiler errors and warnings
- Adding missing imports
- Correcting syntax errors
- Formatting code according to style guide
- Adding inline documentation
- Writing unit tests for new code
- Fixing obvious bugs that prevent compilation

## Table of Contents

1. Project Structure & Setup
2. Architecture Principles
3. Swift, SwiftUI & Apple Framework Practices
4. Swift Package Manager (SPM) & Modularization
5. Multi-threading & Concurrency
6. Security & Privacy
7. Testing & Diagnostics
8. Coding Style & Naming Conventions
9. Build, Deployment & CI/CD
10. VoIP/CallKit Best Practices (when applicable)

---

## 1. Project Structure & Setup

### Folder Organization

- Organize source code by feature using modular structure
- Use SPM for modularization with clear module hierarchy:
  ```
  ├─ Sources/
  │  ├─ App/
  │  ├─ Features/
  │  │  ├─ FeatureA/
  │  │  ├─ FeatureB/
  │  ├─ Core/
  │  │  ├─ Networking/
  │  │  ├─ Storage/
  │  │  ├─ Common/
  │  ├─ UI/
  │  │  ├─ Components/
  │  │  ├─ Styles/
  ├─ Tests/
  ├─ Resources/
  ```

### Project Configuration

- **Minimum iOS Version**: iOS 15+ (use latest stable when possible)
- **Xcode Version**: Xcode 15+ with latest Swift
- Use `.gitignore` appropriate for Xcode/Swift projects
- Maintain a clear modular hierarchy with single responsibility per module
- Each module should have clear dependency boundaries
- All user-facing strings go in localization files (`Localizable.strings`)
- Centralize constants with proper scope using enums

### Dependency Management

- **Primary**: Swift Package Manager (SPM)
- **Fallback**: CocoaPods only if SPM is not feasible
- **Avoid**: Carthage for new projects
- Lock dependency versions to ensure build reproducibility
- Document dependency rationale in package manifest

---

## 2. Architecture Principles

### Recommended Architectures

**Default: MVVM (Model-View-ViewModel)**
- Use MVVM as default for scalable SwiftUI and UIKit apps
- ViewModels handle business logic and state management
- Views remain as thin as possible

**Alternative: TCA (The Composable Architecture)**
- Consider TCA for complex state management needs
- Excellent for testing and modularity
- Steep learning curve but powerful for large applications

**Alternative: MVC+ (Model-View-Controller with Stores)**
- For simpler applications with minimal state
- Add Store layer for networking and caching

### Core Principles

- **Dependency Injection**: Always use DI, avoid global state
- **Minimize Massive View Controllers**: Business logic belongs in ViewModels or Interactors
- **Unidirectional Data Flow**: State flows down, events flow up
- **Protocol-Oriented Programming**: Prefer protocols over inheritance
- **Value Types First**: Use `struct` over `class` when possible

### Event Communication Patterns

Use appropriate patterns based on relationship:
- **Delegate** (1:1): Modal back-communication, tight coupling acceptable
- **Closure/Callbacks** (1:1): Async operations, network requests
- **Combine Publishers** (1:many): Reactive data streams, state observation
- **NotificationCenter** (1:many): Loose coupling, system-wide events
- **@Published** (SwiftUI): Property observation, automatic view updates

### Model Design

- Models should be **immutable** (`let` properties)
- Use `struct` + `Codable` for data interchange
- Separate domain models from API response models
- Use value types to prevent reference cycles

---

## 3. Swift, SwiftUI & Apple Framework Practices

### Swift Language Guidelines

- Use **latest stable Swift** version
- Follow [Apple's API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- Follow [Google Swift Style Guide](https://google.github.io/swift/)
- Follow [Kodeco Swift Style Guide](https://github.com/kodecocodes/swift-style-guide)

### SwiftUI Best Practices

- **View Composition**: Break down complex views into smaller, reusable components
- **State Management**:
  - Use `@State` for local view state
  - Use `@StateObject` for view-owned ObservableObject
  - Use `@ObservedObject` for injected dependencies
  - Use `@EnvironmentObject` for app-wide shared state
  - Use `@Binding` for two-way data flow
- **View Modifiers**: Create custom view modifiers for reusable styling
- **PreferenceKeys**: Use for reverse data flow when needed
- **Avoid**: Force unwrapping in view code

### UIKit Integration

- Use `UIViewRepresentable` and `UIViewControllerRepresentable` for UIKit bridging
- Prefer SwiftUI views over UIKit when possible
- Document UIKit bridge components clearly

### Apple Framework Preferences

- **Always prefer built-in Apple frameworks** over third-party alternatives
- Reference [Apple Developer Documentation](https://developer.apple.com/documentation/)
- Use **Combine** for reactive programming (prefer over RxSwift)
- Use **Swift Concurrency** (async/await) over GCD when possible
- Prefer **SwiftUI** for new UI development (iOS 15+)

### API Design

- Use clear, self-documenting names
- Follow Swift naming conventions (lowerCamelCase for methods/properties)
- Make APIs as simple as possible but no simpler
- Default to internal access, expose public only when necessary

---

## 4. Swift Package Manager (SPM) & Modularization

### SPM as Primary Dependency Manager

- Use SPM for **all new dependencies** when possible
- Benefits: Native Xcode integration, no external tools, faster builds
- Create modular packages for better separation of concerns

### Creating Local Packages

**File Structure:**
```
MyPackage/
├─ Package.swift
├─ Sources/
│  ├─ AppFeature/
│  ├─ Core/
│  ├─ ExternalDependencies/
├─ Tests/
```

**Package.swift Example:**
```swift
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "MyPackage",
    platforms: [.iOS(.v15)],
    products: [
        .library(name: "AppFeature", targets: ["AppFeature"]),
        .library(name: "Core", targets: ["Core"]),
    ],
    dependencies: [
        .package(url: "https://github.com/apple/swift-composable-architecture", 
                 exact: "1.17.0")
    ],
    targets: [
        .target(
            name: "AppFeature",
            dependencies: ["Core", "ExternalDependencies"]
        ),
        .target(
            name: "Core",
            dependencies: []
        ),
        .target(
            name: "ExternalDependencies",
            dependencies: [
                .product(name: "ComposableArchitecture", 
                        package: "swift-composable-architecture")
            ]
        ),
        .testTarget(
            name: "AppFeatureTests",
            dependencies: ["AppFeature"]
        ),
    ]
)
```

### Modularization Strategy

- **Feature Modules**: Self-contained features with minimal dependencies
- **Core Modules**: Shared utilities, networking, storage
- **UI Modules**: Reusable components, styles, design system
- **External Dependencies Module**: Centralize all third-party dependencies

### Benefits of Modularization

- **Improved Build Times**: Only changed modules recompile
- **Better Testing**: Test modules in isolation
- **Code Reusability**: Share modules across targets (app, widgets, extensions)
- **Clear Boundaries**: Enforce architectural boundaries at compile time
- **Team Scalability**: Multiple teams can work on separate modules

### Access Control in Modules

- Use `public` for APIs exposed to other modules
- Use `internal` (default) for module-internal implementation
- Use `private`/`fileprivate` for implementation details
- Document public APIs thoroughly

---

## 5. Multi-threading & Concurrency

### Modern Swift Concurrency (Preferred)

- **Use async/await** for asynchronous operations
- **Use actors** for thread-safe state management
- **Use Task** for structured concurrency
- **Use TaskGroup** for parallel operations

```swift
// Example: Modern Swift Concurrency
actor DataCache {
    private var cache: [String: Data] = [:]
    
    func getData(for key: String) async -> Data? {
        cache[key]
    }
    
    func setData(_ data: Data, for key: String) async {
        cache[key] = data
    }
}

// Usage
Task {
    let data = await dataCache.getData(for: "key")
    // process data on main actor for UI updates
    await MainActor.run {
        self.updateUI(with: data)
    }
}
```

### Legacy GCD (When Necessary)

- Minimize direct thread management
- Use `DispatchQueue.main` for UI updates
- Use background queues for heavy operations
- Prefer `async/await` over GCD for new code

### Concurrency Best Practices

- **Main Thread**: All UI operations MUST run on main thread
- **Background Processing**: Move expensive operations off main thread
- **Thread Safety**: Use actors or synchronization primitives
- **Avoid Shared Mutable State**: Prefer immutable data structures
- **Monitor Performance**: Use Instruments to track thread activity
- **Error Handling**: Propagate errors properly in async contexts

---

## 6. Security & Privacy

### Data Protection

- **Keychain**: Store ALL sensitive data (tokens, passwords, credentials)
- **NEVER**: Store sensitive data in UserDefaults, plists, or unencrypted storage
- **NEVER**: Log sensitive information in production builds
- Use iOS Data Protection APIs for file encryption

### Code Security

- Enable **App Sandbox**
- Apply **code signing** to all targets
- Use **certificate pinning** for critical network requests
- Implement **jailbreak detection** for sensitive apps (if required)

### Privacy

- Request permissions explicitly with clear purpose strings
- Present privacy notices before collecting data
- Follow App Store Review Guidelines strictly
- Implement **Privacy Manifests** for iOS 17+
- Document data collection in Privacy Policy

### Network Security

- Use **HTTPS/TLS** for all network communication
- Use **Certificate Pinning** for sensitive endpoints
- Implement **SRTP/ZRTP** for VoIP media encryption (when applicable)
- Handle connectivity issues gracefully

### Dependency Security

- Regularly audit dependencies for vulnerabilities
- Use exact version pinning for critical dependencies
- Review dependency licenses for compliance
- Use trusted sources (official repos, verified publishers)

---

## 7. Testing & Diagnostics

### Testing Strategy

**Unit Tests (XCTest)**
- Test business logic in isolation
- Use dependency injection for testability
- Aim for >80% code coverage on critical paths
- Mock external dependencies

**UI Tests**
- Test critical user flows
- Keep UI tests fast and reliable
- Use accessibility identifiers for element selection

**Integration Tests**
- Test module interactions
- Test API integrations with mock servers

### Test Best Practices

```swift
// Example: Testable Architecture
protocol NetworkService {
    func fetchData() async throws -> Data
}

class ViewModel {
    private let networkService: NetworkService
    
    init(networkService: NetworkService) {
        self.networkService = networkService
    }
    
    func loadData() async {
        // testable business logic
    }
}

// In Tests
class MockNetworkService: NetworkService {
    var mockData: Data?
    
    func fetchData() async throws -> Data {
        guard let data = mockData else {
            throw NetworkError.noData
        }
        return data
    }
}
```

### Code Quality

- **Compiler Warnings**: Treat warnings as errors
- **SwiftLint**: Use for consistent code style
- **Static Analysis**: Enable Clang Static Analyzer
- **Code Reviews**: Require reviews for all changes

### Diagnostics Tools

- **Instruments**: Profile memory, CPU, leaks, allocations
- **Debug Breakpoints**: Set exception breakpoints
- **Console Logging**: Use `os_log` for structured logging
- **Debug Menu**: Build in-app debug tools for QA

### Debugging Techniques

- Use `print()` sparingly, prefer `os_log`
- Set breakpoints instead of littering code with print statements
- Use LLDB commands for advanced debugging
- Profile before optimizing

---

## 8. Coding Style & Naming Conventions

### General Guidelines

- **Column Limit**: 100 characters (soft limit)
- **Indentation**: 2 spaces (configure Xcode accordingly)
- **Braces**: Opening brace on same line, closing on new line
- **Line Breaks**: One statement per line

### Naming

- **Types & Protocols**: `UpperCamelCase` (e.g., `UserProfile`, `Codable`)
- **Functions, Variables, Properties**: `lowerCamelCase` (e.g., `fetchUser`, `userName`)
- **Constants**: Use `static let` in enum or struct
- **Acronyms**: Treat as words (e.g., `urlSession`, not `URLSession` in variable names)

### Code Organization

```swift
// MARK: - Protocol Conformance
extension MyViewController: UITableViewDataSource {
    // implementation
}

// MARK: - Private Helpers
private extension MyViewController {
    func setupUI() {
        // implementation
    }
}
```

### Documentation

- Use `///` for public APIs
- Include parameter descriptions and return values
- Use `// MARK:` to organize code sections
- Document non-obvious logic with inline comments

### Access Control

- Default to `internal`, explicitly mark `public` or `private`
- Use `private` for implementation details
- Use `fileprivate` sparingly, prefer `private`

### Style Example

```swift
import SwiftUI

// MARK: - Models

struct User: Identifiable, Codable {
    let id: UUID
    let name: String
    let email: String
}

// MARK: - ViewModel

@MainActor
final class UserListViewModel: ObservableObject {
    @Published private(set) var users: [User] = []
    @Published private(set) var isLoading = false
    
    private let userService: UserServiceProtocol
    
    init(userService: UserServiceProtocol) {
        self.userService = userService
    }
    
    func loadUsers() async {
        isLoading = true
        defer { isLoading = false }
        
        do {
            users = try await userService.fetchUsers()
        } catch {
            // Handle error
            print("Error loading users: \(error)")
        }
    }
}

// MARK: - View

struct UserListView: View {
    @StateObject private var viewModel: UserListViewModel
    
    var body: some View {
        List(viewModel.users) { user in
            UserRow(user: user)
        }
        .task {
            await viewModel.loadUsers()
        }
    }
}
```

---

## 9. Build, Deployment & CI/CD

### Build Configurations

- Use multiple build configurations: Debug, Staging, Release
- Use `.xcconfig` files for build settings
- Document configuration differences

### Schemes

- Create schemes for each environment
- Naming: `AppName (Environment)` (e.g., "MyApp (Staging)")
- Configure launch arguments for testing

### Version Control

- Use **semantic versioning** (MAJOR.MINOR.PATCH)
- Tag releases with version numbers
- Use git-flow or trunk-based development
- Never commit secrets or API keys

### CI/CD Pipeline

- Automate builds on pull requests
- Run tests on every commit
- Use Fastlane for deployment automation
- Implement code signing automation

### Release Process

- Test on real devices before release
- Use TestFlight for beta distribution
- Maintain release notes
- Monitor crash reports and analytics

---

## 10. VoIP/CallKit Best Practices (When Applicable)

### VoIP Implementation

- Use **PushKit** for incoming VoIP push notifications
- Enable required background modes (`voip`, `audio`)
- Obtain VoIP certificates per app
- Use **CallKit** for native call UI integration

### CallKit Integration

```swift
// Example: CallKit Setup
import CallKit

class CallManager: NSObject {
    private let provider: CXProvider
    private let callController = CXCallController()
    
    override init() {
        let configuration = CXProviderConfiguration()
        configuration.supportsVideo = false
        configuration.maximumCallGroups = 1
        configuration.supportedHandleTypes = [.phoneNumber]
        
        provider = CXProvider(configuration: configuration)
        super.init()
        provider.setDelegate(self, queue: nil)
    }
}
```

### Media Security

- Use **SRTP/ZRTP** for media encryption
- Use **TLS/SSL** for signaling
- NEVER send unencrypted audio/video

### Performance

- Optimize for battery life
- Release resources between calls
- Handle network connectivity gracefully
- Implement error and packet loss concealment

---

## Repository-Specific Guidelines

### .github/copilot-instructions.md

When working in a repository, check for `.github/copilot-instructions.md` for project-specific guidelines that take precedence over these general instructions.

### Custom Instructions Format

If creating repository instructions:
1. Project overview and purpose
2. Folder structure specifics
3. Build and run instructions
4. Testing procedures
5. API endpoints and integration details
6. Team conventions and practices

---

## Prohibited Practices

❌ **NEVER** do the following without explicit permission:
- Introduce breaking changes to public APIs
- Change module boundaries or architecture
- Add new third-party dependencies
- Modify build settings or schemes
- Refactor working code "just because"
- Change naming conventions mid-project
- Alter authentication/security implementations
- Modify CI/CD configurations

---

## Key Principles Summary

1. **Authorization First**: Always confirm before making product changes
2. **Apple Frameworks First**: Prefer native solutions over third-party
3. **Swift Concurrency**: Use async/await over GCD when possible
4. **Value Types**: Prefer structs over classes
5. **Protocol-Oriented**: Design with protocols for flexibility
6. **SPM Modularization**: Organize code into clear modules
7. **Security by Default**: Never compromise on security practices
8. **Test-Driven**: Write tests for all business logic
9. **SwiftUI Forward**: Use SwiftUI for new UI development
10. **Documentation**: Document public APIs and non-obvious logic

---

## Additional Resources

- [Apple Developer Documentation](https://developer.apple.com/documentation/)
- [Swift.org API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- [Google Swift Style Guide](https://google.github.io/swift/)
- [Kodeco Swift Style Guide](https://github.com/kodecocodes/swift-style-guide)
- [iOS Good Practices](https://github.com/futurice/ios-good-practices)
- [Swift Package Manager Documentation](https://swift.org/package-manager/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

---

## Change Log

- Initial version: Comprehensive iOS development guidelines
- Focus: Swift, SwiftUI, SPM modularization, authorization controls
- Target Audience: GitHub Copilot CLI users in iOS repositories

---

*This instruction set is designed to guide automated coding assistants while maintaining strict control over unauthorized changes. Always prioritize explicit user authorization before implementing product changes.*
