
# TEST RESULTS

| TC ID         | Requirements     | Priority | Date Run   | Run By           | Result | Explanation |
|---------------|------------------|----------|------------|------------------|--------|-------------|
| UA.LS.01      | 3.2.1.1          | H        | 2025-05-15 | Halit Emir Turan | Pass   | User registers a new account and successfully logs in with the newly created credentials. System verifies user session and maintains active login status. |
| UA.LS.02      | 3.2.1.1          | H        | 2025-05-15 | Halit Emir Turan | Pass   | User tries to log in with incorrect credentials and the system displays an appropriate error message (e.g., "Invalid username or password"). |
| UA.LS.03      | 3.2.1.1          | H        | 2025-05-15 | Halit Emir Turan | Pass   | User logs out of the application, and the session is terminated correctly. |
| UA.FP.01      | 3.2.1.2          | H        | 2025-05-15 | Halit Emir Turan | Pass   | User requests a password reset via email. The system sends a reset link, and user successfully resets the password through the link. |
| UA.FP.02      | 3.2.1.2          | M        | 2025-05-15 | Halit Emir Turan | Pass   | User provides an invalid email for password reset, and the system displays an error message (e.g., "Email not found"). |
| UA.FP.03      | 3.2.1.2          | L        | 2025-05-15 | Halit Emir Turan | Pass   | User resets password and tries to log in with the new credentials. System confirms successful login with the new password. |
| NCM.NC.01     | 3.2.8            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User creates a new note with formatted text, inserts an image, and adds a hyperlink. The system verifies that all elements are correctly displayed in the note. |
| NCM.NC.02     | 3.2.8            | H        | 2025-05-15 | Halit Emir Turan | Pass   | The user edits an existing note by changing the content of the note. The system saves and displays the changes correctly. |
| NCM.NC.03     | 3.2.8            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User deletes a note and confirms that it is permanently removed from the system with no trace. |
| NCM.NC.04     | 3.2.8            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User organizes notes by creating folders, adding tags, and categorizing them. The system verifies that notes are placed in the correct folders and tags are applied. |
| NCM.NC.05     | 3.2.8            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User moves a note to a different folder and checks that the note appears in the new folder without losing any content. |
| AIQA.PROC.01  | 3.2.3            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User highlights a text section in the note and asks a question. The system correctly processes the question and generates a relevant AI response. |
| AIQA.PROC.02  | 3.2.3            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User asks a vague or unclear question, and the system prompts the user for clarification. |
| AIQA.RESP.01  | 3.2.3            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User chooses to add the AI-generated response to the note, and the system correctly formats and saves the response. |
| AIQA.RESP.02  | 3.2.3            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User chooses to display the AI-generated response as a pop-up, and the system shows it correctly. |
| TM.CREATE.01  | 3.2.4            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User creates a new task with a title, description, and due date. The system saves and displays the task correctly. |
| TM.CREATE.02  | 3.2.4            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User sets a reminder for a task, and the system sends a notification at the scheduled time. |
| TM.TRACK.01   | 3.2.4            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User marks a task as "Completed," and the system updates the status accordingly. |
| TM.TRACK.02   | 3.2.4            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User modifies an existing task (e.g., changes due date, updates priority), and the system saves the changes correctly. |
| TM.TRACK.03   | 3.2.4            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User deletes a task, and the system removes it from the note and task list. |
| CPA.SYNC.01   | 3.2.5            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User edits a note on iOS, and the changes reflect on Android and Web. |
| CPA.SYNC.02   | 3.2.5            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User adds a task on Android, and it appears correctly on other platforms. |
| CPA.SYNC.03   | 3.2.5            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User deletes a note on one platform, and it is removed across all devices. |
| DUP.UPLOAD.01 | 3.2.7            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User uploads a supported document, and the system extracts text correctly. |
| DUP.UPLOAD.02 | 3.2.7            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User uploads a supported document, and its content appears in the app. |
| DUP.UPLOAD.03 | 3.2.7            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User uploads an unsupported file format, and the system shows an error message. |
| OCRF.ACC.01   | 3.2.7            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User scans a printed document, and the extracted text matches the original. |
| OCRF.ACC.02   | 3.2.7            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User scans handwritten text, and OCR extracts it with high accuracy. |
| OCRF.ACC.03   | 3.2.7            | L        | 2025-05-15 | Halit Emir Turan | Pass   | User scans an image with blurry text, and the system requests a clearer image. |
| RTC.EDIT.01   | 3.2.6            | H        | 2025-05-15 | Halit Emir Turan | Pass   | Two users edit a shared note at the same time, and both changes appear in real time. |
| RTC.EDIT.02   | 3.2.6            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User adds a comment to a shared note, and the collaborator sees it instantly. |
| RTC.EDIT.03   | 3.2.6            | M        | 2025-05-15 | Halit Emir Turan | Pass   | A user is editing offline, and their changes sync when they reconnect. |
| NSO.SEARCH.01 | 3.2.4 , 3.2.2    | H        | 2025-05-15 | Halit Emir Turan | Pass   | User searches for a note by title, and it appears in the results. |
| NSO.SEARCH.02 | 3.2.4 , 3.2.2    | M        | 2025-05-15 | Halit Emir Turan | Pass   | User searches for a keyword, and relevant notes are displayed. |
| NSO.SEARCH.03 | 3.2.4 , 3.2.2    | L        | 2025-05-15 | Halit Emir Turan | Pass   | User filters notes by tags, and only matching notes are shown. |
| NR.ALERT.01   | 3.2.2 , 3.2.6    | H        | 2025-05-15 | Halit Emir Turan | Pass   | User sets a reminder for a task, and the system sends a notification. |
| NR.ALERT.02   | 3.2.2 , 3.2.6    | M        | 2025-05-15 | Halit Emir Turan | Pass   | A shared note is edited, and all collaborators receive an update alert. |
| NR.ALERT.03   | 3.2.2 , 3.2.6    | L        | 2025-05-15 | Halit Emir Turan | Pass   | User receives an AI-generated insight notification. |
| OM.ACCESS.01  | 3.2.6            | H        | 2025-05-15 | Halit Emir Turan | Could not be officially tested.  | User opens and edits a note while offline, and changes sync when reconnected. |
| OM.ACCESS.02  | 3.2.6            | M        | 2025-05-15 | Halit Emir Turan | Could not be officially tested.   | User creates a new note while offline, and it appears in the app. |
| OM.ACCESS.03  | 3.2.6            | M        | 2025-05-15 | Halit Emir Turan | Could not be officially tested.  | User tries to use AI-powered features offline, and the system displays a message indicating that internet access is required. |
| UA.SECURE.01  | 3.2.9            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User successfully signs up with email and password. |
| UA.SECURE.02  | 3.2.9            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User logs in with valid credentials and is granted access. |
| UA.SECURE.03  | 3.2.9            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User enters incorrect credentials, and the system displays an error message. |
| UA.SECURE.04  | 3.2.9            | H        | 2025-05-15 | Halit Emir Turan | Pass   | User enables two-factor authentication and successfully logs in with a secondary verification code. |
| UA.SECURE.05  | 3.2.9            | M        | 2025-05-15 | Halit Emir Turan | Pass   | User forgets their password and successfully resets it via email. |

# **SUMMARY OF TEST RESULTS**

| Priority | Number of TCs | Executed | Passed |
|----------|----------------|----------|--------|
| High     | 21             | 21       | 20    |
| Medium   | 21             | 21       | 19     |
| Low      | 4              | 4        | 4      |
| **Total**    | **46**             | **46**       | **43**     |

# **EXIT CRITERIA**

| Criteria                                                         | Result |
|------------------------------------------------------------------|--------|
| %100 of the test cases are executed                              | Not Met   |
| %95 of the test cases are passed                                 | Met    |
| All High (H) and Medium (M) priorities of test cases passed      | Not Met    |




