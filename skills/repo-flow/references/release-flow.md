# Release Flow

Use when a project declares release model B or C, or when a task touches a stabilization branch, a release pointer, or a version tag. `<trunk>` is the integration branch (commonly `dev`).

## Terms

- **Trunk** (`<trunk>`): where feature branches merge through PRs.
- **Release pointer** (`main`, `preview`): a branch that only points at a commit. Nobody develops on it and it takes no PRs; it is moved to another commit, and deployments read it to know which version to run. `main` is the live version; `preview` is the build under store review (games).
- **Stabilization branch** (`qa/<YYYYMMDD>`): a frozen branch cut on that date. It takes only fixes cherry-picked from `<trunk>`, so QA tests a version without new features arriving. If two are cut on the same day, add `-2`.
- **Version tag**: an annotated tag `vYYYY.MM.DD.N`, where the date is the release date in the project's local time and N counts the releases on that day, starting at 1 (e.g. `v2026.12.16.3`).

## Versioning

- Generate the version when the build is first delivered outside the team, and tag that commit: at store submission in model C, or at release in model B. Stabilization branches carry no version.
- Builds without a tag (QA builds, rehearsals) are labeled `<commit date>-<7-char commit hash>`, e.g. `20261210-1a2b3c4`.
- Compare versions with `sort -V`, so `v2026.12.16.10` follows `v2026.12.16.9`. Projects usually generate the next version in their release script.
- App stores need a separately increasing integer build number; derive it from the version (e.g. `v2026.12.16.1` → `2026121601`) rather than using the version string.

## Model B: Trunk + Release Pointer

1. Features merge into `<trunk>` and are accepted in the test environment.
2. The user releases an accepted commit on `<trunk>`: create the version tag, then move `main` and push the tag in one push, so neither lands alone and a concurrent release is not overwritten:

   ```bash
   git tag -a v2026.12.16.3 -m "v2026.12.16.3" <commit>
   git push --atomic --force-with-lease=main:<old main> origin <commit>:refs/heads/main refs/tags/v2026.12.16.3
   ```

   Projects usually wrap this in a release script that only the user runs.
3. **Hotfix** when the live version has a bug and `<trunk>` already holds unaccepted work: create `qa/<YYYYMMDD>` from the live version's tag and follow steps 2–4 of model C. After the test environment accepts it, the user releases the fixed commit on the stabilization branch as in step 2, then the branch is deleted as in model C step 6. The project's release script and test environment must accept `qa/*` for this.

## Model C: Trunk + Stabilization Branch + Release Pointers

1. **Cut**: create `qa/<YYYYMMDD>` from a chosen commit on `<trunk>` (or from a live tag for a hotfix) and push it. QA tests this branch in the test environment.
2. **Fix trunk first**: a fix goes through a `fix/<topic>` branch and a PR into `<trunk>` as usual.
3. **Pick**: create `pick/<topic>` from the latest `origin/qa/<YYYYMMDD>`, cherry-pick the fix PR's own commits (not its merge commit) in order with `-x`, so each message records its source, then open a PR into the stabilization branch:

   ```bash
   git switch -c pick/<topic> origin/qa/<YYYYMMDD>
   git cherry-pick -x $(git rev-list --reverse --no-merges <merge commit>^1..<merge commit>^2)
   ```

   The Branch Flow applies to `pick/*` with the stabilization branch in place of `<trunk>`: keep it linear, rebase onto the latest `origin/qa/<YYYYMMDD>` if it advanced, and merge with a merge commit. Stop and report conflicts that need a decision.
4. **Branch-only fix**: only when the code no longer exists on `<trunk>`, open a fix PR directly into the stabilization branch and state in the PR why `<trunk>` does not need it.
5. **Submit and release**: the user tags the commit to submit and moves `preview` to it; after approval, moves `main` to the same commit. `main` and `preview` on the same tag means the reviewed build is live. Without store review, skip `preview`.
6. **Clean up**: once the release is live and tagged, delete the stabilization branch locally and remotely; the tag keeps its history.

Never merge a stabilization branch back into `<trunk>`: every fix reached `<trunk>` first, so merging back only adds duplicate commits.

## Authorization

| Action | Default |
| --- | --- |
| Commit, push, and open a PR on your own `fix/*` or `pick/*` branch | Authorized by starting the work |
| Create or push a stabilization branch | Needs consent |
| Merge a PR into `<trunk>` or a stabilization branch | Needs consent |
| Move `main` or `preview`, create or push a version tag, trigger a production deployment | Not done; list the commands for the user unless a project rule allows it |
| Delete a released stabilization branch | Needs consent |
| Prepare release notes, check which branches contain a commit, check acceptance status | Read-only; no authorization needed |

## Declaring a Model

Projects state the model in their Git instructions, for example:

```markdown
### 發布模型
* 模型 B：主幹 `dev`，發布指標 `main`，版號 `vYYYY.MM.DD.N`。
* 發布由開發者執行 `task release`；AI 不得推送 `main` 或 tag。
```
