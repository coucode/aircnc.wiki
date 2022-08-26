# Feature List
The following features will be implemented in this project. 

## User Authentication
* New users can create an account with their first name, last name, email address, username, and password. Upon submitting the signup form with invalid data, the user will be informed of the validations they did not pass and asked to resubmit. 
* New users without an account can log in as a demo user
* Existing users can log into their account and view their current spots/listings or create a new listing. 
* Only logged in users can access certain features, such as creating/updating/deleting a spot/listing, creating/deleting a review.
* Users can log out at any time and are redirected to the splash page.

## Spots/Listings
* Aircnc is a platform for viewing rental properties and their reviews. Other functionality such as booking and images will be added in the future.
* On the splash page for Aircnc, new or existing users are able to view all available spots/listings currently on the website. 
* Existing users have the ability to create a new listing by filling out a form with the address, city, state, country, latitude, longitude, the name, description, price, and a preview image for the spot/listing. If the user fails to provide any of this information or provides an incorrect format, they will be informed and asked to resubmit.
* Existing users can navigate to a page to view all of their spots/listings.
* The owner of a spot/listing can use the edit or delete button to modify their spot/listing.
* New or existing users can click on a spot to view detailed information about it, such as the name, description, average rating, number of reviews, owner name, and reviews if there are any available.

## Reviews
* When a new or existing user views a spot/listing's details, a section is included that shows reviews. If no reviews are available, a message will indicate as such.
* If the user is not the owner of the location, they will be able to add a review to the spot/listing. The create review button only appears if a the user does not have an existing review.
* A user will be able to delete their own review by clicking the delete review button. This button only appears for the user that wrote the review.