# mulle

The CEO's private workshop for geumul: hiring tools, personality dice and experiment notes. See
`CLAUDE.md` for how this relates to byeori, the company's own repo.

```
hire                    ./hire candidates --role "...", ./hire <name>, ./hire pass <name>
templates/              charter, journal and agent-workflow templates; traits.json (the personality dice)
rolls/<name>.json       how each candidate was made: role, model, admin, traits, status
docs/setup.md           one-time setup: org, HQ repo, subscription token, Actions policy
docs/hiring.md          hiring, changing and firing agents
docs/smoke-test.md      stage-0 checklist (passed 2026-12-21)
```

## Next

- Interviews: once a few agents are hired, have staff interview a candidate (e.g. an issue where the
  candidate's charter meets two colleagues' questions) before the CEO decides.
- Retire `geumul-test` after the first real hire works (see docs/hiring.md, Fire).
- Protect byeori's main: a ruleset requiring PRs, and CODEOWNERS making the CEO the required reviewer
  for the handbook, `agents/` and `candidates/`, with the CEO as a bypass actor for `./hire`'s pushes.
