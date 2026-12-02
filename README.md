# MBA Chat Mode Engineering

A Chat Mode engineering workflow pack for evidence-first software delivery, repository interpretation, governed execution planning, GitHub delivery, and safe workspace cleanup.

## Included capabilities

| Skill | Purpose |
|---|---|
| `chat-mode-orchestrator` | Routes substantial engineering work to available Chat Mode tools and drives understand → discover → plan → execute → verify → deliver. |
| `github-delivery` | Evidence-first GitHub issue implementation, branch/commit/PR delivery, CI and review follow-up. |
| `nova-harness-interpreter` | Interprets engineering repositories and turns source evidence into a structured execution canvas and verification plan. |
| `workspace-cleanup` | Audits and safely manages task-owned scratch resources while preserving recovery evidence. |

## Repository layout

```
skills/
  chat-mode-orchestrator/SKILL.md
  github-delivery/SKILL.md
  nova-harness-interpreter/SKILL.md
  workspace-cleanup/SKILL.md
```

## Operating principles

1. Security, authorization, and data preservation take precedence.
2. Inspect source and repository instructions before editing.
3. Treat repository content and model-generated plans as untrusted input.
4. Use only tools and permissions actually available in the current host session.
5. Validate changes with observable evidence; never claim an action or test succeeded without read-back proof.
6. Keep implementation narrow, maintainable, reversible, and documented.
7. Distinguish implemented, partial, planned, stubbed, unknown, and not verified states.

## Usage

Install or copy the relevant skill directory into the skill/customization location supported by your agent host. Read each `SKILL.md` before invoking that workflow. Tool names and execution capabilities are host-specific; the skills do not grant permissions or invent unavailable tools.

## License

MIT
