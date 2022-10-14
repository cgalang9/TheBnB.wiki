`# Backend Routes

## HTML
* GET / - StaticPagesController#root

## API Endpoints

## `session`
* GET `/api/session` - Get the Current User
* POST `/api/session` - Log In a User

## `users`
* POST `/api/users` - Sign Up a User

## `spots`
* GET `/api/spots` - Get all Spots
* GET `/api/spots/current` - Get all Spots owned by the Current User
* GET `/api/spots/:spotId` - Get details of a Spot from an id
* POST `/api/spots/` - Create a Spot
* POST `/api/spots/:spotId/images` - Add an Image to a Spot based on the Spot's id
* PUT `/api/spots/:spotId` - Edit a Spot
* DELETE `/api/spots/:spotId` - Delete a Spot

