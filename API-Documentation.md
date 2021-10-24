# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features. 

## Projects
* A logged in user can: 
  * create a new project so that they can manage deadlines and see tasks.
    * `POST /projects`
  * edit an existing project so that they can make necessary changes to the project.
    * `PUT /projects/:id`
  * delete an existing project so that they don't have to see it anymore.
    * `DELETE /projects/:id`
  * can view all existing projects or a single project so that they know what projects they have.
    * `GET /projects`
    * `GET /projects/:id`

## Tasks
* A logged in user can:
  * create a new task so that they can create steps to help evolve the project.
    * `POST /tasks/:projectId`
  * edit an existing task so that they can make necessary changes to the project.
    * `PUT /tasks/:projectId/:id`
  * delete an existing task so that they don't have to see it anymore.
    * `DELETE /tasks/:projectId/:id`
  * can view an all existing tasks for a project or a single task so that they know what needs to be done.
    * `GET /tasks/:projectId`
    * `GET /tasks/:projectId/:id`
  
## Notes 
* A logged in user can:
  * create a new note to give context to a task or provide explanations and updates.
    * `POST /tasks/:id/notes`
  * edit an existing note to change context or explanations and updates.
    * `PUT /notes/:id`
  * delete an existing note to clear it from the task when it is no longer needed.
    * `DELETE /tasks/:id`
  * view all notes or a specific note on a task so that they know what has already been documented.
    * `GET /tasks/:id/notes`
    * `GET /notes/:id`




