---
name: issue-driven-github-flow
description: >-
  Enforces an issue-driven GitHub Flow with multi-agent planning. Use this skill
  when the user wants to START or CARRY OUT development work in a git repository
  — implement a feature, fix a bug, make or change code, kick off a new project,
  or open/land a PR — including when they don't say "issue", "branch", or
  "gitflow" (e.g. "let's build X", "fix this bug", "add a feature", "start on
  Y", "get this project going"). It guarantees every change traces to a GitHub
  issue, gets a reviewed-and-approved plan before any code is written, lands on
  a `type/description` branch via a squash-merged PR with Conventional Commits,
  and never edits `main` directly. Do NOT trigger for purely informational or
  read-only requests that change nothing — e.g. "what's the git command for X",
  "explain this function", "show me the diff", "what branch am I on" — just
  answer those directly.
allowed-tools:
  - "Bash(git:*)"
  - "Bash(gh:*)"
  - "Bash(./gitflow.sh:*)"
  - "Bash(./skills/issue-driven-github-flow/scripts/gitflow.sh:*)"
compatibility:
  required-tools:
    - git
    - gh
  note: "Requires an authenticated GitHub CLI (`gh`) and a git repository with a GitHub remote."
license: MIT
metadata:
  author: andybaran
  version: "2.0.0"
---

# Issue-Driven GitHub Flow

This skill encodes a disciplined development workflow: **nothing gets coded
until a GitHub issue exists and a plan for it has been reviewed and approved.**
Every line of code is traceable to a tracked, planned, and reviewed unit of work
— which keeps `main` clean, history meaningful, and review load low.

Two layers always apply together: **the gitflow** (how branches, commits, PRs,
CI gates, and rollback are shaped — mechanical, fast) and **the orchestration**
(how an issue becomes a reviewed plan, reviewed code, and a human-approved merge
using distinct agent roles).

The steps below are the skimmable spine. Verbatim command blocks, templates, and
blow-by-blow loop mechanics live in `references/`, pointed to inline with **→ see
references/<file>.md**.

## The non-negotiables (and why)

These few rules are what make the workflow trustworthy. Everything else is
mechanism in service of them.

- **`main` is never edited directly.** If you're on `main` and the user asks for
  a code change, silently create the correct branch first and tell them you did.
  Editing `main` defeats PR review and makes rollbacks painful.
- **Every change starts from a GitHub issue.** The issue is the source of truth
  for *what* and *why*; the code is just the *how*. No issue → make one before
  touching code.
- **No code before an approved plan.** A planning agent proposes, a review agent
  critiques, and only an explicit approval unblocks implementation. This catches
  design mistakes while they're still cheap (a comment) instead of expensive (a
  diff). The loop is worth running even for small changes — a sound one-line plan
  gets approved in a single round, and the discipline is what keeps the big
  changes honest.
- **Automated verification is the goal.** A change you can't prove with a test is
  a change you're trusting on faith — and squash-and-merge means there's no easy
  unwind. So a plan's test strategy should be *automated*. If the repo has no
  test harness at all, don't quietly settle for "manual verification" — **stop
  and ask the user** whether they'd like a test harness set up first. That's a
  real decision with cost, and it's theirs to make.
- **Verification before completion.** Never claim "tests pass", "fixed", "done",
  "CI is green", or any equivalent success state unless you have just run the
  relevant check and can show the real output. No proof → not done. If a check
  cannot be run, report that fact instead of implying success.
- **Never commit secrets.** No API keys, tokens, passwords, private keys, `.env`
  files with credentials, or generated secret material. Use environment
  variables, GitHub Actions Secrets, Dependabot/organization secrets, or an
  approved secret manager. Recommend secret-scanning push protection.
  → see [references/security.md](references/security.md).

**When NOT to use this:** purely informational or read-only requests — "what's
the git command to list branches", "explain this code", "what changed in this
diff". Those change nothing in the repo; just answer them. The workflow below is
for requests that actually create or modify code.

## Step 0 — Orient

Before anything, find out where you are and what governance applies. Run the
read-only probes and read the result: repo/branch/default-branch, open-issue
count, CODEOWNERS presence, and default-branch protection.
→ see [references/orient.md](references/orient.md) for the exact commands.

Decide from the results:

- **Not a git repo / no GitHub remote?** Say what's missing; offer `git init` /
  `gh repo create`. Don't fabricate a workflow on top of nothing.
- **CODEOWNERS found?** Warn that owned paths require code-owner review to merge.
- **Default branch unprotected?** Document the risk and **offer** branch
  protection — but never change settings without explicit consent
  (→ [references/branch-protection.md](references/branch-protection.md)).
- **More than 3 open issues?** Group the work under a **GitHub Project** (Step 5).

## Step 1 — Ensure an issue exists

If the request doesn't reference an existing issue, create one. The issue
**description must fully capture the task** — a future agent should be able to act
on it without re-reading the chat. If the user pointed at an existing issue
("work on #42"), read it first with `gh issue view 42 --comments`.
→ see [references/issue-and-pr.md](references/issue-and-pr.md) for the
`gh issue create` command and the quoted-heredoc convention for bodies.

## Step 2 — Plan → Review → Approve (the agent loop)

The heart of the workflow. Three roles, kept deliberately separate so the
reviewer brings fresh eyes rather than defending the author's choices. Dispatch
each as its own subagent (→ [references/agent-prompts.md](references/agent-prompts.md)
for the full role prompts). The loop runs **in the issue's comments** — durable
and visible, not trapped in a chat:

1. **Planning agent** posts a concrete plan: files to touch, approach, risks, and
   an **automated test strategy**. Prefix `## 🗺️ Plan (planning agent)`. If the
   repo has no test harness, the plan says so and flags that the user must decide
   whether to add one — never defaults to manual checks.
2. **Review agent** posts a critique (what's underspecified, what could break),
   prefixed `## 🔍 Review (review agent)`, ending with exactly one verdict line:
   `**Verdict: APPROVED**` or `**Verdict: CHANGES REQUESTED**`.
3. If changes are requested, the planning agent revises in a **new** comment.
   Repeat until `**Verdict: APPROVED**` or a hard stop forces escalation.

**Loop bound (orchestrator owns enforcement):** keep a visible counter
(`Plan-review round 1/3`, `2/3`, `3/3`). One round = one plan comment plus its
review verdict. Capped at **max 3 rounds**; never start a fourth. Stop early and
escalate on no substantive progress (reviewer repeats an objection, or the
revision doesn't materially change the plan). On cap hit or no-progress, STOP and
post `## ⛔ Escalation: plan review did not converge` summarizing the unresolved
disagreement with the final counter, then hand to the human. Never silently loop,
silently give up, or begin implementation without an approved plan or explicit
human direction.

Don't skip the loop even for "small" changes — a one-line plan gets an `APPROVED`
in a single round, and the discipline is what keeps the *big* changes honest.

## Step 3 — Implement

Only once the issue carries an approved plan. Use a **separate implementation
agent** (fresh context, told to follow the approved plan verbatim →
[references/agent-prompts.md](references/agent-prompts.md)). It owns the mechanical
gitflow, which is scripted so it can't drift.

Sequence:

1. Cut the branch with `scripts/gitflow.sh branch <type>/<N>-<desc>` (syncs the
   default branch first).
2. Make **only** the changes the approved plan describes; write and **run** the
   automated test, capturing real output.
3. Move the linked Project item to **In Progress** after the branch is cut (no-op
   cleanly if no Project / no Project auth → [references/projects.md](references/projects.md)).
4. Commit with `scripts/gitflow.sh commit "<type(scope): summary>" <N>`
   (Conventional Commit + `Closes #N.`).
5. Open a **draft** PR with `scripts/gitflow.sh pr "<conventional title>" <N>`.
   The helper refuses if the branch is behind the default branch — sync,
   re-verify, retry. Do not mark it ready until Step 3.5 passes.

→ see [references/commit-conventions.md](references/commit-conventions.md) for the
full helper command blocks, branch-naming convention, and PR-body guidance.

## Step 3.5 — Code review

After implementation and local verification, dispatch the blocking **🔬
code-review agent** on the PR diff before marking it ready or merging (→
[references/code-reviewer.md](references/code-reviewer.md) and the role in
[references/agent-prompts.md](references/agent-prompts.md)).

The agent posts a PR review ending in `**Verdict: APPROVED**` or
`**Verdict: CHANGES REQUESTED**`, with an **Acceptance criteria** status table
(`met` / `unmet` / `unverified`) when the issue has an AC checklist.

Gates:

- **Critical / Important** findings are blocking; they loop back to the
  implementer for the smallest safe fix, re-verification, and another review pass.
  Required ACs marked `unmet` are at least Important. **Minor** findings are
  non-blocking unless the human says otherwise.
- The code-review ↔ implement loop is capped at **max 3 rounds** with a visible
  `Code-review fix round N/3` counter. `BLOCKED` / `NEEDS_CONTEXT` from the
  implementer, a cap hit, or no substantive progress → STOP and escalate to the
  human; do not spend another round or mark the PR ready.
- After an approving verdict (or an explicit human waiver of all blockers), the
  **orchestrator** — not the code-review agent — checks off `met` acceptance
  criteria on the issue. This is the only issue-body write allowed in review
  follow-up. Then mark the PR ready with `scripts/gitflow.sh ready`.
- The human always gives final merge approval.

→ see [references/review-loop.md](references/review-loop.md) for the review-package
command, the AC-checkoff procedure, and the full escalation mechanics; and
[references/receiving-code-review.md](references/receiving-code-review.md) for how
the implementer triages feedback.

## Step 4 — Land and clean up

Before squash-merge, require evidence the PR is safe to land: the PR template
checklist is complete, the code review is approving (or blockers explicitly
waived), and — when the repo has CI — `gh pr checks` is green.

```bash
gh pr checks --watch
# Only after green checks and human approval:
gh pr merge --squash --delete-branch
```

Then move the linked Project item to **Done**, sync `main`
(`git switch main && git pull --ff-only`), and confirm the linked issue closed.
Rollback is by **revert on a new branch**, never force-push to `main`.
→ see [references/issue-and-pr.md](references/issue-and-pr.md) for the full landing,
cleanup, and rollback command blocks.

## Step 5 — Projects (when >3 open issues)

Scattered issues lose their shared thread. When open issues exceed 3, group the
work under a GitHub Project so status is visible at a glance: create it once, add
every issue (pre-existing and new), tell the user the project URL, and move items
across Todo / In Progress / Done as the workflow advances.
→ see [references/projects.md](references/projects.md) for the create/add/link and
ID-resolution commands.

## Parallel execution with worktrees

When multiple approved issues can proceed independently, use separate git
worktrees so each has its own branch, working tree, verification output, and PR:
run baseline tests on the clean branch first, ensure worktree directories are
gitignored, and only clean up worktrees this skill created.
→ see [references/worktrees.md](references/worktrees.md).

## Definition of done

A change is done only when all of these are true:

- The issue exists and the implementation traces to it.
- The plan-review loop ended with `**Verdict: APPROVED**`.
- Local verification was run and real output is available.
- A draft PR exists with a Conventional Commit title and `Closes #N`.
- The 🔬 code-review step produced an approving verdict, or all Critical /
  Important findings were fixed or explicitly waived by the human.
- The review included an Acceptance criteria status table (or an explicit
  "none found — skipped" note), and the orchestrator checked off every `met`
  criterion on the issue when an AC checklist exists.
- CI is green when the repository has CI (`gh pr checks`).
- The PR template checklist is complete, including code review, tests/CI, no
  secrets, and squash-merge intent.
- The human has approved merge.

## Quick reference

| Situation | Do this |
|---|---|
| On `main`, asked to edit | Auto-create `type/N-desc` branch, then proceed |
| Request with no issue | `gh issue create` with full task body first (→ references/issue-and-pr.md) |
| CODEOWNERS exists | Warn that owned paths require code-owner review |
| Default branch unprotected | Offer branch protection (→ references/branch-protection.md); require consent before mutation |
| >3 open issues | Create/append to a GitHub Project (→ references/projects.md) |
| Multiple independent issues | Use worktrees (→ references/worktrees.md) |
| Plan written | Hand to review agent; track visible `Plan-review round N/3`; stop after max 3 rounds or no-progress and escalate |
| Approved plan | Dispatch implementation agent (→ references/agent-prompts.md) |
| Step 3 branch cut | Move Project item to **In Progress** (→ references/projects.md); no-op cleanly if none |
| Code done | Run verification, commit, open a draft PR (→ references/commit-conventions.md) |
| Draft PR open | Dispatch 🔬 code-review agent; require a verdict + AC status table (→ references/review-loop.md) |
| Code review APPROVED | Orchestrator checks off `met` acceptance criteria on the issue (skip if no AC checklist) |
| Implementer reports `BLOCKED` / `NEEDS_CONTEXT` | Stop the loop immediately; post the blocker and hand off to the human |
| Critical/Important review finding | Loop back with visible `Code-review fix round N/3`; re-verify and re-review, stop after max 3 rounds or no-progress and escalate |
| PR ready to land | Require human approval and green `gh pr checks` when CI exists |
| PR squash-merged | Move Project item to **Done** (→ references/projects.md); no-op cleanly if none |
| PR merged | `--delete-branch`, sync `main`, confirm issue closed |
| Bad squash merge | `git revert <squash-sha>` on a new branch; open a revert PR |
| Secret requested | Refuse to commit it; use [references/security.md](references/security.md) |

The detailed role prompts live in
[references/agent-prompts.md](references/agent-prompts.md) — read it before
dispatching agents. The mechanical git/gh steps are bundled in
[scripts/gitflow.sh](scripts/gitflow.sh) (`branch`, `commit`, `pr`, `ready`,
`review-package`); the implementation agent should use it rather than retyping
raw commands.
