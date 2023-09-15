Frontend Routes: 
- Landing Page: "/"
- Spots owned by current user: "/spots/current"
- Create a Spot: "/spots/new"
- Edit a Spot: "/spots/:spotId/edit"
- Single Spot: "/spots/:spotId"
- Review:"/spots/:spotId/reviews"
- Bookings of current user: "/bookings/current"


Backend Routes:

Auth Routes: '/api/auth'
- Authenticate:'/'
- Login: '/login'
- Logout: '/logout'
- Sign up: '/signup'
- Unauthorized:'/unauthorized'

User Routes: '/api/users'
- Login:'/'
- User:'/id'

Spots Routes: '/api/spots'
- All Spots:'/'
- Single Spot:'/:spotId'
- All Spots of Current User:'/current'
- All reviews for a single Spot:'/:spotId/reviews'
- Create a booking for a Spot: '/:spotId/bookings'
- Create images for a Spot: '/:spotId/images'
- Create a review for a Spot: '/:spotId/reviews'
- Create a Spot:'/'
- Edit a Spot:'/:spotId'
- Delete a Spot: '/:spotId'

Booking Routes: '/api/bookings'
- All Bookings of Current User:'/current'
- Edit a Booking:'/:bookingId'
- Delete a Booking:'/:bookingId'

Review Routes: '/api/reviews'
- Edit a Review:'/:reviewId'
- Delete a Review:'/:reviewId'

