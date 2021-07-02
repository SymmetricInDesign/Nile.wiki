# Backend Routes

## HTML
* `GET` / `StaticPagesController#root` - renders the root component

## API ENDPOINTS
`users`
* `POST /api/users` - Sign Up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`categories`
* `GET /api/categories` - fetch all categories
* `GET /api/categories/:categoryId` - fetch a specific category

`cart items`
* `GET /api/users/:userId/cartItems` - fetch all of a user's cart items.
* `GET /api/users/:userId/cartItems/:cartItemId` - fetch a specific cart item
* `POST /api/users/:userId/cartItems` - add an item to the cart
* `PATCH /api/users/:userId/cartItems/:cartItemId` - update the cart item's quantity (if reduced to 0 will be deleted instead)
* `DELETE /api/users/:userId/cartItems/:cartItemId` - delete an item from the cart


`products`
* `GET /api/products` - get all products
* `GET /api/products/:productId` - get a specific product

`reviews`
* `GET /api/:productId/reviews` - get all reviews for a product
* `GET /api/:productId/reviews/:reviewId` - get a specific review for a product
* `POST /api/:productId/reviews` - create a review
* `PATCH /api/:productId/reviews/:reviewId` - update a specific review for a product
* `DELETE /api/:productId/reviews/:reviewId` - remove a specific review for a product