# Creating the issue and landing the PR

The exact command blocks for the two ends of the workflow: opening the issue
(Step 1) and squash-merging the PR (Step 4). The spine states the gates; this is
the mechanical detail. For the quoted-heredoc convention used below, see
[commit-conventions.md](commit-conventions.md).

## Creating the issue (Step 1)

If the user's request doesn't reference an existing issue, create one. The issue
**description must fully capture the task** — a future agent (or person) should
be able to act on it without re-reading the chat.

```bash
gh issue create --title "<concise imperative title>" --body-file - <<'EOF'
<full task description: context, goal, acceptance criteria>
EOF
```

If the user pointed at an existing issue (e.g. "work on #42"), read it first with
`gh issue view 42 --comments` so you inherit the full context and any prior
discussion.

## Landing and cleanup (Step 4)

Before squash-merge, require evidence that the PR is safe to land:

1. The PR template checklist is complete; see
   [../../../.github/pull_request_template.md](../../../.github/pull_request_template.md).
2. The code-review agent has an approving verdict or every blocking finding has
   an explicit human waiver.
3. If the repository has CI, the checks are green. This repository's CI workflow
   is [../../../.github/workflows/ci.yml](../../../.github/workflows/ci.yml);
   check names are repo-specific, so use `gh pr checks` to read the actual
   current contexts.

```bash
gh pr checks --watch
# Only after green checks and human approval:
gh pr merge --squash --delete-branch
```

Move the linked GitHub Project item to **Done** after the squash merge; use
[projects.md](projects.md) for the ID-resolution recipe, and no-op cleanly if no
Project exists or Project auth is unavailable.

After merge, sync the default branch and confirm the linked issue closed (the
`Closes #N` footer does this automatically on merge). If it didn't, close it with
a comment pointing at the merged PR.

```bash
git switch main && git pull --ff-only
```

## Rollback is by revert, not force-push

If the squash commit must be undone, cut a new branch, run
`git revert <squash-sha>`, verify, and open a revert PR for review. Never
force-push or rewrite `main` to roll back a landed PR.
