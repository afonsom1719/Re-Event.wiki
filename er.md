
# ER: Requirements Specification Component

## A1: Re-EVENT

With the rising scope & expectations of entertainment, theme, food, and security at events, the demand for an application that facilitates the planning and organization of those events is mounting with each day.

This is a tool that can be used by clients and organizers alike. Also, a team of administrators is defined, which will be responsible for managing event reports and also deleting them if necessary.

Users are separated into groups with different permissions. These groups include the above-mentioned administrators, with complete access and modification privileges, but without the ability to engage in events or organize one, the non-authenticated user only can use the application as a means of browsing public events, either by name or for example more specifically by tags. At last, the authenticated users, have privileges to create events, manage them, send invitations and also request to join an already existing event.

The application should also allow attendees to interact with the events pages, for example by leaving their review, either by score or comment, or by answering polls. Users should also be able to check the other attendees list and leave the event if they wish to.

The platform will have an adaptive design, allowing users to have a pleasant browsing experience, regardless of the device (desktop, tablet or smart phone). The product should also provide an intuitive 
UI, that facilitates all interactions necessary according to the user stories.

***

## A2: Actors and User stories


### 1. Actors

![actors](uploads/fac0a120434268dcf00aab899475ff16/img.png)

| Identifier | Description                                                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| User | Generic user that has access to public information, such as collection's items|
| Unauthenticated User | Unauthenticated user that can register itself (sign-up) or sign-in in the system|
| Authenticated User | User that can create, explore and join events as well as manage their personal account|
| Attendee | Authenticated user that has joined an event and can see more detailed information about it and will receive event specific notifications|
| Event Organizer | Creator of an event that can manage attendee and change the event details of his events|
| Comment Author | Authenticated user that can post and edit comments on events
| Administrator | Authenticated user that is responsible for the management of users and for some specific supervisory and moderation functions |


### 2. User Stories

**2.1. User**

| Identifier | Name                       | Priority | Description                                                                                                                                         |
| ---------- | -------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| US01       | Exact Match Search         | high     | As a User, I want to do an exact match search, so that I can find events which name or description include a specific word, for example. |
| US02       | Full-text Search           | high     | As a User, I want to search for full text, so that I can find events that are more relevant for my search.. |
| US03       | Search over Multiple Attributes | medium     | As an User, I want to search events by attributes, so that I can find events with attributes of my liking. |
| US04       | Search Filters             | medium     | As a User, I want to use filters to search for events, so that I can find events with the characteristics I want. |
| US05       | About Us                   | medium     | As a User, I want to access an about page, so that I can see a complete apps's description. |
| US06       | Contact Page               | medium     | As a User, I want to access a contact page, so that I can communicate with the app's administrators via a form, email, phone, etc, so that I can ask questions, make suggestions or complain. |
| US07       | View Comments               | medium     | As a User, I want to view the comments in an event, so that I can see what people think about it. |
| US08       | Browse events         | high     | As a User, I want to be able to browse through events, so that I can be informed about the events currently happening. |
| US09       | Contextual Help         | medium     | As a User, I want to see tips on how to use the site, so that I don't spend too much time trying to figure it out alone. |
| US10       | Contextual Error Messages         | medium     | As a User, I want to get error messages when something doesn't work, so that I know what I am doing wrong and fix it. |
| US11       | Placeholders in Form Inputs         | medium     | As a User, I want to see placeholders in each form field, so that I know how to fill it. |

**2.2. Unauthenticated User**

| Identifier | Name                       | Priority | Description                                                                                                                                         |
| ---------- | -------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| US12       | Sign In                    | high     | As an Unauthenticated User, I want to authenticate into the system, so that I can access privileged information.                                    |
| US13       | Sign Up                    | high     | As an Unauthenticated User, I want to register myself into the system, so that I can authenticate myself into the system.                           |
| US14       | Sign In using external API | low      | As an Unauthenticated User, I want to authenticate into the system using an external account, so that I can access privileged information.          |
| US15       | Sign Up using external API | low      | As an Unauthenticated User, I want to register myself into the system using an external account, so that I can authenticate myself into the system. |


**2.3. Authenticated User**

| Identifier | Name                                   | Priority | Description                                                                                                                                                 |
|------------|----------------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| US16       | Sign Out                               | high     | As an Authenticated User, I want to log out of the system, so that I can close my account.                                                                  |
| US17       | Create Event                           | high     | As an Authenticated User, I want to create my own events, so that I can reach more people and organize better.                                              |
| US18       | Invite Users to Public Event           | high     | As an Authenticated User, I want to invite users to a public event, so that I can share events of my interest with other users.                             |                                 
| US19       | Manage My Events                       | high     | As an Authenticated User, I want to be able to edit my events, so that I can change the details and manage the attendees.                                   |                              
| US20       | Manage Events Attended / to Attend     | high     | As an Authenticated User, I want to manage a list of events attended/to attend, so that I can keep track of event history and events i am interested in.    |
| US21       | Request to Join Event                  | medium     | As an Authenticated User, I want to request to join an event, so that its owner can analyze my request and add me to the attendee list.                     |                          
| US22       | Manage Invitations Sent                | medium     | As an Authenticated User, I want to manage the invitations I have sent , so that i can keep track of people I invited to events.                            |                                       |
| US23       | Manage Invitations Received            | medium     | As an Authenticated User, I want to manage the invitations I have received, so that I can keep track of events I am invited to and answer those invitations.|                                             |
| US24       | Report Event                           | low     | As an Authenticated User, I want to be able to report an event, so that offensive events are deleted from the system after being analyzed.                  |
| US25       | Delete Account                         | medium     | As an Authenticated User, I want to delete my account, so that I can erase my personal information on the application.                                      |
| US26       | Recover Password                       | medium     | As an Authenticated User, I want to securely reset my password, so that I can change my password for security reasons or if i forgot it.                    |
| US27       | View Profile                           | high     | As an Authenticated User, I want to be able to view my profile page, so that I can see all my information in one place.                                     |
| US28       | Edit Profile                           | high     | As an Authenticated User, I want to be able to edit my profile page, so that I can edit my information.                                                     |
| US29       | Support Profile Picture                | medium     | As an Authenticated User, I want to be able to upload an image of myself, so that my profile is more complete.                                              |
| US30       | View Personal Notifications            | medium     | As an Authenticated User, I want to be able to view my notifications, so that I can keep track of any updates to events or other information.                |


**2.4. Atendee**

| Identifier | Name                               | Priority | Description                                                                                                     |
|------------|------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------|
| US31       | Add comments                       | medium     | As an Atendee, I want to be able to comment on an event page, so that other users can be more informed about it.           |
| US32       | Leave event                        | high     | As an Atendee, I want to be able to leave an event, so that i can dismiss it when it is not of my interest anymore.        |
| US33       | View attendees list                | medium     | As an Attendee, I want to be able to see an atendee list, so that i can get to know the people that are attending the event with me. |
| US34       | Answer polls                       | medium     | As an Atendee, I want to be able to answer polls, so that the event organizer can get to know my opinion about some topics.  |
| US35       | View event messages                | medium     | As an Atendee, I want to be able to view event messages, so that I can keep track of any important information about the event.  |
| US36       | Vote in comments                   | medium     | As an Atendee, I want to be able to vote in comments, so that I can help people see more relevant comments (the most voted).  |
| US37       | Upload files                       | medium     | As an Atendee, I want to be able to upload files, so that I can provide any necessary documents to attend the event.  |


**2.5. Event Organizer**

| Identifier | Name                               | Priority | Description                                                                                                     |
|------------|------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------|
| US38       | Edit event details                 | high     | As an Event Organizer, I want to be able to edit details about my event, so that I can keep attendees updated about those details.           |
| US39       | Add user to event                  | high     | As an Event Organizer, I want to be able to add an user to my event, so that the list of attendees is complete.        |
| US40       | Manage event participants          | high     | As an Event Organizer, I want to be able to manage event participants, so that i can add or remove people from the attendee list. |
| US41       | Create polls                       | medium     | As an Event Organizer, I want to be able to create polls, so that I can gather information and ask questions to the participants.  |
| US42       | Cancel event                       | medium     | As an Event Organizer, I want to be able to cancel my event, so that people know about the cancellation and don't go to the venue by mistake.  |
| US43       | Manage event visibility            | medium     | As an Event Organizer, I want to be able to manage the visibility of my events, so that I can make it private or visible to the public in general. |
| US44       | Access Statistics On Event Participation           | low     | As an Event Organizer, I want to check my event's statistics, so that I can learn from it and make better events on the future and know how to maximize attendance in the current one. |
| US45       | Transfer Event Ownership           | medium     | As an Event Organizer, I want to be able to transfer the event ownership, so that in a case of need like account deletion, the event isn't lost. |


**2.6. Comment Author**

| Identifier | Name                               | Priority | Description                                                                                                     |
|------------|------------------------------------|----------|-----------------------------------------------------------------------------------------------------------------|
| US46       | Edit comment                       | medium     | As a Comment Author, I want to edit a comment I made, so that I can update or correct it.                       |
| US47       | Delete comment                     | medium     | As a Comment Author, I want to delete a comment I made, so that users can't see it anymore.                     |


**2.7. Administrator**

| Identifier | Name                  | Priority | Description                                                                                                           |
|------------|-----------------------|----------|-----------------------------------------------------------------------------------------------------------------------|
| US48       | Administrator account | medium     | As an Administrator, I want to have a special account for myself, so that I can manage the system and control users and content. |
| US49       | Browse events         | medium     | As an Administrator, I want to be able to browse through events, so that I can be informed about the events currently on the system. |
| US50       | View event details    | medium     | As an Administrator, I want to be able to view event details, so that I can assess if it complies with all the app's rules. |
| US51       | Manage event reports  | medium     | As an Administrator, I want to be able to manage event reports, so that... ?. |
| US52       | Delete events         | medium     | As an Administrator, I want to be able to delete events, so that events that do not comply with all the rules are not displayed to the users.|
| US53       | Administer user accounts | high     | As an Administrator, I want to be able to take actions over user accounts, so that I can search, view, edit or create them.|
| US54       | Block/unblock user accounts | medium  | As an Administrator, I want to be able to block or unblock user accounts, so that I can regulate the user behavior.|
| US55       | Delete user account   | medium  | As an Administrator, I want to be able to delete user accounts, so that I can permanently ban users that do not comply with the site's regulations.|

### 3. Supplementary Requirements

Section including business rules, technical requirements, and restrictions. For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

| Identifier | Name          | Description                                                                            |
|------------|---------------|----------------------------------------------------------------------------------------|
| BR01       | Privacy | Events can be either public or private. If a event is private, it should not appear to non-invited users on their search results. |
| BR02       | Administrator Accounts | These type of accounts are independent of the other user accounts, meaning they cannot create or participate in events, only moderate them.                                 
| BR03       | Ownership | Only an User that is authenticated is allowed to perform operations on events, like creating or managing their events.|
| BR04       | Creation Date        | Users cannot create an event that the planned date is earlier than the current date.      |
| BR05 | User Deletion | When a User account is deleted, all the events that he was currently managing (without transferring the ownership of the event first) will be deleted, sending a warning message to all the attendees. All its comments and reviews shall stay on the system. | 
| BR06 | Self-Interactions | An User should be able to vote and comment on their own stories/answers, but not review itself.|

#### 3.2. Technical requirements

| Identifier | Name            | Description                                                                                                                                                        |
| ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TR01       | Availability    | The system must be available 99 percent of the time in each 365 days period                                                                                         |
| TR02       | Accessibility   | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use                        |
| TR03       | Usability       | The system should be simple and easy to use                                                                                                                        |
| TR04       | Performance     | The system should have response times shorter than 1s to ensure the user's attention                                                                               |
| TR05       | Web application | The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP)                                                         |
| TR06       | Database        | The PostgreSQL database management system with a version higher than 11 must be used                                                                                                         |
| TR07       | Security        | The system shall protect information from unauthorized access through the use of an authentication and verification system                                         |
| TR08       | Robustness      | The system must be prepared to handle and continue operating when runtime errors occur                                                                             |
| TR09       | Scalability     | The system must be prepared to deal with the growth in the number of users and their actions                                                                       |
| TR10       | Ethics          | The system must respect the ethical principles in software development (for example, the password must be stored encrypted and with salt to ensure that only the owner knows it) |


### Most critical technical requirements

| Identifier | Name            | Justification                                                                                                                                                       |
| ---------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|TR01 | Availability | The system must be available during most of the time in a 365 day period because if the system goes down for a period of time longer than that, it can cause inconvenience for event organizers and attendees.|
| TR03 | Usability | This is one of the most important technical requirements because the main focus of our apllication is to provide a platform where organizers and attendees can keep track of their events easily, and it shoud be simple to use and easy to learn|
| TR04 | Performance | The system should have response times shorter than 1s so that the user can navigate seamlessly and have a good experience, making managing and attending events easy, which is the main focus of the system| 


#### **Restrictions**
| Identifier | Name            | Description  |
| ---------- | --------------- |------------- |
| C01 | Deadline | The system should be ready to be used at the end of the semester. |

---

## A3: Information Architecture

### 1. Sitemap

A sitemap is a visual representation of the relationship between the different pages of a website that shows how all the information fits together.



### 2. Wireframes

The wireframes for the main pages are depicted below. As the two main pages chosen were the home page and the singular event page, we decided to include register and login pages as well.

#### UI_01: Homepage
![home_page](uploads/a26637fae3b8388d0c7344f336b44d5d/home_page.png)

#### UI_15: Event Page
![event_page](uploads/fba9d1d033df298408397dbbea2cd6e9/event_page.png)

#### UI_06: Register Page
![register_page](uploads/0ea36a84edc7f38219fa293d4c00f127/register_page.png)

#### UI_07: Login Page
![login_page](uploads/4bf267a32b74930c00d5e26a53a4998c/login_page.png)

---

## Revision history

First submission:

1. Added A1, A2 and A3 artifacts description and information.
2. Uploaded images for the wireframes relative to A3.
3. Added group/authors identification.

---

GROUP2291, 03/10/2022

* Afonso Jorge Farroco Martins, up202005900@fe.up.pt 
* Eduardo Filipe Leite da Silva, up202005283@fe.up.pt
* José Diogo Pinto, up2020003529@fe.up.pt
* Matilde Maria Amaral Silva, up202007928@fe.up.pt