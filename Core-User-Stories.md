# User Stories

## Users

### Sign Up

* As a new user, I want to be able to sign up for crunchyscroll using a signup form so that I can access reviews, lists, and other auth features.
  * When I'm on the `/login-signup` page:
    * I would like to be able to enter my email, username, and password into a form.
    * I want to be logged in and redirected to the home page after successful completion of the sign-up form.
  * When I enter invalid data I want the form to intelligently clear and error-handle.

### Log in

* As an existing user, I want to log in for crunchyscroll using a login form so that I can access access reviews, lists, and other auth features.
  * When I'm on the `/login-signup` page:
    * I would like to be able to enter my username and password into a form.
    * I want to be logged in and redirected to the home page after successful completion of the log-in form.
  * When I enter invalid data I want the form to intelligently clear and error-handle.

### Demo User

* As a new user, I want to log in as a demo user for crunchyscroll using a demo button so that I can access user features on crunchyscroll with ease.
  * When I'm on the `/login-signup` page:
    * I would like to be able to click the "login as demo" button and log in as a predetermined user.

### Log Out

* As a logged in user, I want to log out via a log out button in the dropdown from the user icon in the nav bar.
  * I want to be able to do this on any page and be redirected to the home page.

## Stories

### Create a Story
* As a logged in user, I want to be able to create a new story.
  * When I’m on the `/mystories` page:
    * I want to be able to create a new story via a form with so that I can share this story with other users.

### Read Stories
* As a user, I want to be able to view all stories on the home page. 
  * When I’m on the `/stories` page:
    * I want to be able to view all of the stories available on the site in a scrollable grid.

* As a user, I want to be able to view a specific story. 
  * When I’m on the `/stories/:story_id` page:
    * I want to be able to view a single story, enact reviews CRUD (logged in only), and add/update/remove it from lists (logged in only).

* As a logged in user, I want to be able to view stories I have added. 
  * When I’m on the `/mystories` page:
    * I want to be able to view all of my stories so that I can see what I have added to crunchyscrolls.


### Update Stories
* As a logged in user, I want to be able to edit my stories. 
  * When I’m on the `/mystories` page:
    * I want to be able to click an edit button above any of my entries so that I can edit my posted story.

### Delete Stories
* As a logged in user, I want to be able to delete my stories. 
  * When I’m on the `/mystories` page:
    * I want to be able to click a delete button above any of my entries so that I can delete my posted story.
    * I want to have a prompt confirming delete before the delete actually runs to avoid accidental deletions.


## List

### Create Lists
* As a logged in user, I want to be able to create a list, so I can later organize stories into a default watchlist or into any category I want.
  * When I’m on the `/lists` page:
    * I want to be able to create a new custom list with the name of my choice.
     

### Read Lists
* As a logged in user, I want to be able to view all my lists, so I can see what categories I have created for my stories, or check my watchlist.
  * When I'm on the `/lists` page:
    * There is a toggleable menu so I can click and look into the default watchlist, or click to see custom lists.
    * Clicking on a custom list then redirects me to the `/lists/:list_id` page.

* As a logged in user, I want to be able to view one of my custom lists, so I can see what is inside of it.
  * When I'm on the `/lists/:list_id` page:
    * I can see the name of the list as well as the stories inside of it.

### Update Lists
* As a logged in user, I want to be able to update my lists, so I can change their name if I want to. 
  * When I'm on the `/lists` page:
   * I can click on three dots to open up an dropdown with the option to rename or delete the list.

### Delete Lists
* As a logged in user, I want to be able to update my lists, so I can change their name if I want to. 
  * When I'm on the `/lists` page:
   * I can click on three dots to open up an dropdown with the option to delete or rename the list.

### Read Stories in Lists
* As a logged in user, I want to be able to view the books in a custom list/watchlist, so I can see how I have categorized my stories.
  * When I'm on the `/lists` page (to view stories in my watchlist) or the `/lists/:list_id` page  (to view stories in my custom lists):
    * I will be able to see a list of stories for the specific list I am viewing.

### Update (add/remove) Stories in Lists
* As a logged in user, I want to be able to update the books in a custom list/watchlist, so I can change how I have categorized my stories.
  * When I'm on the `/lists` page (to remove stories from my watchlist) or the `/lists/:list_id` page (to remove stories from custom lists):
    * I will be able to remove a story from a list by clicking a delete icon. 
  * When I’m on the `/stories/:story_id` page::
    * I will be able to add a story to a list by clicking a button. 