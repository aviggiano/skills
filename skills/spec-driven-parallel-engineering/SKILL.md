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
- Classify every external system, repository, and component the requirements name as a dependency, a reference, or out of scope. A reference informs the design; do not import, vendor, or deploy it.
- Mark requirements likely to change (external integrations, authentication methods, items awaiting a decision) and put each behind one contract owned by one issue, so a change touches one PR.
- Express requirements as enforceable contracts, types, schemas, tests, and static analysis wherever possible. Define the quality gates in section 5 before feature work begins.
- Resolve consequential questions with the user and obtain specification approval before implementation. Reuse approval already given.

Do not decide the following alone. Ask them in one batch before the issue breakdown, each with the default you would take, so the user can answer in a line. Record the answers in the specification.

- The language of all code, including tooling, scripts, and control code. Default: the project's primary language and its native tooling; shell only as thin glue.
- Naming: identifier style and length, test names, and glossary format (including whether it lists terms to avoid). Default: the language's standard conventions and short names.
- Test layout and test doubles. Default: the language's standard layout and libraries.
- Library or hand-written. Default: a maintained library; do not hand-write validation, parsing, fakes, or generators that one provides.
- Repository boundaries, such as infrastructure and application code, checked against the organization's access rules.
- Any language, framework, or tool the team does not already use. Default: do not introduce it.

A decision of these kinds that surfaces later blocks its issue until answered. Do not implement a guess and correct it downstream.

## 2. Create GitHub issues

Follow Matt Pocock's [`to-tickets`](https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets) skill to turn the specification into a directed acyclic graph of implementation issues.

- Prefer small tracer-bullet vertical slices that deliver observable, independently verifiable behavior end to end, rather than horizontal layers.
- Make each issue self-contained enough for a fresh agent to implement without access to the planning conversation.
- Define distinct ownership, shared contracts, and explicit dependencies. Minimize unnecessary sequencing and overlapping mutable code.
- Make the first issue the conventions issue: project layout, the answered conventions from section 1, the verification command, and the static checks that enforce them. Every other issue is blocked by it.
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

- Calibrate before fanning out: implement the conventions issue and one vertical slice, then obtain the user's review of both PRs. Turn each correction into a check (section 5) before dispatching any other issue. Skip only if the user waives it.
- Maintain the ready frontier: unclaimed issues whose prerequisites have been integrated. Claim each issue atomically so only one agent implements it.
- Dispatch a fresh agent per ready issue, with an isolated worktree, branch, or cloud environment. Provide the issue, specification, ADRs, shared contracts, repository instructions, and verification commands.
- Require each implementation agent to follow [`tdd`](https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd): write a failing behavioral test, implement the smallest change that passes, refactor while green, and repeat. Test public behavior rather than private implementation details.
- Require a focused PR linked to its issue, with acceptance-criteria evidence, verification results, and any deviations. Apply all quality gates in section 5.
- Continuously dispatch newly unblocked issues as prerequisites merge. Bound concurrency by independent work and available execution resources.

Do not duplicate implementations, independently redefine shared interfaces, expand scope, weaken checks, or perform unrelated refactors. Return design conflicts, missing dependencies, and material scope changes to the orchestrator; reconcile the specification and affected issues before resuming.

If parallel agent execution is unavailable, provide the ready frontier and worker instructions without claiming agents were launched.

### Keep the stack reviewable

- Use stacked PRs only for genuine dependencies on stable prerequisite contracts. Track base branches explicitly; do not merge a child before its parent.
- Cap a stack at five unmerged PRs by default. At the cap, stop stacking until the base is reviewed and merged.
- Every PR is correct by itself at review time: it passes verification on its own base, and no PR above it replaces, renames, or deletes what it introduces.
- Apply every correction where the code was introduced. Specification changes, clarified misunderstandings, review fixes, security fixes, and simplification passes amend the introducing PR; then restack and revalidate its descendants. Do not open fix-up, refactor, or cleanup PRs on top of the stack.
- On a specification change, update the specification and ADRs first, list the affected issues and PRs, pause them, then amend in place. Remove a dropped requirement in the PR that introduced it.
- Apply a correction to every open PR where the mistake occurs, not only where it was reported, and add the check that prevents it (section 5).
- Measure churn before requesting review: lines a stack adds and then removes or rewrites higher up. Fold changes down until it is near zero, and report what remains.
- Once a human has started reviewing a PR, amend it with new commits, not rewritten history, so the delta is visible.

## 4. Merge through a dependency-aware merge train

Use the repository's native merge queue where available; otherwise coordinate serial integration against the latest authorized integration or target branch.

For each PR:

1. Confirm prerequisites are integrated and acceptance criteria are satisfied.
2. Require independent review, resolved blocking findings, required approvals, and all applicable quality gates.
3. Verify the prospective merged result against the latest integration state, including changes ahead of it in the queue.
4. Merge only when authorized and all checks pass. On conflicts or failures, remove or pause the candidate, return it to its owning agent, and revalidate affected downstream PRs.
5. Update issue and PR status, then dispatch newly unblocked work.

Request human review only on a settled stack: agent review, remediation, and simplification already folded in, and verification green on every PR. Give the reviewer the reading order, what each PR adds, and a link to the full diff of the stack against the target branch.

Keep the integration branch green. Run initiative-level end-to-end verification and applicable security review before final integration. Preserve branch protection and required human approvals. Do not enable autonomous merging or bypass checks without the necessary authorization.

## 5. Enforce Matt Pocock and Poteto best practices throughout

Treat quality as a prerequisite for parallel implementation and merging, not as a final cleanup phase. Follow [Matt Pocock's engineering skills](https://github.com/mattpocock/skills) and read [How to Be Like Poteto](https://thoughtfulbits.ai/how-to-be-like-poteto). Load the relevant TDD and code-review skills for each worker and reviewer. Report unavailable references rather than claiming compliance.

Prefer mechanically enforceable guarantees over natural-language instructions:

- Make invalid states unrepresentable through architecture, data models, types, schemas, and explicit contracts.
- Enforce architectural boundaries, unsafe-pattern restrictions, and repository-specific rules through compiler checks, static analysis, and linting. Avoid generic tooling churn.
- Require behavioral tests through public interfaces, integration and regression tests, and property-based or security tests where appropriate.
- Define a reproducible verification command or repository verification skill. Run applicable build, type checking, lint, tests, and security checks locally and in CI. Treat missing prerequisite checks as blockers, not optional cleanup.
- Do not weaken tests, suppress findings without justification, or change acceptance criteria simply to pass verification.
- Turn every correction that could recur into the strongest enforcement available, in this order: a type or structure that makes it impossible, a lint rule or test, then one line in the instruction file. Keep the instruction file to what checks cannot express; when a check lands, delete the prose it replaces.

Assign reviewers independently of implementation agents. Review against the specification and contracts, not just the diff. Verify correctness, completeness, maintainability, architectural compliance, and security. Require actionable findings supported by evidence. For security-sensitive changes, run threat modeling and adversarial review.

Automatically remediate validated Medium-or-higher security findings, in the PR that introduced them, when the fix is within authorized scope and preserves trust assumptions, public contracts, and architectural decisions. Escalate changes requiring consequential judgment. Add regression tests for fixes where appropriate. Re-run verification and independent review after remediation. Bound review/remediation to four attempts by default, then escalate unresolved failures.

Passing CI alone does not prove correctness. Require independent evidence that the specified behavior is delivered; do not merge past unresolved blocking findings.

## Completion

Return the canonical specification, GitHub issues and dependency relationships, PRs and merge status, verification evidence, and any remaining blockers or review requirements. Distinguish planned, attempted, verified, and merged work. List every judgment call made without the user, so each can be reversed cheaply. For issue-only requests, return the published issue graph and ready frontier without implying implementation occurred.
