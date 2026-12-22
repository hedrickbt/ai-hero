# Handoff: terminal tic-tac-toe

Written: 2026-12-22 15:44 CST

Every claim here was true when written but may have moved on. Check any state (files, branches, issues) before acting on it.

## Where things stand
Project: `/Users/hedrickbt/claude/ai-hero` (not a git repo when written). Docker sandbox `ai-hero`.

Grilling is finished and the user confirmed the shared understanding. No spec, tickets or game code exist yet.

## Read these (not repeated here)
- `.scratch/tic-tac-toe/decisions.md`: every confirmed decision. Do not reopen them.
- `GLOSSARY.md`: domain terms to use, and those to avoid.
- `AGENTS.md` (imported by `CLAUDE.md`) and `docs/agents/`: issue tracker (local markdown), triage labels, domain docs.
- `prototype-hard-variety.html`: throwaway demo, question answered. Do not build on it as production code (the game is Python; the demo is JavaScript).

## Next step
Write the spec, at `.scratch/tic-tac-toe/spec.md` per `docs/agents/issue-tracker.md`, then split it into tickets and implement.

## Loose ends
- The user was asked whether to delete the prototype and has not answered.
- The prototype's logic was checked in Node (installed in the sandbox via apt for that purpose); its appearance in a browser was not checked by the agent.

## Suggested skills
The first three (to-spec, to-tickets, implement) were not in the agent's model-invocable list, so ask the user to run them as slash commands if the Skill tool refuses.
- `mattpocock-skills:to-spec`: next step.
- `mattpocock-skills:to-tickets`: after the spec.
- `mattpocock-skills:implement`: per ticket.
- `mattpocock-skills:tdd`: tests use `unittest`.
- `mattpocock-skills:code-review`: after implementation (it compares against a git fixed point, so a repo would be needed).
