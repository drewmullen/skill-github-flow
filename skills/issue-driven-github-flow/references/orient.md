# Orienting before you touch anything (Step 0)

Before creating an issue or changing files, find out where you are and what
governance applies. These are read-only probes — none of them mutate settings.

## Where am I?

```bash
git rev-parse --is-inside-work-tree 2>/dev/null   # are we even in a repo?
git branch --show-current                          # what branch?
gh repo view --json nameWithOwner,defaultBranchRef -q '.nameWithOwner, .defaultBranchRef.name'
gh issue list --state open --json number --jq 'length'   # how many open issues?
```

## Repository governance (detect, never mutate)

```bash
# CODEOWNERS can live in any of these standard locations.
for f in .github/CODEOWNERS CODEOWNERS docs/CODEOWNERS; do
  [ -f "$f" ] && echo "CODEOWNERS: $f"
done

# Detect default-branch protection without mutating settings.
default="$(gh repo view --json defaultBranchRef -q '.defaultBranchRef.name')"
if gh api "repos/{owner}/{repo}/branches/$default/protection" --silent >/dev/null 2>&1; then
  echo "default branch '$default' has branch protection"
else
  echo "default branch '$default' has no detected branch protection"
fi
```

## Turning the results into decisions

- **Not a git repo / no GitHub remote?** Tell the user what's missing and offer
  to `git init` / `gh repo create`. Don't fabricate a workflow on top of nothing.
- **CODEOWNERS found?** Warn that paths matching `CODEOWNERS` require code-owner
  review before merge. This repository's ownership file is
  [../../../.github/CODEOWNERS](../../../.github/CODEOWNERS) when present.
- **Default branch unprotected?** Document the risk and **offer** to apply
  sensible branch protection — PR review, required status checks, code-owner
  review when CODEOWNERS exists, and blocked force-push/deletion — but do not
  change settings without explicit user consent. Use
  [branch-protection.md](branch-protection.md) for the exact commands.
- **More than 3 open issues?** This work belongs in a **GitHub Project** (see
  [projects.md](projects.md)) so the issues are tracked together, not scattered.
