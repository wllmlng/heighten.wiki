# HTML
* `GET / StaticPagesController#root`

# API Endpoints

## users
* `GET /api/users/:id` - returns user information and purchase history(show)
* `POST /api/users/` - user sign up 
## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## types
* `GET /api/products` - returns list of products from a specific category based on the type_id with controllers help
## products
* `GET /api/products/:productId` - returns specific item, price, description (and review bottom of the page)
## cart
* `GET /api/cart/:id` - individual users cart
* `PATCH /api/cart/:id` - update items in users cart
* `DELETE /api/cart/:id` - delete items in users cart
## reviews/scores
* `GET /api/products/:productId` - reviews of product will be below found below that specific product
* `POST /api/products/:productId` - post review on product page
* `PATCH /api/products/productId` - update reviews on product page owned by that users
* `DELETE /api/products/productId` - delete reviews on product page owned by that users
