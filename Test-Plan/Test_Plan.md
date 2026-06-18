# Test Plan - SauceDemo Web Application

## 1. Introduction

This document represents the test plan for the SauceDemo web application.

The purpose of this test plan is to define the testing scope, objectives, testing approach, test environment, test types, entry criteria, exit criteria, risks and deliverables for the manual testing process.

Tested application:

https://www.saucedemo.com/

SauceDemo is a demo e-commerce web application used for practicing software testing and test automation.

---

## 2. Project Objective

The main objective of this project is to manually test the main user flows of the SauceDemo application and document the testing process using clear QA artifacts.

The project focuses on validating the main functionalities of the application from the perspective of an end user.

Main objectives:

* Verify that users can log in with valid credentials
* Verify that users cannot log in with invalid credentials
* Verify that the products page is displayed correctly
* Verify that products can be added to the cart
* Verify that products can be removed from the cart
* Verify that the cart page displays selected products correctly
* Verify that the checkout process works correctly
* Verify that the order confirmation page is displayed after completing checkout
* Document test cases, bug reports and final test summary

---

## 3. Application Under Test

Application name: SauceDemo
Application URL: https://www.saucedemo.com/
Application type: Web application
Application category: Demo e-commerce website

Main application modules:

* Login page
* Products page
* Product sorting
* Cart page
* Checkout information page
* Checkout overview page
* Order confirmation page
* Logout functionality

---

## 4. Scope of Testing

The following areas are included in the testing scope:

### Login Functionality

* Login with valid credentials
* Login with invalid credentials
* Login with empty username
* Login with empty password
* Login with locked out user
* Error message validation

### Products Page

* Products page visibility
* Product names visibility
* Product prices visibility
* Product images visibility
* Add to cart functionality
* Remove from cart functionality
* Product sorting functionality

### Cart Functionality

* Cart icon visibility
* Cart badge update after adding a product
* Cart page navigation
* Product visibility inside cart
* Remove product from cart

### Checkout Flow

* Checkout button functionality
* Checkout form validation
* Checkout with valid user information
* Checkout with missing required fields
* Checkout overview validation
* Order completion validation

### Navigation

* Navigation between main application pages
* Logout functionality
* Back to products functionality after order completion

---

## 5. Out of Scope

The following areas are not included in the testing scope:

* Performance testing
* Security testing
* API testing
* Database testing
* Mobile application testing
* Cross-browser testing on multiple browsers
* Payment gateway testing
* Real order processing
* Real user account creation
* Email confirmation testing

---

## 6. Test Approach

The testing approach used for this project is manual functional testing.

The application will be tested from the perspective of an end user. Each test case will contain clear steps, expected results and actual results.

The testing process will include:

* Positive test scenarios
* Negative test scenarios
* Functional validation
* UI validation
* Basic regression testing
* Bug reporting
* Test summary reporting

The test cases will be grouped by functionality:

* Login
* Products
* Cart
* Checkout

---

## 7. Test Types

The following test types will be used:

### Functional Testing

Functional testing will be used to verify that the main features of the application work as expected.

Examples:

* User can log in successfully
* User can add products to cart
* User can complete checkout

### Negative Testing

Negative testing will be used to verify how the application behaves when invalid data or invalid actions are used.

Examples:

* Login with invalid credentials
* Checkout with empty required fields
* Login with locked out user

### UI Testing

UI testing will be used to verify that important interface elements are visible and displayed correctly.

Examples:

* Product names are visible
* Product prices are visible
* Cart icon is visible
* Error messages are displayed

### Regression Testing

Regression testing will be used to make sure that the main flows still work after changes or retesting.

Examples:

* Login still works
* Add to cart still works
* Checkout still works

---

## 8. Test Environment

Testing will be performed using the following environment:

Operating system: Windows
Browser: Google Chrome
Application URL: https://www.saucedemo.com/
Internet connection: Required
Testing type: Manual testing

Test data used:

Valid username:

```text
standard_user
```

Valid password:

```text
secret_sauce
```

Other available usernames:

```text
locked_out_user
problem_user
performance_glitch_user
error_user
visual_user
```

---

## 9. Entry Criteria

Testing can start when the following conditions are met:

* The SauceDemo application is accessible
* The tester has access to valid test credentials
* The main application pages can be opened in the browser
* The test plan has been created
* Test cases are ready to be executed
* The browser and internet connection are working

---

## 10. Exit Criteria

Testing can be considered complete when the following conditions are met:

* All planned test cases have been executed
* Passed and failed test cases have been documented
* Identified bugs have been reported
* The test summary report has been created
* Critical flows have been validated
* No blocking issue prevents the main user flow from being completed

---

## 11. Test Deliverables

The following QA documents will be created for this project:

* Test Plan
* Login Test Cases
* Products Test Cases
* Cart Test Cases
* Checkout Test Cases
* Bug Reports
* Test Summary Report
* README.md

---

## 12. Risks

Possible risks during testing:

* The demo application may be temporarily unavailable
* Some application behavior may be intentionally created for testing practice
* The application may behave differently for different demo users
* Browser cache may affect test execution
* Internet connection issues may interrupt testing
* Some defects may be part of the demo application's intended behavior

---

## 13. Assumptions

The following assumptions apply to this project:

* The application is stable enough for manual testing
* The provided demo credentials are valid
* The tested flows are representative of a basic e-commerce application
* The purpose of the project is learning and portfolio demonstration
* No real payment or real order processing is involved

---

## 14. Roles and Responsibilities

Tester responsibilities:

* Analyze the application functionality
* Create test cases
* Execute manual test cases
* Document actual results
* Report bugs
* Create the final test summary report
* Maintain project documentation

---

## 15. Final Conclusion

This test plan defines the testing strategy for the SauceDemo QA Test Documentation Project.

The project focuses on manual functional testing of the main SauceDemo flows, including login, products, cart and checkout.

The final goal is to demonstrate the ability to create structured QA documentation and document the testing process clearly.
