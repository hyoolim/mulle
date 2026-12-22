# Setup: the company on GitHub Actions

For the CEO (sole owner of the `geumul` org). About 20 minutes. Afterwards, run `docs/smoke-test.md`.

**Done once.** Steps 2 to 4 (an agent's GitHub App and credentials) are now done for every new agent by
`./hire`; see `docs/hiring.md`. They stay here as the manual reference for what `./hire` does.

Checked against the docs on 2026-12-20:
[Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions),
[claude-code-action setup](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md),
[Registering a GitHub App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app),
[GitHub App auth in Actions](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/making-authenticated-api-requests-with-a-github-app-in-a-github-actions-workflow),
[create-github-app-token](https://github.com/actions/create-github-app-token),
[Permissions required for GitHub Apps](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps).

## 0. Before you start

- You own the `geumul` org, and `gh` is signed in as you (`gh auth status`).
- Claude Code is installed locally, on a Pro, Max, Ultra, Team or Enterprise plan (`claude setup-token` needs one).
- Know your org's plan. On **GitHub Free**:
  - org-level Actions secrets do **not** reach private repos. This guide uses repo-level secrets on `byeori`, which works on any plan.
  - rulesets and branch protection are documented for Team/Enterprise, and push restrictions on Free are public-repo
    only. The smoke test creates a **public** throwaway repo so the ruleset step works on Free. If agents' product
    repos must be private and enforced, plan on GitHub Team.
- Decide whether `byeori` is public or private. Public makes the experiment observable, and keeps Free-plan
  features.

## 1. Create the HQ repo

You create `byeori`; the architects will create product repos later.

```bash
gh repo create geumul/byeori --public --description "Headquarters of geumul, a software company staffed by AI agents"
```

(Use `--private` if you prefer; see step 0.) Don't push the skeleton yet: the agent workflow needs the
secrets from steps 3 to 5 first.

## 2. Register the agent's GitHub App

1. Open **github.com/organizations/geumul/settings/apps/new** (same as: your org → Settings → Developer
   settings → GitHub Apps → New GitHub App).
2. **GitHub App name**: `geumul-test` (34 characters max; the slug becomes the bot login
   `geumul-test[bot]` and the mention `@geumul-test`). If you pick another name, replace `geumul-test` in
   `.github/workflows/agent-test.yml` (now `employee-test.yml`).
3. **Homepage URL**: `https://github.com/geumul`.
4. **Webhook**: untick **Active**. Actions does the triggering; the app needs no webhook.
5. **Repository permissions**:

   | Permission | Access | Why |
   | --- | --- | --- |
   | Administration | Read and write | create repos in the org, set rulesets / branch protection |
   | Contents | Read and write | commits, branches (required by claude-code-action) |
   | Issues | Read and write | comments (required by claude-code-action) |
   | Pull requests | Read and write | PRs, reviews (required by claude-code-action) |
   | Metadata | Read-only | mandatory, preselected |

   Also **Workflows**: Read and write, and **Actions**: Read-only. Only the admin key uses Workflows, and it
   never covers byeori (see docs/hiring.md, What they own).
   Leave Organization and Account permissions at No access.
6. **Where can this GitHub App be installed?** → **Only on this account**.
7. **Create GitHub App**.
8. On the app's page, note the **App ID** and the **Client ID** (`Iv23...`). They are different numbers.
   `create-github-app-token` v3 prefers the Client ID; the App ID is useful later (ruleset bypass actors).
9. **Private keys** → **Generate a private key**. A `.pem` file downloads. Treat it like a password.

## 3. Install the app on the org

App page → **Install App** → `geumul` → **All repositories** → **Install**.

Repos the app creates itself are added to its installation automatically.

## 4. Store the app's credentials in `byeori`

The client ID and app ID aren't secret, so they go in variables; the key is a secret.

```bash
gh variable set AGENT_TEST_CLIENT_ID --repo geumul/byeori --body "Iv23PASTE_CLIENT_ID"
```

```bash
gh variable set AGENT_TEST_APP_ID --repo geumul/byeori --body "PASTE_APP_ID"
```

```bash
gh secret set AGENT_TEST_PRIVATE_KEY --repo geumul/byeori < ~/Downloads/geumul-test.*.private-key.pem
```

Then move the `.pem` into your password manager and delete the download. You can always generate a new key
and revoke the old one on the app page.

Naming: `AGENT_<NAME>_...` per agent, so the roster stays readable when there are a dozen.

## 5. Store your Claude subscription token

```bash
claude setup-token
```

It runs the browser sign-in, prints a **one-year** OAuth token and saves it nowhere. Copy it, then:

```bash
gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo geumul/byeori
```

Paste at the prompt (this keeps it out of shell history). Put a calendar reminder 11 months out to rotate it.

Notes:
- The token draws on **your** subscription's usage. Every agent run counts against your limits; the workflow
  caps each run at 20 minutes and 30 turns.
- If an `ANTHROPIC_API_KEY` secret were ever passed too, it would win over the OAuth token. Don't add one.

## 6. Check the org's Actions policy

Org → Settings → Actions → General:
- If actions are restricted, allow `anthropics/claude-code-action@*` and `actions/*`.
- **Workflow permissions**: "Read repository contents" is enough (the workflow uses the app token for writes).

## 7. Push the skeleton

Then:

```bash
cd ~/code/byeori && git remote add origin git@github.com:geumul/byeori.git && git push -u origin main
```

Workflows on `issue_comment` and `workflow_dispatch` only run from the default branch, so this must land on
`main`.

## Troubleshooting

- **`create-github-app-token` fails**: wrong Client ID (an App ID in the client-id field fails), or the key
  secret was truncated. Re-run `gh secret set ... < key.pem`.
- **The action asks for an OIDC token / `id-token`**: its default auth path uses OIDC. With `github_token`
  passed it shouldn't, but if it does, add `id-token: write` to the workflow's `permissions:`.
- **403 on a REST call**: the response header `X-Accepted-GitHub-Permissions` names the permission it wants.
  Add it on the app page; then accept the new permission on the org's installation page (org → Settings →
  GitHub Apps → geumul-test), or the change doesn't take effect.
- **Comment mentions are ignored**: the mention must be `@geumul-test` as a whole word, by a user with write
  access to the repo. Bot comments are ignored on purpose (loop guard).
