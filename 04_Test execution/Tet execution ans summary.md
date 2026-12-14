# Test Execution Report: SauceDemo

| Field | Detail |
|---|---|
| **Project** | SauceDemo testing |
| **Test Plan Version** | 1.0 |
| **Tester** | Binisha Parajuli |
| **Execution Date** | - |
| **Environment** | Windows laptop, Google Chrome, https://www.saucedemo.com |
| **Test Type** | Manual functional and exploratory testing |

---

## 1. Execution Summary

| Metric | Count |
|---|---|
| Total test cases executed | 39 |
| Passed | 31 |
| Failed | 8 |
| Blocked / Not executed | 0 |
| **Pass rate** | **79.5%** |
| Bugs logged | 7 |

## 2. Results by Test Suite

| Suite | Feature | Total | Passed | Failed | Pass % |
|---|---|---|---|---|---|
| TS01 | Login | 11 | 10 | 1 | 90.9% |
| TS02 | Product Inventory | 10 | 6 | 4 | 60.0% |
| TS03 | Cart | 6 | 4 | 2 | 66.7% |
| TS04 | Checkout | 6 | 5 | 1 | 83.3% |
| TS05 | Logout | 6 | 6 | 0 | 100% |
| **Total** | | **39** | **31** | **8** | **79.5%** |

## 3. Failed Test Cases

| TC ID | Title | User | Actual Result (short) | Bug ID |
|---|---|---|---|---|
| TC-010 | Login with performance_glitch_user | performance_glitch_user | Inventory page loads noticeably slower (> 4 s) | BUG-001 |
| TC-107 | Inventory page for problem_user | problem_user | Same image shown for every product | BUG-002 |
| TC-108 | Product sorting for problem_user | problem_user | Product order does not change on any sort option | BUG-003 |
| TC-109 | Inventory layout for visual_user | visual_user | Floating carts, disorganized images | BUG-004 |
| TC-110 | Inventory page for error_user | error_user | Sorting buttons and some product names not working | BUG-003 |
| TC-204 | Add to cart for error_user / problem_user | error_user, problem_user | Only 3 of 6 Add to cart buttons work | BUG-005 |
| TC-205 | Remove button for error_user / problem_user | error_user, problem_user | Remove button does nothing, badge not updated | BUG-006 |
| TC-306 | Checkout fields for problem_user | problem_user | Last Name field accepts no input, checkout blocked | BUG-007 |

## 4. Defect Summary

| Bug ID | Title | Severity | Priority | Status |
|---|---|---|---|---|
| BUG-001 | Delayed Inventory Page Load for Performance Glitch User | Medium | Medium | Open |
| BUG-002 | Incorrect Images in Inventory page for problem_user | Medium | Medium | Open |
| BUG-003 | Product Sorting Does Not Change Order for problem_user | Medium | Medium | Open |
| BUG-004 | Inventory Layout Inconsistencies for visual_user | Low | Low | Open |
| BUG-005 | Add to Cart Buttons Unresponsive for error_user and problem_user | High | Medium | Open |
| BUG-006 | Remove Button Unresponsive for error_user and problem_user | High | Medium | Open |
| BUG-007 | Checkout Cannot Proceed for problem_user | High | Medium | Open |

| Severity | Count |
|---|---|
| High | 3 |
| Medium | 3 |
| Low | 1 |

## 5. Observations

- All 7 bugs are tied to special users (problem_user, error_user, visual_user, performance_glitch_user). `standard_user` passed every test case.
- Most failures are in the Inventory and Cart features (6 of 9).
- The 3 High-severity bugs all block a core flow: adding to cart, removing from cart, or checkout.
- The logout suites show session protection works (direct URL, Back button, checkout URL).


## 7. Exit Criteria Check

| Criteria | Status |
|---|---|
| All planned test cases are executed | Partial |
| All defects are logged with steps and evidence | Done but screenshots will be further added. |
| Test summary report is written | Done |

## 8. Conclusion

Execution is mostly complete, with an 79.5% pass rate and 7 open defects. The main flows work for `standard_user`. The special user accounts have defects in inventory, cart, and checkout. The implanted bugs have been identified as per stated scenarios. 
