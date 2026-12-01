# Test Summary Report — SauceDemo & Restful-Booker

| Item | Detail |
|---|---|
| Document ID | TSR-SDQA-001 |
| Related test plan | [TP-SDQA-001](../01-test-plan/test-plan.md) |
| Period | `[Sprint 1 start] – [Sprint 2 end]` |
| Author | Asbelita Farasy Destila |

> Fill in this report at the end of Sprint 2 using **only results you actually observed**.

## 1. Summary
`[2–4 sentences: what was tested, the overall result, and the release recommendation.]`

## 2. Execution results — Build 1.0 (functional)
| Module | Planned | Executed | Pass | Fail | Blocked |
|---|---|---|---|---|---|
| Login | 10 | | | | |
| Products | 6 | | | | |
| Product detail | 3 | | | | |
| Cart | 7 | | | | |
| Checkout | 13 | | | | |
| Navigation | 4 | | | | |
| **Total** | **43** | | | | |

## 3. Regression results
| Build | Executed | Pass | Fail | New regression bugs | Recommendation |
|---|---|---|---|---|---|
| 1.0 `standard_user` (baseline) | /19 | | | – | – |
| 1.1 `problem_user` | /19 | | | | Go / No-Go |
| 1.2 `error_user` | /19 | | | | Go / No-Go |

## 4. API test results (Newman, GitHub Actions)
| Folder | Requests | Assertions | Passed | Failed |
|---|---|---|---|---|
| Health & Auth | | | | |
| Booking CRUD | | | | |
| Negative | | | | |
| **Total** | | | | |

Latest CI run: `[link to GitHub Actions run]`

## 5. Defects
| Severity | Count |
|---|---|
| Critical | |
| High | |
| Medium | |
| Low | |

| Jira key | Title | Severity | Build | Status |
|---|---|---|---|---|
| | | | | |

## 6. Exit criteria check
| Criterion | Met? |
|---|---|
| 100% of planned test cases executed | |
| All Critical/High bugs reported in Jira | |
| Regression suite executed on every RC build | |
| API collection passes in CI or failures logged as bugs | |

## 7. Lessons learned
- `[...]`
