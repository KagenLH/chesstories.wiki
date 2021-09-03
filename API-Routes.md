#### Note on the format of the routes
All API routes in the application are prefixed with `/api` and it can be assumed on all of the routes that follow that this should be prepended to the route in question. Each route may return different types of information when the request is successful, but all failed requests will be answered with an object containing an array of errors. This can always be assumed to be the case for failed requests.

# API Routes
## Authentication Routes

### `GET /auth`
Checks whether the source of the request is authenticated, returns an object representing the current user if so.

### `POST /auth/credential`
Receives a request in JSON format and checks if the given credential matches any email or username, and if so sends back the associated email AND username.

### `POST /auth/login`
Receives a request with a login form and creates a session cookie for the user if the credential and password are valid.

### `GET /auth/logout`
Removes the session cookie from the request, if there is any.

### `POST /auth/signup`
Receives a request with a signup form, and creates a new user with the provided values if the provided values are correct and the username and email are available. Also sets a session cookie on the request with the newly created user.

## User Routes

### `GET /users/<int:id>`
Returns an object representing the user with an ID that matches the ID parameter from the request.

## Collection Routes
### `GET /collections`
Returns an object containing a list of all collections from the database, formatted like so:
```js
{
    collections: [<all collections here represented as objects>]
}
```

### `GET /collections/<int:id>`
Returns an object representing the collection with an ID that matches the ID parameter from the request.

### `POST /collections`
Receives a request with a form and creates a new collection with the provided values given that the provided values pass all validations. Response with an object representing the new collection.

### `PUT /collections/<int:id>`
Receives a request with a form and edits the collection with the ID matching the ID from the request with the provided values given that the provided values pass all validations. Responds with an object representing the updated collection.

### `PATCH /collections/<int:id>/banner`
Receives a request with a banner image file and attempts to upload that file to the AWS S3 bucket and update the associated collection with the new banner_url. Responds with an object representing the updated collection.

### `DELETE /collections/<int:id>`
Deletes the collection with ID matching the ID from the request, given that the user making the request owns the collection. Returns a success message string if the deletion was successful.

### `GET /collections/<int:id>/games/<int:game_num>`
Returns the game belonging to the collection with ID from the request with a number matching the game_num from the request.

## Game Routes
### `POST /games`
Receives a request containing a PGN file and a collection_id, then validates and standardizes the PGN file. If the PGN file is valid, a game will be created belonging to the collection with the given collection_id. Returns an object representing the newly created game.

### `PATCH /games/<int:id>/number`
Receives a request containing the direction to shift the game. If the direction is "down" it will swap the numbers of the game with the ID from the request and the game in the same collection with a number one higher than it, given that the game is not already at the bottom of the list. If the direction is "up" it will swap with the game with a number one lower than it, given that the game is not already at the top of the list. Returns an object representing the collection that the game belongs to.

### `DELETE /games/<int:id>`
Deletes the game with the ID matching the ID from the request parameter, given that the user sending the request owns the game that they are trying to delete.