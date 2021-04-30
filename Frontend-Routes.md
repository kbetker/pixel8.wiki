# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/articles`

This page displays an article, includes view count, likes, comments, and article genre, has a navigation bar with login/signup or logout buttons. Each
article has an edit and delete button _if it belongs to the currently logged in user_. Logged in users can like articles and submit comments.

* `GET /articles/:id/`
* `POST /articles/:id/comments`
* `PUT /articles/:id/comments/:id`
* `DELETE /articles/:id/comments/:id`
* `POST /articles/:id/likes`
* `DELETE /articles/:id/likes`

## `/`

Displays a page of Featured articles, navigation bar for "About" page, login/signup or logout buttons. Banner containing author's name and follower count above navigation bar. Section below Navbar for trending articles. Sidebar with links to topics so users can view all articles related to those topics, main content placed to the left of the sidebar. Link for submit article if user is logged in, placed inside of nav bar.
* `GET /` `(Not logged in)`
* `GET /:id` `(logged in)`

## `/submit`

This page displays a form for creating a new article, includes a navigation bar with login/signup or logout buttons.

* `GET /submit`
* `POST /submit`
* `PUT /submit/:id`
* `DELETE /submit/:id`

## `/about`

This page displays information about the functionality of the site as well as its creators
* `GET /about`