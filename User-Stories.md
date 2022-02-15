# User Stories

## Users

### Log In
* As an unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm not a logged in user, on the `/` page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the login form (frontend validation):
    * I would like the website to inform me that the credentials I passed in failed to pass the length validator by making the submit button disabled. So that I can try again without submitting the wrong credential format.
  * When my login credentials are incorrect (backend validation):
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.


### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm not a logged in user, on the `/accounts/signup` page:
    * I would like to be able to enter my email, full name, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form. So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form (frontend validation):
    * I would like the website to inform me that the credentials I passed in failed to pass the length validator by making the submit button disabled. So that I can try again without submitting the wrong credential format.
  * When I enter invalid data on the sign-up form (backend validation):
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.

### **Demo User**
 * As an unregistered and unauthorized user, I would like an easily accessible and clear button on the ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the ```/login``` pages:
    * I can click on a "Demo User" button to log me in and allow me access as a logged in user.

### Log Out 
* As a logged in user, I want to easily log out with a "logout" button in the drop down menu when I click on my user icon on the navigation bar.
* While on any page of the site, I can log out of my account and be redirected to the splash page asking me to log in again.

## Portfolio

### View Portfolio/Main Page
- When I'm on the ```/``` page:
  - As a logged in user, I want to be able to view my portfolio status and balance. I want to see a graph that shows me my net gain/loss since I made the account. I want to be able to search for stocks by their ticker. I want to be able to create a watchlist for stocks I'm interested in. 


### Buy/Sell Stock
- When I'm on the ```/stocks/<stock:id>``` page:
 - As a logged in user, I want to be able to view details of a specific stock that I am interested in buying or selling. I want to have a form that allows me to customize how many shares of a stock I want to buy/sell, and I want the application to prevent me from buying stock that is worth more than the balance of my purchasing power. 


### Add/Remove a stock from my lists
- When my list form is visible:
  - I would like to be able to easily search, add, and remove stocks from my list.
  - I would like to be able to edit the name of my list and delete my list. 
