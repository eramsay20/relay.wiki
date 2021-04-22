## API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

### Projects 
- A logged in user may add, update and delete tasks show in a project they're a member of dynamically by clicking into the table
  - POST api/new_project (create new project when submitting project form)

  - GET api/:project_id  (include Task, Comment tables in fetch to save in redux)
  - PUT api/:project_id
  - DELETE api/:project_id

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Tasks
- A logged in user may add, update and delete tasks show in a project they're a member of dynamically by clicking into the table
  - POST api/:project_id/new_task

  - PUT api/:project_id/:task_id
  - DELETE api/:project_id/:task_id


### Task Comments
- A logged in user may delete one of their own comments in a task list, removing it from the list of visible task comments without causing a refresh/redirect.
  - POST api/:project_id/:task_id/new_comment

  - PUT api/:project_id/:task_id/:comment_id
  - DELETE api/:project_id/:task_id/:comment_id