# User/Account
- ```POST``` ```/users/signup```
  - Create a new user
- ```POST``` ```/session```
  - Authenticate a user and logs them in 
- ```DELETE``` ```/session```
  - Logs out a user
- ```GET``` ```/users/<user:id>```
  - Get public information about a user (user's lists, stocks, portfolio balance)
- ```POST``` ```/users/<user:id>/<stock:id>```
  - Used to buy/sell stock
- ```GET``` ```/users/<user:id>/<stock:id>```
  - Get how much a user owns of a specific stock

# Stocks
- ```GET``` ```/stocks/<stock:id>```
  - Used to get stock information

# Lists
- ```POST``` ```/lists```
  - This will be used to create a list
- ```GET``` ```/lists/<user:id>```
  - Used to get a users lists
- ```DELETE``` ```/lists/<list:id>```
  - Delete a list you already created- ```POST``` ```/comments/new```
- ```POST``` ```/lists/<stock:id>```
  - Adds a stock to your list
