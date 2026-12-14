# Bug Reports

**Project:** SauceDemo testing    
**Total Bugs:** 7 (for now)  

---

## BUG-001

| Field | Detail |
|---|---|
| **Title** |  Delayed Inventory Page Load for Performance Glitch User |
| **Severity** | Medium |
| **Priority** | Medium |
| **TestCase** | TC-010 |
| **Status** | Open |

**Description**  
   
The Inventory page takes longer to load with performance_glitch_user compared with standard_user. The login is successful, but the delay affects the transition from the Login page to the Inventory page.

**Steps to Reproduce**
1. Login with `performance_glitch_user` / `secret_sauce`
2. Measure time taken for the Inventory page to become fully loaded.
3. Login with standard_user and compare the load time. 
        

 **Expected Result**  
User should successfully log in and the Inventory page should load within the defined acceptable response time.

**Actual Result**  
User successfully logs in, but the Inventory page takes noticeably longer (> 4 seconds) to load compared with standard_user.


---

## BUG-002

| Field | Detail |
|---|---|
| **Title** |Incorrect Images in Inventory page for Problem_user |
| **Severity** | Medium |
| **Priority** | Medium |
| **TestCase** | TC-107 |
| **Status** | Open |

**Description**
   
When logged in as problem_user, all products on the Inventory page show the same image instead of their own.

**Steps to Reproduce**
1. Log in with problem_user / secret_sauce.
2. Navigate to the Inventory page
3. Review the product names and the associated images displayed with them.
4. Compare each image with the corresponding product.

**Expected Result**  
Each product should display its correct corresponding image.

**Actual Result**  
The same image appears for every product on the Inventory page.

---

## BUG-003

| Field | Detail |
|---|---|
| **Title** | Product Sorting Does Not Change Order for problem_user |
| **Severity** | Medium |
| **Priority** | Medium |
| **TestCase** | TC-108 , TC-110 |
| **Status** | Open |

**Description**
   
The product sorting controls do not change the product order when logged in as problem_user..

**Steps to Reproduce**
1. Login and go to inventory page.
2. Sort by "Price (low to high)"
3. Sort Z-A and observe the product order.

**Expected Result**  
Products are sorted by "Price (low to high)" or in other selected orders.

**Actual Result**  
The order of the products stays the same whichever sorting option is selected.

---

## BUG-004

| Field | Detail |
|---|---|
| **Title** | Inventory Layout Inconsistencies for visual_user |
| **Severity** | Low |
| **Priority** | Low |
| **TestCase** | TC-109 |
| **Status** | Open |
 
**Description**
   
The Inventory page contains visual and layout inconsistencies when using visual_user, including issues with product images, spacing, alignment, or overall presentation.

**Steps to Reproduce**
1. Log in with visual_user / secret_sauce.
2. Navigate to the Inventory page.
3. Review the product images, spacing, alignment, and overall page layout.

**Expected Result**  
The Inventory page should have the expected layout, spacing, alignment, and visual presentation.

**Actual Result**  
The Inventory page shows floating carts and not organized images..

---

## BUG-005

| Field | Detail |
|---|---|
| **Title** | Add to Cart Buttons Unresponsive for error_user and problem_user |
| **Severity** | High |
| **Priority** | Medium |
| **TestCase** | TC-204 |
| **Status** | Open |
 
**Description**
   
Three of the six Add to Cart buttons are unresponsive when using error_user and problem_user.

**Steps to Reproduce**
1. Log in with error_user / secret_sauce
2. Navigate to the Inventory page.
3. Click Add to Cart button for all the products.
4. Repeat the steps again for problem_user / secret_sauce.

**Expected Result**  
All products should be added to the cart.

**Actual Result**  
Only three of the six products could be added. The Add to cart button does nothing for the other three.

---
## BUG-006

| Field | Detail |
|---|---|
| **Title** | Remove Button Unresponsive for error_user and problem_user |
| **Severity** | High |
| **Priority** | Medium |
| **TestCase** | TC-205 |
| **Status** | Open |
 
**Description**
   
For error_user and problem_user, the Remove button does not respond when attempting to remove a product from the cart from the Inventory page.

**Steps to Reproduce**
1. Log in with error_user / secret_sauce
2. Add a product to the cart.
3. Remove the products from cart and observe their behaviour.
4. Repeat the steps again for problem_user / secret_sauce.

**Expected Result**  
The product should be removed and the cart number should go down to match.

**Actual Result**  
The Remove button does nothing. The item stays in the cart, and the badge and the page do not update properly.

---
 
## BUG-007

| Field | Detail |
|---|---|
| **Title** |Checkout Cannot Proceed for problem_user |
| **Severity** | High |
| **Priority** | Medium |
| **TestCase** | TC-306 |
| **Status** | Open |
 
**Description**
   
For problem_user, the checkout cannot proceed as the last name field doesnt take any input from the keyboard.

**Steps to Reproduce**
1. Log in using problem_user / secret_sauce.
2. Add a product to the cart and click the cart item and select checkout.
3. Enter valid information in the First Name field.
4. Attempt to enter a valid Last Name.
5. Click continue

**Expected Result**  
The user should be able to complete all required customer information fields and proceed to next page.

**Actual Result**  
The user cannot go to the next page as the Last Name field does not accept the entered value correctly.


---
