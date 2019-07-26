# HTML
  * GET / StaticPagesController#root
# API Endpoints
USERS 
 * Post/api/users = sign up 
SESSION
 * Post/api/session = log in 
 * Delete/api/session = log out
SURFSPOTS
 * GET/api/surfspots = returns index of all surfspots 
 * GET/api/surfspots/:id = returns the listings show page 
 * POST/api/surfspots = creates a new surfspot listing
 * PATCH/api/surfspots/:id = edits a surfspot listing 
 * DELETE/api/surspots/:id = deletes surfspot listing 
BOOKINGS
 * POST/api/surfspots/:surfspotId/bookings = creates new booking, nested 
 * DELETE/api/bookings/:id = deletes booking 
 * GET/api/bookings/:id = gets one booking 
REVIEWS
 * POST/api/surfspots/:surfspotId/reviews = create new review, nested
 * GET/api/surfspots/:surfspotId/reviews = gets all reviews, nested
 * DELETE/api/reviews/:id
 * PATCH/api/reviews/:id
