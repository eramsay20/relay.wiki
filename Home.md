![banner](https://github.com/eramsay20/relay/blob/master/assets/relay_banner_1.png?raw=true)

## Welcome to the Relay wiki! 
***Relay*** is a clone of [Asana](https://www.asana.com/) that focuses on helping teams manage their projects through custom task lists. Users can create new projects, invite team members, organize, delegate and track the completion of tasks. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Live Project
[relay](https://relay-aa.herokuapp.com/)



## Planning Phase
[MVP Features](https://github.com/eramsay20/relay/wiki/MVP-Features)

[Database Schema](https://github.com/eramsay20/relay/wiki/Databse-Schema)

[User Stories](https://github.com/eramsay20/relay/wiki/User-Stories)

[Frontend Routes](https://github.com/eramsay20/relay/wiki/Frontend-Routes)

[API Documentation](https://github.com/eramsay20/relay/wiki/API-Documentation)

[Wireframes](https://github.com/eramsay20/relay/wiki/Wireframes)

[CSS Style Guide](https://github.com/eramsay20/relay/wiki/CSS-Style-Guide)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


------------------- NEW CONTENT HERE -------------------

![banner](https://github.com/eramsay20/relay/blob/master/assets/relay_banner_1.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Project Overview

***[relay](https://ebrite-app.herokuapp.com/)*** is a clone of asana.com that focuses on helping teams manage projects and task delegation across team members. Users can create new projects and assign tasks to members of the team assigned to a given project. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

The goal of this week long, full-stack project was to have 4 fully functional core MVP features finished, which include:  
- Profile Page - create a profile page for a logged in user to view their tasks and projects
- Teams - allow for the creation, updating and deletion of teams on the platform 
- Projects - allow users the ability to create, remove and update the status of a project
- Tasks - allow users the ability to create, remove and update the status of a project

In addition to the core features above, we were able to implement the following bonus features:

- Comments - allow users to view, create, update and delete comments on a specific task within a project
- Refactor all forms into popup modals

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Login/Signup/Splash Pages 
When a user first tries to navigate to Relay, they are auto redirected to a login splash page to sign into their account or sign up for a new one. This behavior mirrors Asana, in that a user can only view projects and tasks that they have permission to view. There is no public asana display without first creating an account, so we leverage the same design. The exception is that we've created an additional Demo User log in button so others can test the functionality of the site. 

![Splash](#)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Main/Profile Page (MVP Req #1 & #2)
When logged in, the user sees their profile page as their 'home' page. In it they can view a summary of their tasks, personal projects and projects for which they subscribe to as a team member. From the profile page a user can create a new project, as well as navigate to all existing projects they have permission to engage with. The sidebar on the left side of the screen allows them to add, update and remove teams from the platform. This sider is available on all pages when in a logged-in state to allow for easy team CRUD functionality. 

![Profile/Main](#)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Project Page - (MVP Req #3 & #4)
When a user clicks on a project card from their Profile page, they are dynamically routed to the respective Project page via NavLinks in React. The Project page renders a new view showing a project header with the title and status, as well as a task table outlining all the tasks for the given project. The project header houses a small checkmark which when clicked will toggle and update the status of the project dynamically. At the bottom of the task table there is a form disguised as another table row. When filled out, a user can hit the enter key or press the green plus button on the left of the row to add the new task to the table in real time. 

![Main](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/event-card-display.png?raw=true)

Here is a snippet of the code component implementation for the main page:
![Main-Frontend-Code](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/ebrite-code-snippets/frontend/main-header-event-display.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Event Page 
Since all the rendered event cards are clickable, I also made an Event page that will populate relevant info for a selected event. Each of the event cards displayed on the main page are actually NavLinks, which will internally switch the route from the main page ('/') to the event page ('/events/:id'), capturing the event's id in the Route path such that useParams can extract and render the relevant information. 

![Main](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/event-page.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Event Registration Modal (MVP #3)
I initially planned on having a separate registration form page for when user's click "Register" from the event page, but the user interface was so simplistic (only selecting a ticket count and confirming the registration fee) that I decided to make it into a modal instead since I had time. 

![Registration](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/event-reg-modal.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Favorite Events (MVP #4)
One of the trickier features to implement, both from a CSS perspective and a functionality perspective, was the action of favoriting an event when logged in. For this I had to create two custom images to display depending on whether a card was selected as a favorite. I then created two callbacks to handle click events: one to fire an 'addFavorite' thunk when clicked, an other to fire a 'removeFavorite' thunk when clicked again after already being favorited (each with their own respective action creators, thunks, backend routes, and reducer handlers). I would also have to update the users favorite events state and rerender in the display on any changes such that whenever a user navigates back to the home page they can see which events they've already favorited when browsing.

![Favorites](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/favoriting-events.png?raw=true)

![favorite-code-1](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/ebrite-code-snippets/frontend/event-card-top-favorite-logic.png?raw=true)

![favorite-code-2](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/ebrite-code-snippets/frontend/event-card-bottom-favorite-logic.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### User Profile 
After registering or favoriting events, I needed a place to showcase the events a user engaged with to satisfy the 'Bookmark' MVP requirement. I chose to house these on the user's profile page, which is split into a settings section on the left, and an events section on the right using a custom grid layout. I also had to make new components for user-specific event cards displayed in the profile page in order to appropriately scale them to fit the container and add buttons to easily cancel registration or remove them from favorites. 

![Main](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/profile.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Search Bar (BONUS #5)
Lastly, as a bonus feature, I opted to make the search bar placeholder functional and render a Results page with filtered event cards whose titles match the search query string. Images and code below. 

![Search](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/eventbrite-comparison/search-results.png?raw=true)
![Search-Code](https://github.com/eramsay20/ebrite/blob/master/wiki-resources/ebrite-code-snippets/frontend/search-frontend.png?raw=true)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Learn more about this project by visiting the wiki page, [here!](https://github.com/eramsay20/ebrite/wiki)





