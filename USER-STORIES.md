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
I can log out of my account and be redirected to a page displaying recent FauxTweets.
So that I can easily log out to keep my information secure.

# 1. Animes

### Anyone can see animes displayed from database on splash page .

"As a UNREGISTERED/UNAUTHORIZED USER, I want to BE ABLE TO SEE ALL AVAILABLE ANIMES ".
	> ROUTE (“/”)

### Anyone can get information about a specific anime.
"As a UNREGISTERED/UNAUTHORIZED USER, I want toCLICK ON A SPECIFIC ANIME, so that I can INDIVIDUAL DETAILS ON THAT ANIME".
	> ROUTE (“/animes/:animeId”)
	>anyone can do more research about a specific anime 

### Registered users can view add unlisted animes to spalsh page/(and maybe database).
"As a REGISTED USER, I want to   BE ABLE TO ADD UNLISTED ANIMES ".
> ROUTE (“/animes/add”)
>Allows users to add animes that aren’t listed in database
>would be displayed as UNLISTED ANIMES

### Registered users can edit unlisted animes to render on spalsh page
"As a REGISTED USER, I want to   BE ABLE TO EDIT ANIMES ON UNLISTED ANIMES ".
> ROUTE (“/animes/:animeId/edit”)
>Allows users to edit animes that aren’t listed in database
>would be displayed under UNLISTED ANIMES

### Registered users can delete unlisted animes .
"As a REGISTED USER, I want to   BE ABLE TO DELETE ANIMES ON UNLISTED ANIMES ".
> ROUTE (“/animes/:animeId/delete”)
>Allows users to delete animes that aren’t listed in database
>would be DELETED from UNLISTED ANIMES


### **OPTIONAL: All users can view a sampling of the most recent animes added to database on mainpage.
"As a UNREGISTERED/UNAUTHORIZED USER, I want to   BE ABLE TO SEE RECENTLY ADDED ANIMES)".
> ROUTE (“/”)
>Allows users to see animes that have just been released
>would be displayed as FEATURED ANIMES

