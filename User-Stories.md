# User Stories

## Users

### Sign Up
* As an unregistered an unauthorized user, I want to be able to sign up for the website via a sign-up form.
* When I am on the `/signup` page, I would like to enter my email, username, and password on a clearly laid out form. 
* Upon successful completion, I expect the website to log me in automatically and route me to the main HeapLeak Page so that I can seamlessly access the site's functionality. 
* If I enter invalid data, I want the website to inform me of the errors. I want it to retain valid entries (except my password) for correction so that I can retry without re-entering all information. 

### Log In
* As a registered and unauthorized user, I want to log in to the website via a log-in form. When I am on the `/login` page, I should be able to enter my email and password on a clearly laid out form. Upon successful login, I expect to be redirected to the homepage as a logged-in user so that I can seamlessly access the site's functionality. 
* If I enter invalid data, I want the website to inform me of the errors and retain valid entries for correction so that I can retry without re-entering all information. 

### Demo User
* As a registered and unauthorized user, I want an easy-to-find Demo User button on the `/signup` and `/login` pages. 
* When I am on either page:
* Clicking the Demo User button should log me in and grant access to the site's features as a typical user so that I can explore the site's functionality without registering or logging in manually. 

### Log Out
* As a logged-in user, I want to log out via an accessible button in the navigation bar. While on any page, I should be able to click on a log out button to securely log out of my account and be redirected appropriately so that I can keep my information secure and logout whenever necessary. 

## Questions

### View Questions
* As a logged-in user, I want to view all questions asked by others. When I am on the `/questions` page, I expect to see a list of all questions posted by users so that I can browse and explore different topics. 

### Create New Question
* As a logged-in user, I want to create a new question. When I am on the `/new-question` page: I should be able to compose and submit a new question so that I can seek answers about coding and development from the tech community. 

### Update Own Question
* As a logged-in user, I want to update a question I created. When viewing my own question on `/questions/:id`, I should have the option to edit the question details so that I can refine or clarify my question as needed. 

### Delete Own Question
* As a logged-in user, I want to delete a question I created. When viewing my own question on `/questions/:id` I should have the option to delete my posted question so that I can remove it from the platform if necessary. 

## Answers

### View Answers on a Question
* As a logged-in user, I want to view all comments on a specific question. When viewing `/questions/:id`, I expect to see all answers related to that question so that I can read additional insights or discussions. 

### Create New Answer on a Question
* As a logged-in user, I want to add a new answer to a question when viewing `/questions/:id`. I should have the ability to write and submit an answer so that I can contribute to the discussion. 

### Update Own Answer on a Question
* As a logged-in user, I want to update an answer I posted. When viewing an answer I authored on `/questions/:id` I should be able to edit the contents of my answer so that I can correct any errors or provide more information to the user who asked the question. 

### Delete Own Answer on a Question
* As a logged-in user, I want to delete a comment I posted. When viewing an Answer I authored on `/questions/:id` I should have the option to remove my answer so that I can manage my contributions to discussions. 


## Follow/ Save for Later

### View Saved Questions
* As a logged-in user, I want to view all questions I saved for later. When on `/saved-questions` I expect to see a list of questions I’ve marked for future reference so that I can easily access questions I find valuable.


### Save Question for Later
* As a logged-in user, I want to save a question for later viewing. When viewing any question on `/questions/:id` I should have an option to save the question to my saved list so that I can revisit and explore it later. 

### Remove Question from Saved List
* As a logged-in user, I want to remove a question from my saved list. When viewing my saved questions on `/saved-questions` I should be able to remove any question from the list so that I can manage my saved content effectively. 

## Topics/Tags

### View Topics/Tags on a Question
* As a logged-in user, I want to view all topics or tags associated with a question. When viewing `/questions/:id`, I should see a list of topics/tags that categorize the question so that I can understand its context and relevance. 

### Add Topic/Tag to Own Question
* As a logged-in user, I want to add a topic or tag to a question I created. When editing my question on `/questions/:id/edit`, I should be able to add or modify topics/tags associated with my question so that I can categorize it effectively for others to find. 

### Change or Remove Topics from Own Question
* As a logged-in user, I want to change or remove topics/tags from a question I created. When editing my question on `/questions/:id/edit` I should have the option to adjust or delete topics/tags as needed so that I can refine the categorization of my question. 
