# Test Summary Report - SauceDemo Web Application

## 1. Introduction

This document represents the test summary report for the SauceDemo QA Test Documentation Project.

The purpose of this report is to summarize the testing activities performed for the SauceDemo web application, including test scope, executed test cases, test results, identified bugs and final conclusion.

Tested application:

https://www.saucedemo.com/

---

## 2. Project Overview

SauceDemo is a demo e-commerce web application used for practicing software testing and test automation.

The application includes common e-commerce flows such as login, product browsing, cart management and checkout.

The main goal of this project was to create structured QA documentation and demonstrate manual testing skills.

---

## 3. Testing Scope

The following areas were included in the testing scope:

* Login functionality
* Products page
* Product sorting
* Add to cart functionality
* Remove from cart functionality
* Cart page
* Checkout information page
* Checkout overview page
* Order completion page
* Negative login scenarios
* Negative checkout scenarios
* UI validation
* Bug reporting

---

## 4. Out of Scope

The following areas were not included in this testing project:

* Performance testing
* Security testing
* API testing
* Database testing
* Mobile application testing
* Payment testing
* Real order processing
* Cross-browser testing on multiple browsers

---

## 5. Test Environment

Testing was documented for the following environment:

| Item                      | Details         |
| ------------------------- | --------------- |
| Operating System          | Windows         |
| Browser                   | Google Chrome   |
| Application Type          | Web application |
| Testing Type              | Manual testing  |
| Test Documentation Format | Markdown        |
| Version Control           | Git / GitHub    |

---

## 6. Test Case Summary

The project contains a total of **61 manual test cases**.

| Module   | Number of Test Cases |
| -------- | -------------------: |
| Login    |                   10 |
| Products |                   16 |
| Cart     |                   15 |
| Checkout |                   20 |
| Total    |                   61 |

---

## 7. Test Execution Summary

| Status         | Number of Test Cases |
| -------------- | -------------------: |
| Passed         |                   58 |
| Failed         |                    3 |
| Blocked        |                    0 |
| Not Run        |                    0 |
| Total Executed |                   61 |

---

## 8. Defects Summary

A total of **3 defects** were documented during the testing process.

| Bug ID  | Title                                                                                         | Severity | Priority | Status |
| ------- | --------------------------------------------------------------------------------------------- | -------- | -------- | ------ |
| BUG_001 | Incorrect product images are displayed on the Products page when logging in with problem_user | Medium   | Medium   | Open   |
| BUG_002 | Login takes too long when using performance_glitch_user                                       | Medium   | Medium   | Open   |
| BUG_003 | Visual layout issues are displayed on the Products page when using visual_user                | Low      | Medium   | Open   |

---

## 9. Summary by Module

### Login

The login functionality was tested using valid credentials, invalid credentials, empty fields and locked out user credentials.

Main validations:

* Login with valid credentials
* Login with invalid username
* Login with invalid password
* Login with empty username
* Login with empty password
* Login with locked out user
* Error message validation

Result:

Most login scenarios worked as expected. A performance-related issue was documented when using `performance_glitch_user`.

---

### Products Page

The Products page was tested for product visibility, product names, product prices, product images, add to cart functionality, remove functionality and sorting options.

Main validations:

* Products page visibility
* Product list visibility
* Product names and prices
* Product images
* Add to cart button
* Remove button
* Sorting functionality
* Product details page navigation

Result:

Most Products page scenarios worked as expected. Issues were documented for incorrect product images and visual layout problems when using specific demo users.

---

### Cart

The Cart functionality was tested by adding products, removing products, validating cart badge behavior and checking product details inside the cart.

Main validations:

* Cart icon visibility
* Cart page navigation
* Product visibility in cart
* Product quantity
* Product price
* Remove product from cart
* Continue Shopping button
* Checkout button

Result:

The Cart functionality worked as expected for the tested scenarios.

---

### Checkout

The Checkout flow was tested using valid user information, missing required fields and order completion.

Main validations:

* Checkout Information page
* Required field validation
* Checkout Overview page
* Product details on overview page
* Price summary
* Finish order
* Order confirmation message
* Back Home button

Result:

The Checkout flow worked as expected for the tested scenarios. Required field validation messages were displayed when mandatory fields were missing.

---

## 10. Bugs Identified

### BUG_001 - Incorrect Product Images Displayed

When logging in with `problem_user`, the product images displayed on the Products page do not match the corresponding products.

Impact:

This can confuse users because the product image does not match the product name or description.

---

### BUG_002 - Slow Login Performance

When logging in with `performance_glitch_user`, the application takes longer than expected to redirect the user to the Products page.

Impact:

This can create a poor user experience because users may think the application is frozen or not responding.

---

### BUG_003 - Visual Layout Issue on Products Page

When logging in with `visual_user`, the Products page displays visual layout inconsistencies.

Impact:

This affects the visual quality of the application and may reduce user trust.

---

## 11. Overall Test Result

The main user flows of the SauceDemo application were successfully documented and tested.

The core functionality works as expected for the standard user flow:

* Login
* Products page
* Add to cart
* Cart validation
* Checkout
* Order completion

Some issues were identified when using special demo users designed to simulate application problems.

Overall result:

```text
Passed with minor issues
```

---

## 12. Final Conclusion

The SauceDemo web application is stable for the main standard user flow.

The standard user can successfully log in, view products, add products to cart, complete checkout and reach the order confirmation page.

The documented issues are mainly related to specific demo users that simulate defects, such as incorrect product images, slow performance and visual layout problems.

This project demonstrates the ability to create structured QA documentation, including a test plan, manual test cases, bug reports and a final test summary report.

---

## 13. Recommendations

Recommended next steps:

* Retest the reported defects after fixes
* Add screenshots or video attachments for each bug report
* Execute the same test cases on another browser
* Add more exploratory testing scenarios
* Add accessibility testing checks
* Add test execution status directly inside each test case document
* Link the documentation project with the related automation project

---

## 14. Final Status

| Item                | Status    |
| ------------------- | --------- |
| Test Plan           | Completed |
| Login Test Cases    | Completed |
| Products Test Cases | Completed |
| Cart Test Cases     | Completed |
| Checkout Test Cases | Completed |
| Bug Reports         | Completed |
| Test Summary Report | Completed |

Final project status:

```text
Completed
```
