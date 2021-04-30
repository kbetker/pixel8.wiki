# Backend routes

## /login
### Log in page

This page displays a log in form / about page if logged in

* GET from TABLE pixel_users (when logged in)
  * full_name to Full Name -> GET /api/pixel_users/:id/full_name
  * username to Username -> GET /api/pixel_users/:id/username
  * about to About -> GET /api/pixel_users/:id/about
  * (Stretch: Popularity, Followers, articles)

* POST and compare to TABLE pixel_users (when not logged in)
  * username -> POST /api/pixel_users/login/username
  * hashedPassword -> POST /api/pixel_users/login/password

***

## /signup
### Sign up page
* POST to TABLE pixel_users (when not logged in)
  * Full Name to: full_name -> POST /api/pixel_users/new
  * Username to: username -> POST /api/pixel_users/new
  * Email to: email -> POST /api/pixel_users/new
  * Password to: hashedPassword -> POST /api/pixel_users/new
  * Re-enter Password: check with Password 

***

## /articles
### Article page
* GET from TABLE pixel_stories, pixel_likes, pixel_comments, pixel_genres, pixel_categories
  * Article Title: -> GET /api/pixel_stories/:id/title
  * Article Picture: -> GET /api/pixel_stories/:id/image_url
  * Article body: -> GET /api/pixel_stories/:id/body
  * Likes: -> GET /api/pixel_stories/:id/:pixel_likes ??? Query
  * Comments: -> GET /api/pixel_stories/:id/:pixel_comments

**For logged in users**
  * Likes: -> POST /api/pixel_likes/:pixel_story_id/likes ??? 
  * Likes Undo: -> Delete /api/pixel_likes/:pixel_story_id/likes ???
  * Comments add: -> POST /api/pixel_stories/:id/pixel_comments/
  * Comments edit: -> PUT /api/pixel_stories/:id/pixel_comments/:id

***

## /
### Home Page
* GET from TABLE pixel_stories
  * Article Likes: -> GET /api/pixel_stories/:id/pixel_stories/query
  * Article Title: -> GET /api/pixel_stories/:id/title
  * Article Picture: -> GET /api/pixel_stories/:id/image_url
  * Article Summary: -> GET /api/pixel_stories/:id/summary
  * (Stretch: For logged in users, change feed by followed users and topics)

***

## /submit
### Article Submission Page
  * Article Title: -> POST /api/pixel_stories/new/title
  * Article Picture: -> POST /api/pixel_stories/new/image_url
  * Article Summary: -> POST /api/pixel_stories/new/summary