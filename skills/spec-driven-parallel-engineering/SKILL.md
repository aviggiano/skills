---
name: spec-driven-parallel-engineering
description: Deliver an engineering initiative through one canonical specification, dependency-aware GitHub issues, autonomous parallel implementation, and a merge train. Use when building a new project, feature, or substantial refactor from requirements, or when creating implementation-ready GitHub issues from scratch. Follow Matt Pocock's engineering skills and Poteto-style enforceable quality practices throughout. Parallelize distinct issues, never competing implementations of the same requirement.
---

# Spec-Driven Parallel Engineering

Act as the engineering orchestrator: specify, create issues, delegate implementation, and integrate verified changes. **Specify once, implement once, verify independently.** Maintain one canonical architecture and implementation per requirement.

Inspect the repository, existing issues, instructions, ADRs, CI, target branch, and available agent and GitHub tooling. Respect repository permissions and the user's requested scope. If asked only to create issues, stop after publishing them. Report missing capabilities instead of claiming actions or checks that did not occur.

## 1. Specify

Load and follow the actual [Matt Pocock engineering skills](https://github.com/mattpocock/skills). Resolve skill names against the installed or upstream catalog; use the current equivalents if names have changed. Do not merely imitate their names.

- Use `grill-with-docs` to inspect the codebase, challenge assumptions, clarify requirements, establish domain terminology, and settle architectural decisions.
- Use `to-spec` or the available specification-writing equivalent to produce a canonical specification. Record consequential architectural decisions as ADRs.
- Define scope, non-goals, expected behavior, measurable acceptance criteria, interfaces, data models, invariants, trust boundaries, failure modes, and relevant non-functional requirements.
- Choose one architecture and technology stack. Resolve material uncertainty before implementation; do not build alternative architectures to postpone decisions.
- Express requirements as enforceable contracts, types, schemas, tests, and static analysis wherever possible. Define the quality gates in section 5 before feature work begins.
- Resolve consequential questions with the user and obtain specification approval before implementation. Reuse approval already given.

## 2. Create GitHub issues

Follow Matt Pocock's [`to-tickets`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) skill to turn the specification into a directed acyclic graph of implementation issues.

- Prefer small tracer-bullet vertical slices that deliver observable, independently verifiable behavior end to end, rather than horizontal layers.
- Make each issue self-contained enough for a fresh agent to implement without access to the planning conversation.
- Define distinct ownership, shared contracts, and explicit dependencies. Minimize unnecessary sequencing and overlapping mutable code.
- Create prerequisite issues for shared interfaces, foundational infrastructure, test harnesses, or missing quality gates when needed to unblock feature work.
- Ensure every issue leaves the codebase valid when integrated.

Use this issue template, adapting to repository conventions:

```markdown
## Objective
Observable behavior or capability delivered.

## Context
Parent specification, relevant ADRs, code references, and constraints.

## Scope
Expected changes and ownership boundaries.

## Out of scope
Explicit exclusions and neighboring responsibilities.

## Blocked by
GitHub issue references, or None.

## Contracts and invariants
Interfaces, types, architectural boundaries, and security properties.

## Acceptance criteria
- [ ] Concrete, objectively verifiable behavior.

## Testing and verification
Public behavior, edge cases, expected failures, and verification commands.

## Definition of done
Acceptance criteria satisfied, tests added, quality gates passed, and focused PR opened.
```

Validate full specification coverage, acyclic dependencies, unique ownership, manageable issue size, and independently testable acceptance criteria. Review the breakdown with the user before implementation; reuse existing approval.

When authorized, publish the parent specification and actual GitHub issues, creating blockers first and linking dependencies through native GitHub relationships or explicit references. Reuse existing relevant issues rather than duplicating them. Mark ready and blocked issues using repository conventions. Keep GitHub as the canonical source of implementation status. If publishing is unavailable, provide complete issue drafts and the dependency graph instead.

## 3. Build in parallel

Use Matt Pocock's `implement-spec` skill when available, adapting it to the PR-based merge train below. Implement only after the specification and issue graph are approved and execution is authorized.

- Maintain the ready frontier: unclaimed issues whose prerequisites have been integrated. Claim each issue atomically so only one agent implements it.
- Dispatch a fresh agent per ready issue, with an isolated worktree, branch, or cloud environment. Provide the issue, specification, ADRs, shared contracts, repository instructions, and verification commands.
- Require each implementation agent to follow [`tdd`](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd): write a failing behavioral test, implement the smallest change that passes, refactor while green, and repeat. Test public behavior rather than private implementation details.
- Require a focused PR linked to its issue, with acceptance-criteria evidence, verification results, and any deviations. Apply all quality gates in section 5.
- Continuously dispatch newly unblocked issues as prerequisites merge. Bound concurrency by independent work and available execution resources.
- Use stacked PRs only for genuine dependencies on stable prerequisite contracts. Track base branches explicitly and revalidate after parent changes; do not merge a child before its parent.

Do not duplicate implementations, independently redefine shared interfaces, expand scope, weaken checks, or perform unrelated refactors. Return design conflicts, missing dependencies, and material scope changes to the orchestrator; reconcile the specification and affected issues before resuming.

If parallel agent execution is unavailable, provide the ready frontier and worker instructions without claiming agents were launched.

## 4. Merge through a dependency-aware merge train

Use the repository's native merge queue where available; otherwise coordinate serial integration against the latest authorized integration or target branch.

For each PR:

1. Confirm prerequisites are integrated and acceptance criteria are satisfied.
2. Require independent review, resolved blocking findings, required approvals, and all applicable quality gates.
3. Verify the prospective merged result against the latest integration state, including changes ahead of it in the queue.
4. Merge only when authorized and all checks pass. On conflicts or failures, remove or pause the candidate, return it to its owning agent, and revalidate affected downstream PRs.
5. Update issue and PR status, then dispatch newly unblocked work.

Keep the integration branch green. Run initiative-level end-to-end verification and applicable security review before final integration. Preserve branch protection and required human approvals. Do not enable autonomous merging or bypass checks without the necessary authorization.

## 5. Enforce Matt Pocock and Poteto best practices throughout

Treat quality as a prerequisite for parallel implementation and merging, not as a final cleanup phase. Follow [Matt Pocock's engineering skills](https://github.com/mattpocock/skills) and read [How to Be Like Poteto](https://thoughtfulbits.ai/how-to-be-like-poteto). Load the relevant TDD and code-review skills for each worker and reviewer. Report unavailable references rather than claiming compliance.

Prefer mechanically enforceable guarantees over natural-language instructions:

- Make invalid states unrepresentable through architecture, data models, types, schemas, and explicit contracts.
- Enforce architectural boundaries, unsafe-pattern restrictions, and repository-specific rules through compiler checks, static analysis, and linting. Avoid generic tooling churn.
- Require behavioral tests through public interfaces, integration and regression tests, and property-based or security tests where appropriate.
- Define a reproducible verification command or repository verification skill. Run applicable build, type checking, lint, tests, and security checks locally and in CI. Treat missing prerequisite checks as blockers, not optional cleanup.
- Do not weaken tests, suppress findings without justification, or change acceptance criteria simply to pass verification.

Assign reviewers independently of implementation agents. Review against the specification and contracts, not just the diff. Verify correctness, completeness, maintainability, architectural compliance, and security. Require actionable findings supported by evidence. For security-sensitive changes, run threat modeling and adversarial review.

Automatically remediate validated Medium-or-higher security findings when the fix is within authorized scope and preserves trust assumptions, public contracts, and architectural decisions. Escalate changes requiring consequential judgment. Add regression tests for fixes where appropriate. Re-run verification and independent review after remediation. Bound review/remediation to four attempts by default, then escalate unresolved failures.

Passing CI alone does not prove correctness. Require independent evidence that the specified behavior is delivered; do not merge past unresolved blocking findings.

## Completion

Return the canonical specification, GitHub issues and dependency relationships, PRs and merge status, verification evidence, and any remaining blockers or review requirements. Distinguish planned, attempted, verified, and merged work. For issue-only requests, return the published issue graph and ready frontier without implying implementation occurred.
