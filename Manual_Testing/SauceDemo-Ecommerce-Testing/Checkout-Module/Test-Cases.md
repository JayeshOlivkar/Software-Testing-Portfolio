# SauceDemo – Checkout Module Test Cases

**Project Name:** SauceDemo E-Commerce Website  
**Module:** Checkout Module  
**Testing Type:** Manual Testing  
**Test Environment:** Chrome Browser  

---

### TC_016 – Verify Checkout with Valid Information

**Test Scenario:** Verify checkout with valid customer information.

**Test Steps:**
1. Open SauceDemo website.
2. Login using valid credentials.
3. Add any product to the cart.
4. Open the Cart page.
5. Click on Checkout.
6. Enter valid First Name, Last Name, and Postal Code.
7. Click Continue.
8. Verify that the Checkout: Overview page opens.

**Test Data:**
- Username: standard_user
- Password: secret_sauce
- First Name: Jayesh
- Last Name: Olivkar
- Postal Code: 444701

**Expected Result:** User should be redirected to the Checkout: Overview page after entering valid information.

**Priority:** High

---

### TC_017 – Verify Empty First Name Validation

**Test Scenario:** Verify validation when First Name is empty.

**Test Steps:**
1. Navigate to the Checkout: Your Information page.
2. Leave the First Name field empty.
3. Enter a valid Last Name.
4. Enter a valid Postal Code.
5. Click Continue.

**Test Data:**
- First Name: Empty
- Last Name: Olivkar
- Postal Code: 444701

**Expected Result:** System should display the error message "Error: First Name is required".

**Priority:** High

---

### TC_018 – Verify Empty Last Name Validation

**Test Scenario:** Verify validation when Last Name is empty.

**Test Steps:**
1. Navigate to the Checkout: Your Information page.
2. Enter a valid First Name.
3. Leave the Last Name field empty.
4. Enter a valid Postal Code.
5. Click Continue.

**Test Data:**
- First Name: Jayesh
- Last Name: Empty
- Postal Code: 444701

**Expected Result:** System should display the error message "Error: Last Name is required".

**Priority:** High

---

### TC_019 – Verify Empty Postal Code Validation

**Test Scenario:** Verify validation when Postal Code is empty.

**Test Steps:**
1. Navigate
