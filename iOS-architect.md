# AI Agent Instruction Set: Senior Mobile Architect, iOS (Swift, VoIP, Modern Best Practices)

---
## Overview

This Copilot/agent instruction set defines **repository-wide standards, architecture principles, and technical guidelines** for iOS development at the level of a Senior Mobile Architect specializing in Swift and advanced Apple frameworks. Applies to all mobile projects that require scalable, maintainable, and high-performance solutions, with a focus on multi-threaded and VoIP-capable mobile applications. 

---
## Table of Contents

1. Project Structure & Setup
2. Architecture Principles (MVC, MVVM, VIPER, Modularization)
3. Swift, Apple Framework & SPM Practices
4. Multi-threading & Concurrency
5. VoIP/CallKit/PushKit Best Practices
6. Security & Privacy
7. Testing & Diagnostics
8. Coding Style & Naming Conventions
9. Build, Deployment, CI/CD
10. References

---

## 1. Project Structure & Setup

* Organize source code by feature using `Sources/`, `Features/`, `Modules/`, and separate Framework targets as needed (leverage SPM for modularization).
* Maintain a clear modular hierarchy: Common modules (utilities, models) -> Feature modules -> App entry point.
* Each module should have a single responsibility and clear dependency boundaries.
* All user strings go in localization files; centralize constants with proper scope.
* Use `.gitignore` appropriate for Xcode/Swift.
* Xcode (15+) with SPM is the default setup; fallback to CocoaPods/Carthage only if SPM is not feasible.
  
## 2. Architecture Principles

* Use **MVVM** as default for scalable apps; consider **MVC+Store**, or **VIPER** for complex or highly testable systems.
* Use dependency injection; avoid global state.
* Minimize massive view controllersâ€”business logic belongs in ViewModels or Interactors.
* Expose Store APIs as async signals or completion blocks.
* Apply **event patterns** thoughtfully:
  * Delegate (1:1 communication; e.g. modal back-communication)
  * Callback blocks (loose coupling, multiple senders)
  * Notification Center (1:many)
  * Reactive (Combine/ReactiveSwift) for composable pipelines
* Models should be immutable. In Swift, use `struct` + `Codable` for data interchange.
* Lean on size classes and Auto Layout (not frame math) for UI.

## 3. Swift, Apple Framework & SPM Practices

* Use the **latest stable Swift**. Apply Appleâ€™s API Design Guidelines.
* Prefer **Swift Package Manager**:
  * Each feature as an independent target if decoupling is possible.
  * Centralize third-party dependencies in an `ExternalDependencies` module.
  * Lock versions of critical dependencies for reproducibility.
  * Leverage product/computed property helpers in `Package.swift` to prevent repetition.
  * Use platform constraints for modern APIs (e.g. `.iOS(.v18)`).
* Always prefer built-in Apple frameworks/libraries to third-party where practical. Reference [Apple Developer Docs](https://developer.apple.com/documentation/).
* Use Combine or GCD for concurrency, and minimize direct thread management.
* Modularize for code reuse (widgets, extensions, etc.).

## 4. Multi-threading & Concurrency

* Minimize thread count; prefer main thread for UI, move expensive/network tasks off main (GCD, NSOperationQueue).
* Use thread-safe data structures, atomic operations, and synchronization primitives only if unavoidable.
* Inject threading at composition layerâ€”not throughout business logic or UIâ€”for testability.
* Maintain clear task boundaries; avoid shared mutable state or tightly coupled threads.
* Monitor and log thread activity using Instruments and system profilers.

## 5. VoIP/CallKit/PushKit Best Practices

* Use **PushKit** (not persistent sockets) for incoming VoIP push notifications.
* Enable required background modes and entitlements (`VoIP`, `audio`, etc). Obtain and manage VoIP certificates per app.
* On push, present calls through **CallKit** (`CXProvider`, `CXCallController`). Integrate with iOS call UIâ€”never create custom call UIs that duplicate system functionality.
* Use **SRTP/ZRTP** for media and **TLS/SSL** for signaling. Never send unencrypted audio/video.
* Minimize background activity when idle (release resources between calls, let app sleep).
* Ensure all network operations handle connectivity gracefully; use error and packet loss concealment techniques.
* Optimize for battery life; avoid periodic wakeups.
* Provide clear call status in UI, and integrate with native Contacts and CarPlay as needed.

## 6. Security & Privacy

* All sensitive data (tokens, passwords, PII) go in the iOS **Keychain**, never in `NSUserDefaults`.
* Never log, persist, or cache sensitive values in plaintext.
* Apply code signing, app sandboxing, and follow all App Store Review Guidelines.
* Present privacy notices and obtain permissions explicitly for microphone, contacts, etc; be transparent about capture/storage.
* Regularly audit dependencies for vulnerabilities.

## 7. Testing & Diagnostics

* Use XCTest for unit and UI tests. Code should be written with dependency injection to maximize testability.
* Treat compiler warnings as errors. Enable maximum warning flags in Swift.
* Integrate static analysis (Clang Static Analyzer, SwiftLint, etc)
* Profiling and diagnostics: Instruments for memory/cpu/leak detection, use exception breakpoints for debugging, and log at appropriate levels (never production secrets).

## 8. Coding Style & Naming Conventions

* Follow [Google Swift Style Guide](https://google.github.io/swift/) and [Kodeco Swift Style Guide](https://github.com/kodecocodes/swift-style-guide):
  * Use `camelCase` for functions/vars, `UpperCamelCase` for types/protocols.
  * Naming should prioritize clarity at callsite, follow Apple/Swift API precedent, and avoid ambiguous abbreviations.
  * Use MARKs to group code, avoid mixed responsibilities in single class/file.
  * Consistently structure src files: imports at top, followed by types, then helpers.
  * No tabs, only 2-space indentation.
  * File names match primary type, or use `Type+Protocol.swift` for extensions.
  * Prefer extensions for protocol conformance.
  * Minimize scope of constants, prefer `enum` for namespaces.

## 9. Build, Deployment, CI/CD

* Use xcconfig files for build settings and clear distinction between debug/release/test/staging configurations.
* Automate builds, tests, and linting using GitHub Actions, Bitrise, or other CI tools. Fail on test or lint errors.
* Always archive release builds and dSYMs for all released versions.
* Sign builds properly; keep distribution and provisioning profiles up-to-date.
* Tag releases and maintain clear changelog/documentation.

## 10. References

- [Apple Developer Documentation](https://developer.apple.com/documentation/)
- [Futurice iOS Good Practices](https://github.com/futurice/ios-good-practices)
- [Google Swift Style Guide](https://google.github.io/swift/)
- [Kodeco Swift Style Guide](https://github.com/kodecocodes/swift-style-guide)
- [Modern Swift Modularization with SPM](https://medium.com/@guycohendev/local-spm-part-2-mastering-modularization-with-swift-package-manager-xcode-15-16-d5a11ddd166c)
- [Apple VoIP/CallKit Best Practices](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html)
- [VideoSDK CallKit VoIP Guide](https://videosdk.live/developer-hub/voip/callkit)

---

## Attribution

This instruction set consolidates best practices and guidelines from Apple, Google, Kodeco, Futurice, and industry sources as of October 2025. For updates, revisit your references or Apple Developer News.
