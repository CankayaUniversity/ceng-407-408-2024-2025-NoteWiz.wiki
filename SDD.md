[NoteWiz SDD](https://github.com/CankayaUniversity/ceng-407-408-2024-2025-NoteWiz/blob/e82d9a1a8d1eb4c0b201668957d2cfddf087a744/SDD-Notewiz%20.docx)
Table of Contents
1 Introduction
1.1 Purpose
1.2 Scope
1.3 Denitions, acronyms, and abbreviations................................................................. 1
1.4 References........................................................................................................................1
1.5 Overview........................................................................................................................... 1
2 Architecture...............................................................................................................................1
2.1 General Design Approach of the Project...................................................................... 2
2.2 Architectural Design............................................................................................................ 2
2.2.1 Front-end Layer
2.2.2 Back-end Layer
2.2.3 Database Layer
2.2.4 Integration and Modularity
3 System Design...............................................................................................................................2
3.1 UML Diagram
3.2 Decomposition Description
3.2.1 Database Layer
3.2 2 User Interface Logic and Workows
3.2.2.1 Sign up and Log in
3.2.2.2 Prole Management
3.2.2.3 Main Menu
3.2.2.4 Note Creation and Management
3.2.2.4.1 Note Creation and Management
3.2.2.4.2 Note Visualization
3.2.2.5 Note Sharing…………………………………………………………………………..25
3.2.2.6 Document Upload and Processing………………………………………...25
3.2.2.7 AI Chat Page (AI-powered question asking)
3.2.2.8 Forgot Password Pages
3.2.3 Admin Page
3.2.3.1 User Record Page
3.2.3.2 User Access Control Page
3.2.4 Settings Page
3.3 User Interface
3.3.1 Login Page
3.3.2 Sign Up Page
3.3.3 User Prole Management page
3.3.4 AI Chat Page
3.3.5 Note Creation and Management
3.3.5.1 Note Creation and Management
3.3.5.2 Note visualization
3.3.6 Note Sharing…………
3.3.7 Document Upload and Processing
3.3.8 Admin Pages
3.3.8.1 User Record Page
3.3.8.2 User Access Control Page
3.3.9 Forgot Password Pages
3.3.10 Settings Page
3.4 Software System attributes...................................................................................27
3.4.1. Portability ..............................................................................................................27
3.4.2. Usability .................................................................................................................27
3.4.3. Adaptability ...........................................................................................................27
3.4.4. Security............................................................................................................27
3.4.5 Reliability…………………………………………………………………27
3.4.6 Availability…………………………………………………………….28
3.4.7 Maintainability……………………………………………………………….28
4. References………………………………………………………………………………………………………………..
Introduction
1.1 Purpose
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
1.2 Scope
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
1.3 Definitions, acronyms, and abbreviations
![a](https://github.com/user-attachments/assets/c905df31-d6e5-41ae-9969-0837349bc64f)

