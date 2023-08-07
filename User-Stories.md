# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/register` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/register` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.
      * So that I can easily log out to keep my information secure.

## Products

### Create Product Listings

* As a logged in user, I want to be able to create a new product listing.
  * When I click on the 'Add a product' button on the top left corner:
    * I can enter a product name, details, price, and image and become the seller of that product.
      * So that I can sell items of my choice.

### Viewing Single Products

* As a user, I want to be able view individual product details.
  * When I click on the product listing:
    * I am directed to the product page displaying the product details.
      * So that I can view specifics of the product.

### Viewing Products

* As a user, I want to be able to view all available products.
  * When I'm on the landing page:
    * I can view all products and categories of products.
      * So that I can see all products I wish to purchase.

### Updating Products

* As a logged in user and seller of the product, I want to be able to edit my product details.
  * When I click on my product listing:
    * I can click "Edit Product" to open a form and make changes to the current product.
      * So that I can fix any errors or update information for my product.

### Deleting Products

* As a logged in user and selling of the product, I want to be able to delete my product.
  * When I click on my product listing:
    * I can click "Remove Product" to open a confirm delete modal, then permanently delete my product listing.
      * So that I can remove any unwanted listings.

## Reviews

### Create Reviews

* As a logged in user and buyer of the product, I want to be able to create reviews for the individual product.
  * When I'm on the product listing, I scroll down to a review form:
    * I can enter a review, start rating, and image.
      * So that I can create new reviews for the seller and future buyers.

### Viewing Reviews

* As a user, I want to be able to view reviews left on a product.
  * When I'm on the product listing, I scroll down to a reviews container:
    * I can view a review section with all of the reviews ordered of my choosing.
      * So that I can view reviews.

### Updating Reviews

* As a logged in user and a creator of the review, I want to be able to edit the review I left.
  * When I click on the 'Edit' button next to the review title:
    * I can view a form and edit the review description, rating, or image.
      * So that I can fix any errors or update information for my review.

### Deleting Reviews

* As a logged in user and a creator of the review, I want to be able to delete any reviews I left.
  * When I click on the 'Delete' button next to the review title:
    * I can confirm through a delete modal, then permanently delete my review.
      * So that I can remove any unwanted reviews.