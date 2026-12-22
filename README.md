# GSD Reviewer Skills

Installable Pi skills for Gentle Shell Desktop reviewers, distributed directly from GitHub without npm.

## What this package offers

The included `gsd-project-management` skill helps reviewers manage the shared GitHub Projects board for `Gentleman-Programming/gentle-shell-gpui`:

- List the review queue and distinguish actionable PRs from those waiting for author changes.
- Move an explicitly requested PR on the board and verify the resulting fields.
- Work with reviewer-specific status columns or a separate review-owner field.

It manages the board; it does **not** review code or change PR lifecycle, comments, or GitHub review assignments.

## Install

After this repository is available on GitHub, install it in Pi or a Gentle Shell Desktop environment using Pi package management:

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

Install and authenticate the GitHub CLI (`gh`) separately with access to the relevant project. Do not share or put credentials in this repository. Supply the GitHub Projects URL, or the project owner and number, and your reviewer identity when asked. The skill discovers the board's actual fields and options; it does not assume a particular personal project or reviewer column. It works with reviewer-specific status columns or a separate review-owner field without migrating the board. The target PR repository is `Gentleman-Programming/gentle-shell-gpui`.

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
