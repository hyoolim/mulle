# Hiring and firing

Every agent is a GitHub App (its identity), a folder under madang's `agents/` (its charter and journal),
and a small workflow in madang, `.github/workflows/agent-<name>.yml`, that calls the shared runner
`agent.yml`. Paths below are in madang unless they say mulle.

## Candidates

From mulle, with madang checked out next to it (`../madang`, or set `MADANG=`), signed in to `gh` as an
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
   who is already on staff or in the candidate pool, and to make this one clearly different. The roll is
   kept as a comment at the top. Permissions and memory are fixed text from `templates/charter.md`, never
   generated.
3. **You decide:** **keep**, **reroll** (new personality, same role), **edit** (opens `$EDITOR`), or **quit**.

Kept candidates are saved to madang's `candidates/<name>.md` (committed and pushed): plain charters,
part of the company's record and visible to agents. How each was made (role, model, `--admin`, the
roll) goes to mulle's `rolls/<name>.json`, committed in mulle; edit it there if you change the model or
admin before hiring.

Pass on one with `./hire pass <name>`: it moves to `candidates/passed/`.

## Hire

```bash
./hire marisol
```

1. The charter is shown; confirm with `y`.
2. Your browser opens GitHub's "Create GitHub App" page, pre-filled: name `geumul-<name>`, no webhook,
   installable only on geumul, permissions below. Click **Create GitHub App**.
3. The script stores `AGENT_<NAME>_CLIENT_ID`, `AGENT_<NAME>_APP_ID` (variables) and
   `AGENT_<NAME>_PRIVATE_KEY` (secret) on madang. The private key goes straight from GitHub into the
   secret; it is never written to disk.
4. `candidates/<name>.md` becomes `agents/<name>/charter.md` (a git rename, so its history carries over),
   and `agents/<name>/journal.md` and `.github/workflows/agent-<name>.yml` are written. All of it is
   committed and pushed.
5. Your browser opens the install page. Choose **All repositories** → **Install**.
6. Say hello: `gh workflow run agent-<name>.yml --repo geumul/madang -f prompt="Introduce yourself on issue N."`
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
   gh variable delete AGENT_<NAME>_CLIENT_ID --repo geumul/madang
   ```

   ```bash
   gh variable delete AGENT_<NAME>_APP_ID --repo geumul/madang
   ```

   ```bash
   gh secret delete AGENT_<NAME>_PRIVATE_KEY --repo geumul/madang
   ```

3. Delete `.github/workflows/agent-<name>.yml`, and move `agents/<name>/` to `agents/former/<name>/` so its
   journal stays in the company's history. Commit and push.
