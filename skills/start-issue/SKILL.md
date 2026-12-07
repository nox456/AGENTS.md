---
name: start-issue
description: Set up this Claude session to work one issue — confirm it (GitHub or Linear), get its workspace ready, mark it In Progress, then write the PRD through the `planner` subagent (in-session only when the harness has no planner) and leave the hand-off record `/work-issue` requires. By default it creates an isolated worktree on a branch the user already created; when the user explicitly asks to work on `main` ("on main", "in the main checkout", "no worktree"), it runs in place on the default branch in the main checkout instead — clean tree, no branch switching. Use when the user wants to start an issue, work several issues in parallel, or says "start issue 42", "start LIN-123 on feat/x", "set up a worktree for this issue", "work this one on main", "spin up a workspace for this ticket", or invokes /start-issue. Requires a session dedicated to that one issue. Never creates a branch. Stops after the PRD. Does not start a PR review — that is `/start-pr-review`.
---

# Start an issue in a worktree or in place

Puts this session on one issue, ready for `/work-issue`, in one of two places: an isolated
worktree on a branch the user already created (the default), or in place in the main checkout
on the default branch when the user explicitly asks for it. It prevents three failures: work
landing on the default branch without the user choosing it, a branch the user never asked for,
and two issues mixed into one session.

## Ground rules

- **The user owns the branch.** Never create one: no `git branch`, no `git switch -c`, no
  `git checkout -b`, no `git worktree add -b`, and no `EnterWorktree` with `name`, which makes
  its own branch. If the branch is missing, stop and ask the user to create it.
- **The default branch is opt-in, never a fallback.** In-place mode (Step 4) is the only way to
  work on it, and only when the user asked for it in this conversation. Never create a worktree
  on the default branch. Never drift in place because a branch is missing, checked out
  elsewhere, or the change looks small.
- **One session, one issue.** This session belongs to the issue from Step 1 onwards. If it
  already holds work on something else (edited files, another issue, another branch), stop and
  ask the user to open a fresh `claude` session and run `/start-issue` there.
- **Worktrees only through `using-git-worktrees`.** Never run `git worktree add` yourself. That
  skill owns directory choice, the gitignore check, project setup and the baseline tests.
- **In-place mode leaves the checkout alone.** No `git switch`, `checkout`, `stash`, `reset` or
  `clean`, and no branch creation. A tree that is not a clean default branch is a stop, not a
  cleanup job.
- **Name the cost once.** In place, later commits land on the default branch with no isolation.
  Say it in the Step 6 report; the user already chose it, so do not re-ask.

## Workflow

- [ ] Step 1 — Confirm the session is dedicated
- [ ] Step 2 — Resolve the issue
- [ ] Step 3 — Choose the mode
- [ ] Step 4 — Prepare the workspace: worktree or in place
- [ ] Step 5 — Mark the issue In Progress
- [ ] Step 6 — Move in and report
- [ ] Step 7 — Write the PRD through `planner`

---

### Step 1 — Confirm the session is dedicated

Look back over this conversation. If earlier turns edited files, worked another issue, or used
another branch, stop with:

> This session already holds other work. Open a new `claude` session in the repo and run
> `/start-issue <issue> <branch>` there. One session per issue keeps the work apart.

A session that only asked questions or read files counts as fresh.

### Step 2 — Resolve the issue

If the user named no issue, ask for one. Do not infer it from the branch name. Read the issue
to confirm it exists and to get its title:

- **GitHub** (`#42`, `42`, or a URL): `gh issue view <n> --json number,title,state,url`
- **Linear** (`ABC-123` or a URL): use the Linear MCP tools if they are connected. If they are
  not, ask the user to paste the title and keep the ID as they gave it.

If the issue is closed, or the lookup fails, say so and ask before going on.

### Step 3 — Choose the mode

Worktree is the default. In-place mode happens only when the user's own message asks for the
default branch or for no worktree:

| The user's message | Mode |
| --- | --- |
| Names `main`, `master`, or the default branch as the place: "on main", "in the main branch", "in the main checkout", "directly on main", "on the default branch" | In place |
| Asks for no worktree: "no worktree", "just work here", "in place" | In place |
| Names any other branch: "on feat/x", "start 42 on fix/login" | Worktree |
| Names neither | Ask for a branch, and do not offer in-place. If the answer is "just use main", that is the request — use in place |

In place works only on the repo's default branch. If the user names `main` but the default is
another branch, say so before Step 4 rather than checking out anything.

A feature branch that turns out missing or checked out elsewhere stays a stop. Never offer
in-place as the way out of a failed branch check.

### Step 4 — Prepare the workspace: worktree or in place

**Worktree mode.** From the main checkout, check the branch:

```bash
git show-ref --verify --quiet "refs/heads/$BRANCH" && echo local
git show-ref --verify --quiet "refs/remotes/origin/$BRANCH" && echo remote
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null   # default branch, e.g. origin/main
git worktree list --porcelain
```

| Finding | Action |
| --- | --- |
| `$BRANCH` is `main`, `master`, or the default branch | Stop: Step 3 chose worktree, so the user did not ask for the default branch. Ask whether they meant in place or a feature branch. Never create a worktree on it |
| Not local and not remote | Stop. Ask the user to create it (for example `git branch <name> main`) |
| Remote only | Stop. Ask the user to create the local branch (`git branch --track <name> origin/<name>`). `git worktree add` would create one implicitly, and that counts as creating a branch |
| Checked out in the main checkout | Stop. `git worktree add` refuses a branch that is checked out elsewhere. Ask the user to switch the main checkout back to the default branch first. Do not switch it yourself |
| Already checked out in a linked worktree | Do not create another. Give the user its path and tell them to start the session there |
| Local and free | Continue |

Invoke the `using-git-worktrees` skill with the Skill tool and pass these overrides in `args`.
They take precedence over its defaults:

```
Consent is given: create the worktree without asking.
Branch: <BRANCH>. It already exists. Do NOT create a branch.
Skip Step 1a (native tools): EnterWorktree always creates a new branch.
Use Step 1b with the existing branch and no -b:  git worktree add "<location>/<BRANCH>" "<BRANCH>"
Run Steps 2 and 3 (project setup, baseline tests) inside the new worktree.
```

Follow that skill to the end. If it creates the worktree on a branch other than `$BRANCH`,
stop and report it. Never `--force` anything.

**In-place mode.** Run these from the main checkout. There is no worktree to absorb a mistake,
so every check must pass:

| Check | Passes when |
| --- | --- |
| Main checkout, not a linked worktree | `git rev-parse --absolute-git-dir` and `git rev-parse --git-common-dir` resolve (`realpath`) to the same directory |
| On the default branch | `git branch --show-current` equals the default from `git symbolic-ref --short refs/remotes/origin/HEAD` with `origin/` removed, or `main`/`master` when `origin/HEAD` is unset |
| Clean tree | `git status --porcelain` prints nothing |
| No operation in progress | no `MERGE_HEAD`, `CHERRY_PICK_HEAD` or `REVERT_HEAD` (`git rev-parse -q --verify <ref>`), and no `rebase-apply`, `rebase-merge` or `BISECT_LOG` in `$(git rev-parse --absolute-git-dir)` |

If one fails, stop and name it, and what the user has to do: commit or stash their own work,
finish the merge, rebase or revert, or switch back to the default branch (in place works only
there). Do not do any of it for them.

No project setup and no baseline run: the main checkout is already the user's environment. The
report records `Baseline: not run`.

### Step 5 — Mark the issue In Progress

Do this only once the workspace is ready: the worktree exists, or the in-place checks passed.
An earlier stop — a closed issue, a missing branch, a failed check — must leave the tracker
alone.

- **Linear:** set the issue's state to `In Progress` with the Linear MCP tools' `save_issue`
  (`save_issue({ issue: "<ID>", state: "In Progress" })`). If the team named the started state
  differently, use theirs. If the tools are not connected, ask the user to change it and
  continue.
- **GitHub:** an issue has no status of its own; `In Progress` lives on its item in a GitHub
  Project. List the projects that hold the issue:

  ```bash
  repo="<owner>/<repo>"; n=<number>
  gh issue view "$n" -R "$repo" --json projectItems \
    --jq '.projectItems[] | "\(.title) — \(.status.name)"'
  ```

  If exactly one project comes back, resolve its number and set the field:

  ```bash
  owner="${repo%%/*}"; project="<project title>"; url="<issue url>"
  num="$(gh project list --owner "$owner" --format json \
    --jq ".projects[] | select(.title == \"$project\") | .number")"
  gh project item-edit "$num" --owner "$owner" --url "$url" \
    --field Status --value "In Progress"
  ```

  If several come back, stop and ask which one to update. If none come back, the issue has no
  project status: ask whether to continue without one rather than inventing a project, label or
  field. If the project belongs to another owner, the lookup comes back empty — ask for the
  owner. If the edit fails because the field or the option is spelled differently, report the
  project's actual options and ask. Never add a label instead.

### Step 6 — Move in and report

In worktree mode, run every command and file edit in the worktree from now on: `cd` there in
Bash and use absolute paths under it for the Read, Edit and Write tools. The main checkout is
no longer this session's workspace. In-place mode stays where it is: the main checkout is the
workspace, and nothing moves.

Report:

```
Issue:     <ID> — <title> (<url>)
Mode:      worktree | in place on <default branch>
Branch:    <branch>
Workspace: <absolute path>
Status:    <In Progress on the tracker | unchanged, with the reason>
Baseline:  <tests passing | failures | not run — in place on the main checkout>
```

In place, add one line: later commits land on `<default branch>`, with no worktree and no
isolation from the rest of the checkout.

Then, from inside the workspace, write the hand-off record. `/work-issue` refuses to run
without it. In a worktree it goes in the worktree's private git directory; in place it goes in
the main checkout's `.git/`. `git status` never shows it in either mode, and there is one record
per workspace, so a second in-place issue overwrites it:

```bash
jq -n --arg issue "<ID>" --arg tracker "<github|linear>" --arg title "<title>" --arg url "<url>" \
  --arg branch "<BRANCH>" --arg worktree "$(git rev-parse --show-toplevel)" \
  --arg mode "<worktree|in-place>" --arg created "$(date +%F)" \
  '{issue: $issue, tracker: $tracker, title: $title, url: $url, branch: $branch,
    worktree: $worktree, mode: $mode, prd: null, plan: null, created: $created}' \
  > "$(git rev-parse --absolute-git-dir)/start-issue.json"
```

### Step 7 — Write the PRD through `planner`

Still in the workspace — the worktree, or the main checkout in place — the PRD is written by the
`planner` agent: it runs `write-prd` in a fresh context on the planning model, and this session
keeps only its report. When the harness's delegation tool lists no `planner` agent, invoke
`write-prd` here with the Skill tool instead, passing the issue ID, title and URL in `args`, and
say that you fell back. The same fallback applies when `gh issue view` cannot resolve the issue
URL — a Linear issue, for example — because the planner reads issues with `gh` and would return
BLOCKED. Run `write-prd` here and name the reason. A missing planner or a non-GitHub issue is a
fallback, not a stop — unlike a missing verifier under `/work-issue`.

1. **Choose the path.** `write-prd` Step 4 would ask where to save; the agent cannot ask, so ask
   here with `AskUserQuestion`, offering the paths that skill proposes and recommending
   `docs/prd/<YYYY-MM-DD>-<slug>.md` inside the workspace. The answer is an absolute path inside
   the workspace.
2. **Delegate.** Under Claude Code, the Agent tool with `subagent_type: planner`; under OpenCode,
   the `subagent` tool with agent `planner`. Keep the agent ID from the spawn result: answers and
   change requests go back to that agent.

   ```
   Task:      prd
   Issue:     <absolute issue URL>
   PRD:       none
   Worktree:  <absolute path>
   Output:    <absolute path inside Worktree>
   ```

3. **Relay its questions and check its report.**
   - `NEEDS_INPUT — <question · options>` — ask the user with `AskUserQuestion` using those
     options, then `SendMessage` the same agent: `Answer: <question> → <answer>`. The interview
     arrives one question per round; relay every round, and never answer one yourself. Keep each
     settled pair — a fresh delegation needs them.
   - `OK` — show the report unchanged. Confirm `git status --short` lists nothing but `Output:`
     and files the session already had; the agent writes that one path only.
   - `BLOCKED — <reason>` — stop and report it; no PRD exists and the record stays `"prd": null`.
   - The agent cannot be resumed — delegate a new `planner` with the five lines, an `Answers:`
     block holding every `<question> → <answer>` pair settled so far, and the pending `Answer:`
     line; say so. For a review round, use `Change: <request>` instead — the existing `Output:`
     is the draft.
4. **Run the review here.** `Task: prd` stops after `write-prd` Step 5's self-review, so this
   session runs Step 6: read the PRD, post the save path and its section map as that step shows,
   and ask for changes as an open prompt, never with `AskUserQuestion`. Send each round back to
   the same agent as `Change: <request>`; it rewrites the same `Output:` and returns the full
   report again. Re-present the map and repeat until the user gives an explicit yes. Do not paste
   the PRD into the conversation. When you fell back, `write-prd`'s own Step 6 runs instead,
   unchanged.

When the PRD is approved, store its absolute path in the record:

```bash
f="$(git rev-parse --absolute-git-dir)/start-issue.json"
jq --arg prd "<absolute PRD path>" '.prd = $prd' "$f" > "$f.tmp" && mv "$f.tmp" "$f"
```

In place, the PRD is an untracked file in the checkout: name it for the user's next commit.

Then stop, and offer `/work-issue` as the next step. It continues from this record, in this
session or a later one opened in the workspace. In place, its base is the default branch itself,
so its review scope is empty; say so before offering it (see Gotchas). Do not start it, the
implementation plan or any code until the user asks.

## Gotchas

- `EnterWorktree` with `name` creates a new branch under `.claude/worktrees/` from
  `origin/<default>`. That is why Step 4 skips it, even though `using-git-worktrees` prefers it.
- `git worktree add <path> <branch>` with a branch that exists only on `origin` silently creates
  a local tracking branch. Step 4 stops before that happens.
- A user who ran `git checkout -b feat/x` has that branch checked out in the main checkout, and
  `git worktree add` fails with "already checked out". This is the most common case. Catch it in
  Step 4, not from the error.
- Branch names with `/` (`feat/x`) give a nested worktree path (`.worktrees/feat/x`). That is
  expected.
- A GitHub issue has no status outside a Project: `gh project item-edit` edits the project item,
  not the issue, and `gh` needs the `project` token scope to run it (`gh auth refresh -s project`).
- In place gives `/work-issue` nothing to diff. When `HEAD` is the default branch,
  `git merge-base <default> HEAD` returns `HEAD`, so its `git diff <base>...HEAD` scope is empty.
  Warn before offering `/work-issue` from an in-place run; the worktree flow has no such problem.
- In place runs in the user's live checkout. A dirty tree, a merge or a rebase means they are
  mid-work elsewhere. Stop and let them finish; never stash, clean, reset or switch for them.
