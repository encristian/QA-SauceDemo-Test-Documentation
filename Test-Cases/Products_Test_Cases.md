# Products Test Cases - SauceDemo

## Module: Products Page

This document contains manual test cases for the Products page of the SauceDemo web application.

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

## Products Page Test Cases

| Test Case ID    | Test Scenario                                                       | Preconditions                            | Test Steps                                                                       | Test Data                                            | Expected Result                                                                  | Actual Result  | Status  |
| --------------- | ------------------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- | -------------- | ------- |
| TC_PRODUCTS_001 | Verify Products page is displayed after successful login            | User is logged in with valid credentials | 1. Login with valid credentials 2. Observe the page title                        | Username: standard_user Password: secret_sauce       | Products page should be displayed and page title should be "Products"            | To be executed | Not Run |
| TC_PRODUCTS_002 | Verify product list is displayed                                    | User is on the Products page             | 1. Login with valid credentials 2. Observe the product list                      | N/A                                                  | Product list should be visible on the Products page                              | To be executed | Not Run |
| TC_PRODUCTS_003 | Verify product names are displayed                                  | User is on the Products page             | 1. Login with valid credentials 2. Check product names                           | N/A                                                  | Each product should display a product name                                       | To be executed | Not Run |
| TC_PRODUCTS_004 | Verify product prices are displayed                                 | User is on the Products page             | 1. Login with valid credentials 2. Check product prices                          | N/A                                                  | Each product should display a price                                              | To be executed | Not Run |
| TC_PRODUCTS_005 | Verify product images are displayed                                 | User is on the Products page             | 1. Login with valid credentials 2. Check product images                          | N/A                                                  | Each product should display an image                                             | To be executed | Not Run |
| TC_PRODUCTS_006 | Verify Add to Cart button is displayed for products                 | User is on the Products page             | 1. Login with valid credentials 2. Observe product cards                         | N/A                                                  | Each product should have an Add to Cart button                                   | To be executed | Not Run |
| TC_PRODUCTS_007 | Verify user can add a product to cart                               | User is on the Products page             | 1. Click Add to Cart for one product 2. Observe cart badge                       | Product: Sauce Labs Backpack                         | Product should be added to cart and cart badge should display 1                  | To be executed | Not Run |
| TC_PRODUCTS_008 | Verify Add to Cart button changes to Remove after adding product    | User is on the Products page             | 1. Click Add to Cart for one product 2. Observe button text                      | Product: Sauce Labs Backpack                         | Button should change from Add to Cart to Remove                                  | To be executed | Not Run |
| TC_PRODUCTS_009 | Verify user can remove product from Products page                   | Product is already added to cart         | 1. Click Remove button 2. Observe cart badge and button text                     | Product: Sauce Labs Backpack                         | Product should be removed from cart and button should change back to Add to Cart | To be executed | Not Run |
| TC_PRODUCTS_010 | Verify cart badge updates when multiple products are added          | User is on the Products page             | 1. Add first product to cart 2. Add second product to cart 3. Observe cart badge | Products: Sauce Labs Backpack, Sauce Labs Bike Light | Cart badge should display 2                                                      | To be executed | Not Run |
| TC_PRODUCTS_011 | Verify product sorting from A to Z                                  | User is on the Products page             | 1. Open sorting dropdown 2. Select Name A to Z                                   | Sort option: Name A to Z                             | Products should be sorted alphabetically from A to Z                             | To be executed | Not Run |
| TC_PRODUCTS_012 | Verify product sorting from Z to A                                  | User is on the Products page             | 1. Open sorting dropdown 2. Select Name Z to A                                   | Sort option: Name Z to A                             | Products should be sorted alphabetically from Z to A                             | To be executed | Not Run |
| TC_PRODUCTS_013 | Verify product sorting by price low to high                         | User is on the Products page             | 1. Open sorting dropdown 2. Select Price low to high                             | Sort option: Price low to high                       | Products should be sorted by price from lowest to highest                        | To be executed | Not Run |
| TC_PRODUCTS_014 | Verify product sorting by price high to low                         | User is on the Products page             | 1. Open sorting dropdown 2. Select Price high to low                             | Sort option: Price high to low                       | Products should be sorted by price from highest to lowest                        | To be executed | Not Run |
| TC_PRODUCTS_015 | Verify user can open product details page                           | User is on the Products page             | 1. Click on a product name 2. Observe product details page                       | Product: Sauce Labs Backpack                         | Product details page should be displayed for the selected product                | To be executed | Not Run |
| TC_PRODUCTS_016 | Verify user can navigate back to products from product details page | User is on a product details page        | 1. Click Back to products button                                                 | N/A                                                  | User should be redirected back to the Products page                              | To be executed | Not Run |

---

## Notes

These test cases cover the main Products page functionality.

The main purpose is to verify that products are displayed correctly, cart actions work as expected and sorting options behave correctly.
