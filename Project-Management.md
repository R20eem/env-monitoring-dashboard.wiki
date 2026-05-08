This page documents how the team organised, tracked, and delivered work using GitHub. Tasks were derived from user stories on the [User Stories](User-Stories) page and assigned through the [Task Allocation](Task-Allocation) page.

## Workflow

We followed an Agile-style process with weekly meetings as informal sprint boundaries. The cycle for any piece of work was: create an issue → assign it on the Project Board → branch from `main` → open a Pull Request → CI runs automatically → someone reviews → merge once CI passes and the review is approved.

## Branching Strategy

`main` was treated as the always-working trunk. All feature work was done on branches named with a `type/description` convention so the purpose of every branch was clear from its name.

| Prefix | Used for | Examples |
|---|---|---|
| `feature/` | New functionality | `feature/farmers-alerts`, `feature/improvements-3-5` |
| `test/` or `test-` | Adding test coverage | `test-export`, `test-scanner`, `test-blog` |
| `docs/` | Documentation and code comments | `docs/ml-training`, `docs/tests-auth`, `docs/file-comments` |
| `fixes-/` | Bug fixes | `fixes-/-button` |

Early branches were less consistent; we standardised on this convention from Sprint 2 onwards.


## Pull Requests and Code Review

Every change to `main` went through a Pull Request. We did not allow direct pushes to `main`. Each PR was reviewed by another team member before being merged, which caught issues that automated tests could not — code style, missing edge cases, and design decisions that needed discussion.


## Continuous Integration (Backend CI)

We set up a GitHub Actions workflow named **Backend CI** in Sprint 1 (issue #18, assigned to Quintin). The workflow lives at `.github/workflows/backend-ci.yml` and runs on every push to `main`, every push to any `feature/*` branch, and every Pull Request targeting `main`.

When triggered, it sets up Python 3.12, installs dependencies from `requirements.txt`, and runs the full pytest suite.

The CI workflow runs on every push and every Pull Request, so if any test fails the PR cannot be merged into `main`. This way, broken code never reaches the main branch.

<img width="700" alt="Actions tab showing 114 successful Backend CI workflow runs" src="https://github.com/user-attachments/assets/3dabd71f-66c2-4b6b-b1b3-e97fca6179c1" />

*GitHub Actions tab showing the Backend CI workflow with 114 successful runs across the project.*

## Issue Tracking and Project Board

GitHub Issues were the main record of work to be done. Each issue was assigned to a team member, and issue numbers were referenced directly in the [Task Allocation](Task-Allocation) page (e.g. `#18`, `#46`, `#74`) so planning documents and executable work were always linked. The GitHub Project Board mirrored these issues and was used during weekly meetings as the reference point for status updates (we may not have had many meetings, but we always knew where each person was).
This page documents how tasks were allocated following the completion of the project plan, outlining how the team organised work for the Easter break.

# Tasks Allocation

## Technical Task
| Task | Assigned To | Linked Issue | Deadline |
|------|------------|--------------|----------|
| FastAPI setup | Quintin| [#18](https://github.com/R20eem/env-monitoring-dashboard/issues/18) |  February 2026  |
| Registration/Login Backend | Reem | [#12](https://github.com/R20eem/env-monitoring-dashboard/issues/12) [#14](https://github.com/R20eem/env-monitoring-dashboard/issues/14) [#16](https://github.com/R20eem/env-monitoring-dashboard/issues/16) [#23](https://github.com/R20eem/env-monitoring-dashboard/issues/23) |  February 2026 |  
| Registration/Login Frontend | Maryam | [#21](https://github.com/R20eem/env-monitoring-dashboard/issues/21) |  April 2026 |  
| Researchers Backend (Dashboard) | Quintin - Reem | [#74](https://github.com/R20eem/env-monitoring-dashboard/issues/74) | 22-March-2026 |  
| Farmers Backend (Dashboard) | Reem - Quintin | [#46](https://github.com/R20eem/env-monitoring-dashboard/issues/46) | 22-March-2026 |
| Researchers Frontend (Dashboard) | Tenyi | [#45](https://github.com/R20eem/env-monitoring-dashboard/issues/45) | April 2026 | 
| Updated Frontend Design & Layout | Tenyi | [#66](https://github.com/R20eem/env-monitoring-dashboard/issues/66) | April 2026 | 
| Scan Page backend | Reem | [#60](https://github.com/R20eem/env-monitoring-dashboard/issues/60) [#61](https://github.com/R20eem/env-monitoring-dashboard/issues/61) [#62](https://github.com/R20eem/env-monitoring-dashboard/issues/62) | 25-April-2026 | 
| Farmers Frontend (Dashboard) | Tenyi | [#53](https://github.com/R20eem/env-monitoring-dashboard/issues/53) | April 2026 |
| Scan Page Frontend | Maryam | [#70](https://github.com/R20eem/env-monitoring-dashboard/issues/70) | April 2026 |
| Alerts (Public + Farmers) | Maryam | [#58](https://github.com/R20eem/env-monitoring-dashboard/issues/58) |  April 2026 |
| Alerts for Farmers (Backend) | Reem | [#58](https://github.com/R20eem/env-monitoring-dashboard/issues/58) |  25-March-2026 |
| Profile Page | Maryam | [#50](https://github.com/R20eem/env-monitoring-dashboard/issues/50) | March 2026 |
| Blog Page | Tenyi | [#34](https://github.com/R20eem/env-monitoring-dashboard/issues/34) | March 2026 |


## Code Standards and Comment Format

As a team we agreed on a consistent format for file-level comments across all 
backend files. Every file follows the same structure so any developer can open 
any file and immediately understand what it does, what it is responsible for, 
and how it connects to the rest of the system.

The agreed format for every backend file is:

```
File: filename.py
Purpose:
A short description of what this file does.
Responsibilities:

Each responsibility listed as a bullet point
Written in plain language, not technical jargon

Layer:
Where this file sits in the system architecture
(e.g. Backend / Router, Backend / Service, Backend / Model)
Related:

Other files this file directly depends on or is used by
With a short note explaining the relationship
```


This format was agreed early in the project and applied consistently across 
all models, routers, repositories, schemas, services, seed scripts, and test 
files. The goal was to make the codebase maintainable and readable for anyone 
picking it up, not just the person who wrote it.

In addition to file-level comments, we added inline comments throughout the 
code to explain non-obvious decisions. For example in security.py the choice 
of pbkdf2_sha256 for password hashing and HS256 for JWT signing are both 
explained inline so the reasoning is visible without having to look it up.

---

## Team Agreements

Beyond the comment format, we agreed on the following standards as a team 
at the start of the project.

**Backend:**

- Variable and function names follow Python snake_case conventions throughout
- All functions have a docstring explaining what they do and what they return

**Frontend:**

- JavaScript files follow camelCase naming for variables and functions
- CSS variables are used for colours and spacing so the theme stays consistent 
  across all pages
- Each HTML page has a corresponding CSS file with the same name to keep 
  styles organised and avoid conflicts between pages

**Git and process:**

- All changes to main go through a Pull Request with at least one approving review
- Branch names follow the convention type/description
- No direct pushes to main under any circumstances
- CI must pass before a PR can be merged
- Issues are created for every piece of work and linked to the Task Allocation page
- Test files are written by a different person than the one who wrote the feature 
  code where possible

These agreements meant that the codebase stayed consistent across four developers 
working on different parts of the system at the same time, and that the main 
branch always contained working, tested code.