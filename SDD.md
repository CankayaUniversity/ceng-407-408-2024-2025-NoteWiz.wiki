[NoteWiz SDD](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-NoteWiz/blob/e82d9a1a8d1eb4c0b201668957d2cfddf087a744/SDD-Notewiz%20.docx)

# Software Design Description
**Project: Notewiz - AI-Assisted Note-Taking Application**
--
**Prepared by: Eray Ateş, Halit Emir Turan, Zeynep Persil, Güneş
Ölçer**
--

# 1 Introduction

## 1.1 Purpose

The purpose of this Software Design Document is to provide details of the project titled
“NoteWiz: AI-Powered Note-Taking and Productivity App”.

 The target audience is professionals, students, and individuals looking for advanced tools
to take notes and increase productivity. NoteWiz is designed to revolutionize the note-taking
experience by combining the latest AI technologies, offering note sharing and cross-platform
accessibility.

 The aim of the NoteWiz project is to create a comprehensive application that integrates
features such as creating and editing notes, planning tasks efficiently, and interacting with an
AI assistant. Notewiz allows users to seamlessly manage their workflow by syncing data
across devices. It also allows users to share notes in real-time. NoteWiz uses AI to assist
users with summarization, personalized content creation, and automated task management,
while providing a smooth and distraction-free interface.

 The app is designed to include features such as AI-powered note management, task
reminders, and visual note displays for intuitive organization. Participants can interact with
NoteWiz via user-friendly interfaces on mobile devices.

 Integration of cutting-edge APIs ensures robust AI interactions for note management, while
cloud-based synchronization facilitates seamless cross-platform usage. Security features like
encryption and two-factor authentication protect user data and privacy.

 NoteWiz also includes customization options like light and dark themes to cater to user
preferences. The app can be accessed using a variety of devices, making it versatile and
adaptable for various user needs. The diagrams and technical details in this document provide
more information about the app’s functionality, system architecture, and user flow.

## 1.2 Scope

This document provides a complete explanation of the design and functionality of
NoteWiz: AI-Powered Note-Taking and Productivity App.

 The development of NoteWiz leverages modern tools and frameworks to deliver an
intuitive, feature-rich app for enhanced productivity and collaboration. The React framework
was chosen because it enables the app to run smoothly on Android devices. React’s support
for creating responsive UIs ensures an optimal experience across screen sizes and
resolutions.[2]

 The backend of NoteWiz uses Firebase for real-time data synchronization, user
authentication, and cloud storage. Firebase’s reliable infrastructure ensures secure and
efficient data processing, while the real-time database provides instant cross-device updates
for tasks, notes, and collaboration projects.[3]

 NoteWiz incorporates advanced AI APIs for functions such as smart summarization,
personalized content creation, cover art generation, and AI-powered question answering.
These APIs allow the app to process user inputs and provide meaningful, context-aware
suggestions. Additionally, the system integrates third-party tools to enable scalable and
efficient AI interactions.

 For visual and functional consistency, Material Design principles are applied throughout
the interface. This design approach provides users with a clean, minimalist layout and an
easy-to-navigate environment.

 The app also supports document uploading and processing, allowing users to extract and
summarize information from various file formats, such as PDF and Word documents. The AI
assistant makes it easy to seamlessly integrate this content into notes or tasks.
 To ensure security and privacy, NoteWiz implements industry-standard encryption
protocols, two-factor authentication.

In summary, NoteWiz combines user-friendly design principles with cutting-edge AI
technologies to deliver an all-in-one platform for note-taking, task management, and
productivity enhancement, delivering a superior experience across multiple devices.

## 1.3 Definitions, acronyms, and abbreviations

| Term               | Description                                                                                                                                       |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| OS                | Operating System                                                                                                                                 |
| IP                | Internet Protocol Address                                                                                                                        |
| SSD               | Solid State Disk                                                                                                                                |
| AI (Artificial Intelligence) | A branch of computer science that aims to create machines capable of performing tasks that would normally require human intelligence, such as learning, reasoning, and problem-solving. |
| NLP (Natural Language Processing) | A field of AI that focuses on the interaction between computers and human language, enabling machines to understand, interpret, and generate human language. |
| API (Application Programming Interface) | A set of rules and protocols that allows one software application to interact with another, enabling the integration of third-party services and functionalities. |

## 1.4 References
See 7. References section

## 1.5 Overview

The remaining sections and their contents are listed below.

Section 2 is the Architectural Design, which defines the project development phase. It also
includes the class diagram of the system and the architectural design of the simulation,
which defines the actors, exceptions, basic sequences, priorities, preconditions, and
postconditions. In addition, this section includes the activity diagram of the scenario
generator.

Section 3 is the Use Case Implementation. In this section, the block diagram of the system
designed according to the use cases in the SRS document is shown and explained.

Section 4 is about the Environment. In this section, we showed the sample frames of the
environment from the prototype and explained the scenario.

# 2 Architecture

## 2.1 General Design Approach of the Project

The NoteWiz project focuses on providing an intuitive and productivity-enhancing
user experience. A user-centric design ensures that the platform is simple, accessible,
and tailored to the needs of students and professionals. With a clean, minimalist
interface, users can effortlessly navigate features such as note creation, task planning,
document processing, and AI-powered question answering, making interactions
seamless and efficient.

The integration of advanced AI APIs increases the accuracy and variety of features,
enabling intelligent summarization and content personalization. Security and data
privacy are top priorities, and robust encryption measures protect user information and
encourage trust.

Visually appealing elements such as auto-generated note covers and customizable
themes enhance the usability and aesthetic appeal of the platform. Regular testing and
iterative feedback ensure continuous improvement and feature optimization.

Analytics are used to increase user satisfaction by improving AI recommendations
and streamlining workflows. The modular design allows for adaptability and future
feature integrations, ensuring NoteWiz remains innovative and in sync with user needs.
NoteWiz offers an engaging platform for cross-device note sharing and cross-platform
accessibility.

## 2.2 Architectural Design
NoteWiz’s architecture is designed to deliver a smooth and efficient user experience
while ensuring scalability, security, and reliability. It is structured into three main
layers: front-end, back-end, and database.

### 2.2.1 Front-end Layer
The front-end layer uses the React framework to create a responsive and visually
appealing user interface. It ensures compatibility across devices such as smartphones.
This layer facilitates user interactions such as note creation, task planning, AI-powered
question answering, and document processing. The user interface is designed for
simplicity and accessibility by offering intuitive navigation and customization options
such as light and dark themes.

### 2.2.2 Back-end Layer
The back-end layer serves as the system's core, handling user requests, executing business
logic, and managing secure interactions with the database. Firebase services are utilized for
real-time synchronization, ensuring seamless cross-device data consistency. The back-end
also includes AI integrations that process user inputs for features like summarization,
question answering, and task recommendations. This layer is designed to handle high traffic
and large data volumes efficiently, ensuring consistent performance and scalability.

### 2.2.3 Database Layer
 The database layer securely stores core data such as user profiles, notes, tasks, and
document metadata. Firebase's real-time database ensures fast and reliable data retrieval
and multi-device syncing. Security measures, including data encryption and controlled
access protocols, safeguard user information and privacy.[3]


### 2.2.4 Integration and Modularity
 APIs connect the three layers, ensuring seamless communication and enabling modularity.
This design supports future feature enhancements, such as new AI capabilities or additional
integrations, without requiring significant architectural changes. The architecture ensures that
NoteWiz remains a reliable and scalable productivity solution as user needs evolve.

# 3 SYSTEM DESIGN

## 3.1 UML Diagram
![image](https://github.com/user-attachments/assets/29e491e0-7f57-4f0c-a65a-a22e28da0d99)

## 3.2 Decomposition Description

For each module provide a flowchart or activity diagram and describe the flow of the module.

### 3.2.1 Database Layer

Summary: This activity diagram outlines the process for managing notes in the system,
including user actions and system responses.

-Actors:

    -User

-Precondition:

    -User must be logged into the system.

-Basic Sequence:

    -Start:

        -The user logs into the system.

    -Create a Note:

        -The user creates a new note.

        -The system saves the note to the database.

    -Edit a Note:

        -If the user edits the note, the system updates it in the database.

        -Completion Check:

            -The system ensures all notes are up-to-date.

    -Exception:

        -Database Connection Failure:

            -If the database connection is unstable, the system displays an error message: "Connection issues."

            -The system analyzes database integrity and prompts the user to retry.

    -Outcome:

        -Notes are securely stored, updated, or managed in the system database.

    -Post Conditions:

         -All notes are up-to-date and stored in the database.

    -Priority:

         -High

![image](https://github.com/user-attachments/assets/7c46a4f1-e0b8-4d5e-8b8c-fc3ee7c90d8c)

### 3.2 2 User Interface Logic and Workflows

#### 3.2.2.1 Sign up and Log in

Summary:

    -This activity diagram outlines the steps for a user to sign up and log in to the
system. It includes actions for both participants and system responses.

Actors:

    -Participant: The user interacting with the system.

Precondition:

    -The user must have the program running.

Basic Sequence:

    -Start:

         -The user starts the program.

    -Sign Up:

         -The user selects the "Sign Up" option.

         -The system displays the registration form.

         -The user enters required details (e.g., username, password, email).

         -The system validates the inputs.

         -If inputs are valid, the system saves the user's data to the database.

         -A success message is displayed to the user.

    -Login:

         -The user selects the "Login" option.

         -The system displays the login form.

         -The user enters their username and password.

         -The system validates the credentials against the database.

         -If credentials are valid, the user is granted access to the system.

         -If invalid, an error message is displayed.

    -Exit:
         -The user can choose to exit the system at any time by selecting the "Exit" option.

         -The system logs the user out and terminates the session.

Exception:

    -Database Connection Failure:

         -If the database connection fails during sign-up or login, an error message is displayed.

         -The user is prompted to try again later.

Post Conditions:

    -The user's account is successfully created and stored in the database (if signing up).

    -The user is logged into the system (if logging in).

Priority:

    -High
