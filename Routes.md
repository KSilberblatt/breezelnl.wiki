# Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `spots`
* `GET /api/spots` - returns the spot information for the Spot Search feature
* `GET /api/spots/:id` - returns single spot
### `reviews` 
* `POST /api/reviews` - posts a review
* `PATCH /api/reviews` - edits a review
* `DELETE /api/reviews` - deletes a review
Note: reviews does not include a GET route because we will have these routes render the api/spots/show.json.jbuilder view.
___________

## Frontend Routes

* `/login`
* `/signup`
* `/feed` - chirp feed, homepage
* `/spots/:spotId` - spot profile
* `/review/new` - create a review
* `/review/:reviewId` - review show
* `/review/:reviewId/edit` - update a review