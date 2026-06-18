# Bug Report 002 - Slow Login Performance

## Bug ID

BUG_002

## Title

Login takes too long when using performance_glitch_user.

## Application

SauceDemo

## Application URL

https://www.saucedemo.com/

## Environment

* Operating System: Windows
* Browser: Google Chrome
* Testing Type: Manual Testing
* User Account: performance_glitch_user

## Severity

Medium

## Priority

Medium

## Status

Open

## Preconditions

* The SauceDemo application is accessible
* The tester is on the login page
* The tester has access to the `performance_glitch_user` account

## Test Data

Username:

```text
performance_glitch_user
```

Password:

```text
secret_sauce
```

## Steps to Reproduce

1. Open the SauceDemo application.
2. Enter username `performance_glitch_user`.
3. Enter password `secret_sauce`.
4. Click the Login button.
5. Observe how long it takes for the Products page to load.

## Actual Result

After clicking the Login button, the application takes significantly longer than expected to redirect the user to the Products page.

## Expected Result

The user should be redirected to the Products page within a normal loading time after entering valid credentials.

## Impact

The slow login response may create a poor user experience. Users may think the application is frozen or that the login action did not work.

## Attachment

Not attached.

## Notes

This issue was observed using the `performance_glitch_user` account, which appears to simulate slow application behavior.
