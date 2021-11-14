# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user's trail reviews
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `trails`
+ `GET /api/trails` - returns a list of trails (filtered by `data`/`params`)
+ `GET /api/trails/:id` - returns a specific trail

### `parks`
+ `GET /api/parks` - returns a list of parks (filtered by `data`/`params`)
+ `GET /api/parks/:id` - returns a specific park
+ `GET /api/parks/:id/trails` - returns a list of trails for a given park

### `reviews`
+ `GET /api/trails/:id/reveiws` - returns reviews for a given trail
+ `GET /api/users/:id/reviews` - returns reviews by a given user
+ `POST /api/trails/:id/reviews` - creates a review
+ `PATCH /api/trails/:id/reviews/:id` - edit a review
+ `DELETE /api/trails/:id/reviews/:id` - remove a review