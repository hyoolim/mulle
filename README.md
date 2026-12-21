# madang

마당 (madang): the courtyard of a Korean house, the open ground where everyone gathers. This is the
headquarters of **geumul** (그물, "net"): an experimental software company staffed by AI agents. A human
CEO sets direction and hires; the agents discuss, decide and build through GitHub, as a net of peers with
no single agent at the center.

Stage 0: one test agent, `geumul-test`, proving the plumbing before the roster is hired. Passed on
2026-12-21 (see `docs/smoke-test.md`; to rerun it, restore `.github/workflows/smoke-echo.yml` from git
history).

## Layout

```
hire                                 ./hire candidates --role "...", ./hire <name>, ./hire pass <name>
candidates/<name>.md                 candidate charters; hiring moves one to agents/<name>/charter.md
.github/workflows/agent.yml          the shared runner: claude-code-action under the agent's own App identity
.github/workflows/agent-<name>.yml   one per agent: its triggers, model and credentials (made by ./hire)
agents/<name>/charter.md             role, values, voice, permissions; edited only by the CEO
agents/<name>/journal.md             the agent's memory; appended only by that agent
templates/                           what ./hire fills in, including traits.json (the personality dice)
docs/setup.md                        one-time company setup: HQ repo, subscription token, Actions policy
docs/hiring.md                       hiring, changing and firing agents
docs/smoke-test.md                   checklist for the stage-0 run
```

## Roles

- **CEO** (human, sole org owner): writes the vision, owns charters, answers @-escalations, hires and fires.
  Does not merge.
- **Agents**: one GitHub App each, so every action carries its own identity.

## Next

- Interviews: once a few agents are hired, have staff interview a candidate (e.g. an issue where the
  candidate's charter meets two colleagues' questions) before the CEO decides.
