## HTML
+ `GET /`-`StaticPagesContoller#root`

## API Endpoints
### users
+ `GET /api/users` - returns user favorites and purchases
+ `POST /api/users` - sign up

### session
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### listings
+ `GET /api/listings` - get all products
+ `GET /api/listings/:listingsId` - show product

### search
+ `GET /api/listings/search/:query` - show product

### reviews
+ `POST /api/reviews`- create a cart item
+ `GET /api/reviews` - get all cart items
+ `PUT /api/reviews/:id` - edit a cart item
+ `DELETE /api/reviews/:id` - delete a cart item

### carts
+ `POST /api/carts`- create a cart item
+ `GET /api/carts` - get all cart items
+ `PUT /api/carts/:id` - edit a cart item
+ `DELETE /api/carts/:id` - delete a cart item

### favorites
+ `POST /api/favorites`- create a cart item
+ `GET /api/favorites` - get all cart items
+ `DELETE /api/favorites/:id` - delete a cart item 

