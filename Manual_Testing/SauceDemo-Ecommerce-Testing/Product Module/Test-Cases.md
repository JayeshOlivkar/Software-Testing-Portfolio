# SauceDemo – Products Module Test Cases

**Application:** SauceDemo  
**Module:** Products  
**Testing Type:** Manual Testing

## TC_007 – Verify Product Listing

**Test Scenario:** Verify that all products are displayed correctly after successful login.

**Test Steps:**
1. Open the SauceDemo website.
2. Login using valid credentials.
3. Navigate to the Products page.
4. Verify that all products are displayed.
5. Check product names, images, prices, and Add to Cart buttons.

**Test Data:**
- Username: `standard_user`
- Password: `secret_sauce`

**Expected Result:** All products should be displayed correctly with their names, images, prices, and Add to Cart buttons.

**Priority:** High

---

## TC_008 – Verify Product Details

**Test Scenario:** Verify that product details are displayed correctly when a product is selected.

**Test Steps:**
1. Login to the SauceDemo website.
2. Navigate to the Products page.
3. Click on any product name.
4. Verify the product name, image, description, and price.
5. Verify the Add to Cart and Back to Products buttons.

**Test Data:**
- Product: Any available product

**Expected Result:** The selected product's details should be displayed correctly.

**Priority:** High

---

## TC_009 – Verify Product Sorting

**Test Scenario:** Verify that products are sorted correctly using all available sorting options.

**Test Steps:**
1. Login to the SauceDemo website.
2. Navigate to the Products page.
3. Click on the sorting dropdown.
4. Select Name (A to Z).
5. Verify the product order.
6. Select Name (Z to A) and verify the product order.
7. Select Price (low to high) and verify the product order.
8. Select Price (high to low) and verify the product order.

**Test Data:**
- Sorting Options:
  - Name (A to Z)
  - Name (Z to A)
  - Price (low to high)
  - Price (high to low)

**Expected Result:** Products should be sorted correctly according to the selected sorting option.

**Priority:** High
