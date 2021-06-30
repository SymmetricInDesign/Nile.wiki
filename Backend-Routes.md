# Backend Routes

##HTML
* `GET` / `StaticPagesController#root` - renders the root component

##API ENDPOINTS
`users`
* `POST /api/users` - Sign Up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`categories`
* `GET /api/categories` - fetch all categories
* `GET /api/categories/:id` - fetch a specific category

`cart`
* `GET /api/cart/:cartId` - get current user's cart (or guest's cart, if null session cart functionality is added)
* `PATCH /api/cart/:cartId` - update cart

`products`
* `GET /api/products` - get all products
* `GET /api/products/:productId` - get a specific product
* `POST /api/products` - list a product for sale
* `PATCH /api/products/productId` - update a specific product
* `DELETE /api/products/:productId` - unlist a specific product 

`reviews`
* `GET /api/:productId/reviews` - get all reviews for a product
* `GET /api/:productId/reviews/:reviewId` - get a specific review for a product
* `POST /api/:productId/reviews` - create a review
* `PATCH /api/:productId/reviews/:reviewId` - update a specific review for a product
* `DELETE /api/:productId/reviews/:reviewId` - remove a specific review for a product