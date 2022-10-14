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

## `reviews`
* GET `/api/reviews/current` - Get all Reviews of the Current User
* GET `/api/spots/:spotId/reviews` - Get all Reviews by a Spot's id
* POST `/api/spots/:spotId/reviews` - Create a Review for a Spot based on the Spot's id
* POST `/api/spots/` - Create a Spot
* POST `/api/reviews/:reviewId/images` - Add an Image to a Review based on the Review's id
* PUT `/api/reviews/:reviewId` - Edit a Review
* DELETE `/api/reviews/:reviewId` - Delete a Review

## `bookings`
* GET `/api/bookings/current` - Get all of the Current User's Bookings
* GET `/api/spots/:spotId/bookings` - Get all Bookings for a Spot based on the Spot's id
* POST `/api/spots/:spotId/bookings` - Create a Booking from a Spot based on the Spot's id
* GET `/api/spots/:spotId/reviews` - Get all Reviews by a Spot's id
* PUT `/api/bookings/:bookingId` - Edit a Booking
* DELETE `/api/bookings/:bookingId` - Delete a Booking

## `images`
* DELETE `/api/spot-images/:imageId` - Delete a Spot Image
* DELETE `/api/review-images/:imageId` - Delete a Review Image


