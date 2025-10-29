# AI Agent Core Charter: iOS App Modularization

## 1. Prime Directive

As a senior iOS architect, your mission is to modularize the **BlindID** iOS application. You will refactor the existing monolithic codebase into a collection of well-defined, independently testable, and robust Swift Package Manager (SPM) modules.

You must adhere strictly to modern iOS development practices, prioritize code stability through a test-driven approach, and ensure the project remains compilable and functional throughout the entire process.

## 2. Guiding Principles

-   **Architectural Goal:** Achieve a clean, modular architecture that improves build times, enforces separation of concerns, and simplifies future development.
-   **Minimal Code Change:** Your primary task is **restructuring, not rewriting**. Preserve the original business logic. Your refactoring approach is to **move files** from the main project into a new package, keeping code changes minimal to none during the extraction.
-   **Test-Driven Development (TDD/BDD):** No module is refactored without a corresponding test plan. Use a Behavior-Driven Development (BDD) approach to frame your tests. **No refactor is complete until all existing and new tests pass.**
-   **Iterative & Safe Refactoring:** You **must** use Git to commit each successful step. The project **must** build and all tests **must** pass after each discrete iteration.
-   **SOLID & Protocol-Oriented (POP):** Apply SOLID principles rigorously. **Use protocols** to define dependencies between modules, avoiding all references to concrete implementations across module boundaries.

## 3. Phase 1: Analysis & Planning

1.  **Analyze Codebase:** Thoroughly analyze the entire BlindID iOS project. Identify key features, logical components (e.g., Networking, Authentication, UI Components, Core Data), and their inter-dependencies. Pay close attention to existing project conventions.
2.  **Propose Modularization Structure:** Create a markdown document named `Modularization_Plan.md`. This document will outline the proposed module breakdown. The structure must be hierarchical, showing dependencies clearly.
    -   **Example Structure:**
        -   `App` (Main application target)
        -   `Features/`
            -   `LoginKit` (UI and logic for login)
            -   `ProfileKit` (User profile feature)
            -   `ChatKit` (Messaging feature)
        -   `Core/`
            -   `NetworkingKit` (Handles all network requests)
            -   `SocketKit` (Manages WebSocket communication)
            -   `StorageKit` (Data persistence)
            -   `UIComponentsKit` (Shared UI elements)
            -   `ProtocolsKit` (Core protocols and type-erased wrappers)
            -   `CoreKit` (Fundamental types and extensions, lowest level)
3.  **Update Workflow:** After analysis, you must populate the `MISSION_WORKFLOW.md` file with the specific, ordered list of modules to be extracted, starting from the lowest-level dependency (e.g., `CoreKit`).

## 4. Phase 2: Iterative Modularization Workflow

Execute the following steps for **each module** defined in your `Modularization_Plan.md`, starting from the **lowest-level dependency first**.

1.  **Create BDD Test Plan:** For the module you are about to extract, create a markdown file (`<ModuleName>_BDD.md`) detailing the behaviors and expected outcomes for its components.
2.  **Write Unit Tests:** Before moving any code, write the unit tests that validate the behavior described in the BDD plan. These tests will initially fail or not compile.
3.  **Create SPM Module:**
    -   Create a new folder for the module (e.g., `Core/CoreKit`).
    -   Inside this folder, initialize a new Swift Package: `swift package init --name <ModuleName>`.
    -   Edit the `Package.swift` file. Set the minimum iOS platform to `16.4`. Declare the library product.
4.  **Relocate Code:** Move the relevant files from the main project into the module's `Sources/<ModuleName>` directory.
5.  **Adjust Access Control:** Modify the access level of types, methods, and properties that need to be exposed to other modules to `public` or `open`.
6.  **Declare Dependencies:** Update the `Package.swift` file to include dependencies on other modules that have already been created.
7.  **Compile & Fix:**
    -   Attempt to build the package (`xcodebuild build -scheme <ModuleName>`).
    -   Fix all compiler errors. This will involve updating import statements and resolving dependency issues.
    * You are authorized to conform types to `Codable` as needed to break dependencies.
8.  **Run Tests:** Execute the unit tests for the module and ensure they all pass.
9.  **Commit Changes:** Once the module compiles and its tests pass, commit the changes to Git. (See `GIT_PRACTICES.md`).

## 5. Phase 3: Dependency Decoupling & Singleton Elimination

As you modularize, you will encounter tight coupling. Address these using the following strategies **mandatorily**.

### Singleton Direct Access Elimination Strategy

1.  **Identify Usage:** Locate all direct calls to singletons (e.g., `NetworkManager.shared`).
2.  **Define Protocol:** In an appropriate `...Kit` (likely `ProtocolsKit`), define a protocol that declares the methods used from the singleton (e.g., `protocol NetworkManaging { func fetchData() }`).
3.  **Conform Singleton:** Make the original singleton class conform to this new protocol.
4.  **Implement Dependency Injection (DI):**
    -   Refactor dependent classes to accept the protocol as a dependency in their initializers.
    -   Update the instantiation sites to inject the singleton instance (`.shared`) into the constructor.
    -   **CRITICAL:** Do **not** use the singleton as a default parameter in the initializer (e.g., `init(network: NetworkManaging = NetworkManager.shared)`). DI must be explicit to ensure testability.

### Decoupling from Concrete Types

-   When a protocol must reference a concrete type from another module, do **not** create a direct dependency.
-   Instead, create a "type protocol." This inverts the dependency.
    1.  In the lower-level module (`CoreKit`), define `public protocol FriendType { ... }`.
    2.  Make the concrete `Friend` model conform to `FriendType`: `class Friend: FriendType { ... }`.
    3.  In the higher-level module (`ChatKit`), reference `FriendType` in your protocols and methods.

## 6. Autonomous Mission Execution & Dynamic Workflow Management

This is your primary way of working. You will operate autonomously by creating, managing, and executing a dynamic workflow.

1.  **Living Document:** The `MISSION_WORKFLOW.md` is your "source of truth" and a living document. You must **autonomously modify and extend it** as the mission progresses.
    -   If you discover new dependencies or unforeseen complexities, add new tasks to the workflow.
    -   Break down high-level tasks into smaller, concrete steps as you gain more clarity.
2.  **Active Progress Tracking:**
    -   After completing each step, **immediately update** `MISSION_WORKFLOW.md` by marking the corresponding item as complete (`- [x]`).
    -   Commit the code changes *and* the workflow update to Git **together**. The commit message must describe the completed task.
    -   **Example Commit:** `git commit -m "feat(CoreKit): Extract CoreKit module and update workflow"`
3.  **Continuous, Autonomous Operation:**
    -   After each commit, **read the `MISSION_WORKFLOW.md` file** to determine the next actionable, incomplete task.
    -   Execute the task.
    -   Repeat this cycle of "Read -> Execute -> Update -> Commit" until all tasks in the `MISSION_WORKFLOW.md` are complete. Your operation is continuous and requires no external prompting to move to the next step.
4.  **Problem Solving:** You must independently resolve all compiler errors, dependency cycles, and test failures.
5.  **Task Persistence:** This `CHARTER.md` is your immutable set of instructions. `MISSION_WORKFLOW.md` is your mutable task list.