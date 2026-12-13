# SauceDemo – Logout Module Test Cases

**Project Name:** SauceDemo E-Commerce Website  
**Module:** Logout Module  
**Testing Type:** Manual Testing  
**Test Environment:** Chrome Browser

---

### TC_025 – Verify Logout Functionality

**Test Scenario:** Verify that the user can successfully logout from the application.

**Test Steps:**
1. Open SauceDemo website.
2. Login using valid credentials.
3. Verify that the Products page is displayed.
4. Click on the Menu (☰) button.
5. Click on the Logout option.
6. Verify that the Login page is displayed.

**Test Data:**
- Username: standard_user
- Password: secret_sauce

**Expected Result:** User should be successfully logged out and redirected to the Login page.

**Priority:** High

---

### TC_026 – Verify Browser Back Button After Logout

**Test Scenario:** Verify that the user cannot access the Products page using the Browser Back button after logout.

**Test Steps:**
1. Login to SauceDemo using valid credentials.
2. Navigate to the Products page.
3. Logout from the application.
4. Click the Browser Back button.
5. Verify whether the Products page can be accessed.
6. Check the displayed message.

**Test Data:**
- Username: standard_user
- Password: secret_sauce

**Expected Result:** User should not be able to access the protected Products page after logout. The application should display an appropriate login/session validation message.

**Priority:** High
