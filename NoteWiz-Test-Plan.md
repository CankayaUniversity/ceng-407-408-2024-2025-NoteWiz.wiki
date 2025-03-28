| Name              | Student Number |
|-------------------|----------------|
| Eray Ateş         | 202011023      |
| Zeynep Persil     | 202011031      |
| Halit Emir Turan  | 202111068      |
| Güneş Ölçer       | 201911046      |

**Advisor:** Dr. Öğr. Üyesi Faris Serdar TAŞEL

# 1. INTRODUCTION

## Version Control

| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0        | First Version          | April 15, 2025 |

## Overview

This is the verification and validation test plan for the NoteWiz project. The system aims to enhance note-taking through AI-powered features such as smart summarization, real-time collaboration, and task management, helping users organize and manage notes, tasks, and projects more efficiently.

## Scope

This document outlines the test plan, design specifications, and test cases for key features of the NoteWiz platform. It covers note creation, AI interaction for question-answering, task scheduling, cross-device synchronization, collaborative note sharing, and OCR functionality to ensure accurate text extraction from images and scanned documents.

## Terminology

| Acronym | Definition |
|--------|------------|
| OCR | Technology used to extract text from images or scanned documents. |
| AI | Technology used to perform tasks typically requiring human intelligence, such as summarization and question-answering |
| API | A set of rules and protocols used for building and interacting with software applications. |
| UI | The visual elements and design through which users interact with the application. |

# 2. FEATURES TO BE TESTED

A brief description of the main features to be tested is given in this section. A test design specification for every significant feature is appended at the end of the test plan document.

## 2.1 User Authentication and Account Management (UA)

Log In and Sign Up: Verifies the process of user registration, login functionality, and session management. Ensures that users can create new accounts, log in securely, and maintain an active session.

Forgot/Change Password: Verifies the ability for users to recover or reset passwords securely. Ensures that the password reset process works properly via email or other secure means.

## 2.2 Note Creation and Management (NCM)

Note Creation and Editing: Allows users to create, edit, delete, and organize notes with rich text formatting (images, text, and links). Verifies the ability to handle multiple note formats and organizational features like folders, tags, and categories.

## 2.3 AI-powered Question Asking (AIQA)

AI Interaction for Question-Answering: Enables users to interact with AI by asking questions based on highlighted text in their notes. Verifies that users can ask questions, receive answers from the AI, and either add the responses to notes or use them as pop-up items.

## 2.4 Task Management (TM)

Task Creation and Management: Allows users to create, manage, and track tasks within notes. Verifies the ability to set reminders, update task statuses, and organize tasks with due dates and deadlines.

## 2.5 Cross-Platform Accessibility (CPA)

Multi-Platform Synchronization: Ensures that the application’s features are accessible on multiple platforms, including iOS, Android, and Web. Verifies the synchronization of notes and tasks across devices, ensuring users can access their data from any platform.

## 2.6 Document Upload and Processing (DUP)

Document Upload and OCR Processing: Verifies the ability for users to upload documents (such as PDFs, Word files, etc.) and process them within the app. Tests the OCR functionality to extract text from uploaded documents accurately.

## 2.7 OCR Functionality (OCRF)

Optical Character Recognition (OCR): Verifies the accuracy and reliability of the OCR feature. Ensures that text can be correctly extracted from images or scanned documents and used within the app.

## 2.8 Real-Time Collaboration (RTC)

Verifies the ability of multiple users to collaborate on shared notes simultaneously. Includes real-time updates, editing, and commenting on shared notes.

## 2.9 Note Search and Organization (NSO)

Search and Organization: Tests the functionality of the search feature within the app. Verifies the ability to search through notes efficiently, as well as organize them with tags, folders, and filters for easier management.

## 2.10 Notifications and Reminders (NR)

Verifies the functionality of notifications and reminders. Ensures that users receive alerts for task deadlines, updates to shared notes, or new AI-generated insights within the app.

## 2.11 Offline Mode (OM)

The offline mode, which allows users to access and edit notes without an internet connection, will be tested for basic note creation, editing, and viewing. However, AI-powered features such as question asking and AI-generated content will not be available in offline mode, as they require an internet connection. This feature will be further refined and tested in future releases.

## 2.12 User Authentication (UA)

The user authentication process, including login and sign-up, will be tested for basic functionality, ensuring that users can securely log in and access their accounts. Two-factor authentication (2FA) will also be tested to add an additional layer of security, requiring users to verify their identity with a secondary method (e.g., a code sent via SMS or generated by an authenticator app).

# 3. FEATURES NOT TO BE TESTED

### Third-Party Integrations

**Explanation:** Integrations with third-party services (such as Google Drive, Dropbox, or other cloud storage services) are not included in this testing phase. These integrations will be tested in future releases once the basic functionality of NoteWiz is confirmed.

### Multiple User Roles and Permissions

**Explanation:** While note sharing and collaboration are being tested, complex user roles and permissions (e.g., admin roles, restricted access) are not yet implemented and will be tested in later releases.

### Advanced Security

**Explanation:** While the application currently provides basic user authentication functionality, advanced security measures such as data encryption, two-factor authentication, and security protocols are not complete.

# 4. ITEM PASS/FAIL CRITERIA

The considered result is that a test case has passed as far as all of its expected results are concerned. If one expected effect does not occur and/or an error or exception occurs during its evaluation, the test case is considered to have failed.

## 4.1 Exit Criteria

Describe under what conditions the testing of the product is considered successful. Some examples are:

- 100% of the test cases are executed  
- 95% of the test cases passed  
- All High and Medium Priority test cases passed  
- No unresolved critical or major bugs remain

# 5. REFERENCES

- TeamID_202416_SRS_Document, March 17, 2025  
- TeamID_202416_SDD_Document, March 17, 2025

# 6. TEST DESIGN SPECIFICATIONS

## User Authentication and Account Management (UA)

### Subfeatures to be tested

#### 6.1.1.1 Log In and Sign Up (UA.LS)  
Verifies the process of user registration, login functionality, and session management.  
Ensures that users can create new accounts, log in securely, and maintain an active session.

#### 6.1.1.2 Forgot/Change Password (UA.FP)  
Verifies the ability for users to recover or reset passwords securely.  
Ensures that the password reset process works properly via email or other secure means.

### Test Cases

| TC ID     | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| UA.LS.01 | 3.2.1.1      | H        | User registers a new account and successfully logs in with the newly created credentials. System verifies user session and maintains active login status. |
| UA.LS.02 | 3.2.1.1      | H        | User tries to log in with incorrect credentials and the system displays an appropriate error message (e.g., "Invalid username or password"). |
| UA.LS.03 | 3.2.1.1      | H        | User logs out of the application, and the session is terminated correctly.           |
| UA.FP.01 | 3.2.1.2      | H        | User requests a password reset via email. The system sends a reset link, and user successfully resets the password through the link. |
| UA.FP.02 | 3.2.1.2      | M        | User provides an invalid email for password reset, and the system displays an error message (e.g., "Email not found"). |
| UA.FP.03 | 3.2.1.2      | L        | User resets password and tries to log in with the new credentials. System confirms successful login with the new password. |

## Note Creation and Management (NCM)

### 6.2.1 Subfeatures to be tested

#### 6.2.1.1 Note Creation and Editing (NCM.NC)  
Allows users to create, edit, delete, and organize notes with rich text formatting (images, text, and links).  
Verifies the ability to handle multiple note formats and organizational features like folders, tags, and categories.

### Test Cases

| TC ID     | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|---------------------------------------------------------------------------------------|
| NCM.NC.01 | 3.2.8        | H        | User creates a new note with formatted text, inserts an image, and adds a hyperlink. The system verifies that all elements are correctly displayed in the note. |
| NCM.NC.02 | 3.2.8        | H        | The user edits an existing note by changing the content of the note. The system saves and displays the changes correctly. |
| NCM.NC.03 | 3.2.8        | M        | User deletes a note and confirms that it is permanently removed from the system with no trace. |
| NCM.NC.04 | 3.2.8        | M        | User organizes notes by creating folders, adding tags, and categorizing them. The system verifies that notes are placed in the correct folders and tags are applied. |
| NCM.NC.05 | 3.2.8        | H        | User moves a note to a different folder and checks that the note appears in the new folder without losing any content. |

## 6.3 AI-powered Question Asking (AIQA)

### 6.3.1 Subfeatures to be tested

#### 6.3.1.1 AI Question Processing (AIQA.PROC)  
Users can highlight text in a note and ask AI-generated questions.  
The system should accurately interpret the question and provide an appropriate response based on the note's content.

#### 6.3.1.2 AI Response Handling (AIQA.RESP)  
Users should be able to add AI-generated answers to their notes or display them as pop-up items for quick reference.  
The system should correctly format and store these responses.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| AIQA.PROC.01  | 3.2.3        | H        | User highlights a text section in the note and asks a question. The system correctly processes the question and generates a relevant AI response. |
| AIQA.PROC.02  | 3.2.3        | H        | User asks a vague or unclear question, and the system prompts the user for clarification. |
| AIQA.RESP.01  | 3.2.3        | M        | User chooses to add the AI-generated response to the note, and the system correctly formats and saves the response. |
| AIQA.RESP.02  | 3.2.3        | M        | User chooses to display the AI-generated response as a pop-up, and the system shows it correctly. |

## 6.4 Task Management (TM)

### 6.4.1 Subfeatures to be tested

#### 6.4.1.1 Task Creation (TM.CREATE)  
Users can create new tasks inside notes, assigning due dates, priorities, and reminders.  
The system should correctly save and display these tasks.

#### 6.4.1.2 Task Tracking (TM.TRACK)  
Users can update task statuses (e.g., In Progress, Completed) and receive reminders for upcoming due dates.  
The system should correctly track these updates.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| TM.CREATE.01  | 3.2.4        | H        | User creates a new task inside a note with a title, description, and due date. The system saves and displays the task correctly. |
| TM.CREATE.02  | 3.2.4        | M        | User sets a reminder for a task, and the system sends a notification at the scheduled time. |
| TM.TRACK.01   | 3.2.4        | M        | User marks a task as "Completed," and the system updates the status accordingly.     |
| TM.TRACK.02   | 3.2.4        | M        | User modifies an existing task (e.g., changes due date, updates priority), and the system saves the changes correctly. |
| TM.TRACK.03   | 3.2.4        | M        | User deletes a task, and the system removes it from the note and task list.          |

## 6.5 Cross-Platform Accessibility (CPA)

### 6.5.1 Subfeatures to be tested

#### 6.5.1.1 Multi-Platform Synchronization (CPA.SYNC)  
Ensures data synchronization across iOS, Android, and Web platforms, allowing users to access their notes and tasks from any device.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| CPA.SYNC.01   | 3.2.5        | H        | User edits a note on iOS, and the changes reflect on Android and Web.                |
| CPA.SYNC.02   | 3.2.5        | H        | User adds a task on Android, and it appears correctly on other platforms.            |
| CPA.SYNC.03   | 3.2.5        | M        | User deletes a note on one platform, and it is removed across all devices.           |

## 6.6 Document Upload and Processing (DUP)

### 6.6.1 Subfeatures to be tested

#### 6.6.1.1 Document Upload and OCR Processing (DUP.UPLOAD)  
Users can upload various document formats (e.g., PDFs, Word files, images), with OCR processing extracting text.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| DUP.UPLOAD.01 | 3.2.7        | H        | User uploads a supported document, and the system extracts text correctly.           |
| DUP.UPLOAD.02 | 3.2.7        | M        | User uploads a supported document, and its content appears in the app.               |
| DUP.UPLOAD.03 | 3.2.7        | M        | User uploads an unsupported file format, and the system shows an error message.      |

## 6.7 OCR Functionality (OCRF)

### 6.7.1 Subfeatures to be tested

#### 6.7.1.1 Optical Character Recognition (OCRF.ACC)  
Verifies the accuracy and reliability of OCR in text extraction.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| OCRF.ACC.01   | 3.2.7        | H        | User scans a printed document, and the extracted text matches the original.          |
| OCRF.ACC.02   | 3.2.7        | M        | User scans handwritten text, and OCR extracts it with high accuracy.                 |
| OCRF.ACC.03   | 3.2.7        | L        | User scans an image with blurry text, and the system requests a clearer image.       |

## 6.8 Real-Time Collaboration (RTC)

### 6.8.1 Subfeatures to be tested

#### 6.8.1.1 Simultaneous Editing (RTC.EDIT)  
Allows multiple users to edit a shared note simultaneously, with real-time updates.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| RTC.EDIT.01   | 3.2.6        | H        | Two users edit a shared note at the same time, and both changes appear in real time. |
| RTC.EDIT.02   | 3.2.6        | M        | User adds a comment to a shared note, and the collaborator sees it instantly.        |
| RTC.EDIT.03   | 3.2.6        | M        | A user is editing offline, and their changes sync when they reconnect.               |

## 6.9 Note Search and Organization (NSO)

### 6.9.1 Subfeatures to be tested

#### 6.9.1.1 Search and Organization (NSO.SEARCH)  
Tests the ability to search and categorize notes efficiently.

### Test Cases

| TC ID         | Requirements      | Priority | Scenario Description                                                                 |
|---------------|------------------|----------|---------------------------------------------------------------------------------------|
| NSO.SEARCH.01 | 3.2.4 , 3.2.2     | H        | User searches for a note by title, and it appears in the results.                    |
| NSO.SEARCH.02 | 3.2.4 , 3.2.2     | M        | User searches for a keyword, and relevant notes are displayed.                       |
| NSO.SEARCH.03 | 3.2.4 , 3.2.2     | L        | User filters notes by tags, and only matching notes are shown.                       |

## 6.10 Notifications and Reminders (NR)

### 6.10.1 Subfeatures to be tested

#### 6.10.1.1 Task and Note Alerts (NR.ALERT)  
Verifies the notification system for task deadlines and shared note updates.

### Test Cases

| TC ID         | Requirements      | Priority | Scenario Description                                                                 |
|---------------|------------------|----------|---------------------------------------------------------------------------------------|
| NR.ALERT.01   | 3.2.2 , 3.2.6     | H        | User sets a reminder for a task, and the system sends a notification.                |
| NR.ALERT.02   | 3.2.2 , 3.2.6     | M        | A shared note is edited, and all collaborators receive an update alert.              |
| NR.ALERT.03   | 3.2.2 , 3.2.6     | L        | User receives an AI-generated insight notification.                                  |

## 6.11 Offline Mode (OM)

### 6.11.1 Subfeatures to be tested

#### 6.11.1.1 Basic Note Access (OM.ACCESS)  
Ensures users can access and edit notes offline.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| OM.ACCESS.01  | 3.2.6        | H        | User opens and edits a note while offline, and changes sync when reconnected.        |
| OM.ACCESS.02  | 3.2.6        | M        | User creates a new note while offline, and it appears in the app.                    |
| OM.ACCESS.03  | 3.2.6        | M        | User tries to use AI-powered features offline, and the system displays a message indicating that internet access is required. |

## 6.12 User Authentication (UA)

### 6.12.1 Subfeatures to be tested

#### 6.12.1.1 Secure Login and 2FA (UA.SECURE)  
Ensures the authentication process, including login, sign-up, and two-factor authentication, is secure.

### Test Cases

| TC ID         | Requirements | Priority | Scenario Description                                                                 |
|---------------|--------------|----------|---------------------------------------------------------------------------------------|
| UA.SECURE.01  | 3.2.9        | H        | User successfully signs up with email and password.                                  |
| UA.SECURE.02  | 3.2.9        | H        | User logs in with valid credentials and is granted access.                           |
| UA.SECURE.03  | 3.2.9        | M        | User enters incorrect credentials, and the system displays an error message.         |
| UA.SECURE.04  | 3.2.9        | H        | User enables two-factor authentication and successfully logs in with a secondary verification code. |
| UA.SECURE.05  | 3.2.9        | M        | User forgets their password and successfully resets it via email.                    |

# 7. DETAILED TEST CASES

## UA.LS.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Verify that a user can successfully register a new account and log in with the created credentials. |
| **Requirements**   | 3.2.1.1                                                                    |
| **Priority**       | High                                                                       |
| **Estimated Time** | 3 Minutes                                                                  |
| **Dependency**     | None                                                                       |
| **Setup**          | The application should be running and accessible                           |
| **Procedure**      | [A01] Navigate to the "Register" page.<br>[A02] Enter a unique username, email, and a valid password.<br>[A03] Click on the "Register" button.<br>[V01] Observe that the system confirms successful registration.<br>[A04] Go to the "Login" page.<br>[A05] Enter the registered email and password.<br>[A06] Click on the "Login" button.<br>[V02] Verify that the login is successful and the system maintains the user session. |
| **Cleanup**        | Logout if automatically logged in.                                         |

## UA.LS.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Ensure that the system correctly handles login attempts with incorrect credentials and displays an appropriate error message. |
| **Requirements**   | 3.2.1.1                                                                    |
| **Priority**       | High                                                                       |
| **Estimated Time** | 3 Minutes                                                                  |
| **Dependency**     | None                                                                       |
| **Setup**          | The application should be running and accessible                           |
| **Procedure**      | [A01] Navigate to the "Login" page.<br>[A02] Enter an invalid or unregistered username/email.<br>[A03] Enter an incorrect password.<br>[A04] Click on the "Login" button. |
| **Validation**     | [V01] Observe that the system displays an error message, such as "Invalid username or password."<br>[V02] Verify that the user is not granted access to the system. |
| **Cleanup**        | None                                                                       |

## UA.LS.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Verify that a user can successfully log out and the session is terminated correctly. |
| **Requirements**   | 3.2.1.1                                                                    |
| **Priority**       | High                                                                       |
| **Estimated Time** | 3 Minutes                                                                  |
| **Dependency**     | User must be logged into the system                                        |
| **Setup**          | The user should be logged in with a valid session                          |
| **Procedure**      | [A01] Navigate to the application dashboard.<br>[A02] Click on the "Logout" button.<br>[V01] Observe that the system redirects the user to the login page.<br>[V02] Attempt to navigate back to the dashboard using the browser's back button.<br>[V03] Verify that the system does not grant access to the dashboard and instead redirects back to the login page. |
| **Cleanup**        | None                                                                       |

## UA.FP.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Verify that a user can request a password reset via email and successfully reset it. |
| **Requirements**   | 3.2.1.2                                                                    |
| **Priority**       | High                                                                       |
| **Estimated Time** | 4 Minutes                                                                  |
| **Dependency**     | User has a valid email registered                                          |
| **Setup**          | The application should be running and accessible                           |
| **Procedure**      | [A01] Go to "Forgot Password" page.<br>[A02] Enter registered email address.<br>[A03] Click submit.<br>[V01] System sends reset email.<br>[A04] Open email and click reset link.<br>[A05] Set new password.<br>[V02] Try logging in with new password and verify success. |
| **Cleanup**        | None                                                                       |

## UA.FP.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Ensure proper handling of an invalid email during password reset            |
| **Requirements**   | 3.2.1.2                                                                    |
| **Priority**       | Medium                                                                     |
| **Estimated Time** | 2 Minutes                                                                  |
| **Dependency**     | None                                                                       |
| **Setup**          | The application should be running and accessible                           |
| **Procedure**      | [A01] Go to "Forgot Password" page.<br>[A02] Enter an email not registered.<br>[A03] Click submit.<br>[V01] System displays "email not found" message. |
| **Cleanup**        | None                                                                       |

## UA.FP.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Purpose**        | Verify that the user can log in using the new password after a reset        |
| **Requirements**   | 3.2.1.2                                                                    |
| **Priority**       | Low                                                                        |
| **Estimated Time** | 2 Minutes                                                                  |
| **Dependency**     | Password must have been successfully reset                                 |
| **Setup**          | Application is accessible and reset process has been completed             |
| **Procedure**      | [A01] Go to Login page.<br>[A02] Enter email and new password.<br>[A03] Click Login.<br>[V01] System logs in user successfully and redirects to dashboard. |
| **Cleanup**        | None        

## NCM.NC.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NCM.NC.01                                                                   |
| **Purpose**       | Verify that a user can create a new note with rich formatting, including images and hyperlinks. |
| **Requirements**  | 3.2.8                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | None                                                                        |
| **Setup**         | The application should be running, and user must be logged in.              |
| **Procedure**     | [A01] Navigate to "Create Note" section.<br>[A02] Enter text content.<br>[A03] Insert an image and add a hyperlink.<br>[A04] Save the note. |
| **Validation**    | [V01] Note content displays correctly with text, image, and hyperlink after saving. |
| **Cleanup**       | User may delete the test note.            

## NCM.NC.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NCM.NC.02                                                                   |
| **Purpose**       | Verify that a user can edit an existing note and the changes are saved correctly. |
| **Requirements**  | 3.2.8                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Note must already exist                                                     |
| **Setup**         | User must be logged in with an existing note                                |
| **Procedure**     | [A01] Open an existing note.<br>[A02] Modify text content.<br>[A03] Save the note. |
| **Validation**    | [V01] System displays the updated content accurately after saving.           |
| **Cleanup**       | Optional: revert note to original content.                                  |

## NCM.NC.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NCM.NC.03                                                                   |
| **Purpose**       | Verify that a user can delete a note and it is removed from the system completely. |
| **Requirements**  | 3.2.8                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | Note must already exist                                                     |
| **Setup**         | User is logged in and has an existing note                                  |
| **Procedure**     | [A01] Open the note.<br>[A02] Click "Delete".<br>[A03] Confirm deletion.     |
| **Validation**    | [V01] Note no longer appears in the list and is not accessible.             |
| **Cleanup**       | None                                                                        |

## NCM.NC.04

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NCM.NC.04                                                                   |
| **Purpose**       | Verify that a user can organize notes using folders and tags.               |
| **Requirements**  | 3.2.8                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | At least one note must exist                                                |
| **Setup**         | User is logged in with notes available                                      |
| **Procedure**     | [A01] Select a note.<br>[A02] Assign it to a folder.<br>[A03] Add tags.<br>[A04] Save changes. |
| **Validation**    | [V01] Note appears in selected folder.<br>[V02] Tags are displayed with the note. |
| **Cleanup**       | Remove folder/tags if needed                                                |

## NCM.NC.05

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NCM.NC.05                                                                   |
| **Purpose**       | Verify that a user can move a note to a different folder without data loss. |
| **Requirements**  | 3.2.8                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | At least two folders must exist                                             |
| **Setup**         | User is logged in and note is placed in a folder                           |
| **Procedure**     | [A01] Select a note.<br>[A02] Move it to another folder.<br>[A03] Open the note from new location. |
| **Validation**    | [V01] Note opens correctly in new folder with all data intact.              |
| **Cleanup**       | Return note to original folder                                              |

## AIQA.PROC.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | AIQA.PROC.01                                                                |
| **Purpose**       | Verify that a user can highlight text and ask an AI-powered question, receiving a relevant response. |
| **Requirements**  | 3.2.3                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | At least one note with content                                              |
| **Setup**         | AI service must be active; user logged in with a note available             |
| **Procedure**     | [A01] Open a note.<br>[A02] Highlight a section of text.<br>[A03] Click "Ask AI".<br>[A04] Submit a question. |
| **Validation**    | [V01] AI response is contextually relevant and displayed under the note.    |
| **Cleanup**       | None                                                                        |

## AIQA.PROC.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | AIQA.PROC.02                                                                |
| **Purpose**       | Ensure the system handles vague questions by prompting for clarification.   |
| **Requirements**  | 3.2.3                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | AI backend must support ambiguity detection                                 |
| **Setup**         | Note with content must be ready                                             |
| **Procedure**     | [A01] Highlight generic content.<br>[A02] Ask an unclear question.<br>[A03] Observe system response. |
| **Validation**    | [V01] System asks user to clarify or narrow down the question.              |
| **Cleanup**       | None                                                                        |

## AIQA.RESP.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | AIQA.RESP.01                                                                |
| **Purpose**       | Verify that a user can save the AI-generated response into the note.        |
| **Requirements**  | 3.2.3                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | AI-generated response must be available                                     |
| **Setup**         | User is logged in with AI functionality active                              |
| **Procedure**     | [A01] Ask a question using the AI tool.<br>[A02] Receive AI response.<br>[A03] Click “Add to Note”. |
| **Validation**    | [V01] The AI response appears correctly appended in the note.               |
| **Cleanup**       | Remove test content from note if needed                                     |

## AIQA.RESP.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | AIQA.RESP.02                                                                |
| **Purpose**       | Verify that the AI-generated response can be displayed as a temporary pop-up.|
| **Requirements**  | 3.2.3                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | AI response must be generated                                               |
| **Setup**         | User is logged in and AI is available                                       |
| **Procedure**     | [A01] Ask a question.<br>[A02] View AI response.<br>[A03] Select “Show as Pop-up”. |
| **Validation**    | [V01] Response is displayed in a temporary window or overlay within the app.|
| **Cleanup**       | None                                                                        |

## TM.CREATE.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | TM.CREATE.01                                                                |
| **Purpose**       | Verify that a user can create a new task inside a note with due date and priority. |
| **Requirements**  | 3.2.4                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Note must be open                                                           |
| **Setup**         | User is logged in and viewing a note                                        |
| **Procedure**     | [A01] Click "Add Task" inside a note.<br>[A02] Enter task details including title, due date, and priority.<br>[A03] Save the task. |
| **Validation**    | [V01] Task is saved and shown in the task list of the note with correct details. |
| **Cleanup**       | Delete the test task if needed                                              |

## TM.CREATE.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | TM.CREATE.02                                                                |
| **Purpose**       | Verify that the system sends a notification for the scheduled reminder.     |
| **Requirements**  | 3.2.4                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| Varies based on reminder time                                               |
| **Dependency**    | Notifications must be enabled                                               |
| **Setup**         | User is logged in; task with future reminder is created                     |
| **Procedure**     | [A01] Create a task and set a reminder 1 minute ahead.<br>[A02] Wait for the reminder time. |
| **Validation**    | [V01] Notification is received at the correct time.                         |
| **Cleanup**       | Remove test task                                                            |

## TM.TRACK.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | TM.TRACK.01                                                                 |
| **Purpose**       | Verify that a user can mark a task as completed and the status updates correctly. |
| **Requirements**  | 3.2.4                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | At least one task must exist                                                |
| **Setup**         | User is logged in with an existing task                                     |
| **Procedure**     | [A01] Open a note with a task.<br>[A02] Click on the task status dropdown.<br>[A03] Select “Completed”. |
| **Validation**    | [V01] Task status changes to “Completed” and appears styled accordingly.    |
| **Cleanup**       | Revert status if needed                                                     |

## TM.TRACK.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | TM.TRACK.02                                                                 |
| **Purpose**       | Verify that a user can edit a task’s due date and priority.                 |
| **Requirements**  | 3.2.4                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | At least one task must exist                                                |
| **Setup**         | User is logged in                                                           |
| **Procedure**     | [A01] Open a task.<br>[A02] Modify the due date and priority.<br>[A03] Save changes. |
| **Validation**    | [V01] Updated fields reflect correctly in the UI and are saved.             |
| **Cleanup**       | Revert task details if needed                                               |

## TM.TRACK.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | TM.TRACK.03                                                                 |
| **Purpose**       | Verify that a user can delete a task from a note and it is removed from the list. |
| **Requirements**  | 3.2.4                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | At least one task must exist                                                |
| **Setup**         | User is logged in                                                           |
| **Procedure**     | [A01] Open a note with a task.<br>[A02] Click “Delete Task”.<br>[A03] Confirm deletion. |
| **Validation**    | [V01] Task no longer appears in the list.<br>[V02] System shows confirmation message. |
| **Cleanup**       | None                                                                        |

## CPA.SYNC.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | CPA.SYNC.01                                                                 |
| **Purpose**       | Verify that changes made to a note on iOS appear on Android and Web versions. |
| **Requirements**  | 3.2.5                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | User has logged in across multiple platforms                                |
| **Setup**         | Application installed and synced on iOS, Android, and Web                   |
| **Procedure**     | [A01] Edit a note on iOS.<br>[A02] Open the same note on Android and Web.   |
| **Validation**    | [V01] Edited content is visible across all platforms.                       |
| **Cleanup**       | Revert note content if needed                                               |

## CPA.SYNC.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | CPA.SYNC.02                                                                 |
| **Purpose**       | Verify that a task created on Android is visible on iOS and Web.            |
| **Requirements**  | 3.2.5                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | User has accounts connected across platforms                                |
| **Setup**         | Android app is installed and synced with others                             |
| **Procedure**     | [A01] Create a new task on Android.<br>[A02] Open same note on iOS/Web.     |
| **Validation**    | [V01] Task is visible and accurate across platforms.                        |
| **Cleanup**       | Delete the test task                                                        |

## CPA.SYNC.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | CPA.SYNC.03                                                                 |
| **Purpose**       | Verify that a deleted note on one platform is removed on all others.        |
| **Requirements**  | 3.2.5                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Note must exist and be synced                                               |
| **Setup**         | User logged in and sync enabled                                             |
| **Procedure**     | [A01] Delete a note on iOS.<br>[A02] Refresh note list on Android and Web.  |
| **Validation**    | [V01] Note no longer visible on any platform.                               |
| **Cleanup**       | None                                                                        |

## DUP.UPLOAD.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | DUP.UPLOAD.01                                                               |
| **Purpose**       | Verify that user can upload a supported document and system extracts text accurately. |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Supported document available                                                |
| **Setup**         | User is logged in and has access to upload interface                        |
| **Procedure**     | [A01] Click “Upload Document”.<br>[A02] Select a supported file (PDF, DOCX).<br>[A03] Confirm upload. |
| **Validation**    | [V01] Extracted text is displayed clearly in note editor.                   |
| **Cleanup**       | Delete uploaded content                                                     |

## DUP.UPLOAD.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | DUP.UPLOAD.02                                                               |
| **Purpose**       | Verify that uploaded document content is rendered in the app correctly.     |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Supported document available                                                |
| **Setup**         | Same as previous                                                           |
| **Procedure**     | [A01] Upload document.<br>[A02] View document content in reading pane.       |
| **Validation**    | [V01] Formatting and extracted content match source file.                   |
| **Cleanup**       | Delete document from system                                                 |

## DUP.UPLOAD.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | DUP.UPLOAD.03                                                               |
| **Purpose**       | Verify that uploading an unsupported file triggers an error message.        |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | Unsupported file available                                                  |
| **Setup**         | Upload interface active                                                     |
| **Procedure**     | [A01] Click “Upload Document”.<br>[A02] Select unsupported format (e.g., .exe).<br>[A03] Attempt upload. |
| **Validation**    | [V01] System shows appropriate error message like "Unsupported File Format".|
| **Cleanup**       | None                                                                        |

## OCRF.ACC.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OCRF.ACC.01                                                                 |
| **Purpose**       | Verify that OCR accurately extracts text from a printed document.           |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Scanned document image available                                            |
| **Setup**         | OCR module active                                                           |
| **Procedure**     | [A01] Upload image of printed document.<br>[A02] Trigger OCR.                |
| **Validation**    | [V01] Extracted text matches the printed content.                           |
| **Cleanup**       | Delete scanned image                                                        |

## OCRF.ACC.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OCRF.ACC.02                                                                 |
| **Purpose**       | Verify that OCR can extract handwritten text with high accuracy.            |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | Handwritten image file available                                            |
| **Setup**         | OCR module must be functional                                               |
| **Procedure**     | [A01] Upload image with handwritten notes.<br>[A02] Run OCR.                 |
| **Validation**    | [V01] Most or all handwritten content is accurately extracted as text.      |
| **Cleanup**       | Delete test file                                                            |

## OCRF.ACC.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OCRF.ACC.03                                                                 |
| **Purpose**       | Ensure the system detects and handles poor image quality during OCR.        |
| **Requirements**  | 3.2.7                                                                       |
| **Priority**      | Low                                                                         |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Low-quality image file available                                            |
| **Setup**         | User logged in; OCR active                                                  |
| **Procedure**     | [A01] Upload a blurry or low-res image.<br>[A02] Attempt OCR extraction.     |
| **Validation**    | [V01] System either extracts partial text or prompts for a better image.    |
| **Cleanup**       | Delete test image                                                           |

## RTC.EDIT.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | RTC.EDIT.01                                                                 |
| **Purpose**       | Verify that two users can edit a shared note simultaneously.                |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 5 Minutes                                                                   |
| **Dependency**    | Shared note and two user accounts                                           |
| **Setup**         | Both users logged in on separate devices                                    |
| **Procedure**     | [A01] Share a note between two users.<br>[A02] Both open and edit note at same time. |
| **Validation**    | [V01] Changes from both users appear in real-time without conflict.         |
| **Cleanup**       | Unshare the note                                                            |

## RTC.EDIT.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | RTC.EDIT.02                                                                 |
| **Purpose**       | Verify that comments added to shared notes are immediately visible.         |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Shared note                                                                 |
| **Setup**         | Users logged in on separate devices                                         |
| **Procedure**     | [A01] User A adds a comment.<br>[A02] User B checks shared note.             |
| **Validation**    | [V01] Comment appears instantly on both ends.                               |
| **Cleanup**       | Delete comment                                                              |

## RTC.EDIT.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | RTC.EDIT.03                                                                 |
| **Purpose**       | Verify that offline edits sync correctly when user reconnects.              |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 5 Minutes                                                                   |
| **Dependency**    | User must be offline and then online                                        |
| **Setup**         | Note shared; device can toggle connection                                   |
| **Procedure**     | [A01] Go offline.<br>[A02] Make edits.<br>[A03] Reconnect to internet.<br>[A04] Open note on another device. |
| **Validation**    | [V01] Offline changes are synced properly without overwriting others’ work. |
| **Cleanup**       | Reset test note                                                             |

## NSO.SEARCH.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NSO.SEARCH.01                                                               |
| **Purpose**       | Verify that searching by note title returns correct result.                 |
| **Requirements**  | 3.2.4 , 3.2.2                                                               |
| **Priority**      | High                                                                        |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | At least one note with specific title                                       |
| **Setup**         | User logged in                                                              |
| **Procedure**     | [A01] Type note title into search bar.<br>[A02] Press enter or click search. |
| **Validation**    | [V01] Relevant note(s) appear in search results.                            |
| **Cleanup**       | None                                                                        |

## NSO.SEARCH.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NSO.SEARCH.02                                                               |
| **Purpose**       | Verify that searching by keyword inside notes works correctly.              |
| **Requirements**  | 3.2.4 , 3.2.2                                                               |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | Notes must contain searchable keywords                                      |
| **Setup**         | User is logged in                                                           |
| **Procedure**     | [A01] Enter a keyword in the search bar.<br>[A02] Execute search.            |
| **Validation**    | [V01] Notes containing the keyword appear correctly in results.             |
| **Cleanup**       | None                                                                        |

## NSO.SEARCH.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NSO.SEARCH.03                                                               |
| **Purpose**       | Verify that filtering by tags returns the correct group of notes.           |
| **Requirements**  | 3.2.4 , 3.2.2                                                               |
| **Priority**      | Low                                                                         |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | Notes must have tags                                                        |
| **Setup**         | User logged in                                                              |
| **Procedure**     | [A01] Open filter panel.<br>[A02] Select one or more tags.                  |
| **Validation**    | [V01] Only notes containing selected tags are shown.                        |
| **Cleanup**       | Clear filters                                                               |

## NR.ALERT.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NR.ALERT.01                                                                 |
| **Purpose**       | Verify that the system sends a reminder notification for tasks.             |
| **Requirements**  | 3.2.2 , 3.2.6                                                               |
| **Priority**      | High                                                                        |
| **Estimated Time**| Varies (based on reminder time)                                             |
| **Dependency**    | Task with future reminder must be created                                   |
| **Setup**         | User is logged in and notifications are enabled                             |
| **Procedure**     | [A01] Create a task with reminder 1 min ahead.<br>[A02] Wait for notification. |
| **Validation**    | [V01] Notification appears at correct time with correct task details.       |
| **Cleanup**       | Delete test task                                                            |

## NR.ALERT.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NR.ALERT.02                                                                 |
| **Purpose**       | Verify that shared note edits trigger update alerts to collaborators.       |
| **Requirements**  | 3.2.2 , 3.2.6                                                               |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Shared note must exist                                                      |
| **Setup**         | Multiple users logged in                                                    |
| **Procedure**     | [A01] Edit shared note as User A.<br>[A02] User B receives notification.     |
| **Validation**    | [V01] Notification appears with edit summary or timestamp.                  |
| **Cleanup**       | Remove edit or unshare note                                                 |

## NR.ALERT.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | NR.ALERT.03                                                                 |
| **Purpose**       | Verify that AI-generated insight notifications appear as expected.          |
| **Requirements**  | 3.2.2 , 3.2.6                                                               |
| **Priority**      | Low                                                                         |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | AI suggestions must be enabled and triggered                                |
| **Setup**         | Note must be active and editable                                            |
| **Procedure**     | [A01] Create or modify a note that meets criteria for AI insight.<br>[A02] Wait for or trigger AI analysis. |
| **Validation**    | [V01] Insight notification appears with relevant content.                   |
| **Cleanup**       | Dismiss insight or delete note                                              |

## OM.ACCESS.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OM.ACCESS.01                                                                |
| **Purpose**       | Verify that users can open and edit notes while offline.                    |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | User must disconnect from internet                                          |
| **Setup**         | Note already synced                                                         |
| **Procedure**     | [A01] Go offline.<br>[A02] Open a note.<br>[A03] Make changes.<br>[A04] Reconnect. |
| **Validation**    | [V01] Edits are saved and synced automatically after reconnection.          |
| **Cleanup**       | Remove test content                                                         |

## OM.ACCESS.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OM.ACCESS.02                                                                |
| **Purpose**       | Verify that a user can create a new note while offline and it syncs correctly. |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | User must be offline                                                        |
| **Setup**         | App must allow offline access                                               |
| **Procedure**     | [A01] Disconnect internet.<br>[A02] Create a new note.<br>[A03] Reconnect.  |
| **Validation**    | [V01] New note is uploaded/synced to account upon reconnection.             |
| **Cleanup**       | Delete test note                                                            |

## OM.ACCESS.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | OM.ACCESS.03                                                                |
| **Purpose**       | Ensure that AI-powered features are unavailable in offline mode.            |
| **Requirements**  | 3.2.6                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | AI connection required normally                                             |
| **Setup**         | Disconnect internet                                                         |
| **Procedure**     | [A01] Go offline.<br>[A02] Attempt to use “Ask AI” or related AI feature.    |
| **Validation**    | [V01] System displays message like “Feature unavailable while offline.”      |
| **Cleanup**       | None                                                                        |

## UA.SECURE.01

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | UA.SECURE.01                                                                |
| **Purpose**       | Verify that user can sign up securely with email and password.              |
| **Requirements**  | 3.2.9                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | Email not already registered                                                |
| **Setup**         | Application accessible                                                      |
| **Procedure**     | [A01] Navigate to sign-up page.<br>[A02] Enter email and password.<br>[A03] Submit registration. |
| **Validation**    | [V01] Account is created, and welcome screen appears.                       |
| **Cleanup**       | Delete test account                                                         |

## UA.SECURE.02

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | UA.SECURE.02                                                                |
| **Purpose**       | Verify that user can log in with valid credentials.                         |
| **Requirements**  | 3.2.9                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | Valid account exists                                                        |
| **Setup**         | Application running                                                         |
| **Procedure**     | [A01] Go to login page.<br>[A02] Enter correct email and password.<br>[A03] Click login. |
| **Validation**    | [V01] User is directed to dashboard or home page.                           |
| **Cleanup**       | Log out after test                                                          |

## UA.SECURE.03

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | UA.SECURE.03                                                                |
| **Purpose**       | Verify that user cannot log in with incorrect credentials.                  |
| **Requirements**  | 3.2.9                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 2 Minutes                                                                   |
| **Dependency**    | None                                                                        |
| **Setup**         | Login page accessible                                                       |
| **Procedure**     | [A01] Enter invalid email or password.<br>[A02] Attempt to log in.          |
| **Validation**    | [V01] System displays "Invalid credentials" message.<br>[V02] No access granted. |
| **Cleanup**       | None                                                                        |

## UA.SECURE.04

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | UA.SECURE.04                                                                |
| **Purpose**       | Verify that 2FA can be enabled and used for login.                          |
| **Requirements**  | 3.2.9                                                                       |
| **Priority**      | High                                                                        |
| **Estimated Time**| 4 Minutes                                                                   |
| **Dependency**    | User account must be verified                                               |
| **Setup**         | User logged in to settings                                                  |
| **Procedure**     | [A01] Navigate to 2FA settings.<br>[A02] Enable 2FA.<br>[A03] Log out and attempt login.<br>[A04] Enter verification code. |
| **Validation**    | [V01] User cannot access account without correct 2FA code.                  |
| **Cleanup**       | Disable 2FA if needed                                                       |

## UA.SECURE.05

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **TC_ID**         | UA.SECURE.05                                                                |
| **Purpose**       | Verify that a user can successfully reset their password via email.         |
| **Requirements**  | 3.2.9                                                                       |
| **Priority**      | Medium                                                                      |
| **Estimated Time**| 3 Minutes                                                                   |
| **Dependency**    | The test user must have a registered email.                                 |
| **Setup**         | The application should be running.                                          |
| **Procedure**     | [A01] Open the login page and click on "Forgot Password?".<br>[A02] Enter the registered email address.<br>[A03] Submit the password reset request.<br>[V01] Verify that the system sends a password reset email.<br>[A04] Open the email and follow the password reset link.<br>[A05] Enter a new password and confirm it.<br>[V02] Ensure that the user can log in with the new password after resetting it. |
| **Cleanup**       | No cleanup required.                                                        |


