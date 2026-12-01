# Test Cases

| File | Content |
|---|---|
| `test-cases.csv` | 43 manual test cases for SauceDemo (functional, negative, boundary, UI, calculation, exploratory) |
| `regression-suite.csv` | 19 test cases flagged `Regression = Y`, with result columns for each build |

## Coverage by module
| Module | Test cases | In regression suite |
|---|---|---|
| Login | 10 | 3 |
| Products | 6 | 4 |
| Product detail | 3 | 1 |
| Cart | 7 | 4 |
| Checkout | 13 | 6 |
| Navigation | 4 | 1 |
| **Total** | **43** | **19** |

## How the regression suite was chosen
A test case is in the regression suite when it covers at least one of:
1. The **critical purchase path** (login → add to cart → checkout → finish).
2. A **money calculation** (item total, tax, total).
3. A **high-risk validation** (login errors, required checkout fields).
4. A **UI element that commonly breaks** between releases (product images, sorting).

## Status values
`Not Run` · `Pass` · `Fail` · `Blocked` · `Skipped`

Each `Fail` must have a Jira bug key in `Bug_ID`.

## API test cases
API test cases are written as executable Postman requests. See [`../04-api-testing/README.md`](../04-api-testing/README.md).
