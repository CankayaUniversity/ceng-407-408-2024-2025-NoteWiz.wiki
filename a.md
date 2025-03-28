## ÇANKAYA UNIVERSITY

## FACULTY OF ENGINEERING

## COMPUTER ENGINEERING DEPARTMENT





Test Plan, Test Design Specifications and Test Cases

Version 1





## CENG 408

Innovative System Design and Development II



## SUMMER TRAINING

## INFORMATION SYSTEM





Name Surname

Student Number

Name Surname

Student Number



Advisor: The name of your advisor

Table of Contents





## INTRODUCTION

Version Control

| Version No | Description of Changes | Date |

|---|---|---|

| 1.0 | First Version | April 15, 2025 |



Overview

This is the verification and validation test plan for the NoteWiz project. The system aims to enhance note-taking through AI-powered features such as smart summarization, real-time collaboration, and task management, helping users organize and manage notes, tasks, and projects more efficiently.

Scope

This document outlines the test plan, design specifications, and test cases for key features of the NoteWiz platform. It covers note creation, AI interaction for question-answering, task scheduling, cross-device synchronization, collaborative note sharing, and OCR functionality to ensure accurate text extraction from images and scanned documents.





Terminology



| Acronym | Definition |

|---|---|

| OCR | Technology used to extract text from images or scanned documents. |

| AI | Technology used to perform tasks typically requiring human intelligence, such as summarization and question-answering |

| API | A set of rules and protocols used for building and interacting with software applications. |

| UI | The visual elements and design through which users interact with the application. |



## FEATURES TO BE TESTED

A brief description of the main features to be tested is given in this section. A test design specification for every significant feature is appended at the end of the test plan document.



2.1 User Authentication and Account Management (UA)



Log In and Sign Up:Verifies the process of user registration, login functionality, and session management. Ensures that users can create new accounts, log in securely, and maintain an active session.

Forgot/Change Password:Verifies the ability for users to recover or reset passwords securely. Ensures that the password reset process works properly via email or other secure means.

2.2 Note Creation and Management (NCM)

Note Creation and Editing
 Allows users to create, edit, delete, and organize notes with rich text formatting (images, text, and links). Verifies the ability to handle multiple note formats and organizational features like folders, tags, and categories.

2.3 AI-powered Question Asking (AIQA)

AI Interaction for Question-Answering
 Enables users to interact with AI by asking questions based on highlighted text in their notes. Verifies that users can ask questions, receive answers from the AI, and either add the responses to notes or use them as pop-up items.

2.4 Task Management (TM)

Task Creation and Management
 Allows users to create, manage, and track tasks within notes. Verifies the ability to set reminders, update task statuses, and organize tasks with due dates and deadlines.

2.5 Cross-Platform Accessibility (CPA)

Multi-Platform Synchronization
 Ensures that the application’s features are accessible on multiple platforms, including iOS, Android, and Web. Verifies the synchronization of notes and tasks across devices, ensuring users can access their data from any platform.

2.6 Document Upload and Processing (DUP)

Document Upload and OCR Processing
 Verifies the ability for users to upload documents (such as PDFs, Word files, etc.) and process them within the app. Tests the OCR functionality to extract text from uploaded documents accurately.

2.7 OCR Functionality (OCRF)

Optical Character Recognition (OCR)
 Verifies the accuracy and reliability of the OCR feature. Ensures that text can be correctly extracted from images or scanned documents and used within the app.

2.8 Real-Time Collaboration (RTC)
 Verifies the ability of multiple users to collaborate on shared notes simultaneously. Includes real-time updates, editing, and commenting on shared notes.

2.9 Note Search and Organization (NSO)

Search and Organization
 Tests the functionality of the search feature within the app. Verifies the ability to search through notes efficiently, as well as organize them with tags, folders, and filters for easier management.

2.10 Notifications and Reminders (NR)
 Verifies the functionality of notifications and reminders. Ensures that users receive alerts for task deadlines, updates to shared notes, or new AI-generated insights within the app.

2.11  Offline Mode(OM)

The offline mode, which allows users to access and edit notes without an internet connection, will be tested for basic note creation, editing, and viewing. However, AI-powered features such as question asking and AI-generated content will not be available in offline mode, as they require an internet connection. This feature will be further refined and tested in future releases.

2.12 User Authentication (UA)

The user authentication process, including login and sign-up, will be tested for basic functionality, ensuring that users can securely log in and access their accounts. Two-factor authentication (2FA) will also be tested to add an additional layer of security, requiring users to verify their identity with a secondary method (e.g., a code sent via SMS or generated by an authenticator app).

## FEATURES NOT TO BE TESTED

Third-Party Integrations

Explanation: Integrations with third-party services (such as Google Drive, Dropbox, or other cloud storage services) are not included in this testing phase. These integrations will be tested in future releases once the basic functionality of NoteWiz is confirmed.

Multiple User Roles and Permissions

Explanation: While note sharing and collaboration are being tested, complex user roles and permissions (e.g., admin roles, restricted access) are not yet implemented and will be tested in later releases.

Advanced Security

Explanation: While the application currently provides basic user authentication functionality, advanced security measures such as data encryption, two-factor authentication, and security protocols are not complete.





## ITEM PASS/FAIL CRITERIA

The considered result is that a test case has passed as far as all of its expected results are concerned. If one expected effect does not occur and/or an error or exception occurs during its evaluation, the test case is considered to have failed.

Exit Criteria

Describe under what conditions the testing of the product is considered successful.  Some examples are:

100% of the test cases are executed

95% of the test cases passed

All High and Medium Priority test cases passed

No unresolved critical or major bugs remain



## REFERENCES

TeamID_202416_SRS_Document, March 17, 2025

TeamID_202416_SDD_Document,March 17, 2025

## TEST DESIGN SPECIFICATIONS

User Authentication and Account Management (UA)

Subfeatures to be tested

6.1.1.1 Log In and Sign Up (UA.LS)

Verifies the process of user registration, login functionality, and session management.

Ensures that users can create new accounts, log in securely, and maintain an active session.

6.1.1.2 Forgot/Change Password (UA.FP)

Verifies the ability for users to recover or reset passwords securely.

Ensures that the password reset process works properly via email or other secure means.

Test Cases



| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| UA.LS.01 | 3.2.1.1 | H | User registers a new account and successfully logs in with the newly created credentials. System verifies user session and maintains active login status. |

| UA.LS.02 | 3.2.1.1 | H | User tries to log in with incorrect credentials and the system displays an appropriate error message (e.g., "Invalid username or password"). |

| UA.LS.03 | 3.2.1.1 | H | User logs out of the application, and the session is terminated correctly. |

| UA.FP.01 | 3.2.1.2 | H | User requests a password reset via email. The system sends a reset link, and user successfully resets the password through the link. |

| UA.FP.02 | 3.2.1.2 | M | User provides an invalid email for password reset, and the system displays an error message (e.g., "Email not found"). |

| UA.FP.03 | 3.2.1.2 | L | User resets password and tries to log in with the new credentials. System confirms successful login with the new password. |



Note Creation and Management (NCM)

6.2.1 Subfeatures to be tested

6.2.1.1 Note Creation and Editing (NCM.NC)

Allows users to create, edit, delete, and organize notes with rich text formatting (images, text, and links).

Verifies the ability to handle multiple note formats and organizational features like folders, tags, and categories.

Test Cases



| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| NCM.NC.01 | 3.2.8 | H | User creates a new note with formatted text, inserts an image, and adds a hyperlink. The system verifies that all elements are correctly displayed in the note. |

| NCM.NC.02 | 3.2.8 | H | The user edits an existing note by changing the content of the note. The system saves and displays the changes correctly. |

| NCM.NC.03 | 3.2.8 | M | User deletes a note and confirms that it is permanently removed from the system with no trace. |

| NCM.NC.04 | 3.2.8- | M | User organizes notes by creating folders, adding tags, and categorizing them. The system verifies that notes are placed in the correct folders and tags are applied. |

| NCM.NC.05 | 3.2.8 | H | User moves a note to a different folder and checks that the note appears in the new folder without losing any content. |



6.3AI-powered Question Asking (AIQA)

6.3.1 Subfeatures to be tested

6.3.1.1 AI Question Processing (AIQA.PROC)
 Users can highlight text in a note and ask AI-generated questions. The system should accurately interpret the question and provide an appropriate response based on the note's content.

6.3.1.2 AI Response Handling (AIQA.RESP)
 Users should be able to add AI-generated answers to their notes or display them as pop-up items for quick reference. The system should correctly format and store these responses.

6.2.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| AIQA.PROC.01 | 3.2.3 | H | User highlights a text section in the note and asks a question. The system correctly processes the question and generates a relevant AI response. |

| AIQA.PROC.02 | 3.2.3 | H | User asks a vague or unclear question, and the system prompts the user for clarification. |

| AIQA.RESP.01 | 3.2.3 | M | User chooses to add the AI-generated response to the note, and the system correctly formats and saves the response. |

| AIQA.RESP.02 | 3.2.3 | M | User chooses to display the AI-generated response as a pop-up, and the system shows it correctly. |



6.4 Task Management (TM)

6.4.1 Subfeatures to be tested

6.4.1.1 Task Creation (TM.CREATE)
 Users can create new tasks inside notes, assigning due dates, priorities, and reminders. The system should correctly save and display these tasks.

6.4.1.2 Task Tracking (TM.TRACK)
 Users can update task statuses (e.g., In Progress, Completed) and receive reminders for upcoming due dates. The system should correctly track these updates.

6.4.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| TM.CREATE.01 | 3.2.4. | H | User creates a new task inside a note with a title, description, and due date. The system saves and displays the task correctly. |

| TM.CREATE.02 | 3.2.4. | M | User sets a reminder for a task, and the system sends a notification at the scheduled time. |

| TM.TRACK.01 | 3.2.4. | M | User marks a task as "Completed," and the system updates the status accordingly. |

| TM.TRACK.02 | 3.2.4. | M | User modifies an existing task (e.g., changes due date, updates priority), and the system saves the changes correctly. |

| TM.TRACK.03 | 3.2.4. | M | User deletes a task, and the system removes it from the note and task list. |



6.5 Cross-Platform Accessibility (CPA)

6.5.1 Subfeatures to be tested

6.5.1.1 Multi-Platform Synchronization (CPA.SYNC)
 Ensures data synchronization across iOS, Android, and Web platforms, allowing users to access their notes and tasks from any device.

6.5.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| CPA.SYNC.01 | 3.2.5. | H | User edits a note on iOS, and the changes reflect on Android and Web. |

| CPA.SYNC.02 | 3.2.5. | H | User adds a task on Android, and it appears correctly on other platforms. |

| CPA.SYNC.03 | 3.2.5. | M | User deletes a note on one platform, and it is removed across all devices. |



6.6 Document Upload and Processing (DUP)

6.6.1 Subfeatures to be tested

6.6.1.1 Document Upload and OCR Processing (DUP.UPLOAD)
Users can upload various document formats (e.g., PDFs, Word files, images), with OCR processing extracting text.

6.6.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| DUP.UPLOAD.01 | 3.2.7. | H | User uploads a supported document, and the system extracts text correctly. |

| DUP.UPLOAD.02 | 3.2.7. | M | User uploads a supported document, and its content appears in the app. |

| DUP.UPLOAD.03 | 3.2.7. | M | User uploads an unsupported file format, and the system shows an error message. |



6.7 OCR Functionality (OCRF)

6.7.1 Subfeatures to be tested

6.7.1.1 Optical Character Recognition (OCRF.ACC)
 Verifies the accuracy and reliability of OCR in text extraction.

6.7.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| OCRF.ACC.01 | 3.2.7 | H | User scans a printed document, and the extracted text matches the original. |

| OCRF.ACC.02 | 3.2.7 | M | User scans handwritten text, and OCR extracts it with high accuracy. |

| OCRF.ACC.03 | 3.2.7 | L | User scans an image with blurry text, and the system requests a clearer image. |



6.8 Real-Time Collaboration (RTC)

6.8.1 Subfeatures to be tested

6.8.1.1 Simultaneous Editing (RTC.EDIT)
 Allows multiple users to edit a shared note simultaneously, with real-time updates.

6.8.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| RTC.EDIT.01 | 3.2.6 | H | Two users edit a shared note at the same time, and both changes appear in real time. |

| RTC.EDIT.02 | 3.2.6 | M | User adds a comment to a shared note, and the collaborator sees it instantly. |

| RTC.EDIT.03 | 3.2.6 | M | A user is editing offline, and their changes sync when they reconnect. |



6.9 Note Search and Organization (NSO)

6.9.1 Subfeatures to be tested

6.9.1.1 Search and Organization (NSO.SEARCH)
 Tests the ability to search and categorize notes efficiently.

6.9.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| NSO.SEARCH.01 | 3.2.4 , 3.2.2 | H | User searches for a note by title, and it appears in the results. |

| NSO.SEARCH.02 | 3.2.4 , 3.2.2 | M | User searches for a keyword, and relevant notes are displayed. |

| NSO.SEARCH.03 | 3.2.4 , 3.2.2 | L | User filters notes by tags, and only matching notes are shown. |



6.10 Notifications and Reminders (NR)

6.10.1 Subfeatures to be tested

6.10.1.1 Task and Note Alerts (NR.ALERT)
 Verifies the notification system for task deadlines and shared note updates.

6.10.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| NR.ALERT.01 | 3.2.2 , 3.2.6 | H | User sets a reminder for a task, and the system sends a notification. |

| NR.ALERT.02 | 3.2.2 , 3.2.6 | M | A shared note is edited, and all collaborators receive an update alert. |

| NR.ALERT.03 | 3.2.2 , 3.2.6 | L | User receives an AI-generated insight notification. |



6.11 Offline Mode (OM)

6.11.1 Subfeatures to be tested

6.11.1.1 Basic Note Access (OM.ACCESS)
 Ensures users can access and edit notes offline.

6.11.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| OM.ACCESS.01 |  | H | User opens and edits a note while offline, and changes sync when reconnected. |

| OM.ACCESS.02 |  | M | User creates a new note while offline, and it appears in the app. |

| OM.ACCESS.03 |  | M | User tries to use AI-powered features offline, and the system displays a message indicating that internet access is required. |



6.12 User Authentication (UA)

6.12.1 Subfeatures to be tested

6.12.1.1 Secure Login and 2FA (UA.SECURE)
 Ensures the authentication process, including login, sign-up, and two-factor authentication, is secure.

6.12.2 Test Cases

| TC ID | Requirements | Priority | Scenario Description |

|---|---|---|---|

| UA.SECURE.01 | 3.2.9 | H | User successfully signs up with email and password. |

| UA.SECURE.02 | 3.2.9 | H | User logs in with valid credentials and is granted access. |

| UA.SECURE.03 | 3.2.9 | M | User enters incorrect credentials, and the system displays an error message. |

| UA.SECURE.04 | 3.2.9 | H | User enables two-factor authentication and successfully logs in with a secondary verification code. |

| UA.SECURE.05 | 3.2.9 | M | User forgets their password and successfully resets it via email. |



Detailed Test Cases





























## LG.AD.01



| TC_ID | UA.LS.01 |

|---|---|

| Purpose | Verify that a user can successfully register a new account and log in with the created credentials. |

| Requirements | 3.2.1.1 |

| Priority | High. |

| Estimated Time Needed | 3 Minutes |

| Dependency | None |

| Setup | The application should be running and accessible |

| Procedure | [A01] Navigate to the "Register" page. |

| Procedure | [A02] Enter a unique username, email, and a valid password. |

| Procedure | [A03] Click on the "Register" button. |

| Procedure | [V01] Observe that the system confirms successful registration. |

| Procedure | [A04] Go to the "Login" page. |

| Procedure | [A05] Enter the registered email and password. |

|  | [A06] Click on the "Login" button. |

|  | [V02] Verify that the login is successful and the system maintains the user session. |

| Cleanup | Logout if automatically logged in. |





| TC_ID | UA.LS.02 |

|---|---|

| Purpose | Ensure that the system correctly handles login attempts with incorrect credentials and displays an appropriate error message. |

| Requirements | 3.2.1.1 |

| Priority | High. |

| Estimated Time Needed | 3 Minutes |

| Dependency | None |

| Setup | The application should be running and accessible |

| Procedure | [A01] Navigate to the "Login" page. |

| Procedure | [A02] Enter an invalid or unregistered username/email. |

| Procedure | [A03] Enter an incorrect password. |

| Procedure | [A04] Click on the "Login" button. |

| Procedure | [V01] Observe that the system displays an error message, such as "Invalid username or          password." |

| Procedure | [V02] Verify that the user is not granted access to the system. |

| Cleanup | None. |













| TC_ID | UA.LS.03 |

|---|---|

| Purpose | Verify that a user can successfully log out and the session is terminated correctly. |

| Requirements | 3.2.1.1 |

| Priority | High. |

| Estimated Time Needed | 3 Minutes |

| Dependency | User must be logged into the system. |

| Setup | The user should be logged in with a valid session. |

| Procedure | [A01] Navigate to the application dashboard. |

| Procedure | [A02] Click on the "Logout" button. |

| Procedure | [V01] Observe that the system redirects the user to the login page. |

| Procedure | [V02] Attempt to navigate back to the dashboard using the browser's back button. |

| Procedure | [V03] Verify that the system does not grant access to the dashboard and instead redirects back to the login page. |

| Cleanup | None. |













| TC_ID | UA.FP.01 |

|---|---|

| Purpose | Verify that a user can successfully request a password reset via email and reset the password. |

| Requirements | 3.2.1.2 |

| Priority | High. |

| Estimated Time Needed | 5 Minutes |

| Dependency | User must have a registered email. |

| Setup | The user should have an existing account with a valid email. |

| Procedure | [A01] Navigate to the "Forgot Password" page. |

| Procedure | [A02] Enter the registered email address. |

| Procedure | [A03] Click the "Submit" button. |

| Procedure | [V01] Observe that a confirmation message appears stating that a reset link has been sent. |

| Procedure | [A04] Open the email and click on the reset link. |

| Procedure | [A05] Enter a new password and confirm it. |

|  | [A06] Submit the new password. |

|  | [V02] Verify that the system confirms a successful password reset. |

| Cleanup | Try logging in with the new password. |





| TC_ID | UA.FP.02 |

|---|---|

| Purpose | Ensure that the system handles invalid email input for password reset requests. |

| Requirements | 3.2.1.2 |

| Priority | Medium |

| Estimated Time Needed | 5 Minutes |

| Dependency | None |

| Setup | The user enters an unregistered email. |

| Procedure | [A01] Navigate to the "Forgot Password" page. |

| Procedure | [A02] Enter an invalid or unregistered email. |

| Procedure | [A03] Click the "Submit" button. |

| Procedure | [V01] Observe that the system displays an error message, such as "Email not found." |

| Cleanup | None. |





| TC_ID | UA.FP.03 |

|---|---|

| Purpose | Verify that the user can log in with a newly reset password. |

| Requirements | 3.2.1.2 |

| Priority | Low |

| Estimated Time Needed | 5 Minutes |

| Dependency | UA.FP.01 should pass successfully. |

| Setup | The user has reset their password. |

| Procedure | [A01] Go to the login page. |

| Procedure | [A02] Enter the username or email. |

| Procedure | [A03] Enter the newly reset password. |

| Procedure | [A04] Click on the "Login" button. |

| Procedure | [V01] Observe that the login is successful and the user is redirected to the dashboard. |

| Cleanup | Logout after successful login. |



| TC_ID | NCM.NC.01 |

|---|---|

| Purpose | Verify that a user can create a new note with formatted text, an image, and a hyperlink, and ensure that all elements are correctly displayed. |

| Requirements | 3.2.8 |

| Priority | High. |

| Estimated Time Needed | 5 Minutes |

| Dependency | None |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "New Note" page. |

| Procedure | [A02] Enter formatted text (e.g., bold, italic, underline). |

| Procedure | [A03] Insert an image into the note. |

| Procedure | [A04] Add a hyperlink to the note. |

| Procedure | [A05] Click on the "Save" button. |

| Procedure | [V01] Observe that the note is saved successfully. |

|  | [V02] Verify that the formatted text appears correctly. |

|  | [V03] Verify that the inserted image is displayed properly. |

|  | V04] Verify that the hyperlink is functional and directs to the correct URL when clicked. |

| Cleanup | Delete the created note if necessary. |





| TC_ID | NCM.NC.02 |

|---|---|

| Purpose | Verify that a user can edit an existing note by modifying its content and ensure that the system correctly saves and displays the changes. |

| Requirements | 3.2.8 |

| Priority | High. |

| Estimated Time Needed | 5 Minutes |

| Dependency | A pre-existing note must be available. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Select an existing note to edit. |

| Procedure | [A03] Modify the text content of the note. |

| Procedure | [A04] Change the formatting of the text (e.g., bold, italic, underline). |

| Procedure | [A05] Add or remove an image in the note. |

| Procedure | [A06] Edit or remove an existing hyperlink in the note. |

|  | [A07] Click on the "Save" button. |

|  | [V01] Observe that the note is saved successfully. |

|  | [V02] Verify that the modified text appears correctly. |

|  | [V03] Confirm that the text formatting is correctly applied. |

|  | [V04] Ensure that the image (if added/removed) is updated correctly. |

|  | [V05] Verify that the hyperlink functions correctly if it was edited. |

| Cleanup | Revert the note to its original content if necessary. |





| TC_ID | NCM.NC.03 |

|---|---|

| Purpose | Verify that a user can delete a note and ensure that it is permanently removed from the system with no trace. |

| Requirements | 3.2.8 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A pre-existing note must be available. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Select an existing note to delete. |

| Procedure | [A03] Click on the "Delete" button. |

| Procedure | [A04] Confirm the deletion when prompted. |

| Procedure | [V01] Verify that the note is removed from the list. |

| Procedure | [V02] Check that searching for the note does not return any results. |

|  | [V03] Ensure that the note is not present in the "Recently Deleted" or "Trash" section (if applicable). |

| Cleanup | No cleanup required, as the note should be permanently deleted. |







| TC_ID | NCM.NC.04 |

|---|---|

| Purpose | Verify that a user can organize notes by creating folders, adding tags, and categorizing them, ensuring that the system correctly places them in the designated structure. |

| Requirements | 3.2.8 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | At least one note should exist for organization. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Create a new folder for organization. |

| Procedure | [A03] Select an existing note and move it to the newly created folder. |

| Procedure | [A04] Add a tag (e.g., "Work", "Personal") to the note. |

| Procedure | [V01] Verify that the note appears in the correct folder. |

| Procedure | [V02] Check that the assigned tag is visible on the note. |

|  | [V03] Search for the note using the tag and confirm it appears in the search results. |

| Cleanup | Remove the created folder and tags if necessary. |











| TC_ID | NCM.NC.05 |

|---|---|

| Purpose | Verify that a user can move a note to a different folder and ensure that it appears in the new location without losing any content. |

| Requirements | 3.2.8 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | At least two folders should exist, and a note must be available for moving. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Select an existing note. |

| Procedure | [A03] Move the note to a different folder. |

| Procedure | [V01] Verify that the note is removed from the original folder. |

| Procedure | [V02] Check that the note appears in the new folder. |

| Procedure | [V03] Open the moved note and ensure that its content remains unchanged. |

| Cleanup | Move the note back to its original folder if necessary. |



| TC_ID | AIQA.PROC.01 |

|---|---|

| Purpose | Verify that a user can highlight a text section in a note, ask a question, and receive a relevant AI-generated response. |

| Requirements | 3.2.3 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | A pre-existing note with text content must be available. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note. |

| Procedure | [A03] Highlight a section of the text. |

| Procedure | [A04] Click on the "Ask AI" option. |

| Procedure | [A05] Enter a relevant question related to the highlighted text. |

| Procedure | [V01] Verify that the system processes the question. |

|  | [V02] Ensure that the AI-generated response is relevant to the highlighted text. |

| Cleanup | No cleanup required. |



| TC_ID | AIQA.PROC.02 |

|---|---|

| Purpose | Verify that when a user asks a vague or unclear question, the system prompts for clarification. |

| Requirements | 3.2.3 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The AI question-answering feature must be enabled. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note. |

| Procedure | [A03] Click on the "Ask AI" option. |

| Procedure | [A04] Enter a vague or ambiguous question (e.g., "Tell me more"). |

| Procedure | [V01] Verify that the system does not provide a direct response. |

| Procedure | [V02] Ensure that the system prompts the user for clarification (e.g., "Can you be more specific?"). |

|  | [V03] Check that after clarification, the AI generates a relevant response. |

| Cleanup | No cleanup required. |





| TC_ID | AIQA.RESP.01 |

|---|---|

| Purpose | Verify that a user can add the AI-generated response to a note and ensure that it is correctly formatted and saved. |

| Requirements | 3.2.3 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | An AI-generated response must be available. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note. |

| Procedure | [A03] Ask a question using the AI feature. |

| Procedure | [A04] Choose the option to add the AI response to the note. |

| Procedure | [V01] Verify that the response is inserted at the correct location in the note. |

| Procedure | [V02] Ensure that the formatting of the inserted text is consistent with the rest of the note. |

|  | [V03] Confirm that the note is saved with the AI response included. |

| Cleanup | Remove the AI-generated response if necessary. |



| TC_ID | AIQA.RESP.02 |

|---|---|

| Purpose | Verify that a user can choose to display the AI-generated response as a pop-up and ensure that it appears correctly. |

| Requirements | 3.2.3 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | An AI-generated response must be available. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note. |

| Procedure | [A03] Ask a question using the AI feature. |

| Procedure | [A04] Choose the option to display the AI response as a pop-up. |

| Procedure | [V01] Verify that the pop-up appears on the screen. |

| Procedure | [V02] Ensure that the response is displayed clearly without formatting issues. |

|  | [V03] Check that the pop-up can be closed properly. |

| Cleanup | No cleanup required. |





| TC_ID | TM.CREATE.01 |

|---|---|

| Purpose | Verify that a user can create a new task inside a note with a title, description, and due date, and that the system correctly saves and displays the task. |

| Requirements | 3.2.4 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | A note must be available to add a task. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note or create a new one. |

| Procedure | [A03] Click on the option to add a new task. |

| Procedure | [A04] Enter a title, description, and due date for the task. |

| Procedure | [A05] Click "Save" to add the task to the note. |

| Procedure | [V01] Verify that the task appears within the note. |

|  | [V02] Ensure that all task details (title, description, due date) are correctly displayed. |

| Cleanup | Delete the created task if necessary. |





| TC_ID | TM.CREATE.02 |

|---|---|

| Purpose | Verify that a user can set a reminder for a task, and the system sends a notification at the scheduled time. |

| Requirements | 3.2.4 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A task must be available in the note. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note containing a task. |

| Procedure | [A03] Click on the task and select the "Set Reminder" option. |

| Procedure | [A04] Choose a reminder time and save the changes. |

| Procedure | [V01] Verify that the system schedules the reminder. |

| Procedure | [V02] Wait until the reminder time and check if a notification is received. |

| Cleanup | Remove the reminder if necessary. |



| TC_ID | TM.TRACK.01 |

|---|---|

| Purpose | Verify that a user can mark a task as "Completed" and that the system updates the task status accordingly. |

| Requirements | 3.2.4 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A task must exist in the note. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note containing a task. |

| Procedure | [A03] Click on the checkbox or "Mark as Completed" button. |

| Procedure | [V01] Verify that the task status updates to "Completed." |

| Procedure | [V02] Ensure that completed tasks are visually distinguished (e.g., strikethrough or different color). |

| Cleanup | Reset the task status if necessary. |



| TC_ID | TM.TRACK.02 |

|---|---|

| Purpose | Verify that a user can modify an existing task (e.g., change the due date, update priority), and that the system correctly saves the changes. |

| Requirements | 3.2.4 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A task must exist in the note. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note containing a task. |

| Procedure | [A03] Click on the task and select "Edit." |

| Procedure | [A04] Modify the task details (e.g., change due date, update priority). |

| Procedure | [V01] Verify that the task displays the updated information. |

| Procedure | [V02] Ensure that changes persist after refreshing the page or reopening the note. |

| Cleanup | Revert the task changes if necessary. |



| TC_ID | TM.TRACK.03 |

|---|---|

| Purpose | Verify that a user can delete a task, and the system correctly removes it from both the note and the task list. |

| Requirements | 3.2.4 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A task must exist in the note. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the "Notes" page. |

| Procedure | [A02] Open an existing note containing a task. |

| Procedure | [A03] Click on the task and select "Delete." |

| Procedure | [A04] Confirm the deletion. |

| Procedure | [V01] Verify that the task is removed from the note. |

| Procedure | [V02] Check that the task no longer appears in the task list. |

| Cleanup | No cleanup required, as the task is permanently deleted. |



| TC_ID | CPA.SYNC.01 |

|---|---|

| Purpose | Verify that when a user edits a note on iOS, the changes are reflected on Android and Web. |

| Requirements | 3.2.5 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The same user account must be logged in on iOS, Android, and Web. |

| Setup | The application should be running on iOS, Android, and Web, with the user logged in on all devices. |

| Procedure | [A01] Open the application on iOS and navigate to an existing note. |

| Procedure | [A02] Make an edit to the note (e.g., add a sentence). |

| Procedure | [A03] Save the changes. |

| Procedure | [A04] Open the application on Android and check the same note. |

| Procedure | [V01] Verify that the edited content appears on Android. |

| Procedure | [A05] Open the application on Web and check the same note. |

|  | [V02] Ensure that the edited content appears on Web as well. |

| Cleanup | No cleanup required, as the task is permanently deleted. |







| TC_ID | CPA.SYNC.02 |

|---|---|

| Purpose | Verify that when a user adds a task on Android, it appears correctly on iOS and Web. |

| Requirements | 3.2.5 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The application should be running on Android, iOS, and Web, with the user logged in on all devices. |

| Setup | The application should be running on iOS, Android, and Web, with the user logged in on all devices. |

| Procedure | [A01] Open the application on Android and navigate to a note. |

| Procedure | [A02] Add a new task inside the note. |

| Procedure | [A03] Save the note. |

| Procedure | [A04] Open the application on iOS and check the same note. |

| Procedure | [V01] Verify that the newly added task appears on iOS. |

| Procedure | [A05] Open the application on Web and check the same note. |

|  | [V02] Ensure that the task is correctly displayed on Web. |

| Cleanup | Delete the created task if necessary. |



| TC_ID | CPA.SYNC.03 |

|---|---|

| Purpose | Verify that when a user deletes a note on one platform, it is removed across all devices. |

| Requirements | 3.2.5 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A note must be available for deletion. |

| Setup | The application should be running on at least two platforms (e.g., iOS and Web), with the user logged in on both. |

| Procedure | [A01] Open the application on any platform (e.g., iOS). |

| Procedure | [A02] Select an existing note and delete it. |

| Procedure | [A03] Confirm the deletion. |

| Procedure | [A04] Open the application on another platform (e.g., Web). |

| Procedure | [V01] Verify that the note no longer appears on the second platform. |

| Procedure | [A05] Open the application on a third platform (e.g., Android). |

|  | [V02] Ensure that the note is also removed from the third platform. |

| Cleanup | No cleanup required, as the note is permanently deleted. |

























| TC_ID | DUP.UPLOAD.01 |

|---|---|

| Purpose | Verify that when a user uploads a supported document, the system correctly extracts and processes the text. |

| Requirements | 3.2.7 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The document must be in a supported format (e.g., PDF, DOCX). |

| Setup | The application should be running, and the user should be logged in. A supported document should be available for testing. |

| Procedure | [A01] Navigate to the "Upload Document" section in the app. |

| Procedure | [A02] Click on "Upload" and select a supported document (e.g., PDF, DOCX). |

| Procedure | [A03] Wait for the system to process the document. |

| Procedure | [V01] Verify that the system successfully extracts the text from the document. |

| Procedure | [V02] Ensure that the extracted text appears correctly without missing content. |

| Cleanup | Delete the uploaded document if necessary. |



| TC_ID | DUP.UPLOAD.02 |

|---|---|

| Purpose | Verify that when a user uploads a supported document, the document’s content appears correctly within the app. |

| Requirements | 3.2.7 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The document must be in a supported format (e.g., PDF, DOCX). |

| Setup | The application should be running, and the user should be logged in. A supported document should be available for testing. |

| Procedure | [A01] Navigate to the "Upload Document" section in the app. |

| Procedure | [A02] Click on "Upload" and select a supported document (e.g., PDF, DOCX). |

| Procedure | [A03] Wait for the system to process the document. |

| Procedure | [V01] Verify that the document’s content appears in the app without formatting issues. |

| Procedure | [V02] Ensure that all pages and text from the document are visible. |

| Cleanup | Delete the uploaded document if necessary. |





| TC_ID | DUP.UPLOAD.03 |

|---|---|

| Purpose | Verify that when a user uploads a file in an unsupported format, the system displays an appropriate error message. |

| Requirements | 3.2.7 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The document must be in a supported format (e.g., PDF, DOCX). |

| Setup | The application should be running, and the user should be logged in. A supported document should be available for testing. |

| Procedure | [A01] Navigate to the "Upload Document" section in the app. |

| Procedure | [A02] Click on "Upload" and select a document in an unsupported format (e.g., EXE, PSD). |

| Procedure | [A03] Wait for the system to process the file. |

| Procedure | [V01] Verify that the system displays an error message stating the format is not supported. |

| Procedure | [V02] Ensure that the file is not uploaded or processed. |

| Cleanup | No cleanup required. |



| TC_ID | OCRF.ACC.01 |

|---|---|

| Purpose | Verify that when a user scans a printed document, the system correctly extracts and displays the text with high accuracy. |

| Requirements | 3.2.7 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The document must be printed in a clear and standard font. |

| Setup | The application should be running, and the user should be logged in. A printed document should be available for scanning. |

| Procedure | [A01] Open the application and navigate to the "Scan Document" section. |

| Procedure | [A02] Use the device camera to scan a printed document. |

| Procedure | [A03] Wait for the OCR system to process the scan. |

| Procedure | [V01] Verify that the extracted text matches the original document. |

| Procedure | [V02] Ensure that there are no missing words or incorrect characters. |

| Cleanup | Delete the scanned document if necessary. |





| TC_ID | OCRF.ACC.02 |

|---|---|

| Purpose | Verify that when a user scans a handwritten document, the OCR system extracts the text with high accuracy. |

| Requirements | 3.2.7 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The handwriting must be legible and not overly stylized. |

| Setup | The application should be running, and the user should be logged in. A handwritten document should be available for scanning. |

| Procedure | [A01] Open the application and navigate to the "Scan Document" section. |

| Procedure | [A02] Use the device camera to scan a handwritten note. |

| Procedure | [A03] Wait for the OCR system to process the scan. |

| Procedure | [V01] Verify that the extracted text is mostly accurate. |

| Procedure | [V02] Ensure that minor errors (e.g., misinterpretations of letters) do not significantly change the meaning. |

| Cleanup | Delete the scanned document if necessary. |



| TC_ID | OCRF.ACC.03 |

|---|---|

| Purpose | Verify that when a user scans an image with blurry text, the system detects the issue and prompts the user for a clearer image. |

| Requirements | 3.2.7 |

| Priority | Low |

| Estimated Time Needed | 3 Minutes |

| Dependency | The scanned image must have blurry or low-resolution text. |

| Setup | The application should be running, and the user should be logged in. An image with blurry text should be available for scanning. |

| Procedure | [A01] Open the application and navigate to the "Scan Document" section. |

| Procedure | [A02] Use the device camera to scan an image with blurry or distorted text. |

| Procedure | [A03] Wait for the OCR system to process the scan. |

| Procedure | [V01] Verify that the system detects the issue and does not process incorrect text. |

| Procedure | [V02] Ensure that the system prompts the user to upload a clearer image. |

| Cleanup | No cleanup required. |



| TC_ID | RTC.EDIT.01 |

|---|---|

| Purpose | Verify that when two users edit a shared note simultaneously, both changes appear in real time. |

| Requirements | 3.2.6 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | Two users must have access to the same shared note. |

| Setup | -The application should be running on two devices with two different user accounts. -A shared note should be available for editing. |

| Procedure | [A01] User A and User B open the shared note on their respective devices. |

| Procedure | [A02] User A edits the note (e.g., adds a sentence). |

| Procedure | [V01] Verify that User B sees the changes in real time. |

| Procedure | [A03] User B edits the note simultaneously. |

| Procedure | [V02] Ensure that User A sees User B’s changes instantly without conflicts. |

| Cleanup | Revert the note to its original state if necessary. |



| TC_ID | RTC.EDIT.02 |

|---|---|

| Purpose | Verify that when a user adds a comment to a shared note, their collaborator sees it instantly. |

| Requirements | 3.2.6 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | A shared note must be available for collaboration. |

| Setup | -The application should be running on two devices with two different user accounts. -A shared note should be open on both devices. |

| Procedure | [A01] User A opens a shared note and adds a comment. |

| Procedure | [A02] User A submits the comment. |

| Procedure | [V01] Verify that User B sees the comment appear instantly. |

| Procedure | [A03] User B replies to the comment. |

| Procedure | [V02] Ensure that User A sees User B’s changes instantly without conflicts. |

| Cleanup | Delete the test comments if necessary. |







| TC_ID | RTC.EDIT.03 |

|---|---|

| Purpose | Verify that a user can edit a note while offline and that changes sync correctly when they reconnect. |

| Requirements | 3.2.6 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The user must be able to go offline and come back online. |

| Setup | - The application should be running, and the user should be logged in. - A shared note should be available for editing. |

| Procedure | [A01] User goes offline (disconnect from the internet). |

| Procedure | [A02] User makes changes to a shared note while offline. |

| Procedure | [A03] User reconnects to the internet. |

| Procedure | [V01] Verify that the offline changes sync automatically. |

| Procedure | [V02] Ensure that no content is lost or overwritten incorrectly. |

| Cleanup | Revert the note if needed. |



| TC_ID | NSO.SEARCH.01 |

|---|---|

| Purpose | Verify that when a user searches for a note by its title, it appears correctly in the search results. |

| Requirements | 3.2.4, 3.2.2 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | At least one note with a known title must exist. |

| Setup | - The application should be running, and the user should be logged in. - A note with a unique title should be created in advance. |

| Procedure | [A01] Open the application and go to the search bar. |

| Procedure | [A02] Enter the exact title of an existing note. |

| Procedure | [V01] Verify that the correct note appears in the search results. |

| Procedure | [V02] Ensure that no unrelated notes appear in the results. |

| Cleanup | No cleanup required. |











| TC_ID | NSO.SEARCH.02 |

|---|---|

| Purpose | Verify that when a user searches for a keyword, relevant notes containing the keyword appear in the results. |

| Requirements | 3.2.4, 3.2.2 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | At least one note should contain the keyword in its content. |

| Setup | - The application should be running, and the user should be logged in. - A note should be created with a specific keyword in its content. |

| Procedure | [A01] Open the application and go to the search bar. |

| Procedure | [A02] Enter a keyword that is present in at least one note. |

| Procedure | [V01] Verify that all notes containing the keyword appear in the search results. |

| Procedure | [V02] Ensure that notes without the keyword are not displayed. |

| Cleanup | No cleanup required. |



| TC_ID | NSO.SEARCH.03 |

|---|---|

| Purpose | Verify that when a user filters notes by tags, only notes with the selected tags are displayed. |

| Requirements | 3.2.4, 3.2.2 |

| Priority | Low |

| Estimated Time Needed | 3 Minutes |

| Dependency | At least one note should have a tag assigned. |

| Setup | - The application should be running, and the user should be logged in. - Multiple notes should exist, each assigned different tags. |

| Procedure | [A01] Open the application and navigate to the notes section. |

| Procedure | [A02] Apply a filter based on a specific tag. |

| Procedure | [V01] Verify that only notes with the selected tag appear in the results. |

| Procedure | [V02] Ensure that notes without the selected tag are not displayed. |

| Cleanup | No cleanup required. |











| TC_ID | NR.ALERT.01 |

|---|---|

| Purpose | Verify that when a user sets a reminder for a task, the system sends a notification at the scheduled time. |

| Requirements | 3.2.2, 3.2.6 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The device must have notifications enabled. |

| Setup | - The application should be running, and the user should be logged in. - A task should be created with a reminder set for a specific time. |

| Procedure | [A01] Open the application and create a new task. |

| Procedure | [A02] Set a reminder for the task at a near-future time (e.g., 2 minutes later). |

| Procedure | [A03] Wait until the reminder time arrives. |

| Procedure | [V01] Verify that the system sends a notification for the reminder. |

| Procedure | [V02] Ensure that the notification is correctly formatted and contains the task details. |

| Cleanup | Delete the test task if necessary. |



| TC_ID | NR.ALERT. 02 |

|---|---|

| Purpose | Verify that when a shared note is edited, all collaborators receive an update alert. |

| Requirements | 3.2.2, 3.2.6 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The note must be shared with at least one collaborator. |

| Setup | - The application should be running, and two users should be logged in on different devices. - A shared note should exist. |

| Procedure | [A01] User A edits a shared note. |

| Procedure | [A02] User A saves the changes. |

| Procedure | [V01] Verify that User B receives a notification about the update. |

| Procedure | [V02] Ensure that the notification correctly indicates which note was updated and by whom. |

| Cleanup | No cleanup required. |









| TC_ID | NR.ALERT.03 |

|---|---|

| Purpose | Verify that when the system generates an AI insight, the user receives a notification. |

| Requirements | 3.2.2, 3.2.6 |

| Priority | Low |

| Estimated Time Needed | 3 Minutes |

| Dependency | AI insights must be enabled for the user. |

| Setup | - The application should be running, and the user should be logged in. - AI insights should be activated for notes. |

| Procedure | [A01] Create or edit a note in a way that triggers an AI-generated insight. |

| Procedure | [A02] Wait for the system to generate the insight. |

| Procedure | [V01] Verify that the user receives a notification about the AI insight. |

| Procedure | [V02] Ensure that the notification includes a summary of the insight. |

| Cleanup | No cleanup required. |



| TC_ID | OM.ACCESS.01 |

|---|---|

| Purpose | Verify that a user can open and edit a note while offline and that the changes sync correctly when they reconnect. |

| Requirements | 3.2.6 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The user must be able to go offline and come back online. |

| Setup | - The application should be running, and the user should be logged in. - A note should already exist in the app. |

| Procedure | [A01] User disconnects from the internet (goes offline). |

| Procedure | [A02] User opens an existing note. |

| Procedure | [A03] User edits the note and saves the changes. |

| Procedure | [A04] User reconnects to the internet. |

| Procedure | [V01] Verify that the offline changes sync automatically once the connection is restored. |

|  | [V02] Ensure that no content is lost or overwritten incorrectly. |

| Cleanup | Revert the note if needed. |







| TC_ID | OM.ACCESS.02 |

|---|---|

| Purpose | Verify that a user can create a new note while offline and that it appears correctly in the app. |

| Requirements | 3.2.6 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The user must be able to go offline. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] User disconnects from the internet (goes offline). |

| Procedure | [A02] User creates a new note with a title and content. |

| Procedure | [A03] User saves the note. |

| Procedure | [V01] Verify that the note appears in the app even while offline. |

| Procedure | [A04] User reconnects to the internet. |

|  | [V02] Ensure that the new note syncs to the cloud after reconnecting. |

| Cleanup | Delete the test note if necessary. |





| TC_ID | OM.ACCESS. 03 |

|---|---|

| Purpose | Verify that when a user tries to use AI-powered features while offline, the system displays an appropriate message indicating that internet access is required. |

| Requirements | 3.2.6 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The AI-powered feature must require an internet connection. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] User disconnects from the internet (goes offline). |

| Procedure | [A02] User attempts to use an AI-powered feature (e.g., AI-generated insights, AI-assisted search). |

| Procedure | [V01] Verify that the system displays a message indicating that an internet connection is required. |

| Procedure | [V02] Ensure that the user is not able to proceed with AI features while offline. |

| Cleanup | No cleanup required. |









| TC_ID | UA.SECURE.01 |

|---|---|

| Purpose | Verify that a user can successfully sign up using an email and password. |

| Requirements | 3.2.9 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The email used for signup should not already be registered. |

| Setup | The application should be running, and the user should be on the signup page. |

| Procedure | [A01] Open the signup page. |

| Procedure | [A02] Enter a valid email address and a secure password. |

| Procedure | [A03] Submit the registration form. |

| Procedure | [V01] Verify that the system successfully creates the user account. |

| Procedure | [V02] Ensure that a confirmation email is sent (if applicable). |

| Cleanup | Delete the test user account if necessary. |



| TC_ID | UA.SECURE.02 |

|---|---|

| Purpose | Verify that a user can log in with valid credentials and gain access to the application. |

| Requirements | 3.2.9 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | A registered user account must exist. |

| Setup | The application should be running, and the test user should be registered. |

| Procedure | [A01] Open the login page. |

| Procedure | [A02] Enter valid credentials (email and password). |

| Procedure | [A03] Submit the login form. |

| Procedure | [V01] Verify that the user is successfully logged in and redirected to the main page. |

| Cleanup | No cleanup required. |















| TC_ID | UA.SECURE.03 |

|---|---|

| Purpose | Verify that the system displays an error message when a user enters incorrect credentials. |

| Requirements | 3.2.9 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The test user should exist but use incorrect credentials for login. |

| Setup | The application should be running. |

| Procedure | [A01] Open the login page. |

| Procedure | [A02] Enter an incorrect email or password. |

| Procedure | [A03] Submit the login form. |

| Procedure | [V01] Verify that the system displays an error message indicating invalid credentials. |

| Procedure | [V02] Ensure that the user is not granted access. |

| Cleanup | No cleanup required. |



| TC_ID | UA.SECURE.04 |

|---|---|

| Purpose | Verify that a user can enable two-factor authentication (2FA) and log in using a secondary verification code. |

| Requirements | 3.2.9 |

| Priority | High |

| Estimated Time Needed | 3 Minutes |

| Dependency | The user account must support 2FA. |

| Setup | The application should be running, and the user should be logged in. |

| Procedure | [A01] Navigate to the security settings. |

| Procedure | [A02] Enable two-factor authentication. |

| Procedure | [A03] Log out of the application. |

| Procedure | [A04] Attempt to log in using the correct credentials. |

| Procedure | [A05] Enter the secondary verification code sent via email/SMS/authenticator app. |

|  | [V01] Verify that the user successfully logs in only after entering the correct verification code. |

| Cleanup | Disable 2FA if necessary. |









| TC_ID | UA.SECURE.05 |

|---|---|

| Purpose | Verify that a user can successfully reset their password via email. |

| Requirements | 3.2.9 |

| Priority | Medium |

| Estimated Time Needed | 3 Minutes |

| Dependency | The test user must have a registered email. |

| Setup | The application should be running. |

| Procedure | [A01] Open the login page and click on "Forgot Password?". |

| Procedure | [A02] Enter the registered email address. |

| Procedure | [A03] Submit the password reset request. |

| Procedure | [V01] Verify that the system sends a password reset email. |

| Procedure | [A04] Open the email and follow the password reset link. |

|  | [A05] Enter a new password and confirm it. |

|  | [V02] Ensure that the user can log in with the new password after resetting it. |

| Cleanup | No cleanup required. |

