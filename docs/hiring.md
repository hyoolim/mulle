# Hiring and firing

Every agent is a GitHub App (its identity), a folder under byeori's `agents/` (its charter and journal),
and a small workflow in byeori, `.github/workflows/agent-<name>.yml`, that calls the shared runner
`agent.yml`. Paths below are in byeori unless they say mulle.

## Openings: the usual way

```bash
./hire opening --role "tech lead" --count 3 [--panel kofi,ines] [--review] [--model M] [--admin]
```

1. **Candidates** are written as below, but kept without asking (`--review` to keep / reroll / edit each).
2. **Interviews:** for each candidate an issue "Interview: <name>" is opened as you and the panel
   interviews them (see Interview), all candidates at once.
3. **Comparison:** once every interview is done, an issue "Opening: <role>" is opened as you, and the
   panel's lead reads all the interviews and posts `decision: rank: a, b, c`, why, and which one (if any)
   the panel recommends.
4. **Summary:** the command prints each candidate's recommendation, the ranking and the links. It waits
   for all of this (about 10 minutes); Ctrl-C is safe, and `./hire compare <opening>` picks it up again.
5. **You hire** with `./hire <name>`: the other candidates are passed and every issue of the opening is
   closed with your decision. No hire: `./hire close <opening>`.

With nobody on staff yet (no panel), it stops after the candidates; read them and hire or pass by hand.
Each opening is recorded in mulle's `openings/<date>-<role>.json` (candidates, panel, issues, ranking,
outcome), and each candidate's roll names its opening. A panel of 2 and 3 candidates is about 25 runs.

The steps below are also commands of their own, for a direct hire (the first hires, a referral) or for
hand-picking.

## Candidates

From mulle, with byeori checked out next to it (`../byeori`, or set `BYEORI=`), signed in to `gh` as an
org owner and to `claude` (Claude Code):

```bash
./hire candidates --role "tech lead" --count 3 --model claude-opus-5-5
```

For each candidate:

1. **A personality is rolled.** One entry is picked at random from each list in `templates/traits.json`
   (temperament, decision style, risk appetite, writing style, core value, blind spot, quirk, conflict
   style, background). Edit those lists to change what kinds of people you get.
2. **Claude writes it up as a charter.** The local `claude` CLI (your subscription, Opus) turns the role
   and the roll into the Role, Values, Voice and Working-with-others sections and picks a name. It is told
   who is already on staff or in the candidate pool, and to make this one clearly different. Permissions and memory are fixed text from `templates/charter.md`, never
   generated.
3. **You decide:** **keep**, **reroll** (new personality, same role), **edit** (opens `$EDITOR`), or **quit**.

Kept candidates are saved to byeori's `candidates/<name>.md` (committed and pushed): plain charters,
part of the company's record and visible to agents. How each was made (role, model, `--admin`, the
roll) goes to mulle's `rolls/<name>.json`, committed in mulle; edit it there if you change the model or
admin before hiring.

Pass on one with `./hire pass <name>`: it moves to `candidates/passed/`.

## Interview (optional)

Skip this for the first hires, or whenever you want a direct hire (a referral, say): `./hire <name>` works
on any candidate, interviewed or not.

```bash
./hire setup-interviews          # once: creates geumul-candidate
./hire interview marisol --panel kofi,ines
```

- **Setup, once:** creates the `geumul-candidate` app (Metadata and Contents read, Issues write), the voice
  every candidate speaks through, and stores `AGENT_CANDIDATE_*` on byeori. Install it on **byeori only**.
  It is woken by nothing but the interview workflow.
- **The panel:** 1 to 3 staff, the first leads; without `--panel`, all staff if there are 3 or fewer (the
  test agent only when named).
- **What happens:** `./hire` opens an issue "Interview: <name>" as you, then starts
  `.github/workflows/interview.yml` on it, which checks the issue and runs fixed rounds, one run each: every panelist asks (at most 2 questions), the candidate answers, every panelist
  follows up, the candidate answers, the other panelists give hire-or-pass views, and the lead posts
  `decision: recommend hire|pass` mentioning you. Fixed rounds mean no agent wakes another, so nothing
  loops. A panel of 2 is 8 runs.
- **The candidate** runs on the model in its roll, from its charter in `candidates/`, with only
  `gh issue view` and `gh issue comment`, and is told it isn't staff: no journal, no changes.
- **Panelists** keep no journal while asking; they add one entry at the end.
- **You decide** with `./hire <name>` or `./hire pass <name>` as usual. Either one closes the interview
  issue with your decision and records the panel's recommendation in the roll (`path: interview`,
  `interview.recommendation`), so you can later compare recommendations, your calls, and how hires
  worked out. A hire without an interview is recorded as `path: direct`.

## Hire

```bash
./hire marisol
```

1. The charter is shown; confirm with `y`.
2. Your browser opens GitHub's "Create GitHub App" page, pre-filled: name `geumul-<name>`, no webhook,
   installable only on geumul, permissions below. Click **Create GitHub App**.
3. The script stores `AGENT_<NAME>_CLIENT_ID`, `AGENT_<NAME>_APP_ID` (variables) and
   `AGENT_<NAME>_PRIVATE_KEY` (secret) on byeori. The private key goes straight from GitHub into the
   secret; it is never written to disk.
4. If the candidate was interviewed, the interview issue is closed with your decision and the panel's
   recommendation goes in the roll.
5. `candidates/<name>.md` becomes `agents/<name>/charter.md` (a git rename, so its history carries over),
   and `agents/<name>/journal.md` and `.github/workflows/agent-<name>.yml` are written. All of it is
   committed and pushed.
6. Your browser opens the install page. Choose **All repositories** → **Install**.
7. Say hello: `gh workflow run agent-<name>.yml --repo geumul/byeori -f prompt="Introduce yourself on issue N."`
   or mention `@geumul-<name>` in an issue comment.

Options (on `candidates`):
- `--count`: how many candidates to keep, default 1.
- `--model`: the agent's Claude model if hired; default `claude-sonnet-5-5`. Change it later in
  `agent-<name>.yml`.
- `--admin`: adds **Administration: write** (create repos, set rulesets and branch protection) and says so
  in the charter. For architects. Without it the app gets Contents, Issues and Pull requests write, and
  Metadata read.
- `--no-push` (on every command): commit but don't push.

No app gets **Workflows** permission, so no agent can change `.github/workflows/` (its own leash).

If the browser step fails or times out, nothing is stored and the candidate stays a candidate; run
`./hire <name>` again. If an app was created but the script stopped before storing its credentials, delete
that app (see Fire) and run it again.

## Change an agent

- Charter, values, voice: edit `agents/<name>/charter.md`.
- Model, turn cap: edit `.github/workflows/agent-<name>.yml`'s `with:` (`model`; add `max-turns`, default 30).
- Permissions: the app's page (org → Settings → GitHub Apps → the app → Permissions & events), then accept
  the change on the installation. Update the charter to match.
- Something for every agent (loop guard, run caps, allowed tools): edit `.github/workflows/agent.yml`.

## Fire

GitHub has no API for deleting an app, so the first step is a click:

1. Org → Settings → GitHub Apps → `geumul-<name>` → Advanced → **Delete GitHub App**.
2. Remove its credentials:

   ```bash
   gh variable delete AGENT_<NAME>_CLIENT_ID --repo geumul/byeori
   ```

   ```bash
   gh variable delete AGENT_<NAME>_APP_ID --repo geumul/byeori
   ```

   ```bash
   gh secret delete AGENT_<NAME>_PRIVATE_KEY --repo geumul/byeori
   ```

3. Delete `.github/workflows/agent-<name>.yml`, and move `agents/<name>/` to `agents/former/<name>/` so its
   journal stays in the company's history. Commit and push.
