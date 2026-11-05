# How we work as a team

Every piece of work is a **ticket** on the **Kanban board**. A ticket moves
through five columns, mostly by itself:

```
 Icebox ──/start──▶ In progress ──open PR──▶ Under review ──approve──▶ Reviewed ──merge──▶ Done
 (idea)             a branch is created      the reviewer is notified   the reviewer merges   automatic
```

| Column | Means | How a ticket gets there |
| --- | --- | --- |
| **Icebox** | Written down, nobody on it yet | New tickets start here |
| **In progress** | Someone is working on it, on its own **branch** | Comment `/start`, or drag the card. The branch `ticket/<number>-<title>` is created for you |
| **Under review** | A **pull request** is open; the reviewer is asked to look | Opening a (non-draft) pull request from the ticket's branch. GitHub notifies the reviewer |
| **Reviewed** | The reviewer approved | The reviewer clicks **Approve**. Requesting changes sends it back to In progress |
| **Done** | Merged into `main` and live | The reviewer merges. The ticket closes itself |

## Roles

| Role | Who | Does |
| --- | --- | --- |
| **Assignee** | Whoever is assigned to the ticket: set when it's created, or later | Writes the change on the ticket's branch and opens the pull request |
| **Reviewer** | Named on the ticket | Reads the pull request, asks for changes or approves, **then merges it** |

**Who created a ticket doesn't matter.** Everyone can open every ticket, assign
it, change the assignee or assign themselves. A ticket can start unassigned and
pick up an assignee whenever someone takes it.

### Team rules

These are rules **in principle**. GitHub doesn't hard-block the exceptions, but every exception is recorded with a reason.

| Rule | Exception, only in an emergency or other extenuating circumstances, or as a repository administrator |
| --- | --- |
| **The reviewer is not the assignee.** Someone other than the person doing the work reviews it. (Who wrote the ticket or opened the pull request doesn't matter) | The assignee-reviewer comments `/self-approve <reason>` on the pull request. The reason is posted on the pull request, which gets the `rule exception` label, and the Review gate turns green |
| **Work happens on branches; nobody pushes to `main` directly.** Every change goes ticket → branch → pull request → review | Push to `main` directly. The bot opens a `rule exception` issue listing the commits, assigned to you: reply with the reason, then close it. If it was a mistake, revert it through a normal ticket |
| **The ticket's reviewer merges** | Someone else merges. The bot labels the pull request `merge rule broken` and leaves a reminder |

## Step by step

### 1. Create a ticket

**Issues → New issue → Task.** Describe *What and why*, then pick an
**Assignee** and a **Reviewer** from the lists, or leave them on **Nobody yet
(decide later)**. Anyone can set or change them later. The bot adds the
ticket to the board in **Icebox** and replies with the list of commands.

> Someone missing from the lists? See [GitHub setup](GitHub-setup#1-add-your-teammates).

### 2. Pick it up

On the ticket, comment:

```
/start
```

You're assigned (if nobody was; to take over from someone, comment `/reassign me`),
the card moves to **In progress**, and the bot replies with your branch name. On your computer:

```bash
git fetch origin
git switch ticket/12-show-last-payment-date     # the name from the bot's comment
```

> No reviewer yet? Ask someone, or they can comment `/reviewer me` themselves.

### 3. Make the change

Please always make changes on a branch. Refrain from making changes directly on `main`!

Use the [screen guides](Screen-by-screen) to find the files. Save your work
often with commits:

```bash
git add .
git commit -m "Show the last payment date on Repay"
```

When you believe the ticket is almost done, or you want to check your result visually on a deployed version, run

```bash
git push
```
This will trigger a PR (pull request, as described in 4.) and a deployment.

Run `npm run check` before the next step.

### 4. Open a pull request

On GitHub, a yellow banner offers **Compare & pull request** for your branch.
Click it, fill in the template (keep the `Closes #12` line), and click
**Create pull request**.

- The ticket moves to **Under review**, and the reviewer gets a GitHub
  notification (and an email, depending on their settings).
- **Not ready yet?** Choose **Create draft pull request** instead. The ticket
  stays **In progress** until you click **Ready for review**.
- A preview link of the app with your change appears as a comment. Share it!

### 5. Review (reviewer)

Open the pull request → **Files changed**. Leave comments on lines, try the
preview link, then **Review changes** →

- **Request changes**: the ticket goes back to **In progress** and the assignee is told.
- **Approve**: the ticket moves to **Reviewed**.

> **Opened the pull request yourself?** GitHub hides the Approve button from
> whoever opened a pull request. Comment **`/approve`** on the pull request
> instead; it counts exactly the same. Both kinds of approval only count for the
> latest commit, so new commits need a fresh approval.

### 6. Merge (reviewer)

When **Checks** and **Review gate** are green, the reviewer clicks **Merge pull
request** (squash is fine). The ticket moves to **Done**, closes itself, the
branch is deleted, and the live site updates a couple of minutes later.

> **Only the ticket's reviewer merges.** GitHub can't enforce *which* person
> clicks the button, so if someone else merges, the bot labels the pull request
> `merge rule broken` and leaves a friendly reminder.

## Ticket commands

Write these as a comment on the **ticket** (not on the pull request):

| Command | Does |
| --- | --- |
| `/start` | Move to In progress, assign you if nobody is, create the branch |
| `/assign me` · `/assign @ann` | Add an assignee (or use **Assignees** on the right) |
| `/reassign @ann` · `/reassign me` | Hand the ticket to someone else (replaces the current assignee) |
| `/unassign me` · `/unassign @ann` | Remove an assignee |
| `/review` or `/reviewer me` | Make yourself the reviewer |
| `/reviewer @ann` | Add a reviewer (several: `/reviewer @ann @bo`) |
| `/reviewer remove @ann` · `/reviewer clear` | Remove a reviewer, or all |
| `/status icebox` (or `in progress`, `under review`, `reviewed`) | Set the column by hand |
| `/help` | List the commands |

On a **pull request** (exceptions only, see [Team rules](#team-rules)):

| Command | Does |
| --- | --- |
| `/approve` | The ticket's reviewer approves (same as the Approve button). Doesn't count if the reviewer is also the assignee |
| `/self-approve <reason>` | Records a self-review exception and opens the Review gate. Only for a reviewer who is also the assignee, or for an administrator. The reason is required |

Reviewers are shown at the bottom of the ticket, in the 🤖 line the bot maintains.

## The board

**Projects → FamilyShield board** (link at the top of the repo's **Projects**
tab). You can drag cards between columns too. The bot catches up within 10
minutes and does the same things the commands do (e.g. dragging to In
progress creates the branch). Labels like `status: in progress` on the ticket
always match the column.

## What the checks require before merging

- **Checks** passed (types, tests, build: see [Testing](Testing-and-checks)), and
- **Review gate** passed: a reviewer who isn't the assignee approved the
  **latest** commit (Approve button or `/approve`), or a `/self-approve`
  exception was recorded, and nobody on the ticket's reviewer list has
  requested changes.
- New commits after an approval need a fresh approval.

Repository administrators can bypass these checks, and GitHub logs every bypass.
See [Team rules](#team-rules) for when that's acceptable.
