# EAP: Architecture Specification and Prototype

The goal of this project is to develop a web application that will help people in organizing and/or attending events. Using Re-Event, users can log in and create events, select events that they want to attend and interact with other users by inviting them for an event, for example. Attendees will also be able to comment and review events, while organizers can manage their events and even interact with attendees.

## A7: Web Resources Specification

This artifact describes the implementation based on the LBAW framework and the architecture layers used, such as: user interface, business logic and data access.

### 1. Overview

> The modules of the application are identified and briefly described with the web resources associated in the individual documentation.

|                                            |                                                                            |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| **M01: Authentication and User Profile**   | Web resources associated with user profile info and authentication.        |
| **M02: Events**                  | Web resources related to searching, creating and editing events.           |
| **M03: Event Participation and Ownership** | Web resources related to participating on events and listing events owned. |
| **M04: Review and Comment**                | Web resources related to reviewing and commenting events.                  |
| **M05: Invitations**   | Web resources related to managing invitations to events.           |
| **M06: Administration**   | Web resources related to administration actions - administer users, events and reports.           |
| **M07 : Static Pages**                 | Web resources associated with static pages, including the following system features: about us, FAQs and guidelines. |                                                                                                             

### 2. Permissions

> The permissions utilized in the modules to ascertain the conditions of access to resources are included in this section.

|          |        |                                                                                 |
| -------- | ------ | ------------------------------------------------------------------------------- |
| **PUB**  | Public | No privileges                                                                   |
| **AUTH** | User   | Authenticated users                                                             |
| **OWN**  | Owner  | Users that are owners of information (Event hosts, profile, comments / reviews) |
| **ADM**  | Admin  | Administrators                                                                  |  

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> The OpenAPI file can be found in  amore readable way <a href ="https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/a9_openapi.yaml"> here </a>.


```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'LBAW Re-Event Web API'
  description: 'Web Resources Specification (A7) for Re-Event'

servers:
- url: http://lbaw.fe.up.pt
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/wikis/home

tags:
  - name: 'M01: Authentication and User Profile'
  - name: 'M02: Events'
  - name: 'M03: Event Participation and Ownership'
  - name: 'M04: Review and Comment'
  - name: 'M05: Invitations'
  - name: 'M06: Administration'
  - name: 'M07: Static Pages'

paths:

  /login:
    get:
      operationId: R101
      summary: 'R101: Login Form'
      description: 'Form page that allows user login. Access: PUB'
      tags:
        - 'M01: Authentication and User Profile'
      responses:
        '200':
          description: 'Ok. Show log-in UI'
    post:
      operationId: R102
      summary: 'R102: Login Action'
      description: 'Web resource that verifies user input in order to perform authentication. Access: PUB'
      tags:
        - 'M01: Authentication and User Profile'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:          # <!--- form field name
                  type: string
                password:    # <!--- form field name
                  type: string
              required:
                - email
                - password

      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to home page.'
                  value: '/home'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

  /logout:

    post:
      operationId: R103
      summary: 'R103: Logout Action'
      description: 'Web resource that logs out the user. Access: AUTH, ADM'
      tags:
        - 'M01: Authentication and User Profile'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to login form.'
                  value: '/login'

  /register:
    get:
      operationId: R104
      summary: 'R104: Register Form'
      description: 'Form page that allows user to register themselves into the application. Access: PUB'
      tags:
        - 'M01: Authentication and User Profile'
      responses:
        '200':
          description: 'Ok. Show register UI'

    post:
      operationId: R105
      summary: 'R105: Register Action'
      description: 'This web resource register the user into the system, processing the new user registration form submission. Access: PUB'
      tags:
        - 'M01: Authentication and User Profile'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                email:
                  type: string
                birthdate:
                  type: string
                  format: date
                gender:
                  type: string
                password:
                  type: string
                password_confirmation:
                  type: string
                picture:
                  type: string
                  format: binary
              required:
                - name
                - email
                - birthdate
                - password
                - password_confirmation

      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to home page.'
                  value: '/home'
                302Failure:
                  description: 'Failed authentication. Redirect to register form.'
                  value: '/register'

  /user{id}:
    get:
      operationId: R106
      summary: 'R106: View user profile page.'
      description: 'Shows the individual user profile page, which includes a form to edit profile details, and a menu with options to view and manage events. Access: AUTH'
      tags:
        - 'M01: Authentication and User Profile'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show view profile UI'

  /updateUser/{id}:

    post:
        operationId: R107
        summary: 'R107: Edit Profile Action'
        description: 'This web resource allows the user to change its user profile information. Access: AUTH'
        tags:
          - 'M01: Authentication and User Profile'

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  email:
                    type: string
                  birthdate:
                    type: string
                    format: date
                  password:
                    type: string
                  gender:
                    type: string
                  picture:
                    type: string
                    format: binary
                required:
                  - name
                  - email
                  - birthdate
                  - gender

        responses:
          '302':
            description: 'Redirect after processing the updated user information.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful update. Redirect to user page.'
                    value: '/user{id}'
                  302Failure:
                    description: 'Failed update. Redirect to same user page.'
                    value: '/user{id}'

#M02 - Events

  /home:

    get:
      operationId: R201
      summary: 'R201: Home Page'
      description: 'Displays highlighted events and other eventse . Access: PUB'
      tags:
        - 'M02: Events'

      responses:
        '200':
          description: 'Ok. Show homepage UI.'

  /search:

    get:
      operationId: R202
      summary: 'R202: Search events'
      description: 'Search events based on name or description via an UI. Access: PUB'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show search results modal UI.'

    post:
      operationId: R203
      summary: 'R203: Search events'
      description: 'Search events based on name or description. Access: PUB'
      tags:
        - 'M02: Events'
      parameters:
        - in: path
          name: query_string
          schema:
            type: string
          required: true
      responses:
        '302':
          description: 'Redirect after processing the search query.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful search. Redirect to search results page.'
                  value: '/search'
                302Failure:
                  description: 'Failed search. Redirect to home page.'
                  value: '/home'

  /event{id}:

    get:
      operationId: R204
      summary: 'R204: Event page'
      description: 'Displays a page with info about an Event. Access: PUB'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show event details page.'

  /createEvent:
    get:
      operationId: R205
      summary: 'R205: Create event form'
      description: 'Displays the UI for creating a new event. Access: AUTH'
      tags:
        - 'M02: Events'
      responses:
        '200':
          description: 'Ok. Show event creation page.'


  /storeEvent:
    post:
        operationId: R206
        summary: 'R206: Create Event Action'
        description: 'This web resource allows the user to change its user profile information. Access: AUTH, OWN'
        tags:
          - 'M02: Events'

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  description:
                    type: string
                  date:
                    type: string
                    format: date
                  capacity:
                    type: integer
                  city:
                    type: string
                  country:
                    type: string
                  price:
                    type: number
                    format: float
                  address:
                    type: string
                  tag:
                    type: string
                  image:
                    type: string
                    format: binary
                required:
                  - name
                  - description
                  - date
                  - capacity
                  - city
                  - country
                  - price
                  - address
                  - tag

        responses:
          '302':
            description: 'Redirect after processing the new event information.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to new event page.'
                    value: '/event{id}'
                  302Failure:
                    description: 'Failed. Redirect to same create event page.'
                    value: '/createEvent'
          '400':
            description: 'Bad Request. Event not created.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Event not created. Redirect to the same create event page.'
                    value: '/createEvent'

  /editEvent{id}:
    get:
      operationId: R207
      summary: 'R207: View event edit page with edit event form'
      description: 'Show the event information available to edit. Access: AUTH, OWN'
      tags:
        - 'M02: Events'

      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true

      responses:
        '200':
          description: 'Ok. Show edit event UI'

  /updateEvent:

    post:
        operationId: R208
        summary: 'R208: Update Event Action'
        description: 'This web resource allows the user that is the owner of an event to update its event information. Access: AUTH, OWN'
        tags:
          - 'M02: Events'

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  name:
                    type: string
                  description:
                    type: string
                  date:
                    type: string
                    format: date
                  capacity:
                    type: integer
                  city:
                    type: string
                  country:
                    type: string
                  price:
                    type: number
                    format: float
                  address:
                    type: string
                  tag:
                    type: string
                  image:
                    type: string
                    format: binary
                required:
                  - name
                  - description
                  - date
                  - capacity
                  - city
                  - country
                  - price
                  - address
                  - tag

        responses:
          '302':
            description: 'Redirect after processing the updated user information.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful authentication. Redirect to user page.'
                    value: '/user{id}'
                  302Failure:
                    description: 'Failed authentication. Redirect to same user page.'
                    value: '/user{id}'
          '400':
            description: 'Bad Request. User not updated.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'User not updated. Redirect to the same user.'
                    value: '/user{id}'


  /deleteEvent{id}:

    post:
        operationId: R209
        summary: 'R209: Delete Event Action'
        description: 'This web resource allows to delete an event. Access: AUTH, OWN'
        tags:
          - 'M02: Events'

        parameters:
          - in: path
            name: id
            schema:
              type: integer
            required: true

        responses:
          '302':
            description: 'Success'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to the home page.'
                    value: '/user{id}'
                  302Failure:
                    description: 'Failed. Redirect to same event page.'
                    value: '/event{id}'
          '404':
            description: 'Not Found. Event not found.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  404:
                    description: 'Event not found. Redirect to the user page.'
                    value: '/user{id}'
          '400':
            description: 'Bad Request. Event not deleted.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Event not deleted. Redirect to the same event page.'
                    value: '/event{id}'

#M03 - Event Participation

  /attendEvent:

    #exclusively used get in this resource for simplicity, as it is not a security risk

    post:
      operationId: R301
      summary: 'R301: Participate in event'
      description: 'Allows a user to participate in an event. Access: AUTH'
      tags:
        - 'M03: Event Participation and Ownership'

      requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  eventid:
                    type: integer
                  userid:
                    type: integer
                required:
                  - eventid
                  - userid

      responses:
        '302':
          description: 'Success'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful. Redirect to the event page.'
                  value: '/event{id}'
                302Failure:
                  description: 'Failed. Redirect to same event page.'
                  value: '/event{id}'
        '400':
          description: 'Bad Request.'
          headers:
            Location:
              schema:
                type: string
              examples:
                400:
                  description: 'Bad request. Redirect to the same event page.'
                  value: '/event{id}'

  /leaveEvent:

    post:
      operationId: R302
      summary: 'R302: Unparticipate in event'
      description: 'Allows a user to unparticipate in an event. Access: AUTH'
      tags:
        - 'M03: Event Participation and Ownership'

      requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  eventid:
                    type: integer
                  userid:
                    type: integer
                required:
                  - eventid
                  - userid

      responses:
        '302':
          description: 'Success'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful. Redirect to the user page.'
                  value: '/user{id}'
                302Failure:
                  description: 'Failed. Redirect to same event page.'
                  value: '/event{id}'
        '400':
          description: 'Bad Request.'
          headers:
            Location:
              schema:
                type: string
              examples:
                400:
                  description: 'Bad request. Redirect to the same event page.'
                  value: '/event{id}'

  /addEventUsers:

      post:
        operationId: R303
        summary: 'R303: Add user to an event'
        description: 'Allows an event owner to add an user to an event. Access: AUTH, OWN'
        tags:
          - 'M03: Event Participation and Ownership'

        requestBody:
          required: true
          content:
            application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  eventid:
                    type: integer
                  userid:
                    type: integer
                required:
                  - eventid
                  - userid

        responses:
          '302':
            description: 'Success'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to the user page with the events managed.'
                    value: '/user{id}'
                  302Failure:
                    description: 'Failed. Redirect to the user page with the events managed.'
                    value: '/user{id}'
          '400':
            description: 'Bad Request.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Bad request. Redirect to the user page with the events managed.'
                    value: '/user{id}'

  /removeEventUsers:

    #exclusively used get in this resource for simplicity, as it is not a security risk

    post:
      operationId: R304
      summary: 'R304: Remove user from an event'
      description: 'Allows an event owner to remove an user from an event. Access: AUTH, OWN'
      tags:
        - 'M03: Event Participation and Ownership'

      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
              schema:
                type: object
                properties:
                  eventid:
                    type: integer
                  userid:
                    type: integer
                required:
                  - eventid
                  - userid

      responses:
        '302':
          description: 'Success'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful. Redirect to the user page with the events managed.'
                  value: '/user{id}'
                302Failure:
                  description: 'Failed. Redirect to the user page with the events managed.'
                  value: '/user{id}'
        '400':
          description: 'Bad Request.'
          headers:
            Location:
              schema:
                type: string
              examples:
                400:
                  description: 'Bad request. Redirect to the user page with the events managed.'
                  value: '/user{id}'

#M04 - Review and Comment




#M05 - Invitations

  /invite:

      post:
        operationId: R501
        summary: 'R501: Invite user to event action'
        description: 'Allows to an invitation to be sent. Access: AUTH'
        tags:
          - 'M05: Invitations'
        requestBody:
                  required: true
                  content:
                    application/x-www-form-urlencoded:
                      schema:
                        type: object
                        properties:
                          invited_user:
                            type: string
                          eventid:
                            type: integer
                        required:
                          - invited_user
                          - eventid

        responses:
          '302':
            description: 'Success'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to the event page.'
                    value: '/event{id}'
                  302Failure:
                    description: 'Failed. Redirect to same event page.'
                    value: '/event{id}'
          '404':
            description: 'Not Found. Event not found.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  404:
                    description: 'Event not found. Redirect to the home page.'
                    value: '/home'
          '400':
            description: 'Bad Request. Invitation not processed.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Bad request. Invitation not processed. Redirect to the same event page.'
                    value: '/event{id}'

  /inviteAccept:

      post:
        operationId: R502
        summary: 'R502: Accept invitation to event action'
        description: 'Allows an invitation to be marked as accepted. Access: AUTH'
        tags:
          - 'M05: Invitations'
        requestBody:
                  required: true
                  content:
                    application/x-www-form-urlencoded:
                      schema:
                        type: object
                        properties:
                          inviter_userid:
                            type: integer
                          eventid:
                            type: integer
                        required:
                          - inviter_userid
                          - eventid

        responses:
          '302':
            description: 'Success'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to the event page.'
                    value: '/event{id}'
                  302Failure:
                    description: 'Failed. Redirect to the user page.'
                    value: '/user{id}'
          '404':
            description: 'Not Found. Event not found.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  404:
                    description: 'Event not found. Redirect to the home page.'
                    value: '/home'
          '400':
            description: 'Bad Request. Invitation accept not processed.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Bad request. Invitation accept not processed. Redirect to the same event page.'
                    value: '/event{id}'

  /inviteReject:

      post:
        operationId: R503
        summary: 'R503: Reject invitation to event action'
        description: 'Allows an invitation to be marked as rejected. Access: AUTH'
        tags:
          - 'M05: Invitations'
        requestBody:
                  required: true
                  content:
                    application/x-www-form-urlencoded:
                      schema:
                        type: object
                        properties:
                          inviter_userid:
                            type: integer
                          eventid:
                            type: integer
                        required:
                          - inviter_userid
                          - eventid

        responses:
          '302':
            description: 'Success'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  302Success:
                    description: 'Successful. Redirect to the event page.'
                    value: '/event{id}'
                  302Failure:
                    description: 'Failed. Redirect to the user page.'
                    value: '/user{id}'
          '404':
            description: 'Not Found. Event not found.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  404:
                    description: 'Event not found. Redirect to the home page.'
                    value: '/home'
          '400':
            description: 'Bad Request. Invitation reject not processed.'
            headers:
              Location:
                schema:
                  type: string
                examples:
                  400:
                    description: 'Bad request. Invitation reject not processed. Redirect to the same event page.'
                    value: '/event{id}'

#M06/M07 - Administration and static pages

  /admin/users:

    get:
      operationId: R601
      summary: 'R601: Admin - Users'
      description: 'Allows an admin to view the users page. Access: ADM'
      tags:
        - 'M06: Administration'

      responses:
        '200':
          description: 'Success'
          content:
            application/json:
              schema:
                type: object
                properties:
                  userid:
                    type: integer
                  username:
                    type: string
                  email:
                    type: string
                  birthdate:
                    type: string
                    format: date
                  address:
                    type: string
                  gender:
                    type: string
                  profilepic:
                    type: string
                  isadmin:
                    type: boolean

  /aboutUs:
    get:
      operationId: R701
      summary: 'R701: About Us'
      description: 'Allows a user to view the about us page. Access: PUB'
      tags:
        - 'M07: Static Pages'

      responses:
        '200':
          description: 'Ok. Show About Us UI.'

  /faq:
    get:
      operationId: R702
      summary: 'R702: FAQ'
      description: 'Allows a user to view the FAQ page. Access: PUB'
      tags:
        - 'M07: Static Pages'

      responses:
        '200':
          description: 'Ok. Show FAQ UI.'

  /contactUs:
    get:
      operationId: R703
      summary: 'R703: Contact Us'
      description: 'Allows a user to view the contact us page. Access: PUB'
      tags:
        - 'M07: Static Pages'

      responses:
        '200':
          description: 'Ok. Show contacts UI.'



```

---


## A8: Vertical prototype

This first prototype of our web app implements visualization, edition, insertion and removal of information, which will be displayed in organized pages, which facilitate the interaction with the end-users. Only the base and some extra functionalities are implemented, as the main purpose of this artifact was for the group to be familiarized with the technology stack used for this project. Control of permissions on the implemented pages is also implemented, in order to guarantee isolation between different groups of users.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01       | Exact Match Search         | high     | As a User, I want to do an exact match search, so that I can find events which name or description include a specific word, for example. |
| US02       | Full-text Search           | high     | As a User, I want to search for full text, so that I can find events that are more relevant for my search.. |
| US05       | About Us                   | medium     | As a User, I want to access an about page, so that I can see a complete apps's description. |
| US08       | Browse events         | high     | As a User, I want to be able to browse through events, so that I can be informed about the events currently happening. |
| US11       | Placeholders in Form Inputs         | medium     | As a User, I want to see placeholders in each form field, so that I know how to fill it. |
| US12       | Sign In                    | high     | As an Unauthenticated User, I want to authenticate into the system, so that I can access privileged information.                                    |
| US13       | Sign Up                    | high     | As an Unauthenticated User, I want to register myself into the system, so that I can authenticate myself into the system.                           |
| US16       | Sign Out                               | high     | As an Authenticated User, I want to log out of the system, so that I can close my account.                                                                  |
| US17       | Create Event                           | high     | As an Authenticated User, I want to create my own events, so that I can reach more people and organize better.                                              |
| US18       | Invite Users to Public Event           | high     | As an Authenticated User, I want to invite users to a public event, so that I can share events of my interest with other users.   ?                   |
| US19       | Manage My Events                       | high     | As an Authenticated User, I want to be able to edit my events, so that I can change the details and manage the attendees.                                   |
| US20       | Manage Events Attended / to Attend     | high     | As an Authenticated User, I want to manage a list of events attended/to attend, so that I can keep track of event history and events i am interested in.   |
| US27       | View Profile                           | high     | As an Authenticated User, I want to be able to view my profile page, so that I can see all my information in one place.                                     |
| US28       | Edit Profile                           | high     | As an Authenticated User, I want to be able to edit my profile page, so that I can edit my information.                                                     |
| US29       | Support Profile Picture                | medium     | As an Authenticated User, I want to be able to upload an image of myself, so that my profile is more complete.                                              |
| US32       | Leave event                        | high     | As an Atendee, I want to be able to leave an event, so that i can dismiss it when it is not of my interest anymore.        |
| US38       | Edit event details                 | high     | As an Event Organizer, I want to be able to edit details about my event, so that I can keep attendees updated about those details.           |
| US39       | Add user to event                  | high     | As an Event Organizer, I want to be able to add an user to my event, so that the list of attendees is complete.        |
| US40       | Manage event participants          | high     | As an Event Organizer, I want to be able to manage event participants, so that i can add or remove people from the attendee list. |
| US43       | Manage event visibility            | medium     | As an Event Organizer, I want to be able to manage the visibility of my events, so that I can make it private or visible to the public in general. |
| US48       | Administrator account | medium     | As an Administrator, I want to have a special account for myself, so that I can manage the system and control users and content. |
| US53       | Administer user accounts | high     | As an Administrator, I want to be able to take actions over user accounts, so that I can search, view, edit or create them.|


...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Authentication and User Profile  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R101: Login form | /login |
| R102: Login action | /login |
| R103: Logout action | /logout |
| R104: Register form | /register | 
| R105: Register action | /register |
| R106: View user profile page | /user{id} |
| R107: View user profile page | /updateUser{id} |

> Module M02: Events

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R201: Home page | /home |
| R202: Login action | /login |
| R203: Search events | /search |
| R204: Event page | /user{id} | 
| R205: Register action | /register |
| R206: Create event action | /storeEvent |
| R208: Update event action | /updateEvent |

> Module M03: Event participation and ownership

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R301: Participate in event | /attendEvent   |
| R302: Unparticipate in event | /leaveEvent |
| R303: Add user to an event | /addEventUsers |
| R304: Remove user from an event | /removeEventUsers | 

> Module M04: Review and Comment

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
|  |  |

> Module M05: Invitations

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R501: Invite user to event  | /invite  |

> Module M06: Administration

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R601: Admin-Users  | /admin/users  |

> Module M07: Static pages

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R701: About Us  | /aboutUs  |
| R701: FAQ  | /faq  |

### 2. Prototype

The prototype is available at https://lbaw2291.lbaw.fe.up.pt  

The source code is available at https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291

__Credentials:__

| User Email | Password                           | Admin |
| ---------------------- | ------------------------------ | ------------------------------ |
| zediogox@hotmail.com  | +#PY'(}N | Yes |
| john_McC71@hotmail.com  | +#PY'(}N  | No |

---


## Revision history

Changes made to the first submission:
1. Added A7 and A8 artifacts description and information.
2. Added group/authors identification.

***

**GROUP2291, 22/11/2022**  
  
* Afonso Jorge Farroco Martins,  [up202005900@fe.up.pt](mailto:up202005900@fe.up.pt)  
* Eduardo Filipe Leite da Silva,  [up202005283@fe.up.pt](mailto:up202005283@fe.up.pt)  
* José Diogo Pinto,  [up202003529@fe.up.pt](mailto:up202003529@fe.up.pt)  
* Matilde Maria Amaral Silva,  [up202007928@fe.up.pt](mailto:up202007928@fe.up.pt)