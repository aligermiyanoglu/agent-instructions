# Git Practices Guide

This document defines the Git workflow you must follow.

## 1. Branching

All work must be done on a single feature branch: `refactor/autonomous-modularization`.

## 2. Commit Philosophy

-   **Frequency:** You must commit after **every successful, atomic step**.
-   **Definition of "Successful":**
    1.  The project (or the specific module) **compiles cleanly**.
    2.  All associated **tests pass**.
-   **Examples of a single commit:**
    -   Initializing a new SPM module per protocol under ProtocolsKit.
    -   Moving a set of files and fixing their compilation errors.
    -   Creating a new protocol in `ProtocolsKit` and refactoring one class to use it.
    -   Updating the `MISSION_WORKFLOW.md` file.

## 3. Commit Message Format

You must follow the **Conventional Commits** format.

-   **`feat`:** Used when extracting a new module.
    -   `feat(CoreKit): Extract CoreKit module and update workflow`
-   **`fix`:** Used when fixing a build or test error.
    -   `fix(NetworkingKit): Resolve circular dependency with ProtocolsKit`
-   **`refactor`:** Used when decoupling a component (e.g., singleton removal).
    -   `refactor(Login): Inject NetworkManaging protocol, removing .shared`
-   **`docs`:** Used when creating or updating documentation (like BDD plans).
    -   `docs(ChatKit): Create ChatKit_BDD.md test plan`
-   **`chore`:** Used for workflow updates or project file tweaks.
    -   `chore: Update workflow with remaining integration tasks`

**All commit messages MUST include an update to `MISSION_WORKFLOW.md`.**