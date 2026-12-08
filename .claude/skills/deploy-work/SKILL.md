---
name: deploy-work
description: Ship reviewed work as far as you say — commit, PR, or a deploy to an environment with preconditions, migrations, flag, smoke test and rollback proven first
argument-hint: "<prd: path | url | text> [commit | pr | <environment>]"
---

# Deploy

**Input**: $ARGUMENTS (the PRD this work was built against — a path, a URL, or already in the conversation, resolved per CLAUDE.md § Inputs — and the target: how far this run goes)

Runs after `/review-work` gave its verdict. The target says where this run stops:

| Target | What this run does | Where it stops |
|---|---|---|
| `commit` | Commits what the review left in the working tree, on the current branch | At the commit. Nothing is pushed |
| `pr` | The above, then pushes the branch and opens the PR against `base_branch` | At the open PR |
| An environment — `staging`, `production`, any name the project has | The above, then, once a person has merged the PR, deploys to that environment by the release plan in PRD §19 | At the deploy record |
| Nothing | Same as `default_env` from CLAUDE.md § Pipeline settings, `staging` if unset | |

Each target includes the ones before it. A step that is already done — the tree is clean, the PR exists, the PR is merged — is detected and skipped, not repeated, so the same command can be run again after the merge to finish the deploy.

This stage never merges a PR. Merging is a person's, under every `autonomy` (CLAUDE.md § Execution boundaries).

Nothing here is advisory. A precondition that fails stops the run; the output says which one.

## Process

1. **Find where the work is.** Mark the stage first: `printf deploy-work > .claude/.stage` (CLAUDE.md § Hooks).

   ```bash
   git status --porcelain                         # anything left to commit
   git branch --show-current
   git log --oneline {base_branch}..HEAD          # what the branch adds
   gh pr list --head {branch} --state all         # no PR, open, or merged
   ```

   Say which steps are already done and which this run will do, given the target.

2. **Review verdict.** Read the review record — `{feature}-review.md` in the `artifacts` directory, same stem as the PRD. This check comes before the commit, the PR, and the deploy alike:
   - No record → stop. `/review-work` has not run.
   - Verdict FAIL → stop.
   - Stale → stop and ask for `/review-work` again. The record is stale when anything changed after it that the review did not see: a commit after the `Reviewed` sha, or a change in the working tree, that touches a file the record does not list as uncommitted. The `artifacts` directory doesn't count, and neither does the commit from step 3 of an earlier run, which holds only the listed files.

3. **Commit.** Skip if the tree is clean. Commit what the review left, on the current branch, in the style `git log` shows for this repo. Stage the files by name — the ones the review record lists, plus this feature's records in the `artifacts` directory — never `git add -A`. A file that holds a secret is not committed; say which one.

   If the current branch is `base_branch` itself, stop and ask: this stage does not create branches or commit to the branch that ships.

   Target `commit` ends here: clear the stage marker and report.

4. **Open the PR.** If one already exists for this branch, push the new commits to it — `git push` — and don't open a second one.

   ```bash
   git push -u origin {branch}
   gh pr create --base {base_branch} --title "{what changed}" --body "{summary}"
   ```

   Body: what changed and why, the validation results table and verdict from the review record, any Medium/Low findings left open, anything the reviewer should look at closely.

   If `base_branch` doesn't exist or there's no remote: stop and set it up with the user. Confirm the target branch name, whether a remote exists and where, and whether they want the branch created now. Don't invent a branching model or push to a remote they didn't name.

   Target `pr` ends here: clear the stage marker and report the PR link.

5. **Wait for the merge.** An environment target needs the PR merged into `base_branch`. Not merged → clear the stage marker, give the PR link, say that the same command finishes the deploy once the PR is merged, and stop. Do not merge it, and do not deploy the branch instead.

6. **Confirm what ships.**

   ```bash
   git fetch --all --tags
   git tag --list '{env}-*' --sort=-creatordate | head -1    # last deploy to this env
   git log --oneline {last-tag}..{base_branch}                # exactly what ships
   gh pr list --state merged --base {base_branch} --limit 10
   ```

   No previous tag means this is the first deploy to that environment — the range is the whole branch. Say so.

   Every commit in the range should trace to a merged PR. One that doesn't is a finding — stop and ask before shipping it.

   Compare against PRD §19. Branch, milestones, ordering, flag name — if what's on the branch differs from the plan, say so before continuing.

7. **Find the deploy mechanism.** CI config, `Makefile`, `package.json` scripts, `Procfile`, Dockerfile, platform CLI, IaC — read what the project actually uses. Don't assume a platform.

   If there isn't one, or the target environment doesn't exist: stop and set it up with the user. Confirm the platform, the environment name, how config gets there, and whether they want it created now. Don't invent a deploy pipeline or pick a host they didn't name.

8. **Preconditions.** Each is pass/fail. One fail stops the deploy.

   | Check | How |
   |---|---|
   | `/review-work` verdict was PASS or PASS WITH NOTES, and not stale | the review record, step 2 |
   | Target env reachable | health endpoint, or the platform's status |
   | Every env var / secret from PRD §19 present in the target env | keys only — never print a value |
   | Migrations backwards-compatible with the code currently running | read each one; a drop or rename before the code stops using it fails |
   | Feature flag exists with the default PRD §19 names | flag provider or config file |
   | Rollback target available | previous tag / image still exists (verified in step 11) |

9. **Migrations.** In the order PRD §19 gives, one at a time. After each: the schema change took effect, and the currently deployed code still responds. Expand, then contract — a destructive migration never ships in the same deploy as the code that stops needing the old shape. Two deploys.

10. **Deploy and smoke test.** Check the gate first — CLAUDE.md § Execution boundaries. Production always waits for a person; other environments wait unless `autonomy` is `auto`. Then use the mechanism from step 7 and follow the rollout PRD §19 chose:
   - **Behind a flag** — deploy flag-off, smoke test, then enable for the cohort the PRD names.
   - **Staged** — one instance / region / percentage at a time, smoke test between each.
   - **All at once** — only if the PRD says so and there's no migration.

   Smoke test = the end-to-end checks in PRD §18 against the target env, plus: health endpoint, one authenticated request, one request through the new code path with the flag on. Capture the output.

11. **Prove the rollback — before the flag goes on.** Actually roll back once (previous image / tag, or flag off) and confirm the app responds. Then roll forward. A rollback that has never been run is a hypothesis.

12. **Tag and record.** Clear the stage marker first: `rm -f .claude/.stage`.

   ```bash
   git tag -a {env}-{YYYY-MM-DD}-{short-sha} -m "{what shipped}"
   git push origin {tag}
   ```

   Write the deploy record in the `artifacts` directory (CLAUDE.md § Artifacts), same stem as the PRD: `user-invite-flow-prd.md` → `user-invite-flow-deploy.md`. A PRD that came from a URL or the conversation has no stem — derive one from its name, kebab-case. It's the input to `/monitor-work`.

13. **Close the worktree.** If this work was built in a POC worktree (`/create-poc --list` shows it as `merged — close me`), invoke `/create-poc --close {name}` — the principal is updated and the worktree, its branch and its port go away. Work that didn't start as a POC has nothing to close.

## Output

Target `commit` or `pr`, or a run that stopped at the merge:

```markdown
# Ship: {Name}

**PRD**: `{the reference as given}` · **Target**: {commit / pr / environment} · **Branch**: `{branch}` · **Date**: {YYYY-MM-DD}

| Step | Result | Details |
|---|---|---|
| Review verdict | ✅/❌ | {PASS / PASS WITH NOTES / FAIL / stale / missing} |
| Commit | ✅/skipped/❌ | `{sha}` — {n files}, or "tree was clean" |
| PR | ✅/skipped/not asked | {link} |
| Merge | waiting/merged/not asked | {who merges; the command to run after} |
```

An environment target that deployed writes the deploy record:

```markdown
# Deploy: {Name}

**PRD**: `{the reference as given}` · **Env**: {environment} · **Tag**: `{tag}` · **Range**: `{from}..{sha}` · **Date**: {YYYY-MM-DD}

| Precondition | Result | Details |
|---|---|---|
| Review verdict | ✅/❌ | {PASS / PASS WITH NOTES / FAIL} |
| Env reachable | ✅/❌ | |
| Config / secrets present | ✅/❌ | {keys only} |
| Migrations backwards-compatible | ✅/❌ | |
| Flag exists, default correct | ✅/❌ | `{flag}` = {default} |
| Rollback proven | ✅/❌ | |

## Migrations run
- `{file}` — {what changed, how it was verified}

## Smoke test
- {check} — ✅/❌

## Flag
`{name}` = {on/off} for {cohort}

## Rollback
- **Previous**: `{tag / image}`
- **Command**: `{exact command}`
- **Data changes one-way?**: {no / yes — which}

## Baseline for /monitor-work
- **Window**: {same length as the first monitoring window, ending at the deploy}
- **Metrics**: {from PRD §3}
```

## Rules

- The target decides where the run stops. Never go past it: `commit` doesn't push, `pr` doesn't deploy.
- No review record, a FAIL, or a stale review means no commit, no PR, and no deploy.
- Never merge a PR, and never deploy a branch that isn't merged.
- No PRD, no deploy. The release plan is the input, not a nice-to-have.
- Never print a secret value. Keys only, and only to confirm presence.
- A destructive migration and the code that stops needing the old shape are two deploys. Always.
- Rollback is proven before the flag goes on, not after something breaks.
- Don't pick an environment, branch, platform, or rollout the PRD didn't name — that's a conversation with the user.
- The deploy, the migration, and the flag flip each pass through the gate in CLAUDE.md § Execution boundaries. Production is always a hard gate.
- A failed precondition means the deploy stops and the output says which one. No "deployed with caveats".
