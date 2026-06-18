# Cart Test Cases - SauceDemo

## Module: Cart

This document contains manual test cases for the Cart functionality of the SauceDemo web application.

Tested application:

https://www.saucedemo.com/

---

## Preconditions

Before executing these test cases:

* The user must open the SauceDemo application
* The user must log in with valid credentials
* The user must be redirected to the Products page

Valid login credentials:

```text
Username: standard_user
Password: secret_sauce
```

---

## Cart Test Cases

| Test Case ID | Test Scenario                                                          | Preconditions                                     | Test Steps                                                                             | Test Data                                            | Expected Result                                                | Actual Result  | Status  |
| ------------ | ---------------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------- | -------------- | ------- |
| TC_CART_001  | Verify cart icon is displayed on Products page                         | User is logged in and on the Products page        | 1. Login with valid credentials 2. Observe the top-right area of the page              | N/A                                                  | Cart icon should be visible on the Products page               | To be executed | Not Run |
| TC_CART_002  | Verify cart page opens when clicking cart icon                         | User is logged in and on the Products page        | 1. Click the cart icon                                                                 | N/A                                                  | User should be redirected to the Cart page                     | To be executed | Not Run |
| TC_CART_003  | Verify empty cart page is displayed correctly                          | User is logged in and no product is added to cart | 1. Click the cart icon 2. Observe the cart page                                        | N/A                                                  | Cart page should be displayed with no products inside          | To be executed | Not Run |
| TC_CART_004  | Verify product is displayed in cart after adding it from Products page | User is logged in and on Products page            | 1. Add Sauce Labs Backpack to cart 2. Click cart icon                                  | Product: Sauce Labs Backpack                         | Selected product should be displayed in the cart               | To be executed | Not Run |
| TC_CART_005  | Verify product name is displayed correctly in cart                     | Product is added to cart                          | 1. Add Sauce Labs Backpack to cart 2. Open cart page 3. Check product name             | Product: Sauce Labs Backpack                         | Product name in cart should match selected product             | To be executed | Not Run |
| TC_CART_006  | Verify product price is displayed correctly in cart                    | Product is added to cart                          | 1. Add product to cart 2. Open cart page 3. Check product price                        | Product: Sauce Labs Backpack                         | Product price should be displayed correctly in cart            | To be executed | Not Run |
| TC_CART_007  | Verify product quantity is displayed in cart                           | Product is added to cart                          | 1. Add product to cart 2. Open cart page 3. Check quantity field                       | Product: Sauce Labs Backpack                         | Product quantity should be displayed as 1                      | To be executed | Not Run |
| TC_CART_008  | Verify user can remove product from cart page                          | Product is added to cart and user is on cart page | 1. Click Remove button for the product                                                 | Product: Sauce Labs Backpack                         | Product should be removed from cart                            | To be executed | Not Run |
| TC_CART_009  | Verify cart badge disappears after removing the only product           | One product is added to cart                      | 1. Open cart page 2. Remove the product 3. Observe cart badge                          | Product: Sauce Labs Backpack                         | Cart badge should disappear after product is removed           | To be executed | Not Run |
| TC_CART_010  | Verify multiple products are displayed in cart                         | User is on Products page                          | 1. Add two products to cart 2. Open cart page                                          | Products: Sauce Labs Backpack, Sauce Labs Bike Light | Both selected products should be displayed in cart             | To be executed | Not Run |
| TC_CART_011  | Verify Continue Shopping button redirects to Products page             | User is on Cart page                              | 1. Click Continue Shopping button                                                      | N/A                                                  | User should be redirected back to Products page                | To be executed | Not Run |
| TC_CART_012  | Verify Checkout button is displayed on cart page                       | User is on Cart page                              | 1. Open cart page 2. Observe buttons                                                   | N/A                                                  | Checkout button should be visible on cart page                 | To be executed | Not Run |
| TC_CART_013  | Verify Checkout button redirects to Checkout Information page          | User has at least one product in cart             | 1. Open cart page 2. Click Checkout button                                             | Product: Sauce Labs Backpack                         | User should be redirected to Checkout Information page         | To be executed | Not Run |
| TC_CART_014  | Verify cart keeps selected product after navigating back from cart     | Product is added to cart                          | 1. Add product to cart 2. Open cart page 3. Click Continue Shopping 4. Open cart again | Product: Sauce Labs Backpack                         | Previously added product should still be present in cart       | To be executed | Not Run |
| TC_CART_015  | Verify cart badge count matches number of added products               | User is on Products page                          | 1. Add two products to cart 2. Observe cart badge 3. Open cart page                    | Products: Sauce Labs Backpack, Sauce Labs Bike Light | Cart badge should display 2 and cart should contain 2 products | To be executed | Not Run |

---

## Notes

These test cases cover the main Cart functionality.

The main purpose is to verify that products can be added, displayed, removed and preserved correctly in the cart before checkout.
