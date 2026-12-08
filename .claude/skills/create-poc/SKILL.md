---
name: create-poc
description: Build a throwaway proof of concept in its own worktree, on its own port, to see a feature before specifying it — then list, open, sync, graduate into the pipeline, close after deploy, or drop
argument-hint: "<idea: text | path | url | tracker id> | --list | --open <name> | --sync <name> | --graduate <name> | --close <name> | --drop <name>"
---

# POC

**Input**: $ARGUMENTS (the idea to try — pasted text, a path, a URL, or a tracker item, resolved per CLAUDE.md § Inputs — or one of the flags below with the POC's name)

The look-first lane. Some features can't be specified until someone has seen them on screen and changed their mind a few times. A POC is where that happens: fast, visual, steered by the person watching. No PRD, no plan, no review.

What keeps this safe is isolation and a one-way door. A POC lives in its own worktree on its own branch and never reaches the principal by itself. The only way out is `--graduate`, which runs the full pipeline over it.

## The principal and the POCs

- **The principal** is the main checkout — the first row of `git worktree list` — sitting on `base_branch` (CLAUDE.md § Pipeline settings). It is what ships. Nobody builds a POC in it.
- **A POC** is a worktree at `{poc_root}/{repo}-poc-{name}` on branch `poc/{name}`, cut from the principal, with a dev-server port of its own that never changes while the POC exists.
- Any number of POCs can be open at once. They share nothing but the git history: different directory, different branch, different port.

Name, port and purpose are stored in git config, which every worktree shares, so any session can see every POC:

```bash
git config branch.poc/{name}.poc-port {port}
git config branch.poc/{name}.description "{one line: what this POC is trying}"
```

## Create — `/create-poc <idea>`

1. **Mark the stage**: `printf create-poc > .claude/.stage` (CLAUDE.md § Hooks). Resolve the input. Pick the name: kebab-case, names the feature, two to four words — `drill-feedback-animation`, not `poc-2` or `test`.

2. **Check the principal.** `git worktree list`; the main checkout must be on `base_branch`. If it's on anything else, stop and say so — a POC cut from the wrong branch shows the idea on a screen that no longer exists. `git fetch` and note how far the principal is behind its remote; ask before cutting from a stale one.

3. **Cut the worktree.**

   ```bash
   git worktree add -b poc/{name} {poc_root}/{repo}-poc-{name} {base_branch}
   ```

   An existing `poc/{name}` or directory is a stop, not something to overwrite. Pick the lowest free port in `poc_ports` — free means no `branch.*.poc-port` holds it and nothing is listening on it — and record port and description as above.

4. **Make it run.** In the worktree: install dependencies the way the project does, and link or copy the gitignored local config the dev server needs (`.env.local` and the like) from the principal. Never print a value from those files; never commit them. Start the dev server on the POC's port — find the real command in `package.json` scripts, `Makefile`, `Procfile`; don't assume a toolchain — and load the URL to confirm it serves this worktree's code.

5. **Build the first cut.** Smallest thing that shows the idea on screen. Follow the codebase's look and conventions where it costs nothing; skip tests, i18n completeness, edge cases, error paths. Hard-coded data is fine. Commit as you go: `POC: {what changed, as seen on screen}`.

6. **Show it.** Clear the stage marker: `rm -f .claude/.stage`. Give the URL and what to look at. Then iterate on what the person says — each round is edit, look at it yourself in the browser, commit, say what changed.

7. **Keep the decision log.** `{artifacts}/{name}-poc.md` in the worktree, updated every round: what was tried, what the person decided on seeing it, what they rejected and why. One line each. This file, not the code, is what `/create-prd` reads — the code shows what exists, the log shows what was chosen.

## While a POC is open

- **Say where you are.** Every reply that touches a POC starts with one line: `POC {name} · poc/{name} · {url}`. With several open, this is how nobody edits the wrong one.
- **Stay inside it.** Edits go to the POC's worktree only. Something the principal needs right now — a bug found along the way — is a `/hotfix` or the pipeline on the principal, not a commit here.
- **Verify on the POC's URL**, never another port. A change that "isn't showing up" is, first, a check of which worktree that port serves.
- **Never**: open a PR from `poc/*`, merge or cherry-pick `poc/*` into anything, push `poc/*` to a branch that deploys, deploy from it. Pushing `poc/{name}` as a backup is fine.

## `--list` — the board

Run from any worktree. One row per `poc/*` branch and per graduated branch still in a worktree, built from `git worktree list`, the config above, and `git rev-list --left-right --count {base_branch}...{branch}`:

```markdown
| POC | State | Branch | URL | Server | vs principal | Dirty | Last change | Trying |
|---|---|---|---|---|---|---|---|---|
| `drill-feedback-animation` | poc | `poc/drill-feedback-animation` | http://localhost:5201 | up / down | +4 / −0 | no | 2h ago — "confetti on finish" | Feedback on right and wrong answers |
```

State is `poc`, `in pipeline ({stage})`, `PR open`, `merged — close me`. Under the table: the principal's branch and whether it's where it should be, any port held by a branch that no longer exists, and any POC more than `poc_stale` behind the principal.

## `--open <name>`

Start the POC's dev server on its recorded port if it isn't up, confirm the URL serves that worktree, print the header line and the last three entries of the decision log. This is how you walk from one POC to another: `--list` to see them, `--open` to land in one.

## `--sync <name>`

Bring the principal's new commits in: `git merge {base_branch}` inside the POC's worktree, on a clean tree. A conflict is reported with the files — never resolved by guessing, never by dropping the POC's side. Do this before graduating and whenever the board shows the POC far behind.

## `--graduate <name>` — into the pipeline

When the person says the POC is what they want. From here the POC is the *input*, not the deliverable: the pipeline decides what ships.

1. `--sync` first. Tree clean, decision log current.
2. Rename the branch to what the pipeline would have created — `git branch -m poc/{name} {type}/{name}` — so `poc/*` always means "not specified yet". The worktree, port and config move with it.
3. Run the pipeline **in this worktree**, with the worktree as the session's project root (the hooks and the stage marker resolve against it): `/create-prd {artifacts}/{name}-poc.md`. If the current session is rooted elsewhere, give the person the exact directory to open and stop.
4. What each stage does with POC code:
   - `/create-prd` — requirements come from the decision log and the screen, not from how the POC happens to be written. `Source:` is the log's path. Everything the POC skipped — tests, i18n, error paths, security rows, accessibility — is a requirement here, not an afterthought.
   - `/create-plan` — lists every file the POC touched (`git diff {base_branch}...HEAD --stat`) and gives each a verdict: keep, rewrite, or remove. Unlisted POC code doesn't ship. "Not in the plan → not in the diff" applies to code that already exists.
   - `/implement-work` — works on the same branch, on top of the POC commits. A kept file still gets its tests.
   - `/review-work` — reviews the whole branch against `base_branch`, POC commits included.
   - `/deploy-work` — commits, opens the PR from the renamed branch, and deploys once a person has merged it.
5. Every gate in CLAUDE.md § Execution boundaries holds. Graduating skips nothing.

## `--close <name>` — after the deploy

Runs once the PR is merged into `base_branch` and `/deploy-work` has recorded the deploy. The merge is the PR — a person merges it, always. Closing is what makes the principal the only place the work lives:

1. Confirm the branch is fully merged: `git branch --merged {base_branch}` lists it. Not merged → stop; closing never deletes unmerged work.
2. Stop the POC's dev server. In the principal: `git pull --ff-only`.
3. `git worktree remove {path}` (never `--force`: a dirty tree is a stop), `git branch -d {branch}`, `git config --remove-section branch.{branch}`. The port is free again.
4. Report what landed in the principal and print the board.

## `--drop <name>`

The idea didn't survive. This deletes work, so it's a gate under every autonomy level: show the branch's commits and the decision log, say they will be gone, wait for an explicit yes. Then stop the server, `git worktree remove`, `git branch -D`, remove the config section. Offer to keep the decision log in the principal first — a rejected idea with its reasons is worth one file.

## Output

```markdown
## POC: {name}

**Trying**: {one line} · **Branch**: `poc/{name}` · **Worktree**: `{path}` · **URL**: {url} · **Cut from**: `{base_branch}` @ `{sha}`

### This round
- {what changed, as seen on screen} — `{sha}`

### Decided so far
- {decision} — {why}

### Not done (on purpose)
{tests, i18n, error paths, … — what graduation will have to add}
```

## Rules

- A POC is cut from the principal, lives in its own worktree, and keeps one port for life. Never build one in the main checkout.
- `poc/*` never merges, never gets a PR, never deploys. The only way out is `--graduate`.
- Graduating runs the whole pipeline. POC code is a draft the plan rules on file by file, not work already done.
- The decision log is the artifact. A POC without one can't graduate — write it from the commits and confirm it with the person first.
- Header line on every reply. Verify on the POC's own URL.
- Closing requires a merged branch; dropping requires an explicit yes. Never `--force` a worktree away.
- Never print or commit the local config copied into a worktree.
