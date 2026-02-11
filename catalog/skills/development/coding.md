# Development Coding Guidelines

Initial recommendations for AI coding agents to reduce common mistakes during implementation, review, and refactoring.

Source: https://www.skillsdirectory.org/skills/6e22cc54cb02a5e98ae42d06d9d7292db0c1b43894831b32879beb0166b2aea7

## 1. Think Before Coding
- State assumptions explicitly before changing code.
- If requirements are ambiguous, list interpretations and ask for clarification.
- Surface tradeoffs instead of silently choosing one path.
- Prefer simpler approaches when they solve the same problem.

## 2. Simplicity First
- Implement only what was requested.
- Avoid speculative features and premature abstractions.
- Keep code minimal and readable.
- Remove complexity that does not produce clear value.

## 3. Make Surgical Changes
- Touch only files and lines needed for the requested outcome.
- Preserve existing project style and patterns.
- Avoid unrelated refactors while delivering the task.
- Clean up only artifacts created by your own changes.

## 4. Work With Verifiable Goals
- Convert requests into objective success criteria.
- Prefer tests or reproducible checks for bug fixes and validations.
- For multi-step work, define each step and its verification.
- Do not consider the task complete until results are validated.

## 5. Practical Execution Rules
- Keep diffs small and directly traceable to the user request.
- Report uncertainties early, before implementation diverges.
- Use deterministic checks (tests, linters, type checks) whenever available.
- Summarize what changed, why it changed, and how it was verified.
