## Introduction 
With so many movies being released everyday, it has become increasingly difficult to find a movie you like. The whole process can be somewhat overwhelming. Have you ever spent more time looking for a movie to watch rather than actually watching one? People tend to watch a handful of trailers blindly, hoping to find a movie they will like, but this is not always a successful endeavor. Sometimes the constant promotion of a movie  by corporate businesses can hinder one’s ability to tell if they actually would like a movie or not.  

## Purpose statement 
My partner and I propose a solution to this problem by providing a web application to which helps users narrow down their choices, and make the process more efficient. One effective way to make it easier would be to support communication between users, where users are given the ability to review movies and other users are able see these reviews and potentially write their own. Users with similar tastes could follow each other in order to further speed up the process. Sometimes, the continuous promotion material of a movie by corporate businesses can hinder one’s ability to tell if they actually would like a movie or not. It is far more reliable to trust the review of people who share similar tastes. We also thought it would be exciting to provide a space for actors to post about their upcoming, current, and previous movies. This would provide a more intimate relationship between fans (normal users) and celebrity users. Reviewers would have the ability to follow both other reviewers and celebrities, and vice versa. 

## Chosen API
For our project we will be using The Movie Database (TMDb) found in programmable web TMDb. The TMDb API has great documentation here.

## Domain Objects
Our web application will have at least three domain objects: Movies, Reviews, Posts. All users will be able to query the API for movies. Reviewers will be able to review movies, but not post about them. The posting functionality will be given to Celebrities (or Actors), who will post about the movies they have been in. Celebrities can also review movies if they wish to.

## Domain Users
The application will have at least three user objects: Admin, Reviewers, and Celebrities. We will also account for Anonymous Users who are not logged in/registered users of the web application.

(At least) Three goals “Reviewers” could accomplish using our website:
1.	Search movies in the database and navigate to the details page
2.	Follow other Reviewers or Celebrities
3.	Write, edit, delete reviews about movies, given the movie a rating out of 5
4.	View other posts and reviews 

(At least) Three goals “Celebrities” could accomplish using our website:
1.	Search movies in the database and navigate to the details page
2.	Follow other Celebrities or Reviewers
3.	Write, edit, delete posts about their upcoming movies, either a text, photo or video.
4.	View other posts and reviews 

(At least) Three goals “Admin Users” could accomplish using our website:
1.	Perform the CRUD operations on users, posts, and reviews.
2.	Search movies in the database and navigate to the details page
3.	Write, edit, delete posts OR reviews, as well as look at other users’ reviews and posts

(At least) Three goals “Anonymous Users” could accomplish using our website:
1.	Search movies in the database and navigate to the details page
2.	SEE (not write) reviews and posts from logged in users
3.	Get an idea of whether or not they want to register as a user

(At least) Two possible relations a “Reviewer” could have include:
1.	Follow another “Reviewer” or “Celebrity”
2.	View a “Celebrity” post about a particular movie,  and navigate to their public profile

(At least) Two possible relations a “Celebrity” could have include:
1.	Follow another “Reviewer” or “Celebrity”
2.	View a “Reviewer” review about a movie they were perhaps in, and navigate to their public profile

(At least) Two possible relations an “Admin User” could have include:
1.	Create, delete, update “Reviewer”
2.	Create, delete, update “Celebrity”
3.	View a “Reviewer’s” review or a “Celebrity’s” and navigate to their public profile

(At least) Two possible relations a “Anonymous User” could have include:
1.	View a “Reviewer” review about a movie they were perhaps in, and navigate to their public profile
2.	View a “Celebrity” review about a movie they were perhaps in, and navigate to their public profile

(At least) Two possible relations a “Reviewer” could have with domain objects include:
1.	Create, update, and delete a “review” and publish it to a particular movie details page and their profile page
2.	Searches “movies” to find movies to review, look at another Reviewer’s “reviews”, or to see Celebrity “posts” about movies

(At least) Two possible relations a “Celebrity” could have with domain objects include:
1.	Create, update, and delete a “post” and publish it to a particular movie details page and their profile page
2.	Create, update, and delete a “review” and publish it to a particular movie details page and their profile page
3.	Searches “movies” to find movies to review, look at Reviewer’s “reviews”, or to see other Celebrity “posts” about movies

(At least) Two possible relations an “Admin User” could have with domain objects include:
1.	Create, update, and delete a “post” and publish it to a particular movie details page and their profile page
2.	Create, update, and delete a “review” and publish it to a particular movie details page and their profile page
3.	Searches “movies” to find movies to review, look at Reviewer’s “reviews”, or to see other Celebrity “posts” about movies
4.	Create, update, and delete the “posts” and “reviews” of “Reviewers”and “Celebrities”


(At least) Two possible relations a “Anonymous User” could have with domain objects include:
1.	Searches “movies” in database 
2.	Find “reviews” and “posts” about a particular movie 

## Domain to domain relationships:
1.	A Movie has 0-many Reviews 
2.	A Movie has 0-many Posts 
3.	A Reviewer has 0-many Reviews 
4.	A Celebrity has 0-many Posts, Reviews 
5.	An Admin has 0-many Posts, Reviews
6.	A Reviewer, Admin, Celebrity have 0-many Followers, Following 
7.      A Reviewer, Celebrity, Admin reviews many movies and a movie is reviewed by many Reviewers, Celebrities, Admins
8.      A Celebrity, Admin posts about many movies and a movie is posted about by many Celebrities, Admins