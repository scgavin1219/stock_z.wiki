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

### products
+ `GET /api/product` - get all products
+ `GET /api/product/:productId` - show product


### carts
+ `POST /api/cart`- create a cart item
+ `GET /api/cart` - get all cart items
+ `PUT /api/cart/:productId` - edit a cart item
+ `DELETE /api/car/:productId` - delete a cart item
