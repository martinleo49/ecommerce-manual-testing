# Test Plan — SauceDemo (Swag Labs) E-commerce

## 1. Objective
Evaluate the main purchase journey of the SauceDemo web store (login, catalog, cart, checkout) and check whether a user can browse, select products and complete an order as expected. Document the results in a reproducible way.

## 2. Application under test
- URL: https://www.saucedemo.com/
- Public demo application by Sauce Labs, built to be tested.

## 3. Scope
**In scope**
- Authentication and session control
- Product catalog (sorting, lazy-load catalog, product content and images)
- Shopping cart (add, remove, badge, persistence)
- Side menu (Reset App State, About, Logout)
- Checkout Step One (form validation) and Step Two (price calculation, Finish)

**Out of scope**
- User registration, product search and real payment processing (the application does not offer them)
- Performance, security and accessibility testing
- Mobile browsers and browsers other than Chrome
- Test automation (planned as a separate portfolio project)

## 4. Test types
- Functional tests, positive and negative
- Field validation and business rules (required fields, tax calculation)
- Exploratory testing across the purchase flow
- Basic regression after a fix (not applicable here: the site is not modified by the tester)

## 5. Test environment
| Item | Value |
|---|---|
| Browser | Google Chrome (desktop) |
| Resolution | 1920x1080 |
| Test accounts | standard_user, problem_user, error_user, locked_out_user |
| Password | secret_sauce (public demo credentials) |

Each account has a different purpose: `standard_user` is the baseline, `problem_user` shows visual and state problems, `error_user` triggers interface exceptions, `locked_out_user` checks blocked access.

## 6. Approach
1. Write test cases (`02-test-cases/`) with preconditions, steps and expected result.
2. Execute them manually and record the actual result and the status (Pass, Fail, Not Executed).
3. Report each failure as a bug report (`03-bug-reports/`) with steps, expected vs. actual result, severity and priority.
4. Keep evidence (screenshots) in `04-evidences/`, named after the bug ID.
5. Anything doubtful is reproduced again before it is confirmed. Behavior that looks intentional is logged as an observation or enhancement, not as a defect.

## 7. Severity and priority
| Severity | Meaning |
|---|---|
| Critical | Blocks the main flow (for example, the order cannot be completed) |
| High | Major feature fails or the user loses data or session |
| Medium | Feature works with a clear problem or workaround |
| Low | Cosmetic issue or minor inconvenience |

Priority (High, Medium, Low) says how soon it should be fixed and may differ from severity.

## 8. Entry and exit criteria
- Entry: application reachable, test accounts available, test cases written.
- Exit: all planned test cases executed, every failure reported with evidence, summary dashboard updated.

## 9. Deliverables
Test plan, test cases, bug reports, evidence, bug summary dashboard (`Bug_Summary_SauceDemo_Complete.xlsx`) and README.

## 10. Risks and assumptions
- SauceDemo is intentionally faulty with some accounts, so some defects are expected by design.
- The site can change without notice, so results are valid for the date of execution.
