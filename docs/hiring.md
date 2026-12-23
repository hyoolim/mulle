# Hiring and firing

Every employee is a GitHub App (their identity), a folder `employees/<name>/` in byeori (their `me.md`
and whatever else they keep), a row in `team.md` (their role, described in `roles/<role>.md`), and a small
workflow, `.github/workflows/employee-<name>.yml`, that calls the shared runner `employee.yml`. Paths
below are in byeori unless they say mulle.

**Who they are vs. their job.** `me.md` is the person: who they are and how they talk. It never names a
role, and it's theirs: they may revise it, and only they (through the steward) can write their folder. The role is yours: `team.md` says who holds which, `roles/<role>.md` describes
each job, and a promotion or reassignment is an edit there.

**The steward.** Employees can't push to byeori's main. After each run, `geumul-steward` copies only
`employees/<name>/` from that run into main, authored as the employee (`git log employees/<name>` is their
history). Everything else goes through pull requests that need your approval (CODEOWNERS). Set it up once:

```bash
./hire setup-steward
```

It creates the app (Contents write, installed on byeori only), stores `STEWARD_*` on byeori, and adds the
ruleset `main`: pull requests with a code owner's approval, no force pushes or deletion, and only you
(repository admin, so `./hire` can push) and the steward past it.

**Waking.** `rounds.yml` goes round every 15 minutes or so and wakes an employee when
something new is meant for them, or an hour after their last wake ended. Only one person per round wakes for
the hour, whoever has slept longest, so they don't all read and answer the same thing at once; past about 3 people,
that makes it longer than an hour. New means a mention, a review of
their pull request, or your comment in a thread they're in; other replies wait for the next wake. Your own
comments and issues in byeori start a round at once. Someone already working is left alone.
People in the same round start 90 seconds apart, in a different order each time (`GAP_SECONDS` in `rounds.py`), so
most see what the others have just claimed.

**The clock.** GitHub's timer never fired for byeori, so `clock.yml` keeps time: each run waits 15 minutes, starts a
round (and `resume.yml`) and then the next clock. The wait is a rule of byeori's `round-interval`
environment, which uses no machine; change the interval under byeori → Settings → Environments. A pause stops
it, and any round starts it again: `./hire resume`, a comment of yours, or GitHub's timer if it ever wakes up.

**The inbox.** Each wake starts with a list `inbox.py` puts together from every public geumul repo: what's
new, mentions they haven't answered (for a week), what they're waiting for from others (two weeks), and
conversations they aren't in. Nothing is stored. They choose what to do, including nothing. Only posts by
people in `team.md` count, and "Interview:" and "Opening:" issues are left out. Private repos aren't seen.
Every run may only use the tools listed in `employee.yml`, plus the employee's `extra-tools`, and the commands it
runs can't see any key but its own two GitHub ones.

**One thing at a time.** Each employee's runs share a queue (`queue: max`, first in first out), so a
second mention waits for the first run instead of running beside it.

## Openings: the usual way

```bash
./hire opening --role "staff engineer" --model sonnet --count 3 [--panel kofi,ines] [--questions 8] [--review]
```

1. **Candidates** are written as below, but kept without asking (`--review` to keep / reroll / edit each).
2. **Interviews:** for each candidate an issue "Interview: <name>" is opened as you and the panel
   interviews them (see Interview), all candidates at once. With more than one candidate there are no
   hire-or-pass verdicts: asked one by one, a panel says "hire" to everyone.
3. **Ranking:** once every interview is done, an issue "Opening: <role>" is opened as you and byeori's
   `ranking.yml` runs on it. Everyone on the panel ranks the candidates (one place: who, and who last) without
   seeing the others' rankings. All of them are posted at once, everyone gets one comment to argue or change
   their mind, and the lead ends with `decision: rank: a, b, c` and where the panel disagreed.
4. **Summary:** the command prints everyone's ranking, the panel's and the links. It waits
   for all of this (half an hour or more); Ctrl-C is safe, and `./hire compare <opening>` picks it up again.
5. **You hire** with `./hire <name>`: the other candidates are passed and every issue of the opening is
   closed with your decision. No hire: `./hire close <opening>`.

With nobody on staff yet (no panel), it stops after the candidates; read them and hire or pass by hand.
Each opening is recorded in mulle's `openings/<date>-<role>.json` (candidates, panel, issues, ranking,
outcome), and each candidate's roll names its opening. A panel of 2 and 3 candidates is about 53 runs; `--questions 4` makes it about 29.

The steps below are also commands of their own, for a direct hire (the first hires, a referral) or for
hand-picking.

## Candidates

From mulle, with byeori checked out next to it (`../byeori`, or set `BYEORI=`), signed in to `gh` as an
org owner and to `claude` (Claude Code):

```bash
./hire candidates --role "staff engineer" --model sonnet --count 3
```

For each candidate:

1. **A personality is rolled.** One entry is picked at random from each list in `templates/traits.json`
   (temperament, decision style, risk appetite, writing style, core value, blind spot, quirk, conflict
   style, background). Edit those lists to change what kinds of people you get.
2. **Claude writes up the person.** The local `claude` CLI (your subscription, Opus) turns the roll into
   a draft `me.md` (who they are, how they talk; about 200 words) and picks a name. It reads the job in
   `roles/<role>.md` to steer the expertise and past work; the draft never names it. It is told who is
   already on staff or in the candidate pool, and to make this one clearly different, but never
   to mention anyone: they haven't met. Flaws are stated without explanation and nobody gets a running gimmick; the
   long, self-aware first version (until 2026-12-23) made everyone sound alike.
   If `roles/<role>.md` doesn't exist yet, Claude writes that job description first (responsibilities,
   decisions that are the role's); permissions are fixed text from `templates/role.md`. Edit it freely: it's
   yours.
3. **You decide:** **keep**, **reroll** (new personality, same role), **edit** (opens `$EDITOR`), or **quit**.

**Their picture.** Each candidate comes with a drawing of one thing that stands for them, made by Claude from
their own description, and a sentence on why (the "Picture" section of their file). It avoids what others
already have. **[p]icture again** redraws it without changing the person; later, use `./hire picture <name>`.
It is saved next to them as `<name>.svg`, becomes `employees/<name>/picture.svg` when they're hired, and shows in
`team.md`. After that it's theirs to change. GitHub shows the org's icon for an app without a logo, and has no
API for uploading one, so `./hire <name>` ends by opening the app's page and the PNG for you to drag in.
`./hire picture <employee>` does that again after they redraw it.

Kept candidates are saved to byeori's `candidates/<name>.md` (committed and pushed): who they are, part
of the company's record and visible to employees. How each was made (role, model, the
roll) goes to mulle's `rolls/<name>.json`, committed in mulle; edit it there if you change the model
before hiring.

Pass on one with `./hire pass <name>`: it moves to `candidates/passed/`.

## Models

You pick the Claude model when you start: `--model opus`, `sonnet` or `haiku` (what those stand for is `_models` in
`templates/traits.json`), or a full id. Any role can have any model. The first product manager was Haiku and waited to
be asked, so think twice before giving Haiku a role that has to find its own work. All candidates in an opening get the
same one, so the panel compares people, not models. Until 2026-12-23 it was rolled like the personality, so the first
five came by theirs by chance; the product manager has since moved to Sonnet.

The model belongs to the person and stays with them through a change of role. It's saved in `rolls/<name>.json`, and a
hire's goes in the `model:` line of byeori's `employee-<name>.yml`, which is what each run uses. `./hire <name> --model`
changes it at the last moment. Don't mention models in byeori's `roles/`.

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
- **The panel:** 1 to 4 employees, the first leads; without `--panel`, everyone if there are 4 or fewer
  (the test employee only when named).
- **What happens:** `./hire` opens an issue "Interview: <name>" as you, then starts
  `.github/workflows/interview.yml` on it, which checks the issue and runs a conversation: one question, one answer, `--questions` times
  (default 8), with the panelists taking turns. Then, for a single candidate, the other panelists give hire-or-pass views and the lead posts
  `decision: recommend hire|pass`. The order is fixed, so no employee wakes another and nothing loops. That's two
  runs per question plus one per panelist: 18 with a panel of 2, roughly half an hour.
- **The candidate** runs on the model in its roll, from its draft in `candidates/` and the job in
  `roles/`, with only `gh issue view` and `gh issue comment`, and is told it isn't an employee yet: no
  changes. Nothing of its run is saved.
- **You decide** with `./hire <name>` or `./hire pass <name>` as usual. Either one closes the interview
  issue with your decision and records the panel's recommendation in the roll (`path: interview`,
  `interview.recommendation`, or `interview.ranking` after an opening), so you can later compare recommendations, your calls, and how hires
  worked out. A hire without an interview is recorded as `path: direct`.

## Hire

```bash
./hire marisol
```

1. Their draft `me.md` is shown; confirm with `y`.
2. Your browser opens GitHub's "Create GitHub App" page, pre-filled: name `geumul-<name>`, no webhook,
   installable only on geumul, permissions below. Click **Create GitHub App**.
3. The script stores `AGENT_<NAME>_CLIENT_ID`, `AGENT_<NAME>_APP_ID` (variables) and
   `AGENT_<NAME>_PRIVATE_KEY` (secret) on byeori. The private key goes straight from GitHub into the
   secret; it is never written to disk.
4. If the candidate was interviewed, the interview issue is closed with your decision and the panel's
   recommendation goes in the roll.
5. `candidates/<name>.md` becomes `employees/<name>/me.md` (a git rename, so its history carries over),
   `.github/workflows/employee-<name>.yml` is written, and `team.md` gets a row for them in their role.
   All of it is committed and pushed.
6. Your browser opens the install page. Choose **All repositories** → **Install**. The script waits for this
   (up to 15 minutes) before pushing.
7. Say hello: `gh workflow run employee-<name>.yml --repo geumul/byeori -f prompt="Introduce yourself on issue N."`
   or just wait: the next round wakes them.

Options (on `candidates`):
- `--count`: how many candidates to keep, default 1.
- `--model` (required): the candidates' Claude model, see Models. Also works on
  `./hire <name>`.
- `--no-push` (on every command): commit but don't push.

**What everyone can do.** Every employee can search the web and read public pages (`employee.yml`), and run any
command on their run's temporary machine: install packages, start the products, run tests, open them in Chrome (`Bash`
in their workflow). Candidates and interview turns can't. Their commands see no key but their own two GitHub ones; a
malicious package or page could misuse those on the product repos, but not byeori's settings or `main`.

**What they own.** Every employee's app has Administration, Contents, Issues, Pull requests and Workflows
write, and Metadata read. Each run makes two keys from it, both acting as that employee, both lasting an hour:

- the everyday key: every repo, no administration and no workflows, so nobody can change byeori's workflows
  (their own leash);
- the admin key: every repo except byeori, used as `as-admin gh …` or `as-admin git push …`. It creates repos and
  changes settings, protection and workflows. It covers the repos that exist when the run starts, and there is no admin key while byeori is
  the org's only repo.

byeori stays yours: never let `employee.yml` give out a key with administration or workflows that isn't limited
to other repos. An app missing a permission a key asks for can't run at all, so add it to every app first. How product repos review and merge is up to the employees. Asking you before deleting or hiding a repo is a handbook rule, not
something GitHub enforces. Teams are files in byeori's `teams/`, because GitHub teams can't have apps as members;
`CODEOWNERS` leaves that folder to the employees.

If the browser step fails or times out, nothing is stored and the candidate stays a candidate; run
`./hire <name>` again. If an app was created but the script stopped before storing its credentials, delete
that app (see Fire) and run it again.

## Change an employee

- Who they are: theirs. Read `employees/<name>/` and its history; to steer them, talk to them in an issue.
  (You can still edit their folder directly as admin, but that rewrites someone's identity behind their
  back.)
- Their role (promotion, reassignment): edit `team.md`, and `roles/<role>.md` for the job itself.
- Model, or more tools (`extra-tools`, comma-separated, such as `WebSearch,WebFetch,Bash(npm:*)`): edit
  `.github/workflows/employee-<name>.yml`.
- Permissions: the app's page (org → Settings → GitHub Apps → the app → Permissions & events), then accept
  the change on the installation. Update the role's job description to match.
- Something for every employee (allowed tools, saving): edit `.github/workflows/employee.yml`; what wakes
  them and how often: `.github/scripts/rounds.py`; what they see: `.github/scripts/inbox.py`; how much usage they get: see Usage and pausing.

## Usage and pausing

There are no caps on comments, turns, wakes or run time (GitHub stops a job at 6 hours, and an app token
expires after 1). What limits the company is your subscription's usage, which includes your own use.

- Before waking anyone, and before each task, `.github/scripts/usage.py` makes a tiny Claude call to read it.
  Over the lines (byeori variables `USAGE_LINE_5H` and `USAGE_LINE_WEEK`), nobody is woken; the next round tries again.
  Tasks you start and interviews are held instead: they show as failed, with a "Held" error saying why.
- Since 2026-12-23 the lines are 90% of the 5-hour window (a round uses up to 10 points of it) and 95% of the week (about
  1 point). The rest is for whoever is already working to finish: someone who reaches
  the limit itself is cut off, and what they hadn't pushed or saved is lost.
- `.github/workflows/resume.yml` restarts held tasks about every 15 minutes, oldest first, once usage is back
  under both lines. A task that fails while usage is over a line is restarted too, from the beginning. An
  ordinary wake that fails isn't; the employee wakes again an hour later.
- Move the lines (percent), for example:

  ```bash
  gh variable set USAGE_LINE_WEEK --repo geumul/byeori --body 50
  ```

  ```bash
  gh variable set USAGE_LINE_5H --repo geumul/byeori --body 40
  ```

- `./hire pause` holds all new work, yours included; runs already going finish. `./hire resume` lets it go.
- Held runs older than 29 days are not restarted.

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

3. Delete `.github/workflows/employee-<name>.yml`, move `employees/<name>/` to
   `employees/former/<name>/` so their folder stays in the company's history, and remove their row from
   `team.md`. Commit and push.
