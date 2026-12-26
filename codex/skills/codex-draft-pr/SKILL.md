---
name: codex-draft-pr
description: Track GitHub repository edits and reverts in a draft PR, mark it ready on request, and sync the local base branch after the user merges. Skip publication for read-only reviews and questions.
---

# Manage a GitHub task in Codex

Use one branch and one PR per independent task. On resuming a session, verify local Git and GitHub state. Follow project instructions, user authorization, and tool permissions. Equivalent GitHub connector operations can replace the gh commands below. Confirm targets separately for each repository.

## Before editing

- Read applicable AGENTS.md files. Inspect `git status -sb`, `git diff`, `git diff --cached`, `git remote -v`, and `git worktree list --porcelain`. Record the starting branch and existing changes. Keep credentials out of output. Leave unrelated files alone, including papers, root configuration, CI, and ignore rules.
- Identify the target repository, writable remote, and base branch. Use the explicit user target or the existing PR base. Otherwise query `gh repo view --json defaultBranchRef`. Fetch the base. Below, BASE denotes its remote-tracking ref and BASE_NAME denotes the branch name.
- Check `gh pr list --state all --head BRANCH` and verify repository, author, state, base, and commits. For forks, distinguish the push destination from the PR target. Ask if the target remains ambiguous.
- Reuse a verified task branch. For new work run `git switch --no-track -c codex/short-task-name BASE`. If Codex assigned a detached HEAD specifically to this task, branch from that commit instead. Never edit directly on a default or shared branch.
- Prefer an isolated worktree for concurrent tasks or unrelated local edits. Follow Codex desktop conventions for worktree location and attachment. Ask if required uncommitted work cannot be isolated safely. Do not automatically stash, clean, or reset.
- Before adding changes to a ready PR for the same task, convert it back to draft and verify the state. Start a new branch and PR for work after a merge.

## Record each turn

1. Run relevant tests and `git diff --check`. Stage only intended files or hunks. Review `git diff --cached` and all outgoing commits for secrets, generated artifacts, unrelated history, and pre-existing user edits. Isolate unrelated staged changes or stop and explain if separation is unsafe.
2. Make at least one commit per turn with actual changes. Split independent changes as appropriate. Include type, scope, and change in the subject. Record rationale, verification, and outstanding issues in the body. Avoid empty commits, history rewrites, and force pushes.
3. After the first commit, run `git push -u REMOTE HEAD:BRANCH`. Check for an existing PR before creating one with `gh pr create --draft --repo OWNER/REPO --base BASE_NAME --head BRANCH --title TITLE --body-file FILE`. Qualify the head with its owner for forks. Follow the PR template and cover purpose, scope, verification, and risks. Attach the PR to the Codex chat using `attach_pull_request` when available.
4. Push later commits to the same destination. Use the PR's Commits tab as the change log. Update scope and verification in the description while preserving human edits. For a requested rollback, compare the merge base with the current upstream base, revert only the requested paths or hunks, and commit the reversal separately.
5. Verify the URL, draft status, base, and head with `gh pr view`. Compare headRefOid with local HEAD. Report the PR link, short SHA, changes, and test results. Keep failing changes in draft. After network or permission errors, check remote state before retrying. If blocked, identify local-only commits and remaining steps, then resume those steps first next turn.

## Hand off for review

Only mark the PR ready when the user explicitly requests it. Fetch again and review `git diff BASE...HEAD`, commits, working tree, tests, and CI. Keep the draft open and explain unresolved failures or scope issues.

Finalize the title and body, remove WIP labels from the title, run `gh pr ready NUMBER`, and verify the result. Share the link and pending checks. Leave merging to the user on GitHub. Never enable auto-merge. Ask the user to confirm once merged.

## Sync after merge

When the user reports a merge or requests a sync, query the original repository and PR number for state, mergedAt, baseRefName, and mergeCommit. Require MERGED. Fetch the base and verify it contains the resulting merge or squash commit.

Use the worktree that has the base branch checked out. If none exists, a clean ordinary checkout for this task may switch back to the base or create it from its remote-tracking ref if missing. Never displace another task or take over a branch checked out elsewhere.

Require a clean target worktree, no Git operation in progress, and a local base that is an ancestor of BASE. Run `git merge --ff-only BASE`. If the branch is ahead or divergent, the worktree is dirty, or the checkout is ambiguous, preserve local state and explain. Verify HEAD equals the remote-tracking SHA. Report path, branch, latest commit, and status. Keep task branches and worktrees unless the user requests cleanup.
