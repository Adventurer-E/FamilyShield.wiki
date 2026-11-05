# One-time GitHub setup (repository admin)

The automation lives in the repo (`.github/`), but a few switches can only be
flipped by the account that owns the repository. Do these once, in order.

## 1. Add your teammates

**Settings → Collaborators → Add people**, with the **Write** role. Everyone who
creates tickets, works on branches or reviews needs this. With it, everyone can
open every ticket, assign it, change the assignee or assign themselves.

## 2. Create the Kanban board

GitHub boards ("Projects") belong to your account, not to the repository.

1. Your profile picture → **Your projects** → **New project** → **Board** template.
   Name it **FamilyShield board**.
2. The board has a **Status** field with columns *Todo / In Progress / Done*.
   Click **⋯** on a column → **Edit details** to rename, and **+** to add, until
   the columns are exactly:

   **Icebox · In progress · Under review · Reviewed · Done**

   (Upper/lower case doesn't matter; the spelling does.)
3. **⋯ (top right) → Settings**:
   - **Manage access**: add your teammates as **Write** (so they can drag cards),
     or set **Visibility: Public**.
4. **⋯ → Workflows**: turn on **Item closed → Done** and **Pull request merged → Done**,
   and turn **off** any workflow that sets other statuses.
5. In the repository, open the **Projects** tab → **Link a project** → choose
   **FamilyShield board**.
6. Note the board's **number** from its address:
   `github.com/users/Adventurer-E/projects/`**`3`**.

## 3. Let the automation move cards

The automation's built-in token can't touch boards (they belong to your
account), so it needs a token of yours.

1. Your profile picture → **Settings → Developer settings → Personal access
   tokens → Tokens (classic) → Generate new token (classic)**.
   - Note: `FamilyShield board automation`
   - Expiration: whatever your team prefers (set a reminder to renew it)
   - Scopes: **`repo`** and **`project`**
2. Copy the token. In the repository: **Settings → Secrets and variables →
   Actions**:
   - **Secrets** tab → **New repository secret**: name `PROJECT_TOKEN`, value = the token
   - **Variables** tab → **New repository variable**: name `PROJECT_NUMBER`, value = the board number from step 2.6
3. **Actions → Tickets → Run workflow** once. It creates the labels and adds
   every open ticket to the board.

Without this step everything still works through labels and commands; only the
board columns won't follow along.

## 3b. Turn on AI wiki updates

After every merge, Claude reads the change and updates the affected wiki pages
(`.github/workflows/wiki-sync.yml`).

1. Create an API key at [platform.claude.com](https://platform.claude.com) (an
   Anthropic account with billing). Each merge is one request; cost depends on
   the size of the change.
2. **Settings → Secrets and variables → Actions → Secrets → New repository
   secret**: name `ANTHROPIC_API_KEY`, value = the key.
3. Optional, **Variables** tab: `WIKI_AI_MODEL` to choose the model (default
   `claude-sonnet-5-5`).

Without the key, merges get a comment saying the wiki update is off; nothing else changes.
To re-run it for a past pull request: **Actions → Wiki sync (AI) → Run workflow** with its number.

## 4. Protect `main` (rules in principle, exceptions allowed)

The team rules (see [Team workflow](Team-workflow#team-rules)) hold **in
principle**: exceptions are allowed in emergencies or for administrators, and
always recorded. Set the ruleset up so it guides people without locking anyone out.

**Settings → Rules → Rulesets → New ruleset → New branch ruleset**:

- Name: `main`, Enforcement: **Active**, Target: **Include default branch**
- **Bypass list → Add bypass → Repository admin**, mode **Always allow**
- ✅ **Require a pull request before merging**
  - Required approvals: **0**. The **Review gate** check enforces the
    reviewer's approval instead, because it understands `/self-approve`
    exceptions and GitHub's own approval count doesn't
  - ✅ Require conversation resolution before merging
- ✅ **Require status checks to pass**: add **Checks** and **Review gate**
- ✅ **Block force pushes** · ✅ **Restrict deletions**

What this does:

| Situation | Result |
| --- | --- |
| Normal work | Ticket branch → pull request → reviewer approves → reviewer merges |
| Assignee also reviewing the work (emergency) | `/self-approve <reason>` on the pull request; the Review gate turns green and the exception is recorded |
| Administrator pushes to `main` or merges early | Allowed. GitHub asks them to confirm the bypass and logs it under **Rules → Insights**; the bot also opens a `rule exception` issue for direct pushes |
| Non-admin needs to push to `main` in an emergency | Blocked by this ruleset. Ask an administrator to push it, or, if your team prefers, also add the **Write** role to the bypass list. Then anyone can bypass after confirming, and every bypass is logged and recorded |

> Prefer no technical guard at all? Leave the ruleset out. The rules stay
> written here, and the bot still records direct pushes, self-approvals and
> merges by non-reviewers.

Also, under **Settings → General → Pull Requests**: ✅ **Automatically delete
head branches**, so merged ticket branches disappear.

## 5. Pages (already done?)

**Settings → Pages → Source: Deploy from a branch → `gh-pages` / `(root)`**.
This serves the live site and the per-pull-request previews.

## What each automation file does

| File | Job |
| --- | --- |
| `.github/workflows/ci.yml` | **Checks**: type-check, tests, automation tests, build |
| `.github/workflows/review-gate.yml` | **Review gate**: passes once the ticket's reviewer approved |
| `.github/workflows/tickets.yml` | Ticket commands, status labels and board column, branch per ticket, review requests, merge reminder, `/self-approve` exceptions, direct-push records, board sync every 10 min |
| `.github/workflows/wiki-sync.yml` | After a merge, Claude updates the affected wiki pages and comments with links |
| `.github/workflows/pages.yml` | Deploys the live site from `main`, and a preview per pull request |
| `.github/scripts/tickets.cjs` | The ticket logic (tested by `tickets.test.cjs`) |
| `.github/scripts/wiki-ai.cjs` | The AI wiki update (tested by `wiki-ai.test.cjs`) |
| `.github/ISSUE_TEMPLATE/task.yml` | The ticket form |
| `.github/pull_request_template.md` | The pull request description template |
