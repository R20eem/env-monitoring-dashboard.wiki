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

## agreed on comment format