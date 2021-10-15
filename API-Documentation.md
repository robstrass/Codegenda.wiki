# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features. 

## Projects
* A logged in user can: 
  * create a new project so that they can manage deadlines and see tasks.
    * `POST /api/projects`
  * edit an existing project so that they can make necessary changes to the project.
    * `PUT /api/projects/:id`
  * delete an existing project so that they don't have to see it anymore.
    * `DELETE /api/projects/:id`
  * can view an all existing projects or a single project so that they know what projects they have.
    * `GET /api/projects`
    * `GET /api/projects/:id`

## Tasks
* A logged in user can:
  * create a new task so that they can create steps to help evolve the project.
    * `POST /api/projects/:id/tasks`
  * edit an existing task so that they can make necessary changes to the project.
    * `PUT /api/tasks/:id`
  * delete an existing task so that they don't have to see it anymore.
    * `DELETE /api/tasks/:id`
  * can view an all existing tasks for a project or a single task so that they know what needs to be done.
    * `GET /api/projects/:id/tasks`
    * `GET /api/tasks/:id`
  
## Notes 
* A logged in user can:
  * create a new note to give context to a task or provide explanations and updates.
    * `POST /api/tasks/:id/notes`
  * edit an existing note to change context or explanations and updates.
    * `PUT /api/notes/:id`
  * delete an existing note to clear it from the task when it is no longer needed.
    * `DELETE /api/tasks/:id`
  * view all notes or a specific note on a task so that they know what has already been documented.
    * `GET /api/tasks/:id/notes`
    * `GET /api/notes/:id`




