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
    * I can log out of my account and be redirected to a page displaying the home page.
      * So that I can easily log out to keep my information secure.

## Reviews

### Create Reviews

* As a logged in user, I want to be able to post new reviews.
  * When I'm on the `/products/:productId/reviews/` page:
    * I can write and submit a new Review.
      * So that I can share my thoughts about the product

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Review.
  * When I'm on the `/products/:productId` page:
    * I can view the ten most recently posted Reviews.
      * So that I can read and interact with the thoughts about the product to anyone visiting that product's page.

### Updating Reviews

* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review anywhere that review appears.
  * When I'm on the `/reviews`, or `/product/:productId` pages:
    * I can click "Edit" to make permanent changes to reviews I have posted.
      * So that I can fix any errors I make in my reviews.

### Deleting Reviews

* As a logged in user, I want to be able to delete my review by clicking a Delete button associated with the review anywhere that review appears.
  * When I'm on the `/reviews`, or `/products/:productId` pages:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Products

### Creating Product Listings

* As a logged in user, I want to be able to delete my review by clicking a Delete button associated with the review anywhere that review appears.
  * When I'm on the `/reviews`, or `/products/:productId` pages:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

### Viewing Product Listings
 * As a logged in _or_ logged out user, I want to be able to view a selection of products.
 * When I navigate to the '/' page:
  ** I will be greeted with a page full of products.
  ** When I click on a products:
    ** I will be navigated to '/products/:productId' which will lead me to a page specifically for the product
      ** The product page will include the product's name, description, price, pictures of the product, reviews.

### Updating Product Listings
 * As a logged in user, I want to be able to make updates to product listings.
   * When I navigate to '/products/:productId'; there will be an option to update the product listing.
   * Upon clicking the update button: 
     * I will be redirected to a form which I will be able to update the product listing.

### Deleting Product Listings
 * As a logged in user, I want to be able to delete product listings.
   * When I navigate to '/products/:productId'; there will be an option to delete the product listing.
   * Upon clicking the delete button:
     * A modal will appear confirming if I really want to delete the product listing.
       * Upon confirmation, the product will be deleted.
       * Upon cancellation, the modal will close. 