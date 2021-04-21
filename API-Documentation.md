## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### Tasks
- A logged in user may add, update and delete tasks show in a project they're a member of dynamically by clicking into the table
  - POST api/:project_id/:task_id
  - PUT api/:project_id/:task_id
  - DELETE api/:project_id/:task_id


### Task Comments
- A logged in user may delete one of their own comments in a task list, removing it from the list of visible task comments without causing a refresh/redirect.
  - POST api/:project_id/:task_id/:comment_id
  - PUT api/:project_id/:task_id/:comment_id
  - DELETE api/:project_id/:task_id/:comment_id

### Task Assignment
- A logged in user can assign and remove fellow team members from specific task items 

  - POST api/:project_id/:task_id/:user_id
  - DELETE api/:project_id/:task_id/:user_id