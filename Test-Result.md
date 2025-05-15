| TC ID     | Requirements | Priority | Scenario Description                                                                 | Result |
|----------|--------------|----------|---------------------------------------------------------------------------------------|--------|
| UA.LS.01 | 3.2.1.1      | H        | User registers a new account and successfully logs in with the newly created credentials. System verifies user session and maintains active login status. | Pass   |
| UA.LS.02 | 3.2.1.1      | H        | User tries to log in with incorrect credentials and the system displays an appropriate error message (e.g., "Invalid username or password"). | Pass   |
| UA.LS.03 | 3.2.1.1      | H        | User logs out of the application, and the session is terminated correctly.           | Pass   |
| UA.FP.01 | 3.2.1.2      | H        | User requests a password reset via email. The system sends a reset link, and user successfully resets the password through the link. | Pass   |
| UA.FP.02 | 3.2.1.2      | M        | User provides an invalid email for password reset, and the system displays an error message (e.g., "Email not found"). | Pass   |
| UA.FP.03 | 3.2.1.2      | L        | User resets password and tries to log in with the new credentials. System confirms successful login with the new password. | Pass   |