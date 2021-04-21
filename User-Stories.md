## Users 

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the /login page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the lob-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
    - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent FauxTweets.
    - So that I can easily log out to keep my information secure.

### Update User Preferences
- As a logged in user on any page I can click a link to my Profile page in the navbar to view my settings.
  - While on my settings page 
    - I can update any of my required info or delete my account dynamically.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Projects & Tasks

### Create, update and delete a project
As a logged in user I want to be able to create a new project from my home page
- When I click on a button to create a new project:
  - I am provided a form asking for the project name, a brief description and team
    - Upon confirmation of project creation, I want to be redirected to the new projects task list
- When inside the project task page, I should see a button to edit the project
  - When clicked, I can update the project name, description and team
- When inside the project task page, I should see a button to delete the project
  - When clicked, a alert/warning confirmation should display to confirm I wish to remove
    - When clicked, the project is deleted from DB and removed from all display areas dynamically

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### View, add and remove tasks in a project
As a logged in user, I want to be able to view my active tasks and projects from my home/profile page
- When I click on a project from my profile page, it opens the projects tasks lisk
  - While on the task list page for a given project, I want to be able to click a button to add a new task
    - Clicking the button adds an empty row to the task list table, which I can then populate
    - I should also be able to delete or complete a task with the click of a button

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Add comments to a project task (STRETCH GOAL)
As a logged in user, I want to be able to click on a project task from the project task list
- When clicked, a modal pops up with more details on a given task
  - From within the modal, I want to be able to enter text in a text area field and click 'add comment' and/or the enter key to add a new comment to the task
  - I should also be able to delete any comments I've added


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Teams

### Create, update and delete a project
As a logged in user I want to be able to click on a button to create a new team
- When I click the button:
  - A modal pops up with a form asking for team name, and a multi-select field to add/choose multiple people from pre-set list of members
    - Upon submit confirmation, the modal closes
      - New team name and members appear in sidebar under Teams section
  - From the Teams sidebar, I have the ability to add team members to a team
  - From the Teams sidebar, I have the ability to remove team members to a team
  - From the Teams sidebar, I have the ability to remove the entire team
  - Any changes to team are dynamic and do not require refresh

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;