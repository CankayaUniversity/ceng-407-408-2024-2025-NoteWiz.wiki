


| TC ID     | Requirements | Priority | Scenario Description                                                                 | Result |
|----------|--------------|----------|---------------------------------------------------------------------------------------|--------|
| UA.LS.01 | 3.2.1.1      | H        | User registers a new account and successfully logs in with the newly created credentials. System verifies user session and maintains active login status. | Pass   |
| UA.LS.02 | 3.2.1.1      | H        | User tries to log in with incorrect credentials and the system displays an appropriate error message (e.g., "Invalid username or password"). | Pass   |
| UA.LS.03 | 3.2.1.1      | H        | User logs out of the application, and the session is terminated correctly.           | Pass   |
| UA.FP.01 | 3.2.1.2      | H        | User requests a password reset via email. The system sends a reset link, and user successfully resets the password through the link. | Pass   |
| UA.FP.02 | 3.2.1.2      | M        | User provides an invalid email for password reset, and the system displays an error message (e.g., "Email not found"). | Pass   |
| UA.FP.03 | 3.2.1.2      | L        | User resets password and tries to log in with the new credentials. System confirms successful login with the new password. | Pass   |
| NCM.NC.01 | 3.2.8        | H        | User creates a new note with formatted text, inserts an image, and adds a hyperlink. The system verifies that all elements are correctly displayed in the note. |Pass   |
| NCM.NC.02 | 3.2.8        | H        | The user edits an existing note by changing the content of the note. The system saves and displays the changes correctly. |Pass   |
| NCM.NC.03 | 3.2.8        | M        | User deletes a note and confirms that it is permanently removed from the system with no trace. |Pass   |
| NCM.NC.04 | 3.2.8        | M        | User organizes notes by creating folders, adding tags, and categorizing them. The system verifies that notes are placed in the correct folders and tags are applied. |Pass   |
| NCM.NC.05 | 3.2.8        | H        | User moves a note to a different folder and checks that the note appears in the new folder without losing any content. |Pass   |
| AIQA.PROC.01  | 3.2.3        | H        | User highlights a text section in the note and asks a question. The system correctly processes the question and generates a relevant AI response. |Pass   |
| AIQA.PROC.02  | 3.2.3        | H        | User asks a vague or unclear question, and the system prompts the user for clarification. |Pass   |
| AIQA.RESP.01  | 3.2.3        | M        | User chooses to add the AI-generated response to the note, and the system correctly formats and saves the response. |Pass   |
| AIQA.RESP.02  | 3.2.3        | M        | User chooses to display the AI-generated response as a pop-up, and the system shows it correctly. |Pass   |
| TM.CREATE.01  | 3.2.4        | H        | User creates a new task inside a note with a title, description, and due date. The system saves and displays the task correctly. |Pass   |
| TM.CREATE.02  | 3.2.4        | M        | User sets a reminder for a task, and the system sends a notification at the scheduled time. |Pass   |
| TM.TRACK.01   | 3.2.4        | M        | User marks a task as "Completed," and the system updates the status accordingly.     |Pass   |
| TM.TRACK.02   | 3.2.4        | M        | User modifies an existing task (e.g., changes due date, updates priority), and the system saves the changes correctly. |Pass   |
| TM.TRACK.03   | 3.2.4        | M        | User deletes a task, and the system removes it from the note and task list.          |Pass   |
| CPA.SYNC.01   | 3.2.5        | H        | User edits a note on iOS, and the changes reflect on Android and Web.                |Pass   |
| CPA.SYNC.02   | 3.2.5        | H        | User adds a task on Android, and it appears correctly on other platforms.            |Pass   |
| CPA.SYNC.03   | 3.2.5        | M        | User deletes a note on one platform, and it is removed across all devices.           |Pass   |
| DUP.UPLOAD.01 | 3.2.7        | H        | User uploads a supported document, and the system extracts text correctly.           |Pass   |
| DUP.UPLOAD.02 | 3.2.7        | M        | User uploads a supported document, and its content appears in the app.               |Pass   |
| DUP.UPLOAD.03 | 3.2.7        | M        | User uploads an unsupported file format, and the system shows an error message.      |Pass   |
| OCRF.ACC.01   | 3.2.7        | H        | User scans a printed document, and the extracted text matches the original.          |Pass   |
| OCRF.ACC.02   | 3.2.7        | M        | User scans handwritten text, and OCR extracts it with high accuracy.                 |Pass   |
| OCRF.ACC.03   | 3.2.7        | L        | User scans an image with blurry text, and the system requests a clearer image.       |Pass   |
| RTC.EDIT.01   | 3.2.6        | H        | Two users edit a shared note at the same time, and both changes appear in real time. |Pass   |
| RTC.EDIT.02   | 3.2.6        | M        | User adds a comment to a shared note, and the collaborator sees it instantly.        |Pass   |
| RTC.EDIT.03   | 3.2.6        | M        | A user is editing offline, and their changes sync when they reconnect.               |Pass   |
| NSO.SEARCH.01 | 3.2.4 , 3.2.2     | H        | User searches for a note by title, and it appears in the results.                    |Pass   |
| NSO.SEARCH.02 | 3.2.4 , 3.2.2     | M        | User searches for a keyword, and relevant notes are displayed.                       |Pass   |
| NSO.SEARCH.03 | 3.2.4 , 3.2.2     | L        | User filters notes by tags, and only matching notes are shown.                       |Pass   |
| NR.ALERT.01   | 3.2.2 , 3.2.6     | H        | User sets a reminder for a task, and the system sends a notification.                |Pass   |
| NR.ALERT.02   | 3.2.2 , 3.2.6     | M        | A shared note is edited, and all collaborators receive an update alert.              |Pass   |
| NR.ALERT.03   | 3.2.2 , 3.2.6     | L        | User receives an AI-generated insight notification.                                  |Pass   |
| OM.ACCESS.01  | 3.2.6        | H        | User opens and edits a note while offline, and changes sync when reconnected.        |Pass   |
| OM.ACCESS.02  | 3.2.6        | M        | User creates a new note while offline, and it appears in the app.                    |Pass   |
| OM.ACCESS.03  | 3.2.6        | M        | User tries to use AI-powered features offline, and the system displays a message indicating that internet access is required. |Pass   |
| UA.SECURE.01  | 3.2.9        | H        | User successfully signs up with email and password.                                  |Pass   |
| UA.SECURE.02  | 3.2.9        | H        | User logs in with valid credentials and is granted access.                           |Pass   |
| UA.SECURE.03  | 3.2.9        | M        | User enters incorrect credentials, and the system displays an error message.         |Pass   |
| UA.SECURE.04  | 3.2.9        | H        | User enables two-factor authentication and successfully logs in with a secondary verification code. |Pass   |
| UA.SECURE.05  | 3.2.9        | M        | User forgets their password and successfully resets it via email.                    |Pass   |

### Summary of the Test Results
**According to our test results, we provided 3 of the Exit Criteria:**
* 100% of the test cases are successfully executed.