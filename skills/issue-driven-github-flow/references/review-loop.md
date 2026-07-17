# The code-review loop (Step 3.5 mechanics)

After implementation and local verification, a blocking **🔬 code-review agent**
reviews the PR diff before the PR is marked ready or merged. The spine names the
gates; this file holds the blow-by-blow. See
[code-reviewer.md](code-reviewer.md) for the reviewer prompt template,
[agent-prompts.md](agent-prompts.md) for the role contract, and
[receiving-code-review.md](receiving-code-review.md) for how the implementer
triages feedback.

## Build the review package

```bash
base="$(git merge-base HEAD origin/$(gh repo view --json defaultBranchRef -q '.defaultBranchRef.name'))"
head="$(git rev-parse HEAD)"
skills/issue-driven-github-flow/scripts/gitflow.sh review-package "$base" "$head" .gitflow-review-package.txt
```

`.gitflow-review-package.txt` is scratch review material, not source. Delete it
before any later `git add -A` / commit in the re-review loop, or choose an
explicit output path outside the working tree when your environment provides one.

## The verdict and its acceptance-criteria table

The code-review agent posts a PR review with `**Verdict: APPROVED**` or
`**Verdict: CHANGES REQUESTED**`, including an **Acceptance criteria** status
table (`met` / `unmet` / `unverified`) when the linked issue has a checklist
under a heading such as `## Acceptance criteria`. If the issue has no such
checklist, the review notes that ACs were skipped.

## Blocking rules

- **Critical** or **Important** findings are blocking. They loop back to the
  implementation agent for the smallest safe fix, followed by the relevant
  verification and another code-review pass. Required acceptance criteria marked
  `unmet` are at least Important.
- **Minor** findings are non-blocking unless the human decides otherwise.
- The implementer uses [receiving-code-review.md](receiving-code-review.md) to
  triage feedback rigorously rather than blindly applying suggestions.
- The human gives final merge approval. An agent may prepare the PR, but it does
  not override human approval.

## Loop bound and escalation (orchestrator owns this)

- Track the code-review ↔ implement loop with a visible counter
  (`Code-review fix round 1/3`, `2/3`, `3/3`). One round is one code-review
  verdict plus the implementer's response/fix attempt. The loop is capped at
  **max 3 rounds**; never request a fourth code-review pass for the same
  unresolved Critical/Important findings.
- If the implementation agent reports `BLOCKED` or `NEEDS_CONTEXT`, stop
  immediately and escalate to the human instead of using another round.
- If a round produces no substantive progress, stop early and escalate. Compare
  the latest diff, implementer status, and review against the prior round: an
  implementer making no material edit, or a reviewer repeating the same blocking
  objection against an unchanged diff, is non-convergence. This is substantive
  comparison, not exact text equality.
- On cap hit, `BLOCKED`, `NEEDS_CONTEXT`, or no-progress, STOP and post a concise
  PR comment prefixed, for example, `## ⛔ Escalation: code review did not
  converge`. Summarize unresolved Critical/Important findings or the missing
  context, include the final round counter when applicable, and hand off to the
  human. Do not mark the PR ready until the human resolves or explicitly waives
  the blockers.

## Acceptance-criteria checkoff (orchestrator, after an approving verdict)

After a code-review verdict of `**Verdict: APPROVED**` (or after the human
explicitly waives all blocking findings), the **orchestrator** — not the
code-review agent — updates the linked issue's acceptance-criteria checkboxes:

1. Read the issue body and the review's **Acceptance criteria** table.
2. For each criterion marked `met`, set the matching checklist item to `- [x]`.
3. Leave `unmet` and `unverified` items as `- [ ]`. Never check a box without
   evidence from the review table.
4. If the issue has no Acceptance criteria section, skip and note that in the PR
   or issue comment (no body edit required).
5. Prefer a surgical body edit (only flip the relevant `[ ]` → `[x]` lines). Do
   not rewrite unrelated issue sections.

This is the **only** issue-body write allowed as part of code-review follow-up.
The code-review agent itself stays read-only on the working tree and must not
edit the issue.

## Marking ready

Only after no Critical or Important findings remain — or the human explicitly
waives them on the PR — may the PR be marked ready:

```bash
skills/issue-driven-github-flow/scripts/gitflow.sh ready
```
