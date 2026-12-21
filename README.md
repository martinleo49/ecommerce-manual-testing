# E-commerce Manual & Exploratory Testing — SauceDemo

Manual and exploratory testing of the SauceDemo (Swag Labs) online store, covering the main purchase flow from login to checkout. The goal is to show a complete QA workflow: planning, test cases, execution, bug reports and a results dashboard.

- **Application:** https://www.saucedemo.com/
- **Environment:** Google Chrome (desktop, 1920x1080)
- **Accounts used:** `standard_user`, `problem_user`, `error_user`, `locked_out_user`

## What was tested
- Authentication and session control
- Catalog: sorting, lazy-load catalog, product content and images
- Cart: add/remove, badge, persistence in LocalStorage
- Side menu: Reset App State, About, Logout
- Checkout: form validation, price calculation (item total, tax, total) and order completion

SauceDemo has no registration, search or real payment, so these were left out of scope (see the test plan).

## Results summary
| Item | Value |
|---|---|
| Test cases | 19 (all executed) |
| Executed: pass / fail | 10 / 9 |
| Confirmed defects | 10 (2 Critical, 3 High, 4 Medium, 1 Low) |
| Other findings | BUG-03 (observation: likely intentional demo data), BUG-09 (enhancement: cart has no quantity control by design), BUG-01 (cannot reproduce: session drop not seen again in 3 attempts) |

Most findings come from the `problem_user` and `error_user` accounts, which are built to misbehave. The most serious ones block the purchase: the Last Name field does not accept input correctly (BUG-11) and the Finish button does nothing (BUG-12). With `standard_user`, the happy path (TC-16) and the login and checkout validations (TC-13 to TC-15, TC-17), the cart (TC-18) and the order total calculation (TC-19) behave as expected, apart from a cosmetic issue in the login error banner (BUG-13).

![Dashboard](docs/dashboard.png)

## Repository structure
```
01-test-plan/      Test plan: scope, approach, environment, criteria
02-test-cases/     test-cases.csv (TC-01 to TC-19)
03-bug-reports/    bug-tracker.csv (BUG-01 to BUG-13)
04-evidences/      Screenshots named after the test case or bug ID
docs/              Bug_Summary_SauceDemo_Complete.xlsx and dashboard screenshots
```

## Spreadsheet
`docs/Bug_Summary_SauceDemo_Complete.xlsx` has four tabs:
- **Dashboard:** indicators and charts by severity and by test status
- **Bug Tracker:** filterable table of all findings with severity, priority and status
- **Test Cases:** preconditions, steps, expected and actual result, status and linked bug
- **Bug reports:** one vertical block per bug (Category / Label / Value)

## How to read a bug report
Each report has: ID, summary, where and when it happened, test account, steps to reproduce, expected vs. actual result, severity, priority and a screenshot.

## Skills shown
Test planning, test case design, exploratory testing, bug reporting, severity and priority analysis, evidence handling and test metrics.

## Next steps
- API testing project with Postman and an automation project with Playwright
