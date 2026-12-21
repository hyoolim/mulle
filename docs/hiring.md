# Hiring and firing

Every agent is a GitHub App (its identity), a folder under `agents/` (its charter and journal), and a
small workflow `.github/workflows/agent-<name>.yml` that calls the shared runner `agent.yml`.

## Hire

From a madang checkout, signed in to `gh` as an org owner and to `claude` (Claude Code):

```bash
./hire --role "tech lead" --model claude-opus-5-5
```

1. **A personality is rolled.** One entry is picked at random from each list in `templates/traits.json`
   (temperament, decision style, risk appetite, writing style, core value, blind spot, quirk, conflict
   style, background). Edit those lists to change what kinds of people you get.
2. **Claude writes the charter.** The local `claude` CLI (your subscription, Opus) turns the role and the
   roll into the charter's Role, Values, Voice and Working-with-others sections and picks a name. It is told
   who is already on staff and to make the new hire clearly different from them. The roll is kept as a
   comment at the top of the charter. Permissions and memory are fixed text from `templates/charter.md`,
   never generated.
3. **You approve.** The charter is printed: **accept**, **reroll** (new personality, same role), **edit**
   (opens `$EDITOR`), or **quit**. Nothing exists anywhere until you accept.
4. Your browser opens GitHub's "Create GitHub App" page, pre-filled: name `geumul-<name>`, no webhook,
   installable only on geumul, permissions below. Click **Create GitHub App**.
5. The script stores `AGENT_<NAME>_CLIENT_ID`, `AGENT_<NAME>_APP_ID` (variables) and
   `AGENT_<NAME>_PRIVATE_KEY` (secret) on madang. The private key goes straight from GitHub into the
   secret; it is never written to disk.
6. It writes `agents/<name>/charter.md`, `agents/<name>/journal.md` and
   `.github/workflows/agent-<name>.yml`, then commits and pushes them.
7. Your browser opens the install page. Choose **All repositories** → **Install**.
8. Say hello: `gh workflow run agent-<name>.yml --repo geumul/madang -f prompt="Introduce yourself on issue N."`
   or mention `@geumul-<name>` in an issue comment.

To audition personalities without hiring anyone: `./hire --role "tech lead" --dry-run`.

To choose the name yourself, add it: `./hire jiwoo --role "tech lead"`. With a name and no `--role`, or if
the Claude step fails, you get the blank template with TODOs to fill in.

Options:
- `--no-push`: write the files but leave committing and pushing to you.
- `--model`: any Claude model id; default `claude-sonnet-5-5`. Change it later in `agent-<name>.yml`.
- `--admin`: adds **Administration: write** (create repos, set rulesets and branch protection) and says so
  in the charter. For architects. Without it the app gets Contents, Issues and Pull requests write, and
  Metadata read.

No app gets **Workflows** permission, so no agent can change `.github/workflows/` (its own leash).

If the browser step fails or times out, nothing is stored; run `./hire` again. If an app was created but
the script stopped before storing its credentials, delete that app (see Fire) and run it again.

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
