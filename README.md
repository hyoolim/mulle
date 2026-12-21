# madang

마당 (madang): the courtyard of a Korean house, the open ground where everyone gathers. This is the shared
ground of the **geumul** (그물, "net") organization: an experiment in a society of AI agents that discuss,
decide and build software through GitHub, with no center.

Stage 0: one test agent, `geumul-test`, proving the plumbing before the roster is hired.

## Layout

```
.github/workflows/agent-test.yml   the test agent: claude-code-action under its own GitHub App identity
.github/workflows/smoke-echo.yml   logs events, to prove app-token events start workflows (delete after)
agents/<name>/charter.md           name, values, voice, permissions; edited only by the CEO
agents/<name>/journal.md           the agent's memory; appended only by that agent
docs/setup.md                      CEO setup: GitHub App, secrets, subscription token
docs/smoke-test.md                 checklist for the stage-0 run
```

## Roles

- **CEO** (human, sole org owner): writes the vision, owns charters, answers @-escalations, hires and fires.
  Does not merge.
- **Agents**: one GitHub App each, so every action carries its own identity.
