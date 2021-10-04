# Front End Routes

## User

### /login

This page displays a log-in form
* GET /user/login
* POST /user/login 

### /register

This page displays a signup form
* GET /user/register
* POST /user/register

## Restaurants

### /restaurants-Splash page 

This page displays 10 highest rated restaurants and their rating 
* GET / 

Gets a collection of ALL restaurants 
* GET /restaurants 

Gets a details of a specific restaurant 
* GET /restaurants/:restaurantId 

IF ADMIN (Demo)
* POST /restaurants
* DELETE /restaurants/:restaurantId

## Reviews 
### /restaurants/:id/reviews

This page displays individual restaurants with associated reviews and ratings, as well as a navigation bar with login/signup or logout buttons. Logged in users can view a specific restaurant’s reviews on this page, and can post reviews. The logged in owners of those reviews can update or delete them.

* GET /restaurants/:id/reviews/
* POST /restaurants/:id/reviews/
* PUT/PATCH /restaurants/:id/reviews/
* DELETE /restaurants/:id/reviews/


## LISTS

### /lists
This page displays a form with which a logged in user can craft a new List of favorite restaurants, as well as a navigation bar with login/signup or logout buttons.

* POST /list 
* PUT/PATCH /list
* DELETE /list


 
 
