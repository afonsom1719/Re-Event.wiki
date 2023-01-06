# PA: Product and Presentation

## A9: Product

The product developed is an event management web app that allows users to host their own events, as well as attend other people events. There is also a big focus on the social component, with users being able to interact and share events between them.

### 1. Installation

> The release with the final version of the source code can be found [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/tags/PA).

Docker Command to start the image:

```sh
docker-compose up

docker exec lbaw_2291 
php artisan db:seed 

docker run -it -p 8000:80 --name=lbaw2291 -e DB_DATABASE="lbaw2291" -e DB_SCHEMA="lbaw2291" -e DB_USERNAME="lbaw2291" -e DB_PASSWORD="kJikBWIK" git.fe.up.pt:5050/lbaw/lbaw2223/lbaw2291
```

### 2. Usage

> URL to the product: http://lbaw2291.lbaw.fe.up.pt  

#### 2.1. Administration Credentials

| Username | Password |
| -------- | -------- |
| zediogox@hotmail.com    | +#PY'(}N |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| normal account | john_McC71@hotmail.com    | +#PY'(}N |

### 3. Application Help

Contextual help has been implemented mainly in forms, giving the user real-time feedback about the inputs typed in each field, stating if they are valid or not, and why. 
When a user tries to delete an account and it is not possible, namely because there are still events being hosted by that user, a prompt with an error message will appear, guiding the user to transfer the ownership of those events or to delete them, in order to be able to finally delete the account.
Custom error landing pages are also implemented. 

### 4. Input Validation

Input validation was implemented both on client-side and server-side. This is done mainly as in the following examples.

Reset password data validation:

```php
Route::post('/reset-password', function (Request $request) {
    $request->validate([
        'token' => 'required',
        'email' => 'required|email',
        'password' => 'required|min:8|confirmed',
    ]);
``` 

Frontend validation using JavaScript (more [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/public/js/input_val.js)) :

```js
function validateEmail(email) {
    if (email.value === '') {
        displayError(email, 'Email is required');
        return false;
    } else if (!/^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4}$/.test(email.value)) {
        displayError(email, 'Please enter a valid email address');
        return false;
    } else {
        email.classList.remove('is-invalid');
        email.classList.add('is-valid');
        return true;
    }
}
```

### 5. Check Accessibility and Usability

In this section, the results of accessibility and usability tests using the following checklists are presented. The results files have been added as .png files, instead of .pdf, in order to improve readability.

> Accessibility checklist: https://ux.sapo.pt/checklists/acessibilidade/ Results available [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/accessibility_chceklist.png) 

> Usability checklist: https://ux.sapo.pt/checklists/usabilidade/ - Results available [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/usability_checklist.png)
 

### 6. HTML & CSS Validation

In this section, the results of HTML and CSS validation are presented.
 
> HTML: https://validator.w3.org/nu/ - Results available [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/homepage.pdf) and [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/event_page.pdf)

> CSS: https://jigsaw.w3.org/css-validator/ - Results available [here](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/pa/css_validation.pdf)

### 7. Revisions to the Project 

Since the requirements specification stage, the project has undergone some changes, mainly due to time constraints and/or incorrect estimation of the complexity of some user stories. However, by focusing on the most critical user stories, we were able to deliver a consistent and working product, which might not have happened otherwise. Extra features like authentication using external API or event statistics, polls and file uploads were not implemented. Although these features would have added complexity and interest to our web app, they were not completeley necessary to provide a good user experience, which was our ultimate goal.

### 8. Web Resources Specification

> OpenAPI specification in YAML format to describe the final product's web resources.

> The OpenAPI file can be found in  amore readable way <a href ="https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/eap/a7_openapi.yaml"> here </a>.


```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'LBAW Re-Event Web API'
  description: 'Web Resources Specification (A9) for Re-Event'

servers:
- url: http://lbaw2291.lbaw.fe.up.pt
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

...
```

### 9. Implementation Details

#### 9.1. Libraries Used

For the final product, we used some helper libraries, which are described below:

- [BootStrap](https://getbootstrap.com/docs/3.4/css/) - used mainly for improving the look of the site, all while maintaining consistency in the design. Can be observed in the [main CSS file](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/public/css/app.css)
- [SweetAlert 2](https://sweetalert2.github.io/) - Used for displaying error and alert messages in a more good-looking way than the default browser alert. Can be seen, for example, in the [user page javascript](https://git.fe.up.pt/lbaw/lbaw2223/lbaw2291/-/blob/main/public/js/userPage.js), at lines 26-30.


#### 9.2 User Stories

> This table includes all high and medium priority user stories, sorted by order of implementation.

| US Identifier | Name    | Priority                       | Team Members               | State  |
| ------------- | ------- | ------------------------------ | -------------------------- | ------ |
|  US05          | About Us | Medium | José Diogo  |  100%  |
|  US08          | Browse Events | High | Afonso Martins, José Diogo  |  100%  |
|  US02          | Full-text Search | High | Afonso Martins  |  100%  |
|  US01          | Exact Match Search | High | Afonso Martins  |  100%  |
|  US27         | View Profile | High | José Diogo, Matilde Silva  |  100%  |
|  US28          | Edit Profile | High | Afonso Martins  |  100%  |
|  US12       | Sign In | High | Eduardo Silva  |  100%  |
|  US13          | Sign Up | High | Eduardo Silva  |  100%  |
|  US16          | Sign Out | High | Eduardo Silva  |  100%  |
|  US38          | Edit event details | High | Afonso Martins, José Diogo  |  100%  |
|  US43          | Manage event visibility | Medium | Afonso Martins  |  100%  |
|  US17          | Create Event | High | Afonso Martins  |  100%  |
|  US19          | Manage My Events | High | José Diogo  |  100%  |
|  US20          | Manage Events Attended / to Attend | High | Eduardo Silva  |  100%  |
|  US39         | Add user to event | High | Afonso Martins, José Diogo  |  100%  |
|  US32         | Leave event | High | Afonso Martins, José Diogo  |  100%  |
|  US40          | Manage event participants | High | Afonso Martins, José Diogo  |  100%  |
|  US29          | Support Profile Picture | Medium | Afonso Martins  |  100%  |
|  US48          | Administrartor account | Medium | Afonso Martins, José Diogo  |  100%  |
|  US53          | Administer user accounts | High | José Diogo, Eduardo Silva  |  100%  |
|  US49          | Browse events (admin) | Medium | Afonso Martins, Eduardo Silva  |  100%  |
|  US50          | View event details (admin) | Medium | Afonso Martins, Eduardo Silva  |  100%  |
|  US52          | Delete events (admin) | Medium | Afonso Martins  |  100%  |
|  US18          | Invite Users to Public Event | High | Matilde Silva  |  100%  |
|  US11          | Placeholders in Form Inputs | Medium | Eduardo Silva  |  100%  |
|  US31          | Add comments | Medium | José Diogo  |  100%  |
|  US07         | View comments | Medium | José Diogo, Afonso Martins  |  100%  |
|  US47          | Delete comment | Medium | Eduardo Silva, José Diogo  |  100%  |
|  US36         | Vote in comments | Medium | Eduardo Silva, José Diogo  |  100%  |
|  US04         | Search filters | Medium | José Diogo  |  100%  |
|  US22         | Manage Invitations Sent | Medium | Matilde Silva, José Diogo  |  100%  |
|  US23         | Manage Invitations Received | Medium | Matilde Silva, José Diogo, Afonso Martins  |  100%  |
|  US54         | Block/unblock user accounts | Medium | Matilde Silva, José Diogo, Afonso Martins |  100%  |
|  US55         | Delete user account | Medium | Afonso Martins, José Diogo  |  100%  |
|  US30         | View Personal Notifications | Medium | Matilde Silva  |  100%  |
|  US42         | Cancel event | Medium | Afonso Martins, José Diogo  |  100%  |
|  US45         | Transfer Event Ownership | Medium | Afonso Martins, José Diogo  |  100%  |
|  US25         | Delete account | Medium | Afonso Martins, José Diogo  |  100%  |
|  US09         | Contextual help | Medium | José Diogo, Eduardo Silva  |  100%  |
|  US10         | Contextual error messages | Medium | José Diogo, Eduardo Silva  |  100%  |
|  US51         | Manage event reports | Medium | José Diogo  |  100%  |
|  US26         | Recover Password | Medium | Eduardo Silva  |  100%  |

---


## A10: Presentation
 
The goal of this artefact is to promote, present and demonstrate the product and work developed by the group during the semester.

### 1. Product presentation

The product developed is an event management web app that will allow users to host their own events, as well as attend other people events. A wide set of features is implemented, with the objective of improving user experience. Some of the most relevant features are: edit events and user profile, comment on events and upvote comments, share and invite other people to events, and for the administrators, administer user accounts and events. Security and protection features are also implemented, such as CSRF fields, prepared statements using ORM, etc.

> URL to the product: http://lbaw2291.lbaw.fe.up.pt  

> The slides used during the presentation can be found [here](https://link-url-here.org).

### 2. Video presentation

> ![vid_screenshot](uploads/6b032d8a26ec674d42cc2e91646741c0/vid_screenshot.png)

> The video that demonstrates the product can be found [here](https://drive.google.com/file/d/1ypW2WKAwnNv_QDCmsgBN658RV7Kkb0at/view).

---

## Revision history

Changes made to the first submission:
1. Added A9 and A10 artifacts description and information.
2. Added group/authors identification.

***
**GROUP2291, 03/01/2023**  
  
* Afonso Jorge Farroco Martins,  [up202005900@fe.up.pt](mailto:up202005900@fe.up.pt)  
* Eduardo Filipe Leite da Silva,  [up202005283@fe.up.pt](mailto:up202005283@fe.up.pt)  
* José Diogo Pinto,  [up202003529@fe.up.pt](mailto:up202003529@fe.up.pt)  
* Matilde Maria Amaral Silva,  [up202007928@fe.up.pt](mailto:up202007928@fe.up.pt)