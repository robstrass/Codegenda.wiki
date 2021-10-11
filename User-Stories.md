# Coders

## Sign Up

* As an unregistered and unauthorized user, I want to be able to signup for the website via a sign-up form. 
  * When I'm on the `/signup` page:
    * I want to enter my email, username, and a preferred password on a form.
    * Upon completion of signup, I want the website to log me in automatically so that I have full access to the site. 
  * When I enter invalid data on the signup form: 
    * I want the website to let me know of the invalid data and repopulate the valid data entries (except for the password) so I can try to signup again. 

## Log In

* As a registered and unauthorized user, I want to log into the website using a login form.
  * When I'm on the `/login` page:
    * I would like to enter my email and password on a clearly laid out form and have the website log me in upon successful completion.
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try to sign in again without having to fill out the form again.


## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup and login pages to allow me to visit the site as a guest without signing up.
  * When I'm on the /login or the /signup page
    * I can click the "Demo" button in order to view the website as if I am a normal signed in user.
      * This is so I can test the site functionality and features without needing to enter credentials.

## Log Out
* As a logged in user, I want to be able to easily log out via a button on a navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So I can keep my account secure by logging out safely and easily.

# Projects & Tasks

## Create Projects and Tasks

* As a logged in user, I want to be able to create and post new projects. 
  * When I'm on `/new-project`:
    * I can create a new project so that I can add it to my Codegenda. 
* As a logged in user, I want to be able to create and post new tasks to a project. 
  * When I'm on `/new-project`: 
    * I can create a new task for a specific project

## Viewing Projects and Tasks

* As a logged in user, I want to be able to view my upcoming to-do tasks for my projects.
  * When I'm on my homepage:
    * I can look at my projects and the tasks corresponding to those projects that are priority and/or next due.
      * So I can be aware of what tasks I need to work on first.
* As a logged in user, I want to be able to go more in-depth on the detail of a projects to see only tasks pertaining to that project.
  * When I click on a project:
    * I can see a list of the tasks pertaining to only that project, ordered by what is priority and/or next due.
      * So I can be aware of the tasks I need to complete for the project to be finished and in what order they need to be done.

## Updating Projects and Tasks

* As a logged in user, I want to be able to edit current projects.
  * When I'm viewing a project:
    * I want to be able to make changes to the priority, deadline, title, and create/change notes within the project.
* As a logged in user, I want to be able to edit current tasks.
  * When I'm viewing a task:
    * I want to be able to make changes to the priority, deadline, title, and create/change notes within the task.

## Deleting Projects and Tasks
* When I'm logged in, I want to be able to delete a project by clicking a Delete button associated with that project.
  * When I'm on the homepage:
    * I can click a delete button that appears upon hover to delete the project and everything associated with it.
      * So I can easily remove a project I no longer want to or can work on.
* When I'm logged in, I want to be able to delete a task within a project by clicking a delete button associated with that task.
  * When I'm on the project's page:
    * I can click a delete button that appears upon hover over a certain task to delete the task and everything associated with that task.
      * So I can easily remove a task that doesn't need done or I cannot complete.