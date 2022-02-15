## `Splash Page`
This page displays the splash page.
* `GET /`
* This page will show when a user isn't logged in
## `Log in page`
This page displays a log in form.
* `GET /login`
* `POST /login`

## `Register`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `Personal Portfolio Page`
This page displays the session user's portfolio and a graph of their net gain.
The post route allows the user to add stock to a list.
* `GET /` 
* `POST /list/:listId`

# `Stock Information Page`
This page displays important information about a stock and also a form to buy or sell the described stock.
* `GET /stocks/:ticker`
* `POST /stocks/:ticker`