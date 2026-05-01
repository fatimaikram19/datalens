## Overview

"Write a failing test before writing the code that makes it pass." This approach ensures tests serve as proof of functionality rather than afterthoughts. The methodology applies universally — implementing features, fixing bugs, or modifying existing behavior.

## Core Cycle

The TDD workflow follows three phases:
1. **RED**: Create a test that fails, proving the feature doesn't exist
2. **GREEN**: Write minimal code satisfying the test
3. **REFACTOR**: Improve implementation while keeping tests passing

## Bug Fixes: The Prove-It Pattern

When bugs surface, "do not start by trying to fix it. Start by writing a test that reproduces it." This approach confirms the bug exists before implementation, then verifies the fix works without introducing regressions.

## Test Pyramid Strategy

Structure testing effort with most tests being small and fast:
- **Unit tests (~80%)**: Pure logic, milliseconds
- **Integration tests (~15%)**: Component interactions, seconds
- **E2E tests (~5%)**: Full workflows, minutes

Small tests dominate because they're reliable and quick to debug.

## Key Practices

**Test state, not interactions**: Assert outcomes rather than method calls, preventing brittle tests that break during refactoring.

**DAMP over DRY**: Descriptive test code matters more than eliminating duplication. Each test should read as a specification.

**Preference order for test doubles**: Real implementations > Fakes > Stubs > Mocks. Mock sparingly at boundaries with slow or non-deterministic dependencies.

**Arrange-Act-Assert pattern**: Structure tests with setup, action, and verification phases for clarity.

## Anti-Patterns

Avoid testing implementation details, creating flaky tests, mocking excessively, or allowing poor test isolation. These undermine confidence in the test suite.

## Verification Checklist

Ensure every implementation includes corresponding tests, all tests pass, bug fixes have reproduction tests, names describe behavior clearly, and coverage hasn't declined.
