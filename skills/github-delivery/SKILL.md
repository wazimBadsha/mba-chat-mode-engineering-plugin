---
name: github-delivery
description: Use when creating GitHub issues or implementing an issue through a validated branch-to-PR workflow, including evidence gathering, review follow-up, and closeout.
---

# GitHub Delivery Workflow

This workflow combines issue-authoring and issue-implementation practices. Use the host's connected GitHub integration when it exposes the required operation; CLI command names are examples, not hard dependencies.

## A. Create a high-quality issue

### 1. Inspect before drafting
- Resolve the target repository from explicit user context or connected repository metadata; do not guess.
- Read relevant existing issues for style where practical.
- Inspect current code, docs, tests, workflows, logs, and related issue/PR history for primary evidence.
- For platform, API, protocol, or framework behavior that may be stale or subtle, verify against primary sources.

### 2. Separate evidence from direction
- State observed current behavior with concrete references.
- Mark recommendations as suggested direction, not established fact.
- Record assumptions and open questions that affect implementation.

### 3. Bound scope
- State goal, scope, and non-goals explicitly.
- Preserve user constraints and exact nouns.
- Avoid turning a narrow follow-up into a broad redesign.

### 4. Define verifiable acceptance criteria
Prefer observable behavior: tests, CI jobs, manual smoke tests, screenshots, logs, or API responses. Include regression checks and platform-specific validation.

### 5. Create only after review
Inspect issue body and repository conventions before submitting. Check for duplicates where practical. Create only when explicitly requested and authenticated write access is available. Without write access, return a complete issue draft; never claim the issue was filed.

## B. Implement an existing GitHub issue

### 1. Establish context before editing
- Read repository `AGENTS.md` and local instructions.
- Inspect `git status --short --branch`; protect unrelated dirty work.
- Fetch the issue/PR and all relevant comments/linked evidence before planning.
- Confirm the target is an issue, not a PR, duplicate, stale branch, or follow-up.

### 2. Confirm implementation contract
Identify concrete behavior, non-goals, expected output, acceptance criteria, and risks. When implementing a GitHub issue, assign yourself before branch planning or edits using an authorized equivalent of `gh issue edit <issue> --add-assignee "@me"`. Do not remove existing assignees. If assignment is impossible because the target is not an issue or permissions are missing, stop and report the blocker.

### 3. Branch and commit planning
- Use a branch in the saved checkout by default.
- Use a separate worktree only when requested or necessary for isolation; record owner, path, base, reason, and disposal condition.
- Create/switch to the requested feature branch before editing.
- Keep commits aligned to actual boundaries: core behavior, UI, docs, release/version, review fix.
- Keep branch/PR metadata aligned with actual scope.

### 4. Implement narrowly
- Follow local patterns and repository validation conventions.
- Stage only requested files; leave unrelated worktree noise unstaged.
- Add focused regression tests for testable behavior.
- For user-facing UI/runtime behavior, verify with a real browser, device, deployment, or output surface when feasible.

### 5. Validate in layers
Run the smallest focused test first, then repository-expected checks for touched surfaces: typecheck, lint, build, unit tests, dry-run deploy, or manual smoke tests. If a command cannot run due to a missing environment dependency, record the exact blocker and continue with the strongest narrower proof available.

### 6. Publish safely
- Push with upstream tracking once the local branch is coherent and the user authorized publishing.
- Create a draft PR for substantial or still-reviewing work unless the user asked otherwise.
- Write PR titles/bodies in English.
- PR body must match the actual diff and include summary, validation, risks/known gaps, and `Closes #<number>` only when it fully implements the issue.
- Do not manually close an issue implemented by the current PR; let GitHub close it when the PR merges.
- Re-check CI/check status before claiming it in the PR body.

### 7. Review and CI follow-up
Inspect unresolved review threads, not only flat PR comments. Inspect failing CI details and reproduce locally where feasible. Patch valid review comments/CI failures, validate, push, reply where appropriate, and re-check unresolved thread/check state.

## Closeout checklist
- Branch name and PR number/link.
- Commit summary.
- Issue closure path and correct closing keyword.
- Validation commands actually run and results.
- Commands not run and exact reason.
- Unrelated dirty files left untouched.
- Remaining risks/follow-up issues.

## Style and safety
- English for GitHub issue/PR titles and bodies.
- Preserve exact code symbols, routes, paths, commands, event names, API names, and error text.
- Do not include secrets or credentials.
- Do not overpromise; label inference explicitly.
- Never claim a repository/branch/commit/PR was changed without an authorized tool action and read-back verification.
