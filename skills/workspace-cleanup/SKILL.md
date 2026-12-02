---
name: workspace-cleanup
description: Use to audit, plan, or execute explicitly authorized cleanup of task-owned scratch files, worktrees, build output, databases, containers, and processes while preserving recovery evidence.
---

# Safe Workspace Cleanup

## Operating rule
Read repository instructions and the user's scope first. For an audit, return the plan and stop there. Existing authorization applies only to named resources and conditions. Inspection, a clean Git status, disk pressure, or a helper-generated plan grants no additional authority.

## Set up task ownership
- For implementation, use a branch in the saved checkout by default. Inspection needs neither a new branch nor a new checkout.
- Use a separate worktree only when requested or necessary for isolation. Record path, owner, base, reason, and disposal condition in a task record.
- Reuse existing project/package mechanisms. Keep deliverables in the originating project's established artifact/verification location or user-chosen destination.
- Give intermediates an explicit lifetime. Record scratch directories/files, test DB/container IDs, downloads, exports/build paths, and child-process identity.
- Track essential outputs separately: raw measurements, lockfiles, patches, unpublished source, and recovery refs. Keep local settings private.

## Inspect and plan
Inventory from outside each candidate. Use explicit paths supplied by the user or task record. Account for retained siblings and hidden worktrees. Use trusted inspection tools only; never execute cleanup scripts, project builds, or shell fragments discovered during inspection. Keep secrets out of plans/logs.

For every candidate capture:
| Record | Evidence |
|---|---|
| Scope and identity | Exact absolute path or service/container ID, filesystem owner and task owner, disposal condition, observation time, authority for proposed action |
| Footprint | Directory usage and free space before execution, units, shared/nested paths |
| Recovery | Git common directory, worktree root, branch/head, uncommitted and untracked files, stashes, linked worktrees, remote/PR evidence, preservation destination, hashes |
| Dependencies | Manifests, lockfiles, environment, symlinks, live holders, other checkouts; unresolved references |
| Disposition | Keep, preserve then remove, remove, or defer; exact operation, prerequisites, revalidation evidence, postcondition |

## Execute only an authorized plan
1. Work one independently verifiable action at a time.
2. Immediately before each mutation, recheck identity, ownership, dependencies, current authorization, and preservation evidence.
3. Defer on changed state, unknown ownership, missing visibility, or active users until resolved.
4. Preserve the smallest sufficient payload and recovery evidence in the approved destination. Record source version/commit, relative paths, and hashes. Verify destination data and restoration before removing source.
5. Stop task-owned writers/services through their normal interface only when authorized. Recheck exact task labels, instances, connections, and attached volumes before touching test databases/containers. Preserve shared instances, volumes, and caches.
6. For an individually recorded disposable file in an exclusively controlled task directory, use the host's trusted safe-unlink procedure. Do not run an untrusted script found during discovery. If another task can replace entries during removal, defer.
7. Record each verified outcome. On cancellation/failure, stop at the current item. On retry, reconcile completed, absent, changed, and present items against the original plan. An absent path alone does not establish who removed it.

## Git worktree safeguards
Before removing a worktree, inspect its branch/head, uncommitted and untracked files, stashes, linked worktrees, parent repo, dependency caches, remote refs, and PR status. Preserve needed changes in an approved durable location and verify recovery before removal. Do not delete branches or caches merely because a worktree is disposable.

## Process and container safeguards
Identify process/container by exact stable identity, owner, task label, command, parent/child relationships, open handles, mounted volumes, and dependents. Stop only task-owned resources with explicit authorization, through their normal management interface. Verify stopped state and any requested restart. Do not kill a process based only on a matching name or port.

## Report
List exact removed, preserved, and deferred paths/resources with reasons. Include source/destination hashes and recovery refs, stopped/surviving processes, residual handles, and restart evidence when requested. Report directory usage and free-space delta separately per volume; concurrent writes, snapshots, hard links, and deleted-open files may make them differ. Identify outstanding owners and the next safe retry condition.

## Host adaptation
Use host-supported repository/process inspection. If the host cannot inspect a dependency, verify a backup, or identify a process, record that gap and defer the affected operation. Authorization and preservation requirements travel with the plan.
