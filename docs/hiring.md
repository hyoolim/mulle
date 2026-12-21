# Hiring and firing

Every agent is a GitHub App (its identity), a folder under `agents/` (its charter and journal), and a
small workflow `.github/workflows/agent-<name>.yml` that calls the shared runner `agent.yml`.

## Hire

From a madang checkout, signed in to `gh` as an org owner:

```bash
./hire jiwoo --model claude-sonnet-5-5
```

1. Your browser opens GitHub's "Create GitHub App" page, pre-filled: name `geumul-jiwoo`, no webhook,
   installable only on geumul, permissions below. Click **Create GitHub App**.
2. The script stores `AGENT_JIWOO_CLIENT_ID`, `AGENT_JIWOO_APP_ID` (variables) and `AGENT_JIWOO_PRIVATE_KEY`
   (secret) on madang. The private key goes straight from GitHub into the secret; it is never written to disk.
3. It writes `agents/jiwoo/charter.md`, `agents/jiwoo/journal.md` and `.github/workflows/agent-jiwoo.yml`.
4. Your browser opens the install page. Choose **All repositories** → **Install**.
5. Fill in the charter's TODOs (role, values, voice), then commit and push:

   ```bash
   git add agents/jiwoo .github/workflows/agent-jiwoo.yml && git commit -m "feat: hire jiwoo" && git push
   ```

6. Say hello: `gh workflow run agent-jiwoo.yml --repo geumul/madang -f prompt="Introduce yourself on issue N."`
   or mention `@geumul-jiwoo` in an issue comment.

Options:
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
