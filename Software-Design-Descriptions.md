# Table of Contents
* **[List of Figures](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#list-of-figures)**	
* **[1.	Introduction](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#1-introduction)**
* * [1.1. Purpose](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#11-purpose)
* * [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#12-scope)
* * [1.3 Definitions, Acronyms, Abbreviations](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#13-definitions-acronyms-abbreviations)
* * [1.4 References](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#14-references)
* * [1.5 Overview](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#15-overview)
* **[2. Design Considerations](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2-design-considerations)**
* * [2.1 Application Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#21-application-design-approach)
* * [2.1.1 Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#211-class-diagram)
* * [2.2 Design Elements](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#22-design-elements)
* * * [2.2.1 Register](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#221-register)
* * * [2.2.2 Login](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#222-login)
* * * [2.2.3 View the feed](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#223-view-the-feed)
* * * [2.2.4 Create a Profile](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#224-create-a-profile)
* * * [2.2.5 View the profile](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#225-view-the-profile)
* * * [2.2.6 Edit the profile](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#226-edit-the-profile)
* * * [2.2.7 View the CV Bank](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#227-view-the-cv-bank)
* * * [2.2.8 Upload CV to the CV Bank](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#228-upload-cv-to-the-cv-bank)
* * * [2.2.9 View the chat panel](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#229-view-the-chat-panel)
* * * [2.2.10 Creating a chat room](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2210-creating-a-chat-room)
* * * [2.2.11 Logout](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2211-logout)
* * * [2.2.12 Check the CV requests](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2212-check-the-cv-requests)
* * * [2.2.13 Approve/Decline the CV upload request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2213-approvedecline-the-cv-upload-request)
* * * [2.2.14 Check the advertisement requests](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2214-check-the-advertisement-requests)
* * * [2.2.15 Approve/Decline the advertisement request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2215-approvedecline-the-advertisement-request)
* * * [2.2.16 Check the request forms from member-to-be](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2216-check-the-request-forms-from-member-to-be)
* * * [2.2.17 Approve/Decline the membership request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2217-approvedecline-the-membership-request)
* * * [2.2.18 List Roles](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2218-list-roles)
* * * [2.2.19 Give/Take permissions to the users](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2219-givetake-permissions-to-the-users)
* * [2.3 Tools Used](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#23-tools-used)
* * [2.4 Constraints](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#24-constraints)
* * [2.5 Assumptions and Dependencies](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#25-assumptions-and-dependencies)
* **[3. Architecture](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#3-architecture)**
* * [3.1 Software Architecture](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#31-software-architecture)
* * [3.2 Hardware Architecture](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#32-hardware-architecture)
* **[4. System Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#4-system-interfaces)**
* * [4.1 External System Interfaces](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#41-external-system-interfaces)
* **[5.User Interface Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5user-interface-design)**
* * [5.1 Navigation](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#51-navigation)
* * [5.2 Screen Definitions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52-screen-definitions)
* * * [5.2.1 Page descriptions](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#521-page-descriptions)
* * * * [5.2.1.1 Home Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5211-home-page)
* * * * [5.2.1.2 Register Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5212-register-page)
* * * * [5.2.1.3 Login Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5213-login-page)
* * * * [5.2.1.4 Create a Profile Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5214-create-a-profile-page)
* * * * [5.2.1.5 Profile Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5215-profile-page)
* * * * [5.2.1.6 Edit Profile Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5216-edit-profile-page)
* * * * [5.2.1.7 Feed Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5217-feed-page)
* * * * [5.2.1.8 CV Bank Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5218-cv-bank-page)
* * * * [5.2.1.9 Chat Panel Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5219-chat-panel-page)
* * * * [5.2.1.10 Chat Room Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52110-chat-room-page)
* * * * [5.2.1.11 Upload CV Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52111-upload-cv-page)
* * * * [5.2.1.12 CV Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52112-cv-requests-page)
* * * * [5.2.1.13 Approve/Decline CV Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52113-approvedecline-cv-page)
* * * * [5.2.1.14 Advertisement Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52114-advertisement-requests-page)
* * * * [5.2.1.15 Approve/Decline Advertisement Request Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52115-approvedecline-advertisement-request-page)
* * * * [5.2.1.16 Membership Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52116-membership-requests-page)
* * * * [5.2.1.17 Approve/Decline Membership Request Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52117-approvedecline-membership-request-page)
* * * * [5.2.1.18 Roles Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52118-roles-page)
* * * * [5.2.1.19 Give/Take Role Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52119-givetake-role-page)
* **[6.Process Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#6process-design)**
* * [6.1 Use Cases](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#61-use-cases)
* * * [6.1.1 Member](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#611-member)
* * * [6.1.2 CV Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#612-cv-administrator)
* * * [6.1.3 Advertisement Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#613-advertisement-administrator)
* * * [6.1.4 Membership Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#614-membership-administrator)
* * * [6.1.5 Permission Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#615-permission-administrator)
* * [6.2 Sequence Diagrams](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#62-sequence-diagrams)
* * * [6.2.1 Member](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#621-member)
* * * [6.2.2 CV Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#622-cv-administrator)
* * * [6.2.3 Advertisement Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#623-advertisement-administrator)
* * * [6.2.4 Member-To-Be](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#624-member-to-be)
* * * [6.2.5 Membership Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#625-membership-administrator)
* * * [6.2.6 Permission Administator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#626-permission-administrator)
* **[7.Database Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#7database-design)**



### List of Figures

* [Figure 1 Class Diagram of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#211-class-diagram)
* [Figure 2 Architecture Design of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#3-architecture)
* [Figure 3 Home Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5211-home-page)
* [Figure 4 Register Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5212-register-page)
* [Figure 5 Login Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5213-login-page)
* [Figure 6 Create a Profile Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5214-create-a-profile-page)
* [Figure 7 Profile Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5215-profile-page)
* [Figure 8 Edit Profile Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5216-edit-profile-page)
* [Figure 9 Feed Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5217-feed-page)
* [Figure 10 CV Bank Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5218-cv-bank-page)
* [Figure 11 Chat Panel Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5219-chat-panel-page)
* [Figure 12 Chat Room Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52110-chat-room-page)
* [Figure 13 Upload CV Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52111-upload-cv-page)
* [Figure 14 CV Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52112-cv-requests-page)
* [Figure 15 Approve/Decline CV Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52113-approvedecline-cv-page)
* [Figure 16 Advertisement Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52114-advertisement-requests-page)
* [Figure 17 Approve/Decline Advertisement Request Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52115-approvedecline-advertisement-request-page)
* [Figure 18 Membership Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52116-membership-requests-page)
* [Figure 19 Approve/Decline Membership Request Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52117-approvedecline-membership-request-page)
* [Figure 20 Roles Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52118-roles-page)
* [Figure 21 Give/Take Role Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52119-givetake-role-page)
* [Figure 22 Member Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#611-member)
* [Figure 23 CV Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#612-cv-administrator)
* [Figure 24 Advertisement Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#613-advertisement-administrator)
* [Figure 25 Membership Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#614-membership-administrator)
* [Figure 26 Permission Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#615-permission-administrator)
* [Figure 27  Member Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#621-member)
* [Figure 28 CV Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#622-cv-administrator) 
* [Figure 29 Advertisement Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#623-advertisement-administrator)
* [Figure 30 Member-To-Be Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#624-member-to-be)
* [Figure 31 Membership Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#625-membership-administrator)
* [Figure 32 Permission Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#626-permission-administrator)
* [Figure 33 Database Design of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#7database-design)



# 1. Introduction

This Software Design Descriptions (SDD) is a document that provides the details of how the software is built and how the hardware works properly along with the software.

## 1.1. Purpose

This SDD document provides the technical explanation of all hardware and software design of the W-COOP TOBB Mobile Application. 
The purpose of this document is to define and visualize the design considerations, navigation, screen definitions, constraints, process, and database design of the system.

## 1.2 Scope

W-COOP - TOBB Ankara Women Entrepreneurs Board Mobile Application is an application for Board members to get to know each other, communicate, and open up.
This SDD document contains complete descriptions and features of this application. By using UML diagrams and use cases, the design of the whole project will be explained visually.

## 1.3 Definitions, Acronyms, Abbreviations

* W-COOP: Women Cooperation 
* TOBB: Türkiye Odalar ve Borsalar Birliği
* AWEB: Ankara Women Entrepreneurs Board
* SDD: Software Design Descriptions
* CV: Curriculum Vitae
* DB: Database
* IEEE: Institute of Electrics and Electronics Engineering
* UML: Unified Modeling Language
* SRS: Software Requirements Specifications
* URL: Uniform Resource Locator

## 1.4 References

* [1] 	IEEE Std 1016-1998, Recommended Practice for Software Design Description. 
* [2] 	"MockFlow" [Online]. Available: https://mockflow.com/. [Accessed: 21 December 2020].
* [3] 	"VisualParadigm Online" [Online]. Available: https://online.visual-paradigm.com/. [Accessed: 21 December 2020].
* [4] 	"DB Designer" [Online]. Available: https://www.dbdesigner.net/. [Accessed: 21 December 2020].
* [5] 	IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications. 
* [6] 	IEEE Std 1058-1998, IEEE Standard for Software Project Management Plans. 


## 1.5 Overview

This SDD is prepared according to the IEEE Std 1016-2009, IEEE Standard for Information Technology - Systems Design- Software Design Descriptions [1]. This SDD document provides the details of how the W-COOP TOBB Mobile Application is done. 

Section 2.0 of this SDD document gives a general design description of the design entities. This section explains each one of these entities in detail. Section 3.0 describes the architecture of the system. System Interfaces are provided in Section 4.0. Screen definitions are provided in section 5.0. Process Design of the project is provided in Section 6.0. Each Use Case stated in the SRS Document will be provided in Section 6.0. Section 7.0 describes Database Design.

# 2. Design Considerations

## 2.1 Application Design Approach

### 2.1.1 Class Diagram

![](https://user-images.githubusercontent.com/54441589/112747591-05935800-8fbf-11eb-839c-d2f577ccfb90.png)

_Figure 1 Class Diagram of the Application_

Figure 1 shows connections between the entities in the application. Main class is the User class. With the roleId variable, each user will have different authentication and one user may have more than one role.  
 
Roles are defined in the Role class. It is responsible for the connections to the Group, Meeting, UserRoles, and RegisterForm classes which will only be used by the respective admins. Meeting Admin will use the News class, Group Admin will use the Group class, Permission Admin will use the UserRoles class Membership Admin will use the RegisterForm class. 
 
Catalog class is for the profile of the user, stating their occupation. Catalog class will have a composition relationship with the User class. If there is no User class, there will be none of it. They exist together.

The Group class is for created chat rooms. This class uses GroupMembers and GroupMessages classes.


## 2.2 Design Elements

### 2.2.1 Register

Summary:  Member-to-be can be registered to the application if they are a member of W-COOP.

Actor: Member-to-be

Trigger: Register button

Precondition:  Member-to-be must be a member of W-COOP.

Basic Sequence: 

1.	Member-to-be shall open the application.
2.	On the login page, there will be a button for the registration page. After hitting Register button, member-to-be will be directed to the Register page.
3.	After filling in their information, they must hit the Register button.
4.	If their membership is approved, member-to-be will receive an e-mail and will be able to create a password.

Exception: E-mail address could already be taken or password does not meet the standards. 

Post Condition: If their registration form is approved by the membership admin, member-to-be can create a password and log in to the application.

Priority: High

Assumptions: Member-to-be must be connected to the internet.

### 2.2.2 Login     
                  
Summary: Members and admins can log in to the application.

Actor: Member, All admins

Trigger: Login button

Precondition: Member and all admins must register before trying to log in into the application.

Basic Sequence:

1.	Member and all admins shall open the application.
2.	If the member and all admins did not log in before, the opening page will be the Login page.
3.	Member and all admins shall log in to the application using their Google or Facebook account or by entering their e-mail and password.
4.	After the login operation, the member and all admins will be directed to the Create a Profile page if they are logging in for the first time. Further logins will direct them to the Feed page.

Exception: Member and all admins can enter the wrong e-mail and password combination or wrong e-mail format.

Post Condition: Member and all admins will be redirected to the Create a Profile page if they are logging in for the first time. Further logins will direct them to the Feed page. 

Priority: High

Assumptions: Member and all admins must be connected to the internet.

### 2.2.3 View the feed

Summary: Members and all admins can view announcements, projects, and news on the Feed page.

Actor: Member, All admins

Trigger:  Feed page icon, Refresh button

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins shall hit the Feed page icon at the bottom left of the screen to open the Feed page.
2.	Members and all admins can scroll down to see the announcements, projects, and news.
3.	To see more, members and all admins can hit the headlines of the announcements, projects, and news.
4.	By hitting the Refresh button, members and all admins can refresh the Feed page.

Exception:  Database connection can be failed.

Post Condition: After refreshing the page, the new announcements, projects, and news will be seen on the page.

Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.4 Create a Profile

Summary:  Member and all admins can create a profile after logging in to the application for the first time.

Actor: Member, All admins

Trigger: Hitting the Login button for the first time.

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins can be directed to this page after logging in to the application for the first time.
2.	Member and all admins can add their personal information, their occupation, and their academic background to their profile.
3.	Member and all admins can filter who can see their information by the privacy settings next to the respective feature.

Exception: Member and all admins can enter their information in the wrong format.

Post Condition: Member’s and all admins’ profiles will be updated. 

Priority: High

Assumptions: Member and all admins must be connected to the internet.

### 2.2.5 View the profile

Summary: Members and all admins can view their profile and other member’s profile.

Actor: Member, All admins

Trigger: Profile icon, the profile picture of other members and admins

Precondition:  Member and all admins must log in to the application and must have been created a profile.

Basic Sequence:

1.	Member and all admins must hit the profile icon to view their profile.
2.	Member and all admins can scroll down through their profile page.
3.	By hitting the Refresh button, members and all admins can refresh their profile page.
4.	Member and all admins can view other member’s profiles by hitting the profile picture of the member and admins.
5.	Member and all admins can scroll down through the other member’s profile pages.
6.	By hitting the Refresh, members and all admins can refresh the other member’s profile page.

Exception: Database connection can be failed.

Post Condition: Member and all admins will be directed to their Profile page.

Priority: High

Assumptions: Member and all admins must be connected to the internet.

### 2.2.6 Edit the profile

Summary: Members and all admins can edit their profile.

Actor: Member, All admins

Trigger: Edit button

Precondition: Member and all admins must log in to the application and must have been created a profile and open the Profile page.

Basic Sequence:

1.	Member and all admins must open their Profile page and hit the Edit button.
2.	Member and all admins can edit their personal information by re-entering the fields they want. They can also change the privacy settings by hitting the respective feature.
3.	Member and all admins can save the changes by hitting the Save button.

Exception: Database connection can be failed.

Post Condition: Member’s and all admins’ profiles will be updated.

Priority: High

Assumptions: Member must be connected to the internet.

### 2.2.7 View the Meetings 

Summary: Members and all admins can view the Calendar page and see the meetings.

Actor: Member, All admins

Trigger: Calendar icon, Refresh

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins must open the Calendar page by hitting the Calendar icon.
2.	Member and all admins can scroll down through the months on Calendar page and see the meetings belonging to the respective month.
3.	By hitting the Refresh button, members and all admins can refresh the CV Bank page.
4.	They can join the meeting hitting the URL of it.

Exception: Database connection can be failed.

Post Condition: After hitting the refresh button, the page will be refreshed.
 
Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.8 View the chat panel

Summary: Members and all admins can view the chat panel and communicate with other members.

Actor: Member, All admins

Trigger: Chat Panel Button, Refresh 

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins must open the chat panel.
2.	On this page, members and all admins can view the chat groups that they belong.
3.	Member and all admins can send messages to the chat groups.
4.	Member and all admins can refresh the Chat Panel by hitting the Refresh button.

Exception: Database connection can be failed.

Post Condition: After hitting the refresh button, the page will be refreshed.

Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.9 Creating a chat room

Summary: Group admin can create a chat group to communicate with the other members.

Actor: Group admin

Trigger: Create Group Button

Precondition: Group admin must log in to the application and open the chat panel.

Basic Sequence:

1.	Group admin must hit the Create a Chat Group button.	
2.	After giving the chat group a name, they can create the chat group by hitting create button.

Exception: Database connection can be failed.

Post Condition: Created groups will be seen on the chat panel.

Priority: Medium

Assumptions: Group admin must be connected to the internet.

### 2.2.10 Logout

Summary: Member and all admins can logout from the application.

Actor: Member, All admins

Trigger: Logout button on the Profile page.

Precondition: Member and all admins must log in to the application.

Basic Sequence: 

1.	Members and all admins can log out from the application by hitting the Logout button on their Profile page.

Exception: No exceptional scenario.

Post Condition: Member and all admins will be redirected to Login Page.

Priority: High

Assumptions: Member and all admins must be connected to the internet.

### 2.2.11 Add user to a chat group

Summary: Group admin can add user to the chat groups.

Actor: Group admin

Trigger: Plus button

Precondition: Group admin must log in to the application, open the chat room and a chat group.

Basic Sequence:	

1.	Group admin must hit plus button.	
2.	They can select users to add.
3.	By hitting the add button, they can add the selected users.

Exception: Database connection can be failed.

Post Condition: Selected users will be added to the chat group.

Priority: Medium

Assumptions: Group admin must be connected to the internet.

### 2.2.12 Remove user from a chat group

Summary: Group admin can remove user from the chat groups.

Actor: Group admin

Trigger: Remove button

Precondition: Group admin must log in to the application, open the chat room and open a chat group.

Basic Sequence:

1.	Group admin must hit the respective user for remove operation.
2.	They hit the remove button.
3.	They hit the yes button on pop up.

Exception: Database connection can be failed.

Post Condition: Removed user will not receive any message from the respective group.

Priority: Medium

Assumptions: Group admin must be connected to the internet.

### 2.2.13 Delete Chat Group

Summary: Group admin can delete chat groups.

Actor: Group admin

Trigger: Delete Chat Group button

Precondition: Group admin must log in to the application, open the chat room and a chat group.

Basic Sequence:

1.	Group admin must hit more options button.
2.	They hit the delete Chat Group button.
3.	They hit the yes button on pop up.

Exception: Database connection can be failed.

Post Condition: The chat group will be deleted.

Priority: Medium

Assumptions: Group admin must be connected to the internet.

### 2.2.14 Add a Meeting

Summary: Meeting admin can add meeting to the Calendar page.

Actor: Meeting admin

Trigger: Add Meeting button, Add button

Precondition: Meeting admin must log in to the application and open the Calendar page.

Basic Sequence:

1.	Group admin must hit the Add Meeting button.
2.	After filling the blanks, they hit the Add button.

Exception: Database connection can be failed.

Post Condition: Added meeting will be seen on Calendar page by other users.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.15 Edit the Meeting 

Summary: Meeting admin can edit the meetings on the Calendar page.

Actor: Meeting admin

Trigger: Edit button

Precondition: Meeting admin must log in to the application, open the Calendar page and a meeting.

Basic Sequence:

1.	Group admin must hit the Edit Meeting button.
2.	After changing the information about meeting, they hit the Save button.

Exception: Database connection can be failed.

Post Condition: The meeting will be updated.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.16 Delete the Meeting

Summary: Meeting admin can delete the meeting.

Actor: Meeting admin

Trigger: Delete Meeting button

Precondition: Meeting admin must log in to the application, open the Calendar page and a meeting.

Basic Sequence:

1.	Meeting admin hits the Delete button.
2.	They hit the yes button on pop up.

Exception: Database connection can be failed.

Post Condition: The meeting will be deleted.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.17 Add a News/Announcement

Summary: Meeting admin can add news/announcement to the feed page.

Actor: Meeting admin

Trigger: Plus button, Share button

Precondition: Meeting admin must log in to the application and open the Feed page.

Basic Sequence:

1.	Group admin must hit the Plus button.
2.	After filling the blanks, they hit the Share button.

Exception: Database connection can be failed.

Post Condition: Added news/announcement will be seen on feed page by other users.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.18 Edit the News/Announcement 

Summary: Meeting admin can edit the news/announcement on the feed page.

Actor: Meeting admin

Trigger: Edit button

Precondition: Meeting admin must log in to the application, open the feed page and a news/announcement.

Basic Sequence:

1.	Group admin must hit the Edit button.
2.	After changing the information about news/announcement, they hit the Save button.

Exception: Database connection can be failed.

Post Condition: The news/announcement will be updated.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.19 Delete the News/Announcement

Summary: Meeting admin can delete the news/announcement.

Actor: Meeting admin

Trigger: Delete button

Precondition: Meeting admin must log in to the application, open the feed page and a news/announcement.

Basic Sequence:

1.	They hit the Delete news/announcement button.
2.	They hit the yes button on pop up.

Exception: Database connection can be failed.

Post Condition: The news/announcement will be deleted.

Priority: Medium

Assumptions: Meeting admin must be connected to the internet.

### 2.2.20 Check the request forms from member-to-be

Summary: The Membership Administrator can check the new requests if there are any membership requests or not.

Actor: Membership Administrator

Trigger: Refresh Button

Precondition:  Membership Admin must log in to the application.

Basic Sequence:

1.	Membership Administrator must open the Membership Requests page.
2.	By hitting the Refresh button, the Membership Administrator can refresh the page. If there is no request, the page will be blank.
3.	Membership Administrator can scroll down through the Membership Requests page. 
4.	Membership Administrator can view the respective membership request by hitting on it.

Exception: No exceptional scenarios.

Post Condition: By hitting the Refresh button, the Membership Requests page will be refreshed.

Priority: High

Assumptions: The Membership Administrator must be connected to the internet.

### 2.2.21 Approve/Decline the membership request

Summary: Membership Administrator can approve the request to give a role to a member if the member-to-be is a member of W-COOP.

Actor: Membership Administrator

Trigger: Approve button, Decline Button

Precondition: Membership Administrator must log in to the application, open the Membership Requests page, and view the respective membership request.

Basic Sequence:  

1.	Membership Administrator must hit the Approve button if they want to approve the respective membership request.
2.	Membership Administrator must hit the Decline button if they want to decline the respective membership request.
 
Exception: Database connection can be failed.

Post Condition: If the membership is approved, an e-mail will be sent to the respective member-to-be. If the membership is declined, the request form will be discarded from the Membership Requests page of the Membership Administrator. 

Priority: High

Assumptions: The Membership Administrator must be connected to the internet.

### 2.2.22 List Roles

Summary: Permission Administrator can list the roles given to the users.

Actor: Permission Administrator

Trigger: Refresh button

Precondition: Permission Administrator must log in to the application.

Basic Sequence:

1.	Permission Administrator must open the Roles page. All users with their roles will be listed on this page.
2.	By hitting the Refresh button, the Permission Administrator can refresh the page. 
3.	Permission Administrator can scroll down through the Roles page. 
4.	Permission Administrator can view the respective user’s roles to change it by hitting on it.

Exception: Database connection can be failed.

Post Condition: By hitting the Refresh button, the Membership Requests page will be refreshed.

Priority: High

Assumptions: The Permission Administrator must be connected to the internet.

### 2.2.23 Give/Take permissions to the users

Summary: Permission Administrator can give roles to the other users.

Actor: Permission Administrator

Trigger: Check button

Precondition: Permission Administrator must log in to the application, open the Permissions page and select a user.

Basic Sequence:

1.	After selecting the user, the Permission Administrator can give an admin role to them or take an admin role from them using the check button. 

Exception: Database connection can be failed.

Post Condition: If a role is given, selected user will have the authority according to their given permission. If a role is taken, selected user will lose the authority.

Priority: High

Assumptions: The Permission Administrator must be connected to the internet.

## 2.3 Tools Used

Mockflow.com [2] is used for designing screen definitions in section 5.2, Dia 0.97.2 for Architecture Design in section 3, online.visual-paradigm.com [3] for the UML Diagram in section 2.2.1, DbDesigner.net [4] for Database Design in section 7, and MS Word 365 for the Use Cases in section 6.1 and Sequence Diagrams in section 6.2.

## 2.4 Constraints

Not only the software development team obeys the IEEE standard [1] [5] [6] for the software development process stated in the references section, but also there are rules, which manipulate the whole requirements process. CV upload operations should not take more than 10 seconds in terms of security.
In-page transitions within the application will be created in a manner not exceeding 3 seconds.

The number of instant users in the application will be between 5 and 10 users for now. It will be able to respond to an average of 60 requests per minute.

Only Admins and Board Members can access the application when they enter their login information. All these issues are covered in the following sections. 

## 2.5 Assumptions and Dependencies

Every user of this application must have the appropriate software and hardware configuration stated in previous sections. Appropriate software configurations are Android 9.0 and iOS 10.

# 3. Architecture

![](https://user-images.githubusercontent.com/54441589/103032486-2f2c8580-4571-11eb-9383-dae9ced1923a.jpeg)

_Figure 2 Architecture Design of the Application_

## 3.1 Software Architecture

W-COOP Mobile Application software will be designed according to the Figure 2. 

The application will have a serverless backend and can be accessed from Android and iOS software-based devices. The database can hold at minimum 380 W-COOP members’ information which includes their personal, business information, and their CVs. 

## 3.2 Hardware Architecture

Devices that run on Android and iOS software need to have enough storage to operate the W-COOP TOBB AWEB Mobile Application.

# 4. System Interfaces

## 4.1 External System Interfaces

There is no external system interface.

# 5.User Interface Design

## 5.1 Navigation

The users will access the application by downloading it from either Google Play Store or App Store. The visitor can access the webpage using a browser. Rest of the navigation information can be found in the Section 2.2 Design Elements.

## 5.2 Screen Definitions

Draft version of the main pages of the application are in the section below. Since the application will be a hybrid one, half of the page descriptions are shown in the Android mobile devices, while the other half are shown in the iOS mobile devices. 

### 5.2.1 Page descriptions

#### 5.2.1.1 Home page

![](https://user-images.githubusercontent.com/54441589/103094272-01494e80-460e-11eb-9996-1a217e7641bf.png)

_Figure 3 Home Page of the Application_

#### 5.2.1.2 Register page

![](https://user-images.githubusercontent.com/54441589/103032534-508d7180-4571-11eb-84a5-094de0fc2bc3.png)

_Figure 4 Register Page of the Application_

#### 5.2.1.3 Login page

![](https://user-images.githubusercontent.com/54441589/103032635-96e2d080-4571-11eb-9286-5809b0c758fa.png)

_Figure 5 Login Page of the Application_

#### 5.2.1.4 Create a Profile Page

![](https://user-images.githubusercontent.com/54441589/103094291-0efed400-460e-11eb-9dfb-cb8ecb7f4c09.png)
![](https://user-images.githubusercontent.com/54441589/103140227-46947b80-46f5-11eb-8beb-e53689d31d5b.png)

_Figure 6 Create a Profile Page of the Application_

#### 5.2.1.5 Profile Page

![](https://user-images.githubusercontent.com/54441589/103094347-3f467280-460e-11eb-8d90-e9dcd5ac888e.png)

_Figure 7 Profile Page of the Application_

#### 5.2.1.6 Edit Profile Page

![](https://user-images.githubusercontent.com/54441589/103140228-48f6d580-46f5-11eb-8099-1640d2f172fa.png)
![](https://user-images.githubusercontent.com/54441589/103140232-4ac09900-46f5-11eb-9289-d19f5167f53b.png)

_Figure 8 Edit Profile Page of the Application_

#### 5.2.1.7 Feed Page 

![](https://user-images.githubusercontent.com/54441589/103032657-a7934680-4571-11eb-844a-ac6006a026db.png)

_Figure 9 Feed Page of the Application_
 
#### 5.2.1.8 Calendar Page

![](https://user-images.githubusercontent.com/54441589/112747696-aeda4e00-8fbf-11eb-9173-6fe6fc5dafdd.png)

_Figure 10 Calendar Page of the Application_

#### 5.2.1.9 Add Meeting Page

![](https://user-images.githubusercontent.com/54441589/112747708-bac61000-8fbf-11eb-8e82-1d1cc8d3af33.jpg)

_Figure 11 Add Meeting Page of the Application_

#### 5.2.1.10 Edit Meeting Page

![](https://user-images.githubusercontent.com/54441589/112747717-c87b9580-8fbf-11eb-94c1-e0dcada517b6.jpg)

_Figure 12 Edit Meeting Page of the Application_

#### 5.2.1.11 Chat Panel Page

![](https://user-images.githubusercontent.com/54441589/103094457-99dfce80-460e-11eb-84b7-0168196e8739.png)

_Figure 13 Chat Panel Page of the Application_

#### 5.2.1.12 Chat Room Page

![](https://user-images.githubusercontent.com/54441589/103032702-c72a6f00-4571-11eb-9a59-20d20211ac4a.png)

_Figure 14 Chat Room Page of the Application_

#### 5.2.1.13 Membership Requests Page

![](https://user-images.githubusercontent.com/54441589/103094517-ceec2100-460e-11eb-81a3-10a080e1caeb.jpg)

_Figure 15 Membership Requests Page of the Application_

#### 5.2.1.14 Approve/Decline Membership Request Page

![](https://user-images.githubusercontent.com/54441589/103094530-dca1a680-460e-11eb-9afc-c0be751da500.jpg)

_Figure 16 Approve/Decline Membership Request Page of the Application_

#### 5.2.1.15 Roles Page

![](https://user-images.githubusercontent.com/54441589/103094546-e9be9580-460e-11eb-9cc0-949c5684b95a.png)

_Figure 17 Roles Page of the Application_

#### 5.2.1.16 Give/Take Role Page

![](https://user-images.githubusercontent.com/54441589/103094564-f9d67500-460e-11eb-96d5-781d96f44071.jpg)

_Figure 18 Give/Take Role Page of the Application_

# 6. Process Design

## 6.1 Use Cases

Use cases for all users are in the sections below.

### 6.1.1 Member

![](https://user-images.githubusercontent.com/54441589/112747606-20fe6300-8fbf-11eb-9858-05bbb8bf140c.png)

_Figure 19 Member Use Case Diagram_

   
### 6.1.2 Group Administrator
 
![](https://user-images.githubusercontent.com/54441589/112747618-2d82bb80-8fbf-11eb-953f-854b8dd855a5.png)

_Figure 20 Group Administrator Use Case Diagram_

### 6.1.3 Meeting Administrator
 
![](https://user-images.githubusercontent.com/54441589/112747624-36738d00-8fbf-11eb-96af-f2a7c138db5d.png)

_Figure 21 Advertisement Administrator Use Case Diagram_

### 6.1.4 Membership Administrator

![](https://user-images.githubusercontent.com/54441589/103032918-428c2080-4572-11eb-970d-cc9a3fdec2d4.jpg)

_Figure 22 Membership Administrator Use Case Diagram_
 
### 6.1.5 Permission Administrator
 
![](https://user-images.githubusercontent.com/54441589/103032952-59327780-4572-11eb-8490-7dbcd5612b31.jpg)

_Figure 23 Permission Administrator Use Case Diagram_

## 6.2 Sequence Diagrams

Sequence diagrams for all users are in sections below.

### 6.2.1 Member

![](https://user-images.githubusercontent.com/54441589/103032965-651e3980-4572-11eb-8a58-9577f5c73701.png)

_Figure 24.1 Member Sequence Diagram_
 
![](https://user-images.githubusercontent.com/54441589/110234016-2a089100-7f39-11eb-98e7-6211f8116615.png)

_Figure 24.2 Member Sequence Diagram (continued)_

![](https://user-images.githubusercontent.com/54441589/103033002-82eb9e80-4572-11eb-94db-a76194d84aa4.png)

_Figure 24.3 Member Sequence Diagram (continued)_


### 6.2.2 Group Administrator
 
![](https://user-images.githubusercontent.com/54441589/103033043-9ac32280-4572-11eb-8496-fcde513d9909.png)

_Figure 25 Group Administrator Sequence Diagram_

### 6.2.3 Meeting Administrator
 
![](https://user-images.githubusercontent.com/54441589/103033068-a57db780-4572-11eb-954d-8da3cd981a74.png)

_Figure 26 Meeting Administrator Sequence Diagram_

### 6.2.4 Member-To-Be
 
![](https://user-images.githubusercontent.com/54441589/103033081-b0d0e300-4572-11eb-8795-4b8fa5a988a4.jpg)

_Figure 27 Member-To-Be Sequence Diagram_

### 6.2.5 Membership Administrator

![](https://user-images.githubusercontent.com/54441589/103033092-bb8b7800-4572-11eb-89f1-8cfccbb3f52c.jpg)

_Figure 28 Membership Administrator Sequence Diagram_

### 6.2.6 Permission Administrator

![](https://user-images.githubusercontent.com/54441589/103033121-cba35780-4572-11eb-958a-83a8d11e29ee.jpg)

_Figure 29 Permission Administrator Sequence Diagram_

# 7.Database Design

![](https://user-images.githubusercontent.com/54441589/112747634-44291280-8fbf-11eb-856e-dee09affaaa6.png)

_Figure 30 Database Design of the Application_

Figure 30 shows the database design of the application. The keys of the tables are shown using key symbol. First key is the Hash key, which is the partition key. Second key is the Range key which will be used to sort the items.  


Catalog, GroupMembers and GroupMessages are referenced to the User table with userId key. User and UserRoles tables are referenced to the Roles table with the roleId key. GroupMembers and GroupMessages tables are referenced to the Group table with the groupId key. 
 
The relations are shown in the database design in order to be more understandable but in DynamoDB, there is no relation.

