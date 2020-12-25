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
* * * [2.2.8 Save an appointment to the calendar](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#228-save-an-appointment-to-the-calendar)
* * * [2.2.9 View the chat panel](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#229-view-the-chat-panel)
* * * [2.2.10 Creating a chat room](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2210-creating-a-chat-room)
* * * [2.2.11 Logout](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2211-logout)
* * * [2.2.12 View the feed on the webpage of TOBB AWEB](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2212-view-the-feed-on-the-webpage-of-tobb-aweb)
* * * [2.2.13 Upload CV](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2213-upload-cv)
* * * [2.2.14 View the member’s profiles of the web page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2214-view-the-members-profiles-on-the-web-page)
* * * [2.2.15 Check the CV requests](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2215-check-the-cv-requests)
* * * [2.2.16 Approve/Decline the CV upload request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2216-approvedecline-the-cv-upload-request)
* * * [2.2.17 Check the advertisement requests](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2217-check-the-advertisement-requests)
* * * [2.2.18 Approve/Decline the advertisement request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2218-approvedecline-the-advertisement-request)
* * * [2.2.19 Check the request forms from member-to-be](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2219-check-the-request-forms-from-member-to-be)
* * * [2.2.20 Approve/Decline the membership request](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2220-approvedecline-the-membership-request)
* * * [2.2.21 List Roles](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2221-list-roles)
* * * [2.2.22 Give/Take permissions to the users](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#2222-givetake-permissions-to-the-users)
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
* * * * [5.2.1.8 Calendar Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5218-calendar-page)
* * * * [5.2.1.9 Add Meeting Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5219-add-meeting-page)
* * * * [5.2.1.10 Edit Meeting Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52110-edit-meeting-page)
* * * * [5.2.1.11 CV Bank Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52111-cv-bank-page)
* * * * [5.2.1.12 Chat Panel Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52112-chat-panel-page)
* * * * [5.2.1.13 Chat Room Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52113-chat-room-page)
* * * * [5.2.1.14 Upload CV Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52114-upload-cv-page)
* * * * [5.2.1.15 CV Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52115-cv-requests-page)
* * * * [5.2.1.16 Approve/Decline CV Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52116-approvedecline-cv-page)
* * * * [5.2.1.17 Advertisement Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52117-advertisement-requests-page)
* * * * [5.2.1.18 Approve/Decline Advertisement Request Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52118-approvedecline-advertisement-request-page)
* * * * [5.2.1.19 Membership Requests Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52119-membership-requests-page)
* * * * [5.2.1.20 Approve/Decline Membership Request Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52120-approvedecline-membership-request-page)
* * * * [5.2.1.21 Roles Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52121-roles-page)
* * * * [5.2.1.22 Give/Take Role Page](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52122-givetake-role-page)
* **[6.Process Design](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#6process-design)**
* * [6.1 Use Cases](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#61-use-cases)
* * [6.1.1 Member](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#611-member)
* * * [6.1.2 Visitor](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#612-visitor)
* * * [6.1.3 CV Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#613-cv-administrator)
* * * [6.1.4 Advertisement Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#614-advertisement-administrator)
* * * [6.1.5 Membership Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#615-membership-administrator)
* * * [6.1.6 Permission Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#616-permission-administrator)
* * [6.2 Sequence Diagrams](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#62-sequence-diagrams)
* * * [6.2.1 Member](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#621-member)
* * * [6.2.2 Visitor](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#622-visitor)
* * * [6.2.3 CV Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#623-cv-administrator)
* * * [6.2.4	Advertisement Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#624-advertisement-administrator)
* * * [6.2.5	Member-To-Be](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#625-member-to-be)
* * * [6.2.6 Membership Administrator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#626-membership-administrator)
* * * [6.2.7 Permission Administator](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#627-permission-administrator)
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
* [Figure 10 Calendar Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5218-calendar-page)
* [Figure 11 Add Meeting Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#5219-add-meeting-page)
* [Figure 12 Edit Meeting Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52110-edit-meeting-page)
* [Figure 13 CV Bank Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52111-cv-bank-page)
* [Figure 14 Chat Panel Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52112-chat-panel-page)
* [Figure 15 Chat Room Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52113-chat-room-page)
* [Figure 16 Upload CV Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52114-upload-cv-page)
* [Figure 17 CV Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52115-cv-requests-page)
* [Figure 18 Approve/Decline CV Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52116-approvedecline-cv-page)
* [Figure 19 Advertisement Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52117-advertisement-requests-page)
* [Figure 20 Approve/Decline Advertisement Request Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52118-approvedecline-advertisement-request-page)
* [Figure 21 Membership Requests Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52119-membership-requests-page)
* [Figure 22 Approve/Decline Membership Request Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52120-approvedecline-membership-request-page)
* [Figure 23 Roles Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52121-roles-page)
* [Figure 24 Give/Take Role Page of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#52122-givetake-role-page)
* [Figure 25 Member Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#611-member)
* [Figure 26 Visitor Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#612-visitor)
* [Figure 27 CV Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#613-cv-administrator)
* [Figure 28 Advertisement Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#614-advertisement-administrator)
* [Figure 29 Membership Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#615-membership-administrator)
* [Figure 30 Permission Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#616-permission-administrator)
* [Figure 31  Member Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#621-member) 
* [Figure 32 Visitor Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#622-visitor) 
* [Figure 33 CV Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#623-cv-administrator) 
* [Figure 34 Advertisement Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#624-advertisement-administrator)
* [Figure 35 Member-To-Be Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#625-member-to-be)
* [Figure 36 Membership Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#626-membership-administrator)
* [Figure 37 Permission Administrator Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#627-permission-administrator)
* [Figure 38 Database Design of the Application](https://github.com/CankayaUniversity/ceng-407-408-2020-2021-TOBB-ANKARA-WOMEN-Entrepreneurs-Board-Mobile-Application/wiki/Software-Design-Descriptions#7database-design)



# 1. Introduction

This Software Design Descriptions (SDD) is a document that provides the details of how the software is built and how the hardware works properly along with the software.

## 1.1. Purpose

This SDD document provides the technical explanation of all hardware and software design of the TOBB AWEB Mobile Application. 
The purpose of this document is to define and visualize the design considerations, navigation, screen definitions, constraints, process, and database design of the system.

## 1.2 Scope

TOBB Ankara Women Entrepreneurs Board Mobile Application is an application for Board members to get to know each other, communicate, and open up.
This SDD document contains complete descriptions and features of this application. By using UML diagrams and use cases, the design of the whole project will be explained visually.

## 1.3 Definitions, Acronyms, Abbreviations

* TOBB: Türkiye Odalar ve Borsalar Birliği
* AWEB: Ankara Women Entrepreneurs Board
* SDD: Software Design Descriptions
* CV: Curriculum Vitae
* IEEE: Institute of Electrics and Electronics Engineering
* UML: Unified Modeling Language
* SRS: Software Requirements Specifications

## 1.4 References

* [1] 	IEEE Std 1016-1998, Recommended Practice for Software Design Description. 
* [2] 	"MockFlow" [Online]. Available: https://mockflow.com/. [Accessed: 21 December 2020].
* [3] 	"VisualParadigm Online" [Online]. Available: https://online.visual-paradigm.com/. [Accessed: 21 December 2020].
* [4] 	"DB Designer" [Online]. Available: https://www.dbdesigner.net/. [Accessed: 21 December 2020].
* [5] 	IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications. 
* [6] 	IEEE Std 1058-1998, IEEE Standard for Software Project Management Plans. 


## 1.5 Overview

This SDD is prepared according to the IEEE Std 1016-2009, IEEE Standard for Information Technology - Systems Design- Software Design Descriptions [1]. This SDD document provides the details of how the TOBB AWEB Mobile Application is done. 

Section 2.0 of this SDD document gives a general design description of the design entities. This section explains each one of these entities in detail. Section 3.0 describes the architecture of the system. System Interfaces are provided in Section 4.0. Screen definitions are provided in section 5.0. Process Design of the project is provided in Section 6.0. Each Use Case stated in the SRS Document will be provided in Section 6.0. Section 7.0 describes Database Design.

# 2. Design Considerations

## 2.1 Application Design Approach

### 2.1.1 Class Diagram

![](https://user-images.githubusercontent.com/54441589/103032238-9b5ab980-4570-11eb-868a-03c536b8946e.png)

_Figure 1 Class Diagram of the Application_

Figure 1 shows connections between the entities in the application. Main class is the User class. With the roleId variable, each user will have different authentication and one user may have more than one role.

Roles are defined in the Role class. It is responsible for the connections to the Advertisement, CV, UserRoles, and RegisterForm classes which will only be used by the respective admins. Advertisement Admin will use the Advertisement class, CV Admin will use the CV class, Permission Admin will use the UserRoles class Membership Admin will use the RegisterForm class. 

Hobbies, Competences, Languages, Projects and Certificates classes are for the profile of the user. News class is for the Feed page and the Meetings class is for the Calendar page. All these classes have a compostion relationship with the User class. If there is no User class, there will be none of them. They exist together.

The Group class is for created chat rooms. This class uses GroupMembers and GroupMessages classes.

## 2.2 Design Elements

### 2.2.1 Register

Summary:  Member-to-be can be registered to the application if they are a member of TOBB AWEB.

Actor: Member-to-be

Trigger: Register button

Precondition:  Member-to-be must be a member of TOBB AWEB.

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

### 2.2.7 View the CV Bank 

Summary: Members and all admins can view the CV Bank Page and see the uploaded CVs.

Actor: Member, All admins

Trigger: CV Bank icon, Refresh

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins must open the CV Bank page by hitting the CV Bank icon.
2.	Member and all admins can scroll down through the CV Bank page. If no CV is approved, the page will be blank.
3.	By hitting the Refresh button, members and all admins can refresh the CV Bank page.
4.	They can view the respective CV by hitting on it.
5.	They can download the respective CV by hitting the Download CV button.

Exception: Database connection can be failed.

Post Condition: After hitting the refresh button, the page will be refreshed. After hitting the Download button, selected CV will be downloaded.

Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.8 Save an appointment to the calendar

Summary: Members and all admins can save their appointments to the calendar.

Actor: Member, All admins

Trigger: Calendar icon

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins must open the Calendar page by hitting the Calendar icon.
2.	Member and all admins can create a new appointment by clicking the Add button. 
3.	After the member and all admins enter all needed information, they can click the Save button.
4.	Member and all admins can edit the saved appointment by clicking the Edit button next to the respective feature.
5.	Member and all admins can save the changes by clicking the Save button.

Exception: The appointment to be saved can be overlapped with another saved appointment.

Post Condition: The appointment will be saved/updated.

Priority: Low

Assumptions: Member and all admins and all admins must be connected to the internet.

### 2.2.9 View the chat panel

Summary: Members and all admins can view the chat panel and communicate with other members.

Actor: Member, All admins

Trigger: Chat Panel Button, Refresh 

Precondition: Member and all admins must log in to the application.

Basic Sequence:

1.	Member and all admins must open the chat panel.
2.	On this page, members and all admins can view the conversations they had with other members.
3.	Member and all admins can continue their conversation or send new messages.
4.	Member and all admins can refresh the Chat Panel by hitting the Refresh button.

Exception: Database connection can be failed.

Post Condition: After hitting the refresh button, the page will be refreshed.

Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.10 Creating a chat room

Summary: Members and all admins can create a chat room to communicate with the other members.

Actor: Member, All admins

Trigger: Create Room Button

Precondition: Member and all admins must log in to the application and open the chat panel.

Basic Sequence:

1.	Member must hit the Create a Chat Room button.
2.	Member and all admins can select members and admins that they want to communicate.
3.	Member and all admins can enter a message and send it to the other members and admins in the room by hitting the Sent button.
4.	Member and all admins can delete the selected messages from the chat room but the other members can still see the deleted messages.

Exception: Database connection can be failed.

Post Condition: Created rooms will be seen on the chat panel.

Priority: Medium

Assumptions: Member and all admins must be connected to the internet.

### 2.2.11 Logout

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

### 2.2.12 View the feed on the webpage of TOBB AWEB

Summary: Visitors can view the news on the webpage of the AWEB using a browser.

Actor: Visitor

Trigger: Refresh button

Precondition: Visitor must open a browser.

Basic Sequence: 

1.	Visitor must type the URL of the TOBB AWEB webpage.
2.	The Feed page will be opened.
3.	Visitor can scroll down through the Feed page.
4.	By clicking refresh button on the browser, visitor can refresh the page.

Exception: Database connection can be failed.

Post Condition: The Feed page will be opened.

Priority: Medium

Assumptions: Visitors must be connected to the internet.

### 2.2.13 Upload CV

Summary: Visitor can upload their CV without registering the application. 

Actor: Visitor

Trigger: Upload CV icon, Upload button

Precondition: Visitors must a browser and type the URL of the TOBB AWEB webpage.

Basic Sequence:

1.	Visitor clicks on the Upload CV icon.
2.	After uploading their CV in the requested format, the visitor must click the Upload button.
3.	Uploaded CV will appear on the CV Requests page of the CV Administrator to approve or not.
4.	If the uploaded CV is approved, it will appear on the CV Bank Page of the application and visitor will be informed via e-mail.
Exception: Visitors can try to upload the file in the wrong format.

Post Condition: Uploaded CV will be sent to the CV Administrator.

Priority: Medium

Assumptions: Visitors must be connected to the internet.

### 2.2.14 View the member’s profiles on the web page

Summary: Visitors can view the application members’ profiles without registering the application.

Actor: Visitor

Trigger: Profile Picture of the member

Precondition: Visitors must open a browser and type the URL of the TOBB AWEB webpage.

Basic Sequence:

1.	The visitor clicks the profile page of the member.

Exception: Database connection can be failed.

Post Condition: Visitors will be directed to the Profile page of the member.

Priority: Medium

Assumptions: Visitors must be connected to the internet.

### 2.2.15 Check the CV requests

Summary: The CV Administrator can check CV requests.

Actor: CV Administrator

Trigger: Refresh button 

Precondition: CV Administrator must log in to the application. 

Basic Sequence:

1.	CV Administrator must open the CV Request page.
2.	By hitting the refresh button, CV Administrator can refresh the page. If there is no request, the page will be blank.
3.	CV Administrator can scroll down through the CV Requests page.
4.	CV Administrator can view the respective CV request by hitting on it.

Exception: Database connection can be failed.

Post Condition: After hitting the refresh button, the page will be refreshed. After hitting one of the CV requests, it will open.

Priority: Medium

Assumptions: CV Administrator must be connected to the internet.

### 2.2.16 Approve/Decline the CV upload request

Summary: The CV Administrator can approve the CV upload request.

Actor: CV Administrator

Trigger: Approve Button, Decline Button

Precondition: CV Administrator must log in to the application, open the CV Requests page, and view the respective CV.

Basic Sequence:

1.	The CV Administrator must hit the Approve button if they want to approve the respective CV request.
2.	The CV Administrator must hit the Decline button if they want to decline the respective CV request.

Exception: Database connection can be failed.

Post Condition: Approved CV can be seen on the CV Bank page of the application. The declined CV will be discarded from the CV Requests page of the CV Administrator.

Priority: Medium

Assumptions: CV Administrator must be connected to the internet.

### 2.2.17 Check the advertisement requests

Summary: Advertisement Administrator can check whether there are any advertisement requests or not.

Actor: Advertisement Administrator

Trigger: Refresh button

Precondition: Advertisement Administrator must log in to the application.

Basic Sequence: 

1.	Advertisement Administrator must open the Advertisement Requests page.
2.	By hitting the Refresh button, the Advertisement Administrator can refresh the page. If there is no request, the page will be blank.
3.	The Advertisement Administrator can scroll down through the Advertisement Requests page. 
4.	The Advertisement Administrator can view the respective advertisement request by hitting on it.

Exception: No exceptional scenarios.

Post Condition: By hitting the Refresh button, the Advertisement Requests page will be refreshed.

Priority: Low

Assumptions: Advertisement Administrator must be connected to the internet.

### 2.2.18 Approve/Decline the advertisement request

Summary: Advertisement Administrator can approve or decline the appropriate advertisement on the Advertisement Requests page.

Actor: Advertisement Administrator

Trigger: Approve button, Decline button.

Precondition: The Advertisement Administrator must log in to the application, open the Advertisement Requests page, and view the respective advertisement request.

Basic Sequence: 

1.	Advertisement Administrator must hit the Approve button if they want to approve the respective advertisement request.
2.	Advertisement Administrator must hit the Decline button if they want to decline the respective advertisement request. 

Exception: Database connection can be failed.

Post Condition: Approved advertisement can be seen in the various places on the application. Declined advertisements will be discarded from the Advertisement Requests page of the Advertisement Administrator.

Priority: Low

Assumptions: Advertisement Administrator must be connected to the internet.

### 2.2.19 Check the request forms from member-to-be

Summary: The Membership Administrator can check the new requests if there are any membership requests or not.

Actor: Membership Administrator

Trigger: Refresh Button

Precondition:  Membership Admin must log in to the application.

1.	Membership Administrator must open the Membership Requests page.
2.	By hitting the Refresh button, the Membership Administrator can refresh the page. If there is no request, the page will be blank.
3.	Membership Administrator can scroll down through the Membership Requests page. 
4.	Membership Administrator can view the respective membership request by hitting on it.

Exception: No exceptional scenarios.

Post Condition: By hitting the Refresh button, the Membership Requests page will be refreshed.

Priority: High

Assumptions: The Membership Administrator must be connected to the internet.

### 2.2.20 Approve/Decline the membership request

Summary: Membership Administrator can approve the request to give a role to a member if the member-to-be is a member of TOBB AWEB.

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

### 2.2.21 List Roles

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

### 2.2.22 Give/Take permissions to the users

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

Only Admins and Board Members can access the application when they enter their login information. Visitors cannot access the application using the login section, they can only view the feed and news section, see restricted information of members, and upload their CVs using the webpage. All these issues are covered in the following sections.

## 2.5 Assumptions and Dependencies

Every user of this application must have the appropriate software and hardware configuration stated in previous sections. Appropriate software configurations are Android 9.0 and iOS 10.

# 3. Architecture

![](https://user-images.githubusercontent.com/54441589/103032486-2f2c8580-4571-11eb-9383-dae9ced1923a.jpeg)

_Figure 2 Architecture Design of the Application_

## 3.1 Software Architecture

TOBB AWEB Mobile Application software will be designed according to the Figure 2. 

The application will have a serverless backend and can be accessed from Android and iOS software-based devices. The database can hold 380 AWEB members’ information which includes their personal, business information, and their CVs. 

## 3.2 Hardware Architecture

Devices that run on Android and iOS software need to have enough storage to operate the TOBB AWEB Mobile Application.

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

![](https://user-images.githubusercontent.com/54441589/103094401-6d2bb700-460e-11eb-8880-c864a701c4ae.png)

_Figure 10 Calendar Page of the Application_

#### 5.2.1.9 Add Meeting Page

![](https://user-images.githubusercontent.com/54441589/103094412-787ee280-460e-11eb-9101-31abe5df5ab0.png)

_Figure 11 Add Meeting Page of the Application_

#### 5.2.1.10 Edit Meeting Page

![](https://user-images.githubusercontent.com/54441589/103094424-83397780-460e-11eb-82ac-a9e36b6d47e5.png)

_Figure 12 Edit Meeting Page of the Application_

#### 5.2.1.11 CV Bank Page

![](https://user-images.githubusercontent.com/54441589/103094446-90566680-460e-11eb-9cb0-79d18fa9025c.png)

_Figure 13 CV Bank Page of the Application_

#### 5.2.1.12 Chat Panel Page

![](https://user-images.githubusercontent.com/54441589/103094457-99dfce80-460e-11eb-84b7-0168196e8739.png)

_Figure 14 Chat Panel Page of the Application_

#### 5.2.1.13 Chat Room Page

![](https://user-images.githubusercontent.com/54441589/103032702-c72a6f00-4571-11eb-9a59-20d20211ac4a.png)

_Figure 15 Chat Room Page of the Application_

#### 5.2.1.14 Upload CV Page

![](https://user-images.githubusercontent.com/54441589/103032732-d6a9b800-4571-11eb-84cc-a1d99bfc653c.png)

_Figure 16 Upload CV Page of the Application_
 
#### 5.2.1.15 CV Requests Page

![](https://user-images.githubusercontent.com/54441589/103032763-e88b5b00-4571-11eb-917c-94efb591a286.png)

_Figure 17 CV Requests Page of the Application_
 
#### 5.2.1.16 Approve/Decline CV Page

![](https://user-images.githubusercontent.com/54441589/103094469-a6fcbd80-460e-11eb-90da-72e5d0467c51.png)

_Figure 18 CV Approve/Decline CV Page of the Application_

#### 5.2.1.17 Advertisement Requests Page

![](https://user-images.githubusercontent.com/54441589/103094487-b419ac80-460e-11eb-838d-e9faf9e68754.jpg)

_Figure 19 Advertisement Requests Page of the Application_

#### 5.2.1.18 Approve/Decline Advertisement Request Page

![](https://user-images.githubusercontent.com/54441589/103094502-c4ca2280-460e-11eb-9cb9-5bb2071d29ea.jpg)

_Figure 20 Approve/Decline Advertisement Request Page of the Application_

#### 5.2.1.19 Membership Requests Page

![](https://user-images.githubusercontent.com/54441589/103094517-ceec2100-460e-11eb-81a3-10a080e1caeb.jpg)

_Figure 21 Membership Requests Page of the Application_

#### 5.2.1.20 Approve/Decline Membership Request Page

![](https://user-images.githubusercontent.com/54441589/103094530-dca1a680-460e-11eb-9afc-c0be751da500.jpg)

_Figure 22 Approve/Decline Membership Request Page of the Application_

#### 5.2.1.21 Roles Page

![](https://user-images.githubusercontent.com/54441589/103094546-e9be9580-460e-11eb-9cc0-949c5684b95a.png)

_Figure 23 Roles Page of the Application_

#### 5.2.1.22 Give/Take Role Page

![](https://user-images.githubusercontent.com/54441589/103094564-f9d67500-460e-11eb-96d5-781d96f44071.jpg)

_Figure 24 Give/Take Role Page of the Application_

# 6.Process Design

## 6.1 Use Cases

Use cases for all users are in the sections below.

### 6.1.1 Member

![](https://user-images.githubusercontent.com/54441589/103032822-0f499180-4572-11eb-9cb8-f9d4b097c546.jpg)

_Figure 25 Member Use Case Diagram_

### 6.1.2 Visitor

![](https://user-images.githubusercontent.com/54441589/103032851-1d97ad80-4572-11eb-8a12-d34aa52bf1c9.png)

_Figure 26 Visitor Use Case Diagram_
   
### 6.1.3 CV Administrator
 
![](https://user-images.githubusercontent.com/54441589/103032878-2b4d3300-4572-11eb-8c83-9e1c2a592bb2.png)

_Figure 27 CV Administrator Use Case Diagram_

### 6.1.4 Advertisement Administrator
 
![](https://user-images.githubusercontent.com/54441589/103032894-356f3180-4572-11eb-9b07-eca3b1525e6b.png)

_Figure 28 Advertisement Administrator Use Case Diagram_

### 6.1.5 Membership Administrator

![](https://user-images.githubusercontent.com/54441589/103032918-428c2080-4572-11eb-970d-cc9a3fdec2d4.jpg)

_Figure 29 Membership Administrator Use Case Diagram_
 
### 6.1.6 Permission Administrator
 
![](https://user-images.githubusercontent.com/54441589/103032952-59327780-4572-11eb-8490-7dbcd5612b31.jpg)

_Figure 30 Permission Administrator Use Case Diagram_

## 6.2 Sequence Diagrams

Sequence diagrams for all users are in sections below.

### 6.2.1 Member

![](https://user-images.githubusercontent.com/54441589/103032965-651e3980-4572-11eb-8a58-9577f5c73701.png)

_Figure 31.1 Member Sequence Diagram_
 
![](https://user-images.githubusercontent.com/54441589/103032989-78310980-4572-11eb-976b-af2707648bc5.png)

_Figure 31.2 Member Sequence Diagram (continued)_

![](https://user-images.githubusercontent.com/54441589/103033002-82eb9e80-4572-11eb-94db-a76194d84aa4.png)

_Figure 31.3 Member Sequence Diagram (continued)_


### 6.2.2 Visitor
 
![](https://user-images.githubusercontent.com/54441589/103033019-90a12400-4572-11eb-8e45-406130003f58.png)

_Figure 32 Visitor Sequence Diagram_

### 6.2.3 CV Administrator
 
![](https://user-images.githubusercontent.com/54441589/103033043-9ac32280-4572-11eb-8496-fcde513d9909.png)

_Figure 33 CV Administrator Sequence Diagram_

### 6.2.4 Advertisement Administrator
 
![](https://user-images.githubusercontent.com/54441589/103033068-a57db780-4572-11eb-954d-8da3cd981a74.png)

_Figure 34 Advertisement Administrator Sequence Diagram_

### 6.2.5 Member-To-Be
 
![](https://user-images.githubusercontent.com/54441589/103033081-b0d0e300-4572-11eb-8795-4b8fa5a988a4.jpg)

_Figure 35 Member-To-Be Sequence Diagram_

### 6.2.6 Membership Administrator

![](https://user-images.githubusercontent.com/54441589/103033092-bb8b7800-4572-11eb-89f1-8cfccbb3f52c.jpg)

_Figure 36 Membership Administrator Sequence Diagram_

### 6.2.7 Permission Administrator

![](https://user-images.githubusercontent.com/54441589/103033121-cba35780-4572-11eb-958a-83a8d11e29ee.jpg)

_Figure 37 Permission Administrator Sequence Diagram_

# 7.Database Design

![](https://user-images.githubusercontent.com/54441589/103033138-d65dec80-4572-11eb-8136-20a2dc90689d.png)

_Figure 38 Database Design of the Application_

Figure 38 shows the database design of the application. News, Hobbies, Meetings, Competences, Languages, Certificates, Projects, Group, GroupMembers and GroupMessages are referenced to the User table with userId key. User, AdvertisementRequests, RegisterForms and UserRoles tables are referenced to the Roles table with the roleId key. GroupMembers and GroupMessages tables are referenced to the Group table with the groupId key.
