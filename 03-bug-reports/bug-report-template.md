# Bug Report Template

Use the same fields when you create a **Bug** in Jira (project `SDQA`). After the sprint, copy each bug into this folder as `SDQA-<n>.md` and add the screenshots.

```markdown
# SDQA-<n>: <Short, specific title — what is wrong, where>

| Field | Value |
|---|---|
| Jira key | SDQA-<n> |
| Reported by | Asbelita Farasy Destila |
| Date | <dd Mmm yyyy> |
| Build / account | Build 1.0 (standard_user) / 1.1 (problem_user) / 1.2 (error_user) |
| Environment | <OS>, Chrome <version> |
| Module | Login / Products / Product detail / Cart / Checkout / Navigation / API |
| Related test case | TC-xxx-000 |
| Related story | US-00 |
| Severity | Critical / High / Medium / Low |
| Priority | Highest / High / Medium / Low |
| Labels | functional / ui / calculation / exploratory / api / regression + build-1.0 / build-1.1 / build-1.2 |
| Status | Open |

## Preconditions
- ...

## Steps to reproduce
1. ...
2. ...
3. ...

## Expected result
...

## Actual result
...

## Evidence
![screenshot](./screenshots/SDQA-<n>.png)

## Notes
- Reproducible: Always / Sometimes (x of y attempts)
- Works on baseline Build 1.0? Yes / No  ← required for regression bugs
```

## Writing tips
- **Title** = *[Module] What happens + where/when*. Example format: `[Checkout] Continue button does nothing when ...`
- One bug per report. If two problems appear, write two reports.
- Steps must work for someone who has never seen the app.
- Expected result comes from the acceptance criteria, not your opinion.
- Severity ≠ priority: a typo on the home page is *Low severity* but could be *High priority*.
