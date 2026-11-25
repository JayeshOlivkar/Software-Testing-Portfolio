# SauceDemo – Login Module Test Cases

**Application:** SauceDemo  
**Module:** Login  
**Application URL:** https://www.saucedemo.com/

## TC_001 – Valid Login

**Test Scenario:** Verify login with valid username and password.

**Test Steps:**
1. Open the SauceDemo website.
2. Enter a valid username.
3. Enter a valid password.
4. Click the Login button.

**Test Data:**
- Username: standard_user
- Password: secret_sauce

**Expected Result:** The user should log in successfully and the Products page should be displayed.

---

## TC_002 – Invalid Password

**Test Scenario:** Verify login with invalid password.

**Test Steps:**
1. Open the SauceDemo website.
2. Enter a valid username.
3. Enter an invalid password.
4. Click the Login button.

**Test Data:**
- Username: standard_user
- Password: wrong123

**Expected Result:** The system should display an error message indicating that the username and password do not match.

---

## TC_003 – Empty Credentials

**Test Scenario:** Verify login with empty username and password.

**Test Steps:**
1. Open the SauceDemo website.
2. Leave both fields empty.
3. Click the Login button.

**Test Data:**
- Username: Empty
- Password: Empty

**Expected Result:** The system should display an error message indicating that the username is required.

---

## TC_004 – Empty Username

**Test Scenario:** Verify login with empty username and valid password.

**Test Steps:**
1. Open the SauceDemo website.
2. Leave the username field empty.
3. Enter a valid password.
4. Click the Login button.

**Test Data:**
- Username: Empty
- Password: secret_sauce

**Expected Result:** The system should display an error message indicating that the username is required.

---

## TC_005 – Empty Password

**Test Scenario:** Verify login with valid username and empty password.

**Test Steps:**
1. Open the SauceDemo website.
2. Enter a valid username.
3. Leave the password field empty.
4. Click the Login button.

**Test Data:**
- Username: standard_user
- Password: Empty

**Expected Result:** The system should display an error message indicating that the password is required.

---

## TC_006 – Locked-Out User

**Test Scenario:** Verify login with a locked-out user.

**Test Steps:**
1. Open the SauceDemo website.
2. Enter the locked-out user's username.
3. Enter the valid password.
4. Click the Login button.

**Test Data:**
- Username: locked_out_user
- Password: secret_sauce

**Expected Result:** The system should display an error message indicating that the user has been locked out.
