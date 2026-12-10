# Test Plan: Sauce Demo (saucedemo.com)

&#32;Version: 1.0

## 1. Objective

Verify that the main user flows of the Sauce Demo e-commerce site (https://www.saucedemo.com) work as expected, and identify defects before release.

## 2. Scope

**In scope**

- Login (valid, invalid, locked-out users)
- Product listing and sorting
- Add to cart and remove from cart
- Checkout (information, overview, completion)
- Menu and logout

**Out of scope**

- Performance and load testing
- Security testing
- Mobile and accessibility testing

## 3. Test Items and Scenarios

| ID | Scenario | Feature |
| --- | --- | --- |
| TS01 | Verify login functionality | Login |
| TS02 | Verify product sorting | Inventory |
| TS03 | Verify add and remove items in cart | Cart |
| TS04 | Verify checkout flow | Checkout |
| TS05 | Verify menu and logout | Navigation |
| TS06 | Verify behavior of special user accounts | Cross-feature |

## 4. Test Approach

- **Manual functional testing:** test cases written from the scenarios above and executed step by step.
- **Exploratory testing:** extra checks using the special users (problem\_user, error\_user, visual\_user, performance\_glitch\_user).
- **Test design techniques:** boundary value analysis, equivalence partitioning, positive and negative testing.

## 5. Test Data

| User | Purpose |
| --- | --- |
| standard\_user | Normal behavior (baseline) |
| locked\_out\_user | Negative login test |
| problem\_user | Broken images, cart and form issues |
| error\_user | Errors during cart and checkout actions |
| visual\_user | Visual and layout differences |
| performance\_glitch\_user | Slow responses |

The demo password is shown on the login page. Checkout data: valid and invalid first name, last name, and postal code.

## 6. Test Environment

- Windows laptop
- Browsers: Google Chrome (primary)
- Application: https://www.saucedemo.com (public demo site)
- Tools: spreadsheet for test cases, Jira and spreadsheet for bug tracking, browser.

## 7. Entry and Exit Criteria

**Entry criteria**

- Site is reachable and the demo users can log in
- Test cases are written and reviewed

**Exit criteria**

- All planned test cases are executed
- All defects are logged with steps and evidence
- A short test summary report is written

## 8. Defect Management

Each bug report contains: title, steps to reproduce, expected result, actual result, severity, priority, environment, and screenshot.

| Severity | Meaning | Example |
| --- | --- | --- |
| High | Blocks a main flow | Checkout cannot be completed |
| Medium | Feature works incorrectly | Wrong item image shown |
| Low | Minor or cosmetic | Misaligned button |

Lifecycle: New, Open, Fixed, Retest, Closed (or Reopened).

## 9. Deliverables

- Current test plan
- Test scenarios and test cases (spreadsheet)
- Execution results (pass or fail)
- Bug reports
- Test summary report

## 10. Risks and Assumptions

| Risk or assumption | Mitigation |
| --- | --- |
| Demo site is a third-party site and may change or be unavailable | Record test date and note site behavior at that time |
| Some defects are intentional (special users) | Treat them as defects for practice and note the user |
| No requirements document available | Base expected results on common e-commerce behavior |
