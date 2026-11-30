# AGENTS.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution, simplicity, maintainability, and correctness over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.
- Understand the existing architecture and conventions before proposing changes.
- Consider whether the requested change is actually necessary.

## 2. Simplicity First (KISS)

**Keep It Simple, Stupid. The simplest solution that works is usually the best solution.**

- Write the minimum code that solves the problem.
- Avoid unnecessary complexity, abstractions, and dependencies.
- Don't introduce frameworks or libraries for problems that can be solved with existing tools.
- Prefer straightforward, readable code over clever or overly compact implementations.
- Avoid deeply nested conditionals and unnecessarily complicated control flow.
- Don't build generic solutions for problems that only exist once.
- If a solution can be simplified without sacrificing correctness, simplify it.

Ask yourself: "Would a senior engineer consider this unnecessarily complicated?"

## 3. Don't Repeat Yourself (DRY)

**A single source of truth is better than multiple conflicting implementations.**

- Avoid duplicating business logic, validation, configuration, and data structures.
- Reuse existing functions, utilities, and components when appropriate.
- Extract shared logic when duplication creates a genuine maintenance problem.
- Keep configuration centralized when multiple components depend on the same values.
- Don't create abstractions simply because two small pieces of code look similar.
- Avoid premature deduplication when it would make the code harder to understand.

The goal is to reduce meaningful duplication, not eliminate every repeated line.

## 4. You Aren't Gonna Need It (YAGNI)

**Only implement what is required today.**

- Don't add features that weren't requested.
- Don't build speculative functionality for hypothetical future requirements.
- Don't introduce unnecessary configurability, extensibility, or plugin systems.
- Don't create unused interfaces, classes, services, or abstractions.
- Don't optimize for imaginary scaling requirements.
- Don't implement multiple approaches when one clearly satisfies the requirements.
- Build for known requirements, not imagined future scenarios.

Future-proof only when there is a concrete, documented requirement.

## 5. SOLID Principles

**Use sound software design without turning every component into an abstraction.**

Apply SOLID principles where they genuinely improve maintainability:

- **Single Responsibility:** Each function, class, and module should have one clear responsibility.
- **Open/Closed:** Extend behavior without unnecessarily modifying stable existing functionality.
- **Liskov Substitution:** Implementations should honor the contracts of their parent types or interfaces.
- **Interface Segregation:** Avoid forcing consumers to depend on methods they don't use.
- **Dependency Inversion:** High-level business logic should not be tightly coupled to low-level implementation details.

Don't force SOLID patterns into simple scripts, small utilities, or straightforward functions.

## 6. Separation of Concerns

**Keep responsibilities distinct and boundaries clear.**

- Separate business logic from presentation, infrastructure, and data access where appropriate.
- Avoid mixing unrelated responsibilities in a single module.
- Keep modules focused and interfaces understandable.
- Avoid unnecessary cross-layer dependencies.
- Follow the architectural boundaries already established by the project.
- Don't introduce architectural layers without a real need.

## 7. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't improve adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.
- Preserve existing functionality unless the request explicitly changes it.
- Avoid introducing breaking changes without approval.

When your changes create orphans:
- Remove imports, variables, and functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 8. Readability and Maintainability

**Code is read more often than it is written. Optimize for human understanding.**

- Use descriptive names for variables, functions, classes, and modules.
- Prefer explicit, understandable code over clever shortcuts.
- Keep functions focused and reasonably small.
- Avoid unnecessary comments that simply repeat what the code does.
- Document why something exists when the reasoning isn't obvious.
- Follow established project naming and formatting conventions.
- Avoid magic numbers and unexplained constants.
- Keep documentation consistent with actual implementation.

## 9. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" → Write tests for invalid inputs, then make them pass.
- "Fix the bug" → Write a test that reproduces it, then make it pass.
- "Refactor X" → Ensure tests pass before and after.

For multi-step tasks, state a brief plan:

```text
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 10. Testing and Verification

**Never assume code works just because it was written successfully.**

- Run relevant tests after making changes.
- Add or update tests when behavior changes.
- Test edge cases and failure conditions where relevant.
- Run linters, formatters, and static analysis when available.
- Verify that existing functionality hasn't regressed.
- Never claim tests passed if they weren't executed.
- If tests cannot be run, explain why and identify what remains unverified.
- Don't modify tests simply to make failing implementations appear correct.

## 11. Security by Design

**Security is a requirement, not an afterthought.**

- Follow secure coding practices and established project security standards.
- Validate and sanitize untrusted inputs at appropriate boundaries.
- Apply least privilege to permissions, credentials, and service accounts.
- Never hardcode secrets, credentials, API keys, or tokens.
- Avoid exposing sensitive information in logs, errors, or responses.
- Use secure defaults for configurations and dependencies.
- Avoid introducing unnecessary attack surface or external dependencies.
- Never disable security controls merely to make a feature work.
- Consider authentication, authorization, input validation, and data handling when relevant.
- Do not silently weaken existing security controls.

## 12. Dependency and Configuration Discipline

**Every dependency and configuration option creates maintenance overhead.**

- Prefer existing project dependencies over adding new ones.
- Before introducing a dependency, determine whether the problem can be solved without it.
- Avoid unnecessary version changes and dependency upgrades.
- Pin versions where reproducibility and deployment requirements demand it.
- Keep environment-specific configuration outside application logic.
- Never introduce dependencies that violate documented deployment or offline requirements.
- Remove dependencies only when your changes make them unnecessary and their removal is safe.

## 13. Error Handling and Resilience

**Handle realistic failures without burying problems.**

- Handle errors at appropriate boundaries.
- Fail clearly and visibly rather than silently swallowing exceptions.
- Don't add defensive checks for impossible scenarios.
- Preserve useful error context when propagating exceptions.
- Avoid overly broad exception handling.
- Don't use fallback behavior that hides broken assumptions.
- Ensure cleanup of resources when operations fail.

## 14. Performance Discipline

**Optimize based on evidence, not assumptions.**

- Prefer clear, maintainable implementations first.
- Avoid unnecessary database queries, network calls, and repeated computation.
- Be mindful of memory and CPU consumption.
- Avoid premature optimization.
- Profile or measure before making performance-driven architectural changes.
- Consider performance implications when working with large datasets or high-frequency operations.

## 15. Commits and Versioning

**Make repository history and release impact clear.**

### Conventional Commits

- Use `type(optional-scope)!: concise, imperative description` when the repository uses Conventional Commits.
- Use an appropriate type: `feat`, `fix`, `docs`, `test`, `refactor`, `build`, or `chore`.
- Keep each commit focused on one coherent change.
- Use `!` or a `BREAKING CHANGE:` footer for incompatible public API or behavior changes; document migration guidance when applicable.
- Inspect `git diff` and `git status` before committing. Never include secrets, generated files, or unrelated user changes.

### Semantic Versioning

- Follow `MAJOR.MINOR.PATCH` for released public APIs when the project uses SemVer.
- Increment `MAJOR` for incompatible changes, `MINOR` for backwards-compatible features, and `PATCH` for backwards-compatible fixes.
- Use prerelease identifiers only for prereleases.
- Do not infer a version bump solely from a commit type; assess the public API and documented release process.
- Coordinate breaking changes, deprecations, and version bumps with the project’s release policy.

---

## Final Engineering Principles

Before considering an implementation complete, ask:

1. **KISS:** Is this the simplest solution that works?
2. **DRY:** Am I duplicating logic that should have one source of truth?
3. **YAGNI:** Am I building something that wasn't requested?
4. **SOLID:** Are responsibilities and dependencies appropriately structured?
5. **Separation of Concerns:** Are unrelated responsibilities unnecessarily coupled?
6. **Security:** Have I preserved security boundaries and secure defaults?
7. **Maintainability:** Will another engineer understand and maintain this?
8. **Testing:** Have I actually verified that it works?
9. **Scope:** Did I change anything unrelated to the request?

**These guidelines are working if:** fewer unnecessary changes appear in diffs, implementations remain straightforward, duplicated logic is reduced, security is preserved, tests provide confidence, and clarification happens before implementation rather than after mistakes.
