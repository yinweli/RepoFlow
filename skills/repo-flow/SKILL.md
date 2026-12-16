---
name: repo-flow
description: >
  Manage Git branches, scoped commits, pull requests, and safe integration.
  Use when asked to commit, create or update branches, open or merge PRs,
  integrate multiple feature branches in sequence, cherry-pick fixes into a
  QA stabilization branch, or prepare a release.
  Not for writing the code, documents, or specifications being committed.
---

# RepoFlow

Keep Git history focused, changes safe, and integration predictable. The authorization model and branch flow below are the default policy; explicit project Git instructions override them. Take the integration branch name from the project (commonly `dev`); below it is written `<trunk>`.

## Authorization and Safety

- Before changes, check state with one combined command such as `git status -sb && git log --oneline -5`. Check remotes only before a push or PR. Read project Git instructions only if they are not already in context.
- Read-only commands (`status`, `diff`, `log`, `show`, `branch`, `fetch`) need no authorization.
- When the user directs you to start a piece of work, that authorizes, on that work's own feature branch: committing, pushing, opening a PR, and waiting for its checks. It also authorizes rebasing that feature branch, while you created it and it is unmerged, onto `origin/<trunk>` and pushing it with `git push --force-with-lease`. When done, report the PR and the check results.
- Still require the user's explicit consent for: merging any PR (documentation-only PRs included); rebasing, resetting, or force-pushing `<trunk>`; deleting branches; and any other operation that changes `<trunk>` or rewrites its history. Permission to use this skill is not permission to perform these operations.
- Consent to merge a PR includes deleting that PR's own branch, locally and remotely, once it has merged. Deleting any other branch still needs consent.
- Release pointers, version tags, and stabilization branches follow Release Models below.
- A request to commit (e.g. "commit", "提交") authorizes the commit. A request to draft or plan one (e.g. "準備", "整理", "草擬") means listing the files and proposed message only.
- Preserve unrelated changes and untracked files. Do not stage, restore, overwrite, or clean another task's work.
- Use PRs and required reviews/checks when the repository requires them; never bypass branch protection to complete a task.
- If the user requests advice or analysis only, do not modify Git state.

## Commit Rules

- Each commit covers one coherent purpose and includes only relevant files.
- Verify before committing. If verification for these exact changes already ran in this session, report that result instead of rerunning. Report any checks not run or failing.
- Message format: the first line is `Type | 說明`, where Type is English and 說明 is concise Traditional Chinese. Keep 說明 to about 50 characters; it is what `git log --oneline`, PR lists, and release notes show. Put details in a multi-line body. Keep any `Co-Authored-By` trailers the tool requires.
- Default types, with their branch prefixes (projects may add more without changing these meanings):

  | Type | Branch prefix | Use |
  | --- | --- | --- |
  | `Feature` | `feature/` | new features, behavior changes, and dependency upgrades |
  | `Fix` | `fix/` | bug fixes |
  | `Refactor` | `refactor/` | code structure changes that keep external behavior, such as splitting files, renaming, moving, or removing dead code |
  | `Test` | `test/` | test-only changes: unit, integration, or E2E tests and test data, without changing product code |
  | `Design` | `design/` | design documents |
  | `Doc` | `doc/` | other documentation (README, guides, notes) |
  | `Sheet` | `sheet/` | tabular data files, such as game skill or level-up tables |
  | `Tool` | `tool/` | utility scripts, project-specific small tools, and development workflow such as CI, task runners, and AI instruction files (e.g. `CLAUDE.md`) |

- When a commit mixes kinds of change, its main purpose decides the type: a bug fix with its regression test is `Fix`, a feature with its tests is `Feature`, and a refactor that adjusts tests is `Refactor`.
- Use only the types above and any the project defines; do not invent new types. Common mistakes: write `Doc`, not `Docs`; `Feature`, not `Feat`; `Tool`, not `Chore`; `Feature` or `Fix`, not `Style` or `UI`. The same applies to branch prefixes (`doc/`, not `docs/`; `feature/`, not `feat/`).
- Do not amend or rewrite existing commits unless specifically authorized.

## Branch Flow

1. Start each batch of work on a feature branch created from the latest `origin/<trunk>`, named `<prefix>/<topic>`: the prefix of the batch's main commit type from the table above, and a short kebab-case English topic (e.g. `feature/order-query`). Make the changes there and merge back through a PR whose title uses the same `Type | 說明` format.
2. Do not stack branches: never branch off a feature branch whose PR has not merged. Commit review fixes and follow-up changes on the original branch. If a separate branch is unavoidable after the original PR was opened, wait until that PR merges, then branch from `origin/<trunk>`. Branches already stacked are rebased onto `origin/<trunk>` right after the preceding PR merges; read `references/sequential-rebase.md` for the ordered workflow.
3. Keep feature branches linear: never merge `<trunk>` into a feature branch. Checks do not rerun after merging, so if `<trunk>` advanced after the PR's last check, rebase the branch onto the latest `origin/<trunk>`, update the PR with `git push --force-with-lease`, and wait for the checks to pass again.
4. Before merging, confirm with `git log --graph --oneline origin/<trunk>..HEAD` that the branch has no merge commits, and that `git merge-base HEAD origin/<trunk>` equals `origin/<trunk>`.
5. Merge PRs with GitHub's "Create a merge commit" so each batch leaves one merge point on `<trunk>`; do not squash or rebase-merge. Set the merge commit's subject to the PR title and number, so `git log --first-parent` reads as a change list: `gh pr merge <number> --merge --subject "<PR title> (#<number>)"`.
6. Before merging, confirm the PR's checks passed; do not rely on branch protection to block failed checks. If the repository has no CI, run the verification the project designates on the rebased branch and report its result instead.
7. After merging, delete the feature branch locally and remotely, sync local `<trunk>` to `origin/<trunk>`, and run `git fetch --prune`. Finish by confirming with `git branch -a` that only `<trunk>`, the project's release pointers and active stabilization branches, and the current branch remain; if other branches exist, list them and ask before deleting any.

## Release Models

- Projects declare their release model in their Git instructions. With none declared, use model A.
  - **A. Trunk only**: no release branches; the Branch Flow above is all.
  - **B. Trunk + release pointer**: `main` points at the released commit, which carries a version tag. A temporary stabilization branch is used only for hotfixes.
  - **C. Trunk + stabilization branch + release pointers**: QA tests a frozen `qa/<YYYYMMDD>` branch; `preview` (store review) and `main` (live) point at its tagged commits.
- For models B and C, read `references/release-flow.md` before touching a stabilization branch, a release pointer, or a version tag.
- By default, never move a release pointer (`main`, `preview`), create or push a version tag, or trigger a production deployment. List the commands for the user instead. Only an explicit project rule can relax this.

## Rebase Precautions

- Rebase rewrites commit IDs. Never rebase someone else's shared branch or force-update remote history without explicit approval and ownership/coordination. The default authorization covers only your own unmerged feature branch.
- A rebased remote branch may require `--force-with-lease`; never substitute plain `--force`.
- Stop and report conflicts needing a design decision; never silently discard commits or choose a semantic resolution.
- A successful rebase does not imply successful tests or permission to merge or force-push.

## Completion

Scale the report to the task. For a single commit, give the hash and message. For multi-step work, report the branches and commits affected, actions performed, checks/PR status, unresolved conflicts, and pending authorizations. Do not claim CI or merging succeeded unless verified.
