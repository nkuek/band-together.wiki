README.MD

## Unauthorized User
As an **unauthorized user**, I want to be able to view website content.

## Login/Signup

As an **unauthorized user**, I want to **be able to sign up to the website via
a form**, so that I can **access my private information**.

As an **authorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.



### Questions

- Will the user enter a username or an email address to login?
  - User will login via username and password
- What routes should we use for login?
  - User will login via `/users/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- What happens if the user doesn't exist yet?
  - Display the message ```Username password combination not valid.```
- What happens if the user enters the wrong password?
  - Display the message ```Username password combination not valid.```
- Should logging in use session-based or use token-based authentication?
  - We will use session-based auth for now
- Will we confirm their password during signup?
  - Yes we will need to confirm password during signup
- What routes should we use for signup?
  - We will register via `/register` route
- Where should the user be redirected after signup?
  - The user will be redirected to `/` after signup
- What happens if the username already exists?
  - The user will be shown an error message instructing them that that username is already taken
- What happens if the user with the username or email already exists?
  - An error will instruct the user that the email has already been taken

- What happens if the user enters the wrong password confirmation?
  - An error will instruct them that the passwords did not match

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to create a post, upvote, downvote, or comment
   - **Then** I will be redirected to the `/login` route
   - **BONUS** A popup that lets you login will appear without redirecting.
7. **When** I am creating a new account
   - **Then** I will be instructed to confirm my password
8. **When** I click register on the website
   - **Then** I will be redirected to the `/register` page to register
9. **When** I finish registering on the website
   - **Then** I will be redirected to `/` the home page
10. **When** I enter a username that already exists into the register form
   - **Then** I will be instructed that that username already exists
11. **When** I enter an email address that is already in use
   - **Then** I will be instructed that the email is already in use
12. **When** I enter an incorrect password confirmation
   - **Then** I will be instructed that the passwords did not match

## SongPosts

As an **authorized user**, I want to **be able to create SongPosts**, so that I can **access Band-Together**.

### Questions
1. As an authorized user what am I able to post in a SongPost?
2. As an unauthorized user, how can I interact with a SongPost?
3. As an authorized user, how can I interact with a SongPost?


### Acceptance Criteria

1. **Given** That I am an authorized user
   - **When** I go to make a SongPost 
   - **Then** I will be instructed to enter the Song Title, Album, Artist, Link to 
              Song, and Post message

2. **Given** That I am an unauthorized user 
   - **When** Click on a SongPost
   - **Then** I am able to view the content (post in its entirety)

   - **When** Attempt to add a note (comment)
   - **Then** I get redirected to the login page


3. **Given** That I am an authorized user 
   - **When** Click on a SongPost
   - **Then** I am able to add Notes to the post



** Thursday 1/28 ** 
(Note: Also finished No. 2 on Song Post Acceptance )


## Demo User

As a demo user who just wants to demo Band Together, I want to be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access Band Together without having to go through
the trouble of creating a new account**.

...Questions and Acceptance Criteria

As an authorized user we can...
As an unauthorized user can ...

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.



## See all the Notes

As a **User**, I can see all SongPosts on the homepage, filtering by either 'Popular' or 'Most Recent'

### Questions

1. As an authorized user how can I view the most recent SongPosts?
2. As an authorized user how can I view the SongPosts, organized by genre?


### Acceptance Criteria

1. **Given** That I am an authorized user
   - **When** I click the drop-down button to view 'Most Recent' SongPosts 
   - **Then** the HomePage will refresh with the list of SongPosts ordered by 'Most Recent'

1. **Given** That I am an authorized user
   - **When** I click the drop-down button to view 'Most Recent' SongPosts 
   - **Then** the HomePage will refresh with the list of SongPosts ordered by 'Most Recent'




## Create a SongPost && Notes

As a **logged-in user**, I want to **create a SongPost or Note via a form at the top of the homepage**, so that I can **tell others my current thoughts on Song**.

### Questions
1. As an authorized user how can I create a SongPost?
2. As an authorized user how can I create a Note?

### Acceptance Criteria
1. **Given** That I am an authorized user
   - **When** I go to create a SongPost
   - **Then** I will be redirected to the SongPost creation page

2. **Given** That I am an authorized user
   - **When** I go to create a Note on a SongPost
   - **Then** the SongPost will append the Note, without refresh


## Edit and Delete a SongPost && Notes

As a **logged-in user**, I want to **be able to delete my own SongPosts and Notes**, so that I can **modify or retract my thoughts from the rest of the users so none of the users in Band Together can see the old SongPost or Note anymore, including myself**.

### Questions
1. As an authorized user how can I interact with my SongPosts and Notes?

### Acceptance Criteria
1. **Given** That I am an authorized user
   - **When** I go to edit my SongPosts and Notes
   - **Then** I will be able to edit or delete a SongPost or Note
   



## User Profile Page

As a **logged-in user**, I want to **be able to see all the SongPosts and Notes that I
created**, so that I can **browse through all my thoughts I shared with the
other users on Band Together**.

As a **logged-in user**, I want to **be able to see all the SongPosts and Notes for a single user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.


### Questions
1. As an authorized user what am I able to see on our profile page?
2. As an unauthorized user what am I able to see on our profile page?

### Acceptance Criteria
1. **Given** That I am an authorized user
   - **When** I go to click on a profile page
   - **Then** I will be able to see SongPosts and Notes history 
   
2. **Given** That I am an unauthorized user
   - **When** I go to click on a profile page
   - **Then** I will be redirected to login page



## Search

As a **authorized user**, I want to **be able to search discussions and users**, so that I can **find relevant SongPosts or user profiles**.

As a **unauthorized user**, I am not **able to search discussions and users**, so that I can **find relevant SongPosts or user profiles**, and instead I am redirected to the login page. 

### Questions
1. As an authorized user what/who am I able to search for?
2. As an unauthorized user what/who am I able to search for?

### Acceptance Criteria
1. **Given** That I am an authorized user
   - **When** I go to use the search bar
   - **Then** I will be redirected to a results page with relevant Users and SongPosts 
   
2. **Given** That I am an unauthorized user
   - **When** I go to use the search bar
   - **Then** I will be redirected to the login page


**End of 1.28.2021