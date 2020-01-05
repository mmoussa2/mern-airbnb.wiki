

# 1- users:
 * GET /api/users 
 * POST /api/users - sign up

# 2- session:
 * POST /api/session - log in
 * DELETE /api/session - log out

# 3- properties:
 * GET /api/properties - returns all properties
 * GET /api/properties/:id - returns property
 * POST /api/properties - creates a property
 * PATCH /api/properties/:id - edit a property
 * DELETE /api/properties/:id - remove a property

# 4- images:
 * GET /api/images - returns relevant images (filtered by data/params)
 * GET /api/images/:id - returns image 
 * POST /api/images - creates an image
 * PATCH /api/images/:id - edit image
 * DELETE /api/images/:id - remove an image

# 4- booking:
 * GET /api/bookings/ - returns relevant bookings (filtered by data/params)
 * GET /api/bookings/:id - returns a booking 
 * POST /api/bookings - creates a booking
 * PATCH /api/bookings/:id - edit booking
 * DELETE /api/bookings/:id - cancel a booking

# 4- booking:
 * GET /api/transactions/ - returns relevant transactions (filtered by data/params)
 * GET /api/transactions/:id - returns a transaction 
 * POST /api/transactions - creates a transaction
 * PATCH /api/transactions/:id - edit/cancel transaction


# 5- comments:
 * POST /api/properties/:property_id/comments
 * DELETE /api/properties/:property_id/comments

# 6- likes:
 * POST /api/images/:image_id/likes - like an image
 * DELETE /api/images/:image_id/likes - unlike an image