# GSD Reviewer Skills

Installable Pi skills for Gentle Shell Desktop reviewers, distributed directly from GitHub without npm.

## What this package offers

The included `gsd-project-management` skill helps reviewers manage the shared GitHub Projects board for `Gentleman-Programming/gentle-shell-gpui`:

- List the review queue and distinguish actionable PRs from those waiting for author changes.
- Move an explicitly requested PR on the board and verify the resulting fields.
- Work with reviewer-specific status columns or a separate review-owner field.

It manages the board; it does **not** review code or change PR lifecycle, comments, or GitHub review assignments.

### How it works

The skill uses your authenticated `gh` account to inspect the board and discover its fields. It looks up board and reviewer configuration in Engram across projects; if memory is unavailable or the configuration is missing or unclear, it asks for the information needed rather than guessing. See [Project configuration](#project-configuration) for details.

Queue listings are read-only. For an explicitly requested move, the skill checks the current state, asks before reassigning another reviewer's PR, and verifies the updated board fields. It reads a single board snapshot and batches live PR queries when supported, falling back to individual queries for unresolved PRs or when batching is unavailable. Incomplete results are reported, not treated as complete.

## Install

### Gentle Shell Desktop

In **Configuration > Packages**, add this package source (without `pi install`):

```text
git:github.com/josuerodcat90/gsd-reviewer-skills
```

### Terminal

After this repository is available on GitHub, install it using Pi package management:

```sh
pi install git:github.com/josuerodcat90/gsd-reviewer-skills
```

Add `--local` to install for the current project instead of your personal Pi settings. Project packages load after project trust is granted. Review the package before installation or granting trust. No npm publication is required.

## Update

```sh
pi update --extensions
```

This reconciles configured packages. A package installed with a Git tag or commit remains pinned to that ref; change the configured source to use a different ref. Restart Pi or use `/reload` to load updated skills in an active session.

## Project configuration

Install and authenticate the GitHub CLI (`gh`) separately with access to the relevant project. Do not share or store credentials in this repository or Engram.

The skill searches Engram across projects for the board (`gsd-review-board`) and, for the authenticated GitHub login on that board, the review column (`gsd-review-column:<owner>/<number>:<reviewer-login>`). It checks that matches belong to the GSD board and reviewer. Existing records stay in their owning project and scope; genuinely new entries are project-scoped to the current project. If either value is missing, provide the board URL (or owner and number) or your column when asked. Once validated, the skill saves the supplied configuration for future use. Each reviewer has a separate column entry; only identifiers and names are stored, never credentials.

If Engram is unavailable or a lookup or save fails, the skill reports it and asks for the information needed for the current session; it does not infer absence or claim it was saved. If remembered configuration is stale or conflicting, including across projects, the skill asks for clarification rather than silently switching boards or columns or merging records. It discovers actual fields and options, and supports reviewer-specific status columns or a separate review-owner field without migrating the board. The target PR repository is `Gentleman-Programming/gentle-shell-gpui`.

Listing the queue is read-only. The skill changes project fields only for an explicitly requested move and asks before reassigning another reviewer's PR. It does not impose a reviewer PR limit.

## Usage

Pi can select the skill automatically when relevant, or invoke it explicitly:

```text
/skill:gsd-project-management List the actionable PRs on my review board and distinguish those waiting for author changes.
/skill:gsd-project-management Move PR #123 to my review column on the project at <project URL>.
```

Provide the actual board URL and PR number in place of the examples. The skill will ask for missing details or permission and verify an authorized move.

## Adding skills

Place each additional skill in `skills/<skill-name>/SKILL.md` with portable skill frontmatter. The `pi.skills` entry exposes the `skills` directory, so no additional manifest entry is needed for each skill. See the Pi skills and package documentation for authoring and discovery details.
