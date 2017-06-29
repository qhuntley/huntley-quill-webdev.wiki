## Required roles:
* Admin
* User 1 (Reviewer): alice
* User 2 (Celebrity): bob
* Anonymous

### Admin
* Directed to homepage
* To log or register, click 'Login' or 'Register' in top navigation button. Login will take you to Login page, where admin needs to fill in credentials (username, password) and login. If successful, will navigate back to homepage as logged in user. Register will take you to Register page, where admin needs to create an account. If successful, will navigate to profile page. Admin can update general information displayed here by typing changes and clicking 'Update Profile' in the dropdown menu in the top right corner. Admin's cannot follow or have followers, so these tabs should not populate here.
* On homepage, admin can search for movies. To search for movies, type in search bar and click the search glyphicon. This will redirect admin to the movies page, with a list of movies, some general information, and a 'Details' button. Click this 'Details' button to navigate to that movie's page. Here, you can see more basic information, as well as the 'Reviews' and 'Posts' for that movie, in the tabs at the bottom of the page.
* Admins can Review and Post: To review, navigate to the 'Reviews' tab and scroll down to bottom. Here, there is a 'Write a Review' form. Fill out the form and select a rating (1-5) and click 'Review it' button. The review will populate in this 'Reviews' tab. Click on own username ('admin') to navigate to public profile page (i.e. the page that other users can see). Can check Reviews, Posts, and Following here or in private profile under the respective tabs. To edit or delete review, navigate back to the 'Reviews' tab and click on the 'pencil' glyphicon. This glyphicon should only appear for the reviews/posts that the current user made. Once you click on pencil, scroll down to bottom to the 'Edit' form. Either make changes and click 'Update it!' or simply click 'Delete it!'
* To post, navigate to the 'Posts' tab on the movie's page and scroll down to the 'Write a Post' form. Post can be of type: Text, Image, Youtube. Select whichever one you want from dropdown and fill our respective forms. Post will populate under Posts tab with username and the post. Edit post the same way you Edit a review.
* Perform CRUD operations for users, posts, reviews, as admin: On homepage, click 'Admin' to navigate to 'Admin' homepage. Follow steps in the 'Prototype' page to perform CRUD operations.  

## User 1 (Reviewer): alice
When a user is logged in as Alice, you are a Reviewer. 
* If Alice tries to log in as an unregistered user or with the wrong username/password, Alice will get the respective errors. 
* Upon log in, Alice is directed to the homepage, with a top navigation. 
* The top navigation bar includes a 'Logout' and a 'Profile' button. 
* If Alice decides to logout by clicking the 'Logout' button, she would be directed back to the login page. 
* If Alice clicks on her profile, she will see her basic information, including username and password, as well as her reviews, her followers, and her following. 
* Alice can update her general information by typing in changes and clicking the 'Check' button in the dropdown menu at the top navigation bar. 
* Alice can navigate to movie page like Admin, but Alice can only review movies, not post. 
* Alice can navigate to reviews tab and create/edit a review like an Admin. 
* If Alice clicks on Posts tab, she should be able to see the posts and click on the usernames of the posts to go to that user's public profile, but she should not be able to Post. The post form at the bottom of the page should be disabled for Reviewers.
* If Alice writes a review, it will populate under the Reviews tab. She can either click on her username here to navigate to her public profile, or navigate to her private profile page using the top navigation bar. Her reviews should be populated in both places under 'Reviews' tab. All users can only write ONE review. So the 'Write a Review' form should disappear once Alice has successfully created a review. Alice must delete review to create another, or edit it.
* To follow another user, Alice must click on a username in either the Reviews or Posts tab of a movie's page. This will navigate to that user's public profile. If Alice is not yet following, there will be a follow button in the top right corner. If Alice clicks 'Follow', Alice will be added under that user's followers tab. Like Twitter, Alice will be able to see who that user is following once she is also following them. Once 'Follow' button is clicked, it will dynamically switch to an 'Unfollow' button.
* To unfollow this user, Alice simply needs to click the 'Unfollow' button. This is simultaneously take Alice off that user's followers tab, and restrict Alice from seeing that users 'Following' tab.
* Alice can see her own Followers and Following on her private or public profile. 

## User 2 (Celebrity): bob
* Upon log in, Bob is directed to the homepage, with a top navigation. 
* The top navigation bar includes a 'Logout' and a 'Profile' button. 
* If Bob decides to logout by clicking the 'Logout' button, he would be directed back to the login page. 
* If Bob clicks on his profile, she will see her basic information, including username and password, as well as his reviews, his posts, his followers, and his following. 
* Bob can update his personal information, write/edit/delete reviews and posts like Admin. 

## Anonymous
* An anonymous user is brought initially to homepage. There, of course, are options to log in and register, but anonymous users should have all of the following functionality when not logged in or registered:
* An anonymous user should also be able to search for movies, click the 'Details' button, and see the movie's personalized page. 
* An anonymous user can still see the 'Reviews' and 'Posts' tabs on the movie page. An anonymous user ca still click on the users who have posted/reviewed to navigate to that user's public profile. 
* However, both the 'Write A Review' and 'Write A Post' forms at the bottom of both tabs should be disabled. Instead, there is an extra button that prompts the user to login/register to carry out this functionality.