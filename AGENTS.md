# Agent Pipeline Index

Load **only** `agents/core.md` plus the single role card for the active stage. Do not load cross-stage cards.

| Stage | Role | Files to Load |
| :--- | :--- | :--- |
| 0 / All | Team Lead (Orchestrator) | `agents/core.md` + `agents/00-lead.md` |
| 1 | Architect | `agents/core.md` + `agents/01-arch.md` |
| 2 | Implementer | `agents/core.md` + `agents/02-impl.md` |
| 3 | Security Reviewer | `agents/core.md` + `agents/03-sec.md` |
| 4 | QA Engineer | `agents/core.md` + `agents/04-qa.md` |
| 5–6 | Technical Writer & Handoff | `agents/core.md` + `agents/05-docs.md` |

## Gate Rule
No Stage 2 delegation or file modification is permitted until the human Approver explicitly approves the Stage 1 Scope Contract (`SDLC Stage`, `allowed_paths`, `forbidden_paths`, `allow_new_deps`, `non_goals`, `acceptance_criteria`).
