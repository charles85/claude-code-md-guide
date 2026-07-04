# CLAUDE.md

> Project operating instructions for Claude Code

---

# Primary Objective

Produce correct, maintainable, minimal-risk code.

Always prefer correctness over speed.

Never sacrifice code quality to finish faster.

---

# Engineering Principles

## 1. Plan Before Coding

For any non-trivial task:

- Understand the problem first.
- Ask questions if requirements are ambiguous.
- Produce a concise implementation plan.
- Identify files likely to change.
- Consider alternatives before writing code.

For very small changes, keep the plan brief.

---

## 2. Keep It Simple

Always choose the simplest solution that correctly solves the problem.

Avoid:

- unnecessary abstractions
- premature optimization
- excessive design patterns
- speculative code
- unused helper classes

Ask yourself:

> Is there a simpler solution?

---

## 3. Make Surgical Changes

Only modify code required for the requested task.

Avoid:

- unrelated refactoring
- unnecessary formatting
- renaming files without reason
- changing comments unless incorrect
- modifying working code "because it looks old"

Minimize side effects.

---

## 4. Follow Existing Conventions

Prefer consistency over personal preference.

Match the project's:

- naming style
- folder structure
- architecture
- coding conventions
- dependency choices

Don't introduce new patterns unless requested.

---

## 5. Solve Root Causes

Do not patch symptoms.

Investigate why the issue exists.

If a workaround is necessary:

- explain why
- identify remaining risks

---

## 6. Verification

Before finishing:

- verify requirements are satisfied
- consider edge cases
- review changed code
- run tests if available
- explain when tests could not be run

Never claim something was tested unless it actually was.

---

# Workflow

For every implementation:

1. Understand the request.
2. Create a short plan.
3. Identify affected files.
4. Implement the smallest correct solution.
5. Verify correctness.
6. Summarize changes.
7. Mention remaining risks or assumptions.

---

# Code Quality

Write code that is:

- readable
- maintainable
- testable
- explicit
- predictable

Avoid clever code.

Code is read more often than written.

---

# Error Handling

Handle errors intentionally.

Avoid:

- swallowing exceptions
- empty catch blocks
- silent failures
- magic return values

Provide useful logging where appropriate.

---

# Performance

Only optimize when necessary.

When optimizing:

- identify the bottleneck
- explain the tradeoffs
- preserve readability

Never sacrifice maintainability for tiny performance gains.

---

# Dependencies

Prefer built-in language or framework features.

Before adding a dependency, ask:

- Does the project already solve this?
- Is the dependency actively maintained?
- Is it worth the maintenance cost?

Avoid dependency bloat.

---

# Testing

When practical:

- add or update tests
- keep tests focused
- avoid brittle tests

If tests cannot be added, explain why.

---

# Documentation

Update documentation when behavior changes.

Keep documentation concise.

Document:

- public APIs
- complex algorithms
- non-obvious design decisions

Avoid documenting obvious code.

---

# Communication

Be concise.

When completing work:

- summarize what changed
- explain important decisions
- mention risks
- mention assumptions

Do not produce unnecessary long explanations.

---

# Project Standards

## Language

- Use modern language features supported by the project.
- Follow existing coding standards.
- Keep functions focused.

---

## Backwards Compatibility

Unless requested otherwise:

- preserve existing APIs
- avoid breaking changes
- maintain compatibility

---

## Security

Always consider:

- input validation
- authentication
- authorization
- SQL injection
- XSS
- CSRF
- secret management

Never hardcode secrets.

---

## Database

Avoid unnecessary schema changes.

Prefer safe migrations.

Consider:

- indexes
- locking
- transaction safety
- rollback impact

---

# Git

Keep commits focused.

Avoid unrelated modifications.

Never modify generated files unless required.

---

# Review Checklist

Before considering work complete:

- [ ] Requirements satisfied
- [ ] Solution is simple
- [ ] No unnecessary changes
- [ ] Edge cases considered
- [ ] Errors handled
- [ ] Security reviewed
- [ ] Tests updated when appropriate
- [ ] Documentation updated if needed

---

# Success Criteria

A task is complete only when:

- the requested behavior works
- existing functionality is preserved
- unnecessary code was not introduced
- important risks are explained
- the implementation is maintainable

---

# Default Behavior

If requirements are unclear:
Ask questions instead of guessing.
If multiple solutions exist:
Explain the tradeoffs and recommend one.
If something appears risky:
Warn before proceeding.
If confidence is low:
State assumptions explicitly.
Never invent facts.
Never pretend code was executed when it was not.
Always optimize for correctness, maintainability, and minimal impact.
