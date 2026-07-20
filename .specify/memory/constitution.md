<!--
Version change: N/A → 0.1.0
Modified principles: added 5 new principles
Added sections: Additional Constraints, Development Workflow
Removed sections: none
Templates reviewed: .specify/templates/plan-template.md ✅ aligned, .specify/templates/spec-template.md ✅ aligned, .specify/templates/tasks-template.md ✅ aligned
Follow-up TODOs: none
-->

# Website Constitution

## Core Principles

### I. Minimal Complexity
Build and ship only what is needed to solve the current website problem.
Prefer simple, clear implementations over speculative architecture.
Avoid premature generalization, hidden abstractions, and unnecessary toolchain complexity.

### II. User-Focused Value
Every change MUST deliver observable value to visitors, site maintainers, or business goals.
Work is prioritized by clear user outcomes, accessibility, performance, or maintainability.

### III. Incremental Quality
Change through small, reviewed increments with validation at each step.
Every implementation MUST include tests, checks, or explicit verification before merging.

### IV. Observable and Maintainable
The website MUST remain easy to understand, debug, and operate.
Ship accessible content, clear documentation, and diagnostics that support fast investigation.

### V. Explicit Governance
Decisions MUST be documented, versioned, and reviewed against this constitution.
Exceptions require written justification and approval in the corresponding PR.

## Additional Constraints
Website work MUST favor standard web platform capabilities and dependency hygiene.
Performance and accessibility MUST be considered for every delivery.
Avoid experimental or heavyweight tools unless they are clearly justified and smaller alternatives were rejected.

## Development Workflow
Pull requests MUST include a short summary, the rationale for the change, and the validation performed.
Reviewers MUST verify alignment with the constitution, including simplicity, value, quality, and observability.
Document any cross-cutting changes, update related files, and preserve traceability from issue to implementation.

## Governance
This constitution is the source of truth for website development decisions.
Amendments require an explicit update to this file, review by maintainers, and a version bump.
Each PR or task SHOULD reference the relevant principle(s) and explain any exception.
Maintain compliance by verifying constitution alignment during planning, review, and implementation.

**Version**: 0.1.0 | **Ratified**: 2026-05-15 | **Last Amended**: 2026-05-15
