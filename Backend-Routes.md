# HTML

* `GET /` `StaticPagesController#root`

# API Endpoints

## users
* `GET /api/users/:id` - returns user page including recent orders
* `POST/api/users` - sign up

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## products 
* `GET /api/products/` - returns all products sorted by category
* `GET /api/products/:id` - returns individual product and its details

## cart_items
* `GET /api/cart_items` - returns all items in shopping cart
* `POST /api/cart_items` - creates a new cart item
* `PATCH /api/cart_items/:id` - updates a cart item
* `DELETE /api/cart_items/:id` - removes a cart item
