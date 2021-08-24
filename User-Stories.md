## Basic Requirements
***Replace default README File***<br>
**User Story**<br>
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project.<br>
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki. See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example.

***Replace default favicon File***<br>
**User Story**<br>
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs.<br>
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. Seehttps://www.favicon-generator.org/for a simple favicongenerator

***Deploy for the first time***<br>
**User Story**<br>
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently.<br>
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.

***Create About Links on the Home Page***<br>
**User Story**<br>
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project.<br>
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application

## Authentication
***Sign Up Functionality***<br>
**User Story**<br>
As a User, I want to create an account so I can use the website.<br>
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit
button an account is created.
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in.

***Login Functionality***<br>
**User Story**<br>
As a User, I want to login with my previously created account so I can use the website.<br>
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form.
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve beenlogged in by having their username displayed in the navigation bar.

***Error handling Complete***<br>
**User Story**<br>
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application.<br>
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails.
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid.
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid.

***Logout Functionality Complete***<br>
**User Story**<br>
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission.<br>
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out.
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in
- [ ] The logged out user can log in with a separate account without issue.

***Demo Login Functionality Complete***<br>
**User Story**<br>
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.<br>
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login” (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form.
- [ ] The user is redirected as if they successfully completed the Log In form.

***Auth Styling Complete***<br>
**User Story**<br>
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. **NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes.<br>
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately.

## Collections
***View list of collections***<br>
**User Story**<br>
As a logged in User, I can navigate to the `/collections` page and see a list of available collections for me to explore laid out in cards so that I can find a collection to enjoy. If I click on any of those cards, I will be taken to the page for that specific collection.<br>
**Acceptance Criteria**
- [ ] Each available collection on the platform has a card displaying its information (preview image, name, description snippet)
- [ ] Clicking on the card for a collection redirects to the page for that collection

***Make custom collections***<br>
**User Story**<br>
As a logged in User, I can click on a link on the `/collections` page that will bring me to a form to fill out for creating a new collection. After I submit this form, a new collection with the given name, description, and preview image will be created so that I can share my content with the community. I will then be redirected to the page for that collection. The banner image for my new collection will be a default stock banner image so that I can change it to my preferences later.<br>
**Acceptance Criteria**
- [ ] There is a link on the collections page that redirects to a collection creation form.
- [ ] There are fields for name, description, and an image upload field for preview image.
- [ ] Preview image provides an image preview when uploaded
- [ ] Banner image is a default stock image.
- [ ] Submission creates a collection with the submitted information, and redirects to that collection's page.

***Change existing collections***<br>
**User Story**<br>
As a logged in User, I can navigate to the page for any collection that I own and there will be a link to make changes to my collection. If I follow that link there will be a form where I can change the name, description, preview image, or delete my collection so that I can update or remove my collection if I need to. I can also change the banner image of my collection at any time from the collection page itself.<br>
**Acceptance Criteria**
- [ ] Collections that I own have an edit link to change the title, description, preview image, or delete the collection.
- [ ] Collections that I own have a button to click to upload a new banner image for the collection.
- [ ] Collections that I do not own do not have an edit link.
- [ ] Collections that I do not own do not have a change banner image button.

***View collection pages***<br>
**User Story**<br>
As a logged in User, I can view the page for any specific collection which will display the banner image, title, and description of this collection so that I can decide if I would like to explore this collection or not.<br>
**Acceptance Criteria**
- [ ] Each individual collection has its own collection page
- [ ] The individual collection page displays the banner image, title, and description of that collection.

## Games
***Explore games***<br>
**User Story**<br>
As a logged in User I can explore chess games contained within collections move by move so that I can enjoy educational/historical chess games in a natural progression.<br>
**Acceptance Criteria**
- [ ] Collections provide an entry point into their associated games via a "start collection" type of button
- [ ] Each game has a page with a board to view the game on
- [ ] Each game's page provides links to the previous and next game in the collection it belongs to
- [ ] Each game starts at the starting position
- [ ] Each game provides arrows to move the game ahead by one move or back by one move.

***Upload games to collections***<br>
**User Story**<br>
As a logged in User on the page of a collection that I own, I can click on a link to add a game to my collection so that I can fill my collections with the games that I want.<br>
**Acceptance Criteria**
- [ ] Collections that are owned by the user have a link to add a game
- [ ] The "add game" link directs the user to a form to add their game
- [ ] Submitting the form with valid information successfully saves the game to the collection
- [ ] Submitting the form with invalid information displays validation errors about what is wrong with the input data

***Remove games from collections***<br>
**User Story**<br>
As a logged in User on the page of a collection that I own, I can click on a button that will change the view of the collection page to a table showing the games in my collection. From this collection, I can click on an icon to delete any game from the collection so that I can remove games that I no longer want in that collection.<br>
**Acceptance Criteria**
- [ ] Collections that are owned by the user have a button that changes the default collection details component into a table showing the games that belong to that collection
- [ ] There is a delete game icon for each game on the table
- [ ] Clicking on the delete game icon removes the game from the collection

***Changing existing games in collections***<br>
**User Story**<br>
As a logged in User on the page of a collection that I own, I can click on a button that will change the view of the collection page to a table showing the games in my collection. From this collection, I can click on any of the games in the table and I will be redirected to a page for editing that particular game. The edit page will render a form that I can submit to make changes to the game so that I can change the details of any game inside my collections if the need arises.
**Acceptance Criteria**
- [ ] Collections that are owned by the user have a button that changes the default collection details component into a table showing the games that belong to that collection
- [ ] Each game on the table is a link to a form for making changes to that game
- [ ] Submitting the edit game form with valid data saves the new game information to the existing game
- [ ] Submitting the edit game form without valid data results in the presentation of validation errors that describe the problem with the input data.