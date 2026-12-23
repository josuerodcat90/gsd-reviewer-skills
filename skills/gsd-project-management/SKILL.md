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
- Resolve the project owner, number and reviewer identity from user-approved configuration, the project URL or the Engram configuration below. Do not hardcode a personal project or guess the reviewer from display names.
- Read actual field names, options and IDs. Support reviewer-specific `Status` columns or a separate `Review owner` field; do not silently migrate between layouts.
- Work only on PRs in the configured repository and board. Never change source PRs, post comments, assign GitHub reviewers, approve, close, merge or reopen PRs as part of board management.
- Never impose a fixed PR limit. Distinguish active reviews from PRs waiting for author responses or changes using available evidence. Mark uncertain waiting states as unknown.

## Engram Configuration

Before asking for the board or the user's review column, search Engram across all projects. Keep records in their existing project and scope; do not convert them to global-scope memory. Use these stable topic keys and titles:

- `gsd-review-board`: the project board's owner and number (or URL).
- `gsd-review-column:<owner>/<number>:<reviewer-login>`: the review column name for that board and authenticated GitHub login. Use the actual owner, project number and login, not display names. Store only identifiers and names, never credentials or tokens.

Search by the specific topic key with `mem_search` using `all_projects: true`, and read plausible matches in full with `mem_get_observation`. Confirm each record belongs to the GSD review board and, for a column, matches that board and the authenticated GitHub login; do not treat a search snippet or a similar title as a match. If matching records conflict across projects or scopes, ask the user to resolve them rather than guessing or merging them. A board or column explicitly supplied for this request takes precedence; do not silently switch boards based on memory.

If a successful search finds no board, ask the user for its URL or owner and number. Once the board and authenticated reviewer login are known, search for that reviewer's column on that board; if absent, ask for the column. Discover the actual board fields and options and validate the supplied or remembered configuration before using it. If a board or column is stale, inaccessible, ambiguous or conflicts with the user's request, explain the issue and ask for the correct information; never silently select a replacement or move a card. Preserve support for a separate review-owner field: a column alone does not authorize an ownership or status change.

After the user supplies missing or corrected values and they are validated, follow the canonical topic workflow: search across all projects first and read plausible entries in full. Update an unambiguous matching entry with `mem_update` in its existing owning project and scope, preserving still-valid facts; never merge records across projects or scopes. Only when the value is genuinely new, use `mem_save` with the stable topic key in the current project and project scope. Do not create duplicates or overwrite an ambiguous match. If Engram is unavailable, a lookup fails, or a read or write fails, say so; do not treat the failure as absence or claim persistence. Ask for the needed values for the current session, validate them, and proceed only under the existing authorization gates. Never change memory or the board merely because memory is unavailable.

## Decision Gates

| Situation | Action |
| --- | --- |
| List or prioritize a queue | Read only; distinguish actionable and waiting items. |
| Take or move a PR explicitly requested by the user | Check current owner, status and PR state; update only the requested project fields. |
| PR already held by another reviewer | Ask before reassigning. |
| PR closed/merged or project state conflicts with GitHub | Report the discrepancy; prefer native lifecycle workflows, not an unsolicited fix. |
| Missing project/column/identity, conflicting state, or insufficient access | Stop and obtain the missing information or permission. |

## Execution Steps

1. Check `gh auth status` and use `gh api user --jq .login` to establish account identity when needed. Resolve configuration through the Engram workflow above, then check `gh project view NUMBER --owner OWNER` and `gh project field-list NUMBER --owner OWNER --format json --limit N`. Choose a sufficient field limit and disclose incomplete results.
2. Read items using `gh project item-list NUMBER --owner OWNER --format json --limit N`. Choose a sufficient limit; paginate if needed and disclose incomplete results. From the same complete, unfiltered item snapshot, compute both board totals and the subset filtered by repository, PR number, actual field values and reviewer; do not make a second item-list call just for a total. A total from an incomplete snapshot is incomplete, not an exact board total.
3. Obtain live state for each distinct relevant PR. When supported, use `gh api graphql` with a read-only query against `repository(owner:, name:)`, selecting aliased `pullRequest(number:)` fields for multiple validated PR numbers in one request. Select `number`, `title`, `url`, `state`, `isDraft`, `reviewDecision` and `updatedAt` for each PR. Split into batches as needed for request or output limits, covering every PR; do not impose a fixed queue limit. Check command success, GraphQL errors, the repository, every requested alias and PR number, and required fields before treating a result as complete. `reviewDecision` may legitimately be null. Preserve successful results from a partial response; report unresolved PRs as unknown and, when needed and permitted, use `gh pr view PR --repo Gentleman-Programming/gentle-shell-gpui --json number,title,url,state,isDraft,reviewDecision,updatedAt` for only those unresolved PRs. If batching is unsupported, use that read-only fallback for each distinct PR. Never treat missing data or errors as a complete result.
4. Within the current request, reuse successful project, field and item results for the same board and successful live PR results for the same repository and PR; collect all needed fields in one read rather than repeating identical calls. Do not reuse failed or incomplete results as complete, or reuse results across requests. Independent reads may run concurrently when feasible; concurrency must not disguise duplicate work. Do not substitute board data for live PR state.
5. Keep tool output bounded: filter or aggregate at the source while retaining the data, errors and completeness evidence needed for the task. Check the tool's truncation indicator before parsing its output; never parse truncated JSON as complete. If output is truncated, narrow or split the affected read and disclose anything still incomplete. A parse or output error after a successful side effect does not make that side effect fail: inspect state before retrying and never repeat a successful memory write or mutation.
6. For an authorized move, freshly re-read the item and PR state before deciding and use `gh project item-edit --id ITEM_ID --project-id PROJECT_ID --field-id FIELD_ID --single-select-option-id OPTION_ID` with discovered IDs. For separate ownership and status fields, update only those explicitly requested. Do not add a missing item without authorization.
7. After a mutation, freshly re-read the item and verify the resulting field values; do not reuse the pre-mutation snapshot. On an ambiguous error, inspect the current state before retrying; do not repeat a successful mutation. Leave GitHub PR lifecycle to native workflows.

### Batched live PR query

For example, after validating two distinct positive PR numbers, supply them as typed GraphQL variables (not interpolated query text):

```sh
gh api graphql -F first="$PR_NUMBER_1" -F second="$PR_NUMBER_2" -f query='query($first: Int!, $second: Int!) { repository(owner: "Gentleman-Programming", name: "gentle-shell-gpui") { p1: pullRequest(number: $first) { number title url state isDraft reviewDecision updatedAt } p2: pullRequest(number: $second) { number title url state isDraft reviewDecision updatedAt } } }'
```

For larger queues, construct distinct aliases and typed integer variables in bounded batches; process all batches and use a single alias for a remainder. Never insert unvalidated input into query text. An error on an alias or one of its fields makes that PR unresolved; an error on the repository or without an attributable path makes all affected PRs unresolved. A null repository, null PR, missing required field or mismatched number is unresolved, not a closed PR. A present null `reviewDecision` is valid. Do not discard independently verified PRs solely because another alias failed.

## Output Contract

Return linked PR numbers, titles, actual states, board positions and waiting reasons if supported. For a move, report the previous and verified new values; flag discrepancies or incomplete verification. Do not claim a review was completed merely because a card moved.

## References

Use the installed CLI's `gh project --help` and subcommand help for version-specific flags. No auxiliary files required.
