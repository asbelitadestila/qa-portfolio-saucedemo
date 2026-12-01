# QA Portfolio — SauceDemo Web App & Restful-Booker API

[![API Tests](https://github.com/asbelitadestila/qa-portfolio-saucedemo/actions/workflows/api-tests.yml/badge.svg)](https://github.com/asbelitadestila/qa-portfolio-saucedemo/actions/workflows/api-tests.yml)

End-to-end QA project covering the full **Software Testing Life Cycle (STLC)**: test planning, test design, manual functional and **regression testing** of an e-commerce web app, **API testing** with Postman/Newman in CI, and defect tracking in **Jira**, run as a simulated **Scrum** project over two sprints.

| | |
|---|---|
| **Web app under test** | [SauceDemo](https://www.saucedemo.com), a demo e-commerce store |
| **API under test** | [Restful-Booker](https://restful-booker.herokuapp.com), a demo hotel-booking REST API |
| **Tools** | Jira Cloud · Postman · Newman · GitHub Actions · Google Chrome |
| **Method** | Scrum (2 × 1-week sprints, solo, simulated) |
| **Author** | Asbelita Farasy Destila · [LinkedIn](https://www.linkedin.com/in/asbelitadestila) |

---

## Highlights
- **43 manual test cases** across 6 modules: positive, negative, boundary, UI, calculation and exploratory cases.
- **19-case regression suite**, run on a baseline build and two release-candidate builds.
- **14 automated API requests** with chained auth, dynamic test data, JSON-schema validation and negative/authorisation checks, running in **GitHub Actions**.
- **13 user stories** with acceptance criteria, managed on a **Jira Scrum board**, with full **traceability** from story to test case to bug.

## Results
> *To be completed after execution. Only real, observed results are reported here.*

| Metric | Result |
|---|---|
| Functional test cases executed (Build 1.0) | `__ / 43` |
| Pass rate (Build 1.0) | `__ %` |
| Regression failures (Build 1.1 / Build 1.2) | `__ / __` |
| Bugs logged in Jira | `__` (Critical `_` · High `_` · Medium `_` · Low `_`) |
| API assertions passing in CI | `__ / __` |

### Top findings
| Jira key | Title | Severity |
|---|---|---|
| | | |

![Jira board](03-bug-reports/jira-screenshots/board.png)

## STLC applied in this project
```
Requirement analysis ─▶ Test planning ─▶ Test design ─▶ Environment setup ─▶ Test execution ─▶ Test closure
 (user stories & AC)    (test plan)     (test cases,     (Jira, Postman,      (Sprint 1:         (summary report,
                                         regression       GitHub Actions)      functional + API   retrospective)
                                         suite, API                            Sprint 2:
                                         collection)                           regression)
```

## Regression approach
SauceDemo provides several user accounts that load different behaviour of the same app. In this project they are treated as **builds**:

| Build | Account | Purpose |
|---|---|---|
| 1.0 (baseline) | `standard_user` | Full functional cycle |
| 1.1 (release candidate) | `problem_user` | Regression cycle |
| 1.2 (release candidate) | `error_user` | Regression cycle |

Any test that passes on 1.0 but fails on 1.1/1.2 is logged as a **regression bug** in Jira.

## Repository structure
```
qa-portfolio-saucedemo/
├── 01-test-plan/          Test plan (scope, approach, entry/exit criteria, risks)
├── 02-test-cases/         Manual test cases + regression suite (CSV)
├── 03-bug-reports/        Bug report template, bug reports, Jira screenshots
├── 04-api-testing/        Postman collection & environment, API test docs
├── 05-agile/              Product backlog, Jira import file, sprint plans & retrospectives
├── 06-reports/            Traceability matrix, test summary report
└── .github/workflows/     Newman CI pipeline
```

## How to run the API tests
See [`04-api-testing/README.md`](04-api-testing/README.md). In short:
```bash
npm install -g newman newman-reporter-htmlextra
cd 04-api-testing
newman run restful-booker.postman_collection.json -e restful-booker.postman_environment.json
```

## What I learned
> *To be completed at the end of Sprint 2.*

---
*SauceDemo and Restful-Booker are public applications provided for testing practice. This is an independent learning project.*
