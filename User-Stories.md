&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Users 

## Visiting Pages (Unregistered, Unauthorized)
As an unregistered and unauthorized user, I want to be able to visit ebrite to browse virtual events to attend.

### Navigation Bar (site wide):
  - Should show logo, search bar (placeholder, stretch), Log In, and Sign Up

### Home Page:
  - I want to see a welcome banner
  - I want to see a categories bar below the welcome banner with categories to choose from
    - I would like to be able to see upcoming events by default
  - I want to click on a category and dynamically see new event cards related to the given category
  - I want to be able to click directly on an event card to go directly to the related Event page.

### Event page:
  - I would like to be able to see an overview summary of the event, image, title, host name, datetime, ticket price and registration link
  - As an unregistered user, when I click to register I am prompted to create an account with ebrite and must log in to continue

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Visiting Pages (Registered, Authorized)
As a registered and signed in user, I want to be able to do everything an unregistered user can do, plus...

### Navigation Bar (site wide):
  - Should show logo, search bar (placeholder, stretch), Profile, Logout

### Event Page:
  - After clicking to register for an event, I am immediately directed to a Registration page to select my ticket count, see my expense total and confirm my registration to the event

### Profile Page: 
 - Show my account info, allow me to update it, or delete it entirely
 - Show my favorited events (STRETCH)
 - Show my registered events


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for ebrite via a sign-up form.

### When I'm on the /signup page (or modal):
  - I would like to be able to enter my username, email, password, confirmedPassword, name, and number on a clearly laid out form with a submit button.
  - I would like the website to log me in upon successful completion of the sign-up form and redirect home.
  - When I enter invalid data on the sign-up form:
    - I would like ebrite to inform me of the validations I failed to pass
    - I would like ebrite to repopulate the form with my valid entries (except my password).

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

### When I'm on the login page (or modal):
- I would like to be able to enter my email OR username (i.e. credentials) and password in a clearly laid out form with two fields and a Login button.
  - I would like the website to log me in upon successful completion send me to the main page in a logged in state that distinctly confirms I am logged in by having different elements appear in the nav bar.
  - When I enter and submit invalid data in the log-in form I would like the website to inform me I failed to pass validations
- As an unregistered and unauthorized user who lands on the login page, I want to be able to click a link to sign up for an ebrite account.
 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a demo guest without signing up or logging in.

### When I'm on either the /signup or /login pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

### While on any page of the site:
    - I can log out of my account and be redirected to the main page to keep my information secure.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Update User Preferences
As a logged in user on any page I can click a link to my Profile page in the navbar to view my settings.
### While on my settings page 
    - I can update any of my required info or delete my account dynamically.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Events

## Register for an Event
As a logged in user I want to be able to register for an event I find interesting
- When I click on an event card its brings me to the related Event Page
  - From the Event Page, I can easily locate a button to register for the event
    - From the Registration page, I can select how many tickets I want and see my total cost to register
      - After selecting the ticket amount, I can either register or cancel my registration process and be redirected back to the Event page

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Cancel an event registration
As a logged in user, I want to be able to cancel an event Im already registered for
- When I’m in my Profile page, I want to be able to see the events Im registered to attend
  - The event card in my profile page should have a button to cancel registration
    - When clicked, I should see a notification to confirm whether I want to cancel my registration, from which I can continue or cancel

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

--------------------------------- STRETCH ---------------------------------------

## Add Favorited Event to my Profile
As a logged in user, I want to be able to find events Ive previously favorited
- When I’m in my Profile page, I want to be able to see the events I favorited
  - The event card in my profile page should have a button to remove from favorites
    - When clicked, I should see a notification to confirm whether I want to remove the event from my favorites


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;