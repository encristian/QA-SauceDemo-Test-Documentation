# Checkout Test Cases - SauceDemo

## Module: Checkout

This document contains manual test cases for the Checkout flow of the SauceDemo web application.

Tested application:

https://www.saucedemo.com/

---

## Preconditions

Before executing these test cases:

* The user must open the SauceDemo application
* The user must log in with valid credentials
* The user must add at least one product to the cart
* The user must open the Cart page
* The user must click the Checkout button

Valid login credentials:

```text
Username: standard_user
Password: secret_sauce
```

Valid checkout data:

```text
First Name: John
Last Name: Smith
Postal Code: 12345
```

---

## Checkout Test Cases

| Test Case ID    | Test Scenario                                              | Preconditions                                | Test Steps                                                                                                    | Test Data                                             | Expected Result                                                                          | Actual Result  | Status  |
| --------------- | ---------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------- | -------------- | ------- |
| TC_CHECKOUT_001 | Verify Checkout Information page is displayed              | User has product in cart and is on Cart page | 1. Click Checkout button                                                                                      | Product: Sauce Labs Backpack                          | Checkout Information page should be displayed                                            | To be executed | Not Run |
| TC_CHECKOUT_002 | Verify checkout form fields are displayed                  | User is on Checkout Information page         | 1. Observe checkout form                                                                                      | N/A                                                   | First Name, Last Name and Postal Code fields should be visible                           | To be executed | Not Run |
| TC_CHECKOUT_003 | Verify user can continue checkout with valid information   | User is on Checkout Information page         | 1. Enter first name 2. Enter last name 3. Enter postal code 4. Click Continue                                 | First Name: John Last Name: Smith Postal Code: 12345  | User should be redirected to Checkout Overview page                                      | To be executed | Not Run |
| TC_CHECKOUT_004 | Verify checkout with empty first name                      | User is on Checkout Information page         | 1. Leave First Name empty 2. Enter last name 3. Enter postal code 4. Click Continue                           | First Name: empty Last Name: Smith Postal Code: 12345 | Error message should be displayed for missing first name                                 | To be executed | Not Run |
| TC_CHECKOUT_005 | Verify checkout with empty last name                       | User is on Checkout Information page         | 1. Enter first name 2. Leave Last Name empty 3. Enter postal code 4. Click Continue                           | First Name: John Last Name: empty Postal Code: 12345  | Error message should be displayed for missing last name                                  | To be executed | Not Run |
| TC_CHECKOUT_006 | Verify checkout with empty postal code                     | User is on Checkout Information page         | 1. Enter first name 2. Enter last name 3. Leave Postal Code empty 4. Click Continue                           | First Name: John Last Name: Smith Postal Code: empty  | Error message should be displayed for missing postal code                                | To be executed | Not Run |
| TC_CHECKOUT_007 | Verify checkout with all fields empty                      | User is on Checkout Information page         | 1. Leave all fields empty 2. Click Continue                                                                   | Empty checkout form                                   | Error message should be displayed for missing first name                                 | To be executed | Not Run |
| TC_CHECKOUT_008 | Verify Cancel button on Checkout Information page          | User is on Checkout Information page         | 1. Click Cancel button                                                                                        | N/A                                                   | User should be redirected back to Cart page                                              | To be executed | Not Run |
| TC_CHECKOUT_009 | Verify Checkout Overview page displays selected product    | User completed Checkout Information form     | 1. Continue to Checkout Overview page 2. Observe product details                                              | Product: Sauce Labs Backpack                          | Selected product should be displayed on Checkout Overview page                           | To be executed | Not Run |
| TC_CHECKOUT_010 | Verify Checkout Overview page displays item total          | User is on Checkout Overview page            | 1. Observe price summary section                                                                              | Product: Sauce Labs Backpack                          | Item total should be displayed                                                           | To be executed | Not Run |
| TC_CHECKOUT_011 | Verify Checkout Overview page displays tax                 | User is on Checkout Overview page            | 1. Observe price summary section                                                                              | Product: Sauce Labs Backpack                          | Tax value should be displayed                                                            | To be executed | Not Run |
| TC_CHECKOUT_012 | Verify Checkout Overview page displays total price         | User is on Checkout Overview page            | 1. Observe total price section                                                                                | Product: Sauce Labs Backpack                          | Total price should be displayed                                                          | To be executed | Not Run |
| TC_CHECKOUT_013 | Verify Cancel button on Checkout Overview page             | User is on Checkout Overview page            | 1. Click Cancel button                                                                                        | N/A                                                   | User should be redirected back to Products page                                          | To be executed | Not Run |
| TC_CHECKOUT_014 | Verify user can complete order                             | User is on Checkout Overview page            | 1. Click Finish button                                                                                        | Product: Sauce Labs Backpack                          | Order should be completed successfully                                                   | To be executed | Not Run |
| TC_CHECKOUT_015 | Verify order confirmation message is displayed             | User clicked Finish button                   | 1. Observe confirmation page                                                                                  | N/A                                                   | Confirmation message "Thank you for your order!" should be displayed                     | To be executed | Not Run |
| TC_CHECKOUT_016 | Verify Back Home button redirects to Products page         | User is on order confirmation page           | 1. Click Back Home button                                                                                     | N/A                                                   | User should be redirected to Products page                                               | To be executed | Not Run |
| TC_CHECKOUT_017 | Verify checkout flow works with multiple products          | User has multiple products in cart           | 1. Add two products to cart 2. Start checkout 3. Enter valid checkout information 4. Continue 5. Finish order | Products: Sauce Labs Backpack, Sauce Labs Bike Light  | Order should be completed successfully with multiple products                            | To be executed | Not Run |
| TC_CHECKOUT_018 | Verify checkout overview displays payment information      | User is on Checkout Overview page            | 1. Observe payment information section                                                                        | N/A                                                   | Payment information should be displayed                                                  | To be executed | Not Run |
| TC_CHECKOUT_019 | Verify checkout overview displays shipping information     | User is on Checkout Overview page            | 1. Observe shipping information section                                                                       | N/A                                                   | Shipping information should be displayed                                                 | To be executed | Not Run |
| TC_CHECKOUT_020 | Verify user cannot continue checkout without required data | User is on Checkout Information page         | 1. Leave required fields empty 2. Click Continue                                                              | Empty checkout form                                   | User should remain on Checkout Information page and validation error should be displayed | To be executed | Not Run |

---

## Notes

These test cases cover the main Checkout flow.

The main purpose is to verify that the user can complete an order using valid information and that proper validation messages are displayed when required checkout fields are missing.
