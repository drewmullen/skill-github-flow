# Changelog

All notable changes to this skill are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project aims
to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Consumers can pin to an annotated git tag (e.g. `v2.0.0`) as a stable upgrade
target — see the README's "Upgrading / pinning a version" section.

## [2.0.0] - 2026-07-17

This release formally versions the substantial feature work added on top of the
upstream `1.1` baseline and restructures `SKILL.md` for progressive disclosure.

### Changed

- **Slimmed `SKILL.md` into a lean, skimmable spine** (~440 → ~280 lines).
  Verbatim command blocks, message/PR templates, and blow-by-blow loop mechanics
  moved into `references/`, loaded on demand via inline `→ see references/…`
  pointers. No enforced guarantee changed — this is a behavior-preserving
  documentation refactor.
- Reworked the orientation, issue-creation, implementation, code-review, and
  landing steps so each spine step states *what* happens and its gates, with the
  exact commands relocated to reference files.

### Added

- **Progressive-disclosure reference files:** `references/orient.md` (Step 0
  probes), `references/commit-conventions.md` (branch/commit/PR command blocks
  and the quoted-heredoc convention), `references/review-loop.md` (Step 3.5
  mechanics, escalation, and acceptance-criteria checkoff), and
  `references/issue-and-pr.md` (issue creation and PR landing/rollback commands).
- **Acceptance-criteria evaluation and checkoff:** the code-review agent emits a
  `met`/`unmet`/`unverified` status table; the orchestrator checks off `met`
  criteria on the linked issue after an approving verdict.
- **Bounded agent loops:** plan↔review and code-review↔implement are each capped
  at max 3 rounds with a visible counter, a no-progress guard, and mandatory
  human escalation on cap hit, `BLOCKED`, or `NEEDS_CONTEXT`.
- **Automated GitHub Project status transitions** (Todo → In Progress → Done),
  no-op'ing cleanly when no Project or Project auth exists.
- **Core `SKILL.md` skill integration** with agent-neutral, `npx`-distributable
  packaging.
- **Blocking 🔬 code-review agent role** with status codes and
  `references/receiving-code-review.md` triage guidance.
- **Hardened `scripts/gitflow.sh`** — co-author attribution, default-branch sync
  checks, draft-PR-by-default, and the `review-package` subcommand.
- **Repository governance scaffolding:** GitHub Actions CI, a PR template, and
  CODEOWNERS, with Step 0 detection of CODEOWNERS and branch protection.
- **Versioning scaffolding:** semver `version: "2.0.0"` in `SKILL.md`
  frontmatter, this changelog, and README pinning/upgrade guidance.

### Notes

- This skill implements **GitHub Flow** (single `main`, short-lived branches,
  squash-merge via PR), despite the historical repo name.

## [1.1.0] - upstream baseline

- Initial issue-driven GitHub Flow skill from `andybaran/skill-github-flow`
  (frontmatter `version: "1.1"`): issue-first workflow, plan→review→approve
  loop, `type/description` branches, Conventional Commits, squash-merge, and the
  bundled `gitflow.sh` helper.

[2.0.0]: https://github.com/drewmullen/skill-github-flow/releases/tag/v2.0.0
