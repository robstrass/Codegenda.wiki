# User-facing routes
## `/login`
### **Log in page**

This page displays a log in form
* `GET /login`
* `POST /login`

## `/signup`
This page displays a signup form

### **Sign up page**
* `GET /signup`
* `POST /signup`

## `/`
This page displays the homepage, as well as a navigation bar with login/signup or demo user buttons. 

* `GET /`

## `/user/:id`
This page displays the users projects as well as a navigation bar with a logout button and a search future. Each project will have an edit and delete button. In the projects section, there's also an ability to create new projects and to list your projects in a certain order.

* `GET /user/:id`

## `/projects`
This page is how a user will create a new project.

* `POST /projects`

## `/projects/:id`
This page displays the user's project as well as all the tasks for that project. In this page you can edit or delete your project. You can also add, edit or delete tasks for the project. You can also set the turn-in date and have the "order-by: due date and language" for the tasks.

* `GET /projects/:id`
* `DELETE /projects/:id`
* `PUT /projects/:id`
* `POST /projects/:id/tasks`
* `DELETE /projects/:id/tasks/:id`


## `/tasks/:id`
This page displays the tasks for a certain project. In this page you can add notes to a task, edit and delete them.

* `GET /tasks/:id` 
* `POST /tasks/:id/edit`
* `DELETE /tasks/:id`
* `POST /tasks/`
* `POST /tasks/`

## `/notes/:id`
This page displays the notes for a certain task. In this page you can edit and delete a task.

* `GET /notes/:id`
* `POST /notes/:id/edit
* `DELETE /notes/:id
