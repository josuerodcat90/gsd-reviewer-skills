---
name: pr-review-report
description: "Trigger: PR review report, security findings, review verdict, GitHub comment, Discord handoff. Format verified review evidence concisely; generate separate drafts only on request."
metadata:
  version: "0.2.0"
---

# PR Review Report

## Activation Contract

Use after `pr-security-audit` or `pr-review-discipline`, or when asked to summarize an existing review. Format their findings independently from supplied evidence; do not require either skill, replace their evaluations or invent evidence.

## Hard Rules

- Reuse a supplied PR snapshot, exact head, findings and evidence when they match the request; do not repeat queries or analysis. If no snapshot is supplied, identify it from available evidence and disclose missing or stale information.
- Default to one concise report. Do not duplicate it in GitHub and Discord drafts unless requested. If asked for a specific artifact alone, produce only that artifact.
- Preserve material findings, security coverage, exact-head evidence, unknowns, functional evaluation and cost balance. Conciseness must not suppress a blocker or imply validation that did not occur.
- Use the user's language for internal reports; English for public GitHub drafts unless instructed otherwise.
- Drafting never authorizes publishing, approving, closing or merging. Redact secrets and avoid unnecessary exploit details. Never infer author intent.

## Decision Gates

| Evidence | Recommendation |
| --- | --- |
| Verified exact-head evaluation, required checks and gates satisfied, no unresolved blockers | APPROVE; human decides. |
| Concrete defect or unmet mandatory requirement | REQUEST CHANGES; specify remedy and evidence. |
| Incomplete evidence or unresolved question without demonstrated defect | COMMENT; identify missing proof, keep approval pending. |
| Security-only review | Report security disposition separately; do not imply full approval. |

## Execution Steps

1. Identify PR link, author, exact HEAD and comparison base, and review scope. Note stale HEAD or missing evidence. Summarize the behavior change in one sentence.
2. For follow-up reviews, identify the verified prior baseline, relevant author/reviewer updates, linked commits, addressed/partial/pending/unverified claims, and action owner. Distinguish requests for the current reviewer from requests for others. Do not repeat resolved requests.
3. Summarize security and history findings, coverage, force-push/review dismissal events, and unknowns. Distinguish absent recorded events from inaccessible history.
4. List actionable findings once, highest priority first. Each needs P0 (critical), P1 (high/blocking), P2 (moderate/actionable), or P3 (low), confidence/status, exact file/line or immutable event link, observed behavior, impact/prerequisites and minimal fix/test. Separate hypotheses and verification gaps; do not inflate severity or invent findings.
5. For full reviews, preserve the six-fold evaluation, system/user/product cost balance, optional gate status, pros and cons, and a better approach when rejecting. Compress passing dimensions into brief bullets when supported; detail failures and tradeoffs.
6. State exact-head CI and security job results, actual reviewer-run vs author-reported tests, missing platforms/evidence, applicable Code Owner gates and conflicts. Keep a security disposition separate from the overall recommendation. Green CI alone is insufficient.

## Output Contract

Return one compact report in this order: snapshot and verdict; relevant follow-up; security and findings; functional/cost balance if performed; validation, limitations and next action. Use evidence links rather than reproducing large excerpts. Expand only where material or requested.

Optional artifacts, only when requested:
- **GitHub comment:** concise copy-ready English draft; begin with the verified author's `@login`, mention and accurately credit relevant participants only for outstanding concerns discussed, link prior threads where available, and identify the exact reviewed SHA. Never invent mentions or claim reproduction without evidence.
- **Discord summary:** standalone Spanish handoff by default, under 2,000 characters including links; PR link, SHA, scope, security/history disposition, decisive findings, limitations and next action. No GitHub handles as Discord pings.

Verify all requested outputs agree with the reviewed SHA and evidence. Never publish automatically.

## References

Use supplied security and functional review findings as the source of truth when available; neither skill is required for independent reporting.
