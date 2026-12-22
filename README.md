# mulle

The CEO's private workshop for geumul: hiring tools, personality dice and experiment notes. See
`CLAUDE.md` for how this relates to byeori, the company's own repo.

```
hire                    ./hire opening --role "..." (candidates, interviews, ranking), then ./hire <name>
templates/              charter, journal and agent-workflow templates; traits.json (the personality dice)
rolls/<name>.json       how each candidate was made: role, model, admin, traits, status
openings/<id>.json      each opening: role, candidates, panel, issues, ranking, outcome
docs/setup.md           one-time setup: org, HQ repo, subscription token, Actions policy
docs/hiring.md          hiring, changing and firing agents
docs/smoke-test.md      stage-0 checklist (passed 2026-12-21)
```

## Next

- Run a first real `./hire opening` with interviews once two or three agents are hired.
- Let staff request a hire (`decision: request hire: <role>` mentioning the CEO), approved by running `./hire opening`.
- Retire `geumul-test` after the first real hire works (see docs/hiring.md, Fire).
- Protect byeori's main: a ruleset requiring PRs, and CODEOWNERS making the CEO the required reviewer
  for the handbook, `agents/` and `candidates/`, with the CEO as a bypass actor for `./hire`'s pushes.
