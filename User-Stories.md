# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Spots

### Create a Spot

* As a logged in user, I want to be able to create a Spot.
  * When I'm on the `/spots/new` page:
    * I can create a new Spot.

### Viewing Spots

* As a logged in or logged out user, I want to be able to view a selection of all the spots available to book.
  * When I'm on the `/` page:
    * I can view all spots.
     

### Updating Spots

* As a logged in user, I want to be able to edit my spots listing
  * When I'm on the `/spots/:spotId/edit` page:
      * So that I can make changes to any information regarding my spot.

### Deleting Spots

* As a logged in user, I want to be able to delete my spot.
  * When I'm on the `/spots/current` page:
    * I can click "Delete" to permanently delete a book from my cart.

## Bookings

### Create a Booking

* As a logged in user, I want to be able to book a spot.
  * When I'm on the `/spots/:spotId` page:
    * I can book a spot for certain days.

### Viewing my Bookings

* As a logged in user, I want to be able to view a selection of all the bookings I have made.
  * When I'm on the `/bookings/current` page:
    * I can view the bookings I've made.
     
### Updating Spots

* As a logged in user, I want to be able to edit my bookings.
  * When I'm on the `/bookings/current` page:
      * So that I can make changes to my bookings.

### Deleting Bookings

* As a logged in user, I want to be able to delete my bookings.
  * When I'm on the `/bookings/current` page:
    * I can click "Delete" to permanently delete a booking.

## Reviews

### Create Review

* As a logged in user, I want to be able to add a review for a spot.
  * When I'm on the `/spots/:spotId` page:
    * I can add a review for a spot.

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews for a spot.
  * When I'm on the `/spots/:spotId` page:
    * I can view the reviews for a spot.
     

### Updating Reviews

* As a logged in user , I want to be able to edit the reviews i made for a spot
  * When I'm on the `/spots/:spotId` page:
    * I can click "Edit" button to make permanent changes to my Review.


### Deleting Reviews

* As a logged in user , I want to be able to delete my reviews for a spot.
  * When I'm on the `/spots/:spotId` page:
    * I can click "Delete" to permanently delete a review for a spot.
