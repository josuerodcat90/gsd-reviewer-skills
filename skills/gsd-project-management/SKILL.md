---
name: gsd-project-management
description: "Trigger: GSD PR queue, review backlog, GitHub Projects board, move PR, reviewer workload, cola de PRs, mover tarjeta. Inspect and update the Gentle Shell Desktop review board with gh."
metadata:
  version: "0.1"
---

# GSD Project Management

## Activation Contract

Use for managing the shared PR review board for `Gentleman-Programming/gentle-shell-gpui`. Do not use for reviewing code itself; use the team's PR review skills for that.

## Hard Rules

- Use the authenticated user's `gh` CLI. Never request, print or store tokens. Project access does not imply repository write access.
- Resolve the project owner, number and reviewer identity from user-approved configuration or the project URL. Do not hardcode a personal project or guess the reviewer from display names.
- Read actual field names, options and IDs. Support reviewer-specific `Status` columns or a separate `Review owner` field; do not silently migrate between layouts.
- Work only on PRs in the configured repository and board. Never change source PRs, post comments, assign GitHub reviewers, approve, close, merge or reopen PRs as part of board management.
- Never impose a fixed PR limit. Distinguish active reviews from PRs waiting for author responses or changes using available evidence. Mark uncertain waiting states as unknown.

## Decision Gates

| Situation | Action |
| --- | --- |
| List or prioritize a queue | Read only; distinguish actionable and waiting items. |
| Take or move a PR explicitly requested by the user | Check current owner, status and PR state; update only the requested project fields. |
| PR already held by another reviewer | Ask before reassigning. |
| PR closed/merged or project state conflicts with GitHub | Report the discrepancy; prefer native lifecycle workflows, not an unsolicited fix. |
| Missing project/column/identity, conflicting state, or insufficient access | Stop and obtain the missing information or permission. |

## Execution Steps

1. Check `gh auth status`, `gh project view NUMBER --owner OWNER` and `gh project field-list NUMBER --owner OWNER --format json`. Use `gh api user --jq .login` to establish account identity when needed.
2. Read items using `gh project item-list NUMBER --owner OWNER --format json --limit N`. Choose a sufficient limit; paginate if needed and disclose incomplete results. Filter by repository, PR number, actual field values and reviewer. Check live PR state with `gh pr view PR --repo Gentleman-Programming/gentle-shell-gpui --json number,title,url,state,isDraft,reviewDecision,updatedAt`.
3. For an authorized move, re-read the item and use `gh project item-edit --id ITEM_ID --project-id PROJECT_ID --field-id FIELD_ID --single-select-option-id OPTION_ID` with discovered IDs. For separate ownership and status fields, update only those explicitly requested. Do not add a missing item without authorization.
4. Re-read the item and verify the resulting field values. On an ambiguous error, inspect the current state before retrying; do not repeat a successful mutation. Leave GitHub PR lifecycle to native workflows.

## Output Contract

Return linked PR numbers, titles, actual states, board positions and waiting reasons if supported. For a move, report the previous and verified new values; flag discrepancies or incomplete verification. Do not claim a review was completed merely because a card moved.

## References

Use the installed CLI's `gh project --help` and subcommand help for version-specific flags. No auxiliary files required.
