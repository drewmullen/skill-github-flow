# Branches, commits, and PRs: the mechanical git/gh detail

The spine (SKILL.md Step 3) says *what* happens and in what order. This file
holds the exact command blocks and conventions the implementation agent uses so
they can't drift. Reach for `scripts/gitflow.sh` rather than retyping raw
`git`/`gh` — it validates its inputs (branch name, Conventional Commit) so
mistakes fail fast instead of landing in history.

## The bundled helper, end to end

```bash
SKILL=skills/issue-driven-github-flow

# Branch — syncs the default branch, then cuts type/N-desc off it.
"$SKILL/scripts/gitflow.sh" branch feat/42-add-csv-export

# ... make only the changes the approved plan describes, then write/run tests ...
git add -A

# Commit — Conventional message + "Closes #42." + Copilot co-author trailer.
"$SKILL/scripts/gitflow.sh" commit "feat(export): add CSV export for reports" 42

# PR — fetches origin, refuses if this branch is behind the default branch,
# pushes, and opens a DRAFT PR by default.
"$SKILL/scripts/gitflow.sh" pr "feat(export): add CSV export for reports" 42
```

Subcommands: `branch`, `commit`, `pr`, `ready`, `review-package`.

## Branch naming

Pick `type` (∈ `feat|fix|chore|docs|refactor|test|perf`) to match the work and a
hyphenated description that reads cleanly. Prefer issue-numbered branch names —
they are the durable convention:

- `feat/42-oauth-login`
- `fix/87-null-deref-on-empty-cart`
- `chore/105-bump-deps`

The helper still accepts legacy `type/description`, but `type/N-desc` is
preferred.

## The `pr` subcommand is deliberately conservative

It fetches the remote default branch and **stops if the work branch is behind
it**. Sync with rebase or merge, resolve conflicts, re-run verification, and only
then retry the PR. It opens a **draft** PR; do not mark it ready until the code
review in Step 3.5 is satisfied (`gitflow.sh ready`).

To supply a richer PR body, pass a project-local body file that you delete before
commit (for example `.gitflow-pr-body.md`) rather than writing under `/tmp`.

Before opening the PR, **run the tests** the plan called for and capture the real
output. The PR's test plan should describe a green automated check, not a promise.

## Passing multi-line bodies safely (issues, comments, PR bodies)

Issue bodies, plan/review comments, and PR bodies are markdown full of code
fences, backticks, `$`, and quotes. Always pass them on **stdin via a quoted
heredoc** (`<<'EOF'`) rather than `--body "..."`. The quoted delimiter disables
all shell expansion, so the markdown lands exactly as written; an inline
`--body "..."` lets the shell mangle it or end the string early.

```bash
gh issue create --title "<concise imperative title>" --body-file - <<'EOF'
<full task description: context, goal, acceptance criteria>
EOF
```

The same `--body-file - <<'EOF'` shape applies to `gh issue comment` and
`gh pr review`.
