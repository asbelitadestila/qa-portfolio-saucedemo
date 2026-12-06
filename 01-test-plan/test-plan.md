# Test Plan — SauceDemo Web App & Restful-Booker API

| Item | Detail |
|---|---|
| Document ID | TP-SDQA-001 |
| Version | 1.0 |
| Author | Asbelita Farasy Destila |
| Project | QA Portfolio — SauceDemo (Phase A) |
| Jira project key | `SDQA` |
| Status | Draft → Approved at Sprint 1 planning |

> **Context:** This is a self-directed portfolio project run as a *simulated, solo Scrum* engagement. Both systems under test are public demo applications built for testing practice.

---

## 1. Introduction & Objectives
This plan describes the scope, approach, resources and schedule for testing:

1. **SauceDemo** (`https://www.saucedemo.com`) — a demo e-commerce web application.
2. **Restful-Booker** (`https://restful-booker.herokuapp.com`) — a demo hotel-booking REST API.

Objectives:
- Verify the core purchase flow (login → browse → cart → checkout) works as specified.
- Detect and report defects with clear, reproducible bug reports in Jira.
- Build a reusable **regression suite** and run it against a "new build".
- Validate the API's CRUD operations, authentication and error handling with automated Postman tests executed in CI (Newman + GitHub Actions).

## 2. Scope

### 2.1 In scope — SauceDemo (UI)
| Module | Features |
|---|---|
| Authentication | Login, validation messages, locked-out user, logout |
| Product listing | Product display, sorting (A–Z, Z–A, price low–high, high–low) |
| Product detail | Detail page, add/remove from detail page, back navigation |
| Cart | Add/remove items, cart badge count, cart persistence, continue shopping |
| Checkout | Customer info form validation, order overview, price/tax/total calculation, order completion, cancel |
| Navigation | Burger menu (All Items, About, Logout, Reset App State), footer links |

### 2.2 In scope — Restful-Booker (API)
`GET /ping`, `POST /auth`, `GET /booking`, `GET /booking/:id`, `POST /booking`, `PUT /booking/:id`, `PATCH /booking/:id`, `DELETE /booking/:id`.

### 2.3 Out of scope
- Performance/load testing, security/penetration testing.
- Mobile native apps; browsers other than those listed in §5.
- UI test automation (planned for a later phase).

## 3. Test Approach

| Level / Type | Applied to | Technique |
|---|---|---|
| Functional testing | SauceDemo, API | Black-box: equivalence partitioning, boundary values, positive & negative cases |
| Smoke testing | SauceDemo | Critical-path subset run first in each cycle |
| **Regression testing** | SauceDemo | Re-run of the regression suite (test cases flagged `Regression = Y`) on a new build |
| UI / usability checks | SauceDemo | Visual check of images, labels, layout |
| **API testing** | Restful-Booker | Postman requests with `pm.test` assertions: status code, response body, JSON schema, response time, auth |
| Exploratory testing | SauceDemo | Time-boxed 30-minute sessions; notes recorded in the sprint log |

### 3.1 Build mapping (regression simulation)
SauceDemo exposes several user accounts that load different behaviour of the same app. In this project they are treated as builds:

| Build | Account | Role in this project |
|---|---|---|
| Build 1.0 (baseline) | `standard_user` | Full functional test cycle — Sprint 1 |
| Build 1.1 (release candidate) | `problem_user` | Regression cycle — Sprint 2 |
| Build 1.2 (release candidate) | `error_user` | Regression cycle — Sprint 2 |
| — | `locked_out_user` | Negative login scenarios |

All accounts use the password `secret_sauce` (published on the login page).

## 4. Entry & Exit Criteria

**Entry criteria**
- Test plan reviewed; user stories and acceptance criteria available in Jira.
- Test cases written and peer-checked (self-review in this project).
- Test environment reachable (§5).

**Exit criteria**
- 100% of planned test cases executed.
- All *Critical* and *High* bugs reported in Jira with reproducible steps.
- Regression suite executed on every release-candidate build.
- API collection passes in CI (any failing check is either fixed or logged as a bug).
- Test Summary Report completed.

**Suspension criteria:** test environment unavailable for more than 1 day, or a blocker defect prevents login on the baseline build.

## 5. Test Environment
| Item | Value |
|---|---|
| OS | `[fill in, e.g. Windows 11]` |
| Browser | Google Chrome `158.0.8127.108` (primary) |
| API client | Postman `12.39.1`; Newman (CI) |
| CI | GitHub Actions (`ubuntu-latest`, Node.js 20) |
| Defect tracker | Jira Cloud (Free plan), project `SDQA` |

## 6. Test Deliverables
| Deliverable | Location |
|---|---|
| Test plan | `01-test-plan/test-plan.md` |
| Test cases & regression suite | `02-test-cases/` |
| Bug reports | Jira `SDQA` + `03-bug-reports/` |
| Postman collection, environment, CI report | `04-api-testing/`, `.github/workflows/` |
| Backlog, sprint plans, reviews, retrospectives | `05-agile/` |
| Traceability matrix, test summary report | `06-reports/` |

## 7. Schedule (2 sprints × 1 week)
| Sprint | Dates | Goal |
|---|---|---|
| Sprint 0 | `[01 December – 15 December 2026]` | Planning: test plan, backlog, Jira setup, test design |
| Sprint 1 | `[01 December – 15 December 2026]` | Functional testing on Build 1.0 + API testing |
| Sprint 2 | `[01 December – 15 December 2026]` | Regression on Builds 1.1 & 1.2, reporting, retrospective |

## 8. Defect Management
- Every defect is logged in Jira (issue type **Bug**) and linked to the failing test case ID.
- **Severity** (impact): Critical / High / Medium / Low.
- **Priority** (urgency to fix): Highest / High / Medium / Low.
- Workflow: `To Do → In Progress → In Review → Done` (no developer team in this project, so bugs stay **Open** at the end of the cycle and are reported as known issues).

| Severity | Definition |
|---|---|
| Critical | Blocks the purchase flow or login; no workaround |
| High | Major feature broken or wrong calculation; workaround is hard |
| Medium | Feature partly wrong; workaround exists |
| Low | Cosmetic / text / layout issue |

## 9. Risks & Mitigations
| Risk | Mitigation |
|---|---|
| Public demo sites may be down or reset | Retry later; note the downtime in the sprint log |
| Restful-Booker data is shared and periodically reset | Tests create their own data and do not depend on existing IDs |
| Single tester (no independent review) | Use checklists and a structured bug-report template |

## 10. Approvals
| Role | Name | Date |
|---|---|---|
| QA (author) | Asbelita Farasy Destila | `[date]` |
