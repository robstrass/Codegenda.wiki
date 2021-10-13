# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features. 

## Projects
* A logged in user can: 
  * create a new project so that they can manage deadlines and see tasks.
    * `POST /api/projects`
  * edit an existing project so that can make necessary changes to the project.
    * `PUT /api/projects/:id`
  * delete an existing project so that they don't have to see it anymore.
    * `DELETE /api/projects/:id`
  * can view an all existing projects or a single project so that they know what projects they have.
    * `GET /api/projects`
    * `GET /api/projects/:id`


