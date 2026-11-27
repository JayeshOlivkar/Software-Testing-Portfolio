# SauceDemo – Cart Module Test Cases

**Application:** SauceDemo  
**Module:** Cart  
**Testing Type:** Manual Testing

## TC_010 – Verify Add Product to Cart

**Test Scenario:** Verify that a user can successfully add a product to the shopping cart.

**Test Steps:**
1. Open the SauceDemo website.
2. Login using valid credentials.
3. Navigate to the Products page.
4. Click the Add to Cart button for any product.
5. Verify that the button changes to Remove.
6. Verify that the cart icon displays 1.

**Test Data:**
- Username: `standard_user`
- Password: `secret_sauce`
- Product: Any available product

**Expected Result:** The selected product should be added successfully to the cart, the button should change to Remove, and the cart icon should display the updated item count.

**Priority:** High

---

## TC_011 – Verify Cart Icon Count

**Test Scenario:** Verify that the cart icon count increases correctly when products are added.

**Test Steps:**
1. Navigate to the Products page.
2. Add one product to the cart.
3. Verify that the cart icon displays 1.
4. Add a second product.
5. Verify that the cart icon displays 2.
6. Add a third product.
7. Verify that the cart icon displays 3.

**Test Data:**
- Username: `standard_user`
- Password: `secret_sauce`
- Products: Three available products

**Expected Result:** The cart icon count should increase correctly whenever a product is added to the cart.

**Priority:** High

---

## TC_012 – Verify Cart Page Product Details

**Test Scenario:** Verify that the cart page displays all added products with correct details.

**Test Steps:**
1. Login to the SauceDemo website.
2. Add at least two products to the cart.
3. Click the cart icon.
4. Verify the cart heading.
5. Check each product's name, description, price, and quantity.
6. Verify the Remove, Continue Shopping, and Checkout buttons.

**Test Data:**
- Products: At least two available products

**Expected Result:** The cart page should display all added products with their correct details, quantity, and available action buttons.

**Priority:** High

---

## TC_013 – Verify Remove Product from Cart

**Test Scenario:** Verify that a user can successfully remove a product from the cart.

**Test Steps:**
1. Navigate to the Products page.
2. Add two products to the cart.
3. Open the cart page.
4. Click the Remove button for one product.
5. Verify that the selected product is removed.
6. Verify that the remaining product is still available.
7. Verify that the cart icon count decreases from 2 to 1.

**Test Data:**
- Products: Two available products

**Expected Result:** The selected product should be removed successfully from the cart, and the cart item count should be updated correctly.

**Priority:** High

---

## TC_014 – Verify Continue Shopping

**Test Scenario:** Verify that the Continue Shopping button redirects the user to the Products page.

**Test Steps:**
1. Navigate to the Products page.
2. Add any one product to the cart.
3. Open the cart page.
4. Click the Continue Shopping button.
5. Verify that the Products page opens.
6. Verify that the previously added product remains in the cart.

**Test Data:**
- Product: Any available product

**Expected Result:** The user should be redirected to the Products page, and previously added products should remain in the cart.

**Priority:** Medium

---

## TC_015 – Verify Proceed to Checkout

**Test Scenario:** Verify that a user can proceed to checkout from the cart page.

**Test Steps:**
1. Navigate to the Products page.
2. Add any one product to the cart.
3. Open the cart page.
4. Verify that the product is available in the cart.
5. Click the Checkout button.
6. Verify that the Checkout: Your Information page opens.

**Test Data:**
- Product: Any available product

**Expected Result:** The user should be redirected to the Checkout: Your Information page after clicking the Checkout button.

**Priority:** High
