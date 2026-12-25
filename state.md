# OBE — State

## Status
- Repo: origin = github.com/dheerajpatel56/PROJECT_B (SHA-1). Branch `main`. Others: `git pull` to sync.
- Project: NBA OBE system (CO/PO/PSO attainment + gap analysis). Real institution rollout; IT has no stack mandate.
- Stack (approved): React+TS (Tailwind, shadcn, ECharts) | FastAPI, SQLAlchemy 2, Alembic | Postgres | openpyxl/pandas, WeasyPrint | Docker+Nginx.
- Plan: local login now, Keycloak-ready. Exam marks = own Postgres schema + DB role.
- Content: no code yet. Next: design doc (docs/superpowers/specs/), then Phase 1 plan.

## File map (1 line per file: purpose)
- CLAUDE.md — permanent rules for all sessions/users.
- state.md — status, file map, action log.
- .claude-flow/policy/state.json — ruflo plugin policy (auto-made, not ours).

## Log (newest last) — `[date] [user] note`
- [2026-12-19] [dj] Set OBE as project folder. Added CLAUDE.md rules + state.md.
- [2026-12-19] [dj] Plugin auth audit. Missing: 21st magic key; animatedwebs, figma, intercom, eng connectors need /mcp sign-in.
- [2026-12-19] [dj] Added `21st` HTTP MCP (user scope). Needs /mcp sign-in + restart. Old `magic` entry still broken; user chose keep.
- [2026-12-19] [dj] `magic` re-added w/ new API_KEY (user scope). Restart to load. Key was pasted in chat → rotate advised.
- [2026-12-19] [dj] magic key rotated by user. git init (main) + origin NBa_OBE linked. Remote empty.
- [2026-12-19] [dj] First commit b6575c4: CLAUDE.md, state.md, .gitignore (.claude-flow/). Not pushed.
- [2026-12-19] [dj] Push failed: remote SHA-256, local SHA-1. User recreating GitHub repo as SHA-1, then push.
- [2026-12-21] [dj] origin → PROJECT_B (SHA-1). NBa_OBE (SHA-256) dropped. CLAUDE.md: sync rule added. Pushed main.
- [2026-12-25] [gk] Analyzed SRS (NBA_CO_Attainment_SRS.md, not in repo). Compared 4 stacks + exam isolation options.
- [2026-12-25] [gk] Approved stack option 3 (React+TS, FastAPI, Postgres). Recorded in Status.
- [2026-12-25] [dj] Pulled gk work. Stack confirmed final. Design doc deferred. dj to add SRS to repo. Next: dj gives order → impl plan only.
