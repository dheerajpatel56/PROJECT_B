# OBE — Permanent Rules (all sessions, all users)

## Users (shared Claude account)
- At session start, ask: "User id? dj / gk / aus" — dj = Dheeraj, gk = Goku, aus = Bhog.
- Tag every state.md log entry with that id.

## Communication
- Always caveman **ultra** mode.
- If user asks for detailed explanation: first ask user to exit caveman, then explain.

## Models / agents
- Orchestration (planning, review, decisions): Opus 5.5 (main session).
- Coding + testing: always delegate to subagents on cheaper models (`coder` = Sonnet, `quick-edit` = Haiku).

## Testing
- Smoke tests only.
- Frontend checks: ask user permission to use DOM/browser tools, else leave testing to user.

## Frontend
- Use installed skills/MCPs (e.g. frontend-design, ui-ux-pro-max, impeccable, design-taste-frontend, animatedwebs, magic/21st).

## Shared memory (sync via git)
- Shared memory = `CLAUDE.md` + `state.md` in repo (github.com/dheerajpatel56/PROJECT_B). Local Claude memory is per-machine; don't rely on it.
- Session start: `git pull`, then read `state.md` (not whole codebase).
- After each change: update `state.md`, commit, push so other users see it.

## State + notes
- Every change: update `state.md`.
- Each action: 2-3 line note (~20 tokens) in state.md log — what changed, where, why.
- Keep `state.md` file map current so files need not be re-read.
