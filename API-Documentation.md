## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### Teams
- A logged in user may add, view, update and delete teams they've created
  - POST api/teams (create new project when submitting project form)

  - GET api/teams/team_id  (include Task, Comment tables in fetch to save in redux)
  - PUT api/teams/team_id
  - DELETE api/teams/team_id

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Projects 
- A logged in user may add, view, update and delete projects
  - POST api/projects (create new project when submitting project form)

  - GET api/projects/:project_id  (include Task, Comment tables in fetch to save in redux)
  - PUT api/projects/:project_id
  - DELETE api/projects/:project_id

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Tasks
- A logged in user may add, update and delete tasks show in a project they're a member of dynamically by clicking into the table
  - POST api/projects/:project_id/tasks

  - PUT api/projects/:project_id/tasks/:task_id
  - DELETE api/projects/:project_id/tasks/:task_id

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Task Comments
- A logged in user may delete one of their own comments in a task list, removing it from the list of visible task comments without causing a refresh/redirect.
  - POST api/projects/:project_id/tasks/:task_id/comments

  - PUT api/projects/:project_id/tasks/:task_id/comments/:comment_id
  - DELETE api/projects/:project_id/tasks/:task_id/comments/:comment_id