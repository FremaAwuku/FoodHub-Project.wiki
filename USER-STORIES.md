# Users

#Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the sign-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.


# Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the /login page:
I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the lob-up form.
So that I can seamlessly access the site's functionality
When I enter invalid data on the log-up form:
I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

# Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
When I'm on either the /signup or /login pages:
I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.

# Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
So that I can easily log out to keep my information secure.

# 1. Restaurants

### Anyone can see restaurants displayed from database on splash page .

"As a UNREGISTERED/UNAUTHORIZED USER, I want to BE ABLE TO SEE ALL AVAILABLE Restaurants ".
	> ROUTE (“/”)

### Anyone can get information about a specific restaurant.
"As a UNREGISTERED/UNAUTHORIZED USER, I want to CLICK ON A SPECIFIC RESTAURANT, so that I can INDIVIDUAL DETAILS ON THAT restaurant".
	> ROUTE (“/restaurants/:restaurantId”)
	>anyone can do more research about a specific restaurant 

### Registered users can view add unlisted restaurants to spalsh page/(and maybe database).
"As a REGISTED USER, I want to   BE ABLE TO ADD UNLISTED ANIMES ".
> ROUTE (“/restaurant/add”)
>Allows users to add restaurants that aren’t listed in database
>would be displayed as UNLISTED restaurants

### Registered users can edit unlisted restaurants to render on spalsh page
"As a REGISTED USER, I want to   BE ABLE TO EDIT restaurants ON UNLISTED ANIMES ".
> ROUTE (“/restaurants/:restaurantid/edit”)
>Allows users to edit restaurants that aren’t listed in database
>would be displayed under UNLISTED restaurants

### Registered users can delete unlisted restaurants .
"As a REGISTED USER, I want to   BE ABLE TO DELETE restaurants ON UNLISTED restaurants".
> ROUTE (“/restaurants/:restaurantId/delete”)
>Allows users to delete restaurants that aren’t listed in database
>would be DELETED from UNLISTED restaurants


# 2. List

### Logged in users can delete to their visited or haven't yet  restaurants list.
"As a user, I want to Delete a restaurant from my list, so that I can keep track of the restaurants I've visited or haven't yet".
	> ROUTE (“/list/:userId/edit”)

### Logged in users can edit their restaurants list.
"As a user, I want to Edit restaurants  from my list, so that I can keep track of the restaurants I've visited or haven't yet.".
	> ROUTE (“/list/:userId/edit”)


# 4. Reviews/Rating 

### All users can click on restaurants to view a list of all reviews/ratings.
"As a (USER), I want to (VIEW), so that I can (VIEW THE REVIEWS AND RATINGS FOR THAT restaurants AND FORM AN OPINION ON WHETHER OR NOT I’D LIKE TO EATE THERE.)".
	> ROUTE (“/reviews/:restaurantId”)

### Logged in users can add reviews/ratings to their restaurants.
"As a (REGISTERED USER), I want to (ADD REVIEWS AND RATINGS), so that I can (SHARE MY OPINIONS REGARDING SPECIFIC restaurants ON A PUBLIC FORUM AND KEEP TRACK OF MY LIKES AND DISLIKES)".
> ROUTE (“/reviews/:restaurantId/add”)

### **When a logged in user reviews/rates an anime, that rating affects the restaurant's overall rating
"As a (REGISTERED USER), I want to (RATE AND REVIEW restaurants), so that I can (INFLUENCE PUBLIC OPINION ABOUT THAT restaurant AND HAVE MY OPINION REGARDING THAT restaurant HEARD)".
> ROUTE (same as add reviews/ratings)



