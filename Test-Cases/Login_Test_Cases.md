# Login Test Cases - SauceDemo

## Module: Login

This document contains manual test cases for the login functionality of the SauceDemo web application.

Tested application:

https://www.saucedemo.com/

---

## Test Data

Valid username:

```text
standard_user
```

Valid password:

```text
secret_sauce
```

Invalid username:

```text
invalid_user
```

Invalid password:

```text
wrong_password
```

Locked out username:

```text
locked_out_user
```

---

## Login Test Cases

| Test Case ID | Test Scenario                                       | Preconditions                            | Test Steps                                                                              | Test Data                                        | Expected Result                                                           | Actual Result  | Status  |
| ------------ | --------------------------------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------- | -------------- | ------- |
| TC_LOGIN_001 | Verify successful login with valid credentials      | User is on the SauceDemo login page      | 1. Enter valid username 2. Enter valid password 3. Click Login button                   | Username: standard_user Password: secret_sauce   | User should be logged in successfully and redirected to the Products page | To be executed | Not Run |
| TC_LOGIN_002 | Verify login with invalid username                  | User is on the SauceDemo login page      | 1. Enter invalid username 2. Enter valid password 3. Click Login button                 | Username: invalid_user Password: secret_sauce    | Error message should be displayed and user should not be logged in        | To be executed | Not Run |
| TC_LOGIN_003 | Verify login with invalid password                  | User is on the SauceDemo login page      | 1. Enter valid username 2. Enter invalid password 3. Click Login button                 | Username: standard_user Password: wrong_password | Error message should be displayed and user should not be logged in        | To be executed | Not Run |
| TC_LOGIN_004 | Verify login with empty username and empty password | User is on the SauceDemo login page      | 1. Leave username field empty 2. Leave password field empty 3. Click Login button       | Username: empty Password: empty                  | Error message should be displayed for missing username                    | To be executed | Not Run |
| TC_LOGIN_005 | Verify login with empty username                    | User is on the SauceDemo login page      | 1. Leave username field empty 2. Enter valid password 3. Click Login button             | Username: empty Password: secret_sauce           | Error message should be displayed for missing username                    | To be executed | Not Run |
| TC_LOGIN_006 | Verify login with empty password                    | User is on the SauceDemo login page      | 1. Enter valid username 2. Leave password field empty 3. Click Login button             | Username: standard_user Password: empty          | Error message should be displayed for missing password                    | To be executed | Not Run |
| TC_LOGIN_007 | Verify login with locked out user                   | User is on the SauceDemo login page      | 1. Enter locked out username 2. Enter valid password 3. Click Login button              | Username: locked_out_user Password: secret_sauce | Error message should be displayed saying the user is locked out           | To be executed | Not Run |
| TC_LOGIN_008 | Verify error message can be closed                  | Error message is displayed on login page | 1. Trigger a login error 2. Click the close icon on the error message                   | Invalid login data                               | Error message should disappear after clicking close icon                  | To be executed | Not Run |
| TC_LOGIN_009 | Verify username and password fields are visible     | User is on the SauceDemo login page      | 1. Open SauceDemo login page 2. Observe login form fields                               | N/A                                              | Username field, password field and login button should be visible         | To be executed | Not Run |
| TC_LOGIN_010 | Verify login button is visible and clickable        | User is on the SauceDemo login page      | 1. Open SauceDemo login page 2. Observe Login button 3. Click Login button without data | N/A                                              | Login button should be visible and clickable                              | To be executed | Not Run |

---

## Notes

These test cases cover positive and negative login scenarios.

The main purpose is to verify that the login functionality works correctly and that proper validation messages are displayed when invalid data is used.
