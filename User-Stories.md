**User Authentication:**

_Sign Up_
- As a new user on the site, I want to be able to sign up to become a user on the site. 
- When I'm on the /signup page:
  - I would like to enter my information on the website's sign up form and choose a username and password.
  - This is to access the site's full functionality 
- When I enter bad data during sign-up:
  - I would like the site to alert me of which fields contained errors/incorrect data.
  - I would like the site to keep my data (except passwords) so that I may re-enter valid data.

_Log in_
- I want to be able to log into the site via credentials made on the sign up page via a log-in form.
 - When I'm on the /login page:
   - I would like to enter my credentials on a login form.
- When I enter invalid data on the log-up form:
  - I would like the site to alert me of which fields contained errors/invalid data

_Demo User_
- As a new user on the site, I would like a button to simulate the sign up process to allow me to view the functionality and features of the site without an account.

_Log Out_
- As an authenticated user, I want to have the ability to log out using a button in the menu on the navigation bar.

**Business:**

_Create Business:_

- As a logged in user, I want to be able to create a new business on the website. Information such as business name/phone number/website/location will be available for users to input.

_View Businesses:_

- While on the /business/business_id page, I want to be able to see any amenities and reviews on the business page. I want to see the available services/food along with business name/phone number/website/location/open/close times.

_Update Business:_

- I want to be able to update the business information such as the business name/phone number/website/location.
- Only a user who owns the business will see the update functionality on the /business/business_id page.

_Delete Business:_

- I want to be able to delete the business from the website from the /business/business_id page.
- Only a user who owns the business will see the delete functionality on the /business/business_id page.

**Reviews:**

_Create Review:_
- As an authenticated user, I want to be able to post a review on a business.
- While on the /business_id/new-review page, I want to be able to give a rating and review of the business 

_Viewing Reviews:_
- Any user (logged in or unauthenticated) can view a business's reviews on the /business_id or business details page. 

_Updating Reviews:_
- As the author of a review, I want to be able to update my review of a business from the /business_id/review_id page. 
- As a user who did not write the review, I want to hide the update form. 

_Deleting Reviews:_
- As the author of a review I want to be able to delete my review of a business from the /business_id/review_id page 
- As a user who did not write the review, I want to hide the delete functionality. 

**Menu Items**

_Create Menu Item:_

- Logged-in and authenticated users will have the ability to create a menu item for their business listing

_Read Menu Item:_

- Any user will be able to view the available menu items of any business, no need to be logged in

_Delete Item:_

- I want to be able to delete the menu items from the business from the /business/business_id page.
- Only a user who owns the business will see the delete for a menu item on the /business/business_id page.
