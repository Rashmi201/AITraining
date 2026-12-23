# Login Screen Test Case

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC_LOGIN_001 |
| Test Case Title | Verify successful login with valid credentials |
| Module | Login Screen |
| Test Type | Functional / Positive |
| Priority | High |
| Automation Candidate | Yes |

## Objective

Verify that a registered and active user can successfully log in using valid credentials and is redirected to the correct post-login page.

## Preconditions

1. The application is accessible.
2. A registered and active test account exists.
3. The valid username/email and password are available.
4. The user is on the login screen.
5. The application and authentication service are available.

## Test Data

| Data | Value |
|---|---|
| Username/Email | Valid registered username or email |
| Password | Valid password for the registered account |

## Test Steps and Expected Results

| Step | Action | Expected Result |
|---|---|---|
| 1 | Open the application URL. | The login screen is displayed without errors. |
| 2 | Verify all login-screen elements. | Username/email field, password field, Login button, and configured links such as Forgot Password or Sign Up are displayed and aligned correctly. |
| 3 | Leave the username/email and password fields empty and select **Login**. | Required-field validation messages are displayed. Authentication is not submitted. |
| 4 | Enter the valid username/email. | The value is accepted and displayed in the username/email field. |
| 5 | Enter the valid password. | The password is masked according to the configured password behavior. |
| 6 | Select **Login**. | The login request is submitted once and a loading or processing state is shown if configured. |
| 7 | Wait for the authentication response. | The user is authenticated successfully. |
| 8 | Verify navigation. | The user is redirected to the expected post-login page or dashboard. |
| 9 | Verify the authenticated session. | The authenticated user's name, role, or session indicator is displayed correctly. |
| 10 | Refresh the post-login page. | The authenticated session remains valid when session persistence is required. |

## Postconditions

- The user is authenticated.
- A valid session or token is created.
- The user is on the expected post-login page.
- The password is not exposed in the URL, browser console, page source, or logs.

## Additional Login Screen Checks

The following checks should be covered by related test cases:

| Test Case ID | Scenario | Expected Result |
|---|---|---|
| TC_LOGIN_002 | Invalid username/email and valid password | Authentication fails with a generic error message; the user remains on the login screen. |
| TC_LOGIN_003 | Valid username/email and invalid password | Authentication fails with a generic error message; the user remains on the login screen. |
| TC_LOGIN_004 | Empty username/email | A required-field message is displayed for username/email. |
| TC_LOGIN_005 | Empty password | A required-field message is displayed for password. |
| TC_LOGIN_006 | Password visibility toggle | The password is shown or masked according to the selected toggle state. |
| TC_LOGIN_007 | Enter key pressed in password field | Login is submitted when keyboard submission is supported. |
| TC_LOGIN_008 | Multiple rapid Login selections | Only one authentication request is submitted, or duplicate submission is prevented. |
| TC_LOGIN_009 | Authentication service unavailable | A clear, user-friendly error is displayed without exposing technical details. |
| TC_LOGIN_010 | Session timeout or expired session | The user is redirected to login or prompted to reauthenticate according to the application design. |
| TC_LOGIN_011 | Account lockout after repeated failures | The account is locked according to the configured security policy and a safe message is displayed. |
| TC_LOGIN_012 | Login page accessed on mobile and desktop | The layout is responsive, readable, usable, and has no overlapping controls. |
| TC_LOGIN_013 | Login page accessibility check | Controls are keyboard-accessible, have labels, and provide accessible error announcements. |
| TC_LOGIN_014 | Login page security check | Password is transmitted securely, not stored in plain text, and sensitive data is not exposed in URLs or logs. |

## Notes

- Actual field labels, validation messages, authentication rules, and post-login destination may differ by application.
- Error messages should not reveal whether the username or password is incorrect.
- Critical security behavior should be confirmed with the application's security requirements.
