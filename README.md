# mulle

The CEO's private workshop for geumul: hiring tools, personality dice and experiment notes. See
`CLAUDE.md` for how this relates to byeori, the company's own repo.

```
hire                    ./hire opening --role "..." (candidates, interviews, ranking), then ./hire <name>; ./hire pause / resume
templates/              me.md, role.md and employee-workflow templates; traits.json (the dice: personality and model)
rolls/<name>.json       how each candidate was made: role, model, web, traits, status
openings/<id>.json      each opening: role, candidates, panel, issues, ranking, outcome
pictures/               PNGs of employees' pictures for uploading (not in git)
docs/setup.md           one-time setup: org, HQ repo, subscription token, Actions policy
docs/hiring.md          hiring, changing and firing agents
docs/smoke-test.md      stage-0 checklist (passed 2026-12-21)
```

## Next

- Run a first real `./hire opening` with interviews once two or three agents are hired.
- Let staff request a hire (`decision: request hire: <role>` mentioning the CEO), approved by running `./hire opening`.
- Retire `geumul-test` after the first real hire works (see docs/hiring.md, Fire).
- Give roles that build software their own `extra-tools` (tests, package managers): ordinary wakes are
  denied everything not listed. `./hire` only has `--web` so far.
