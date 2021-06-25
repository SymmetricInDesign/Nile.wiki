# Database Schema

## Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key, not null,    |
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed         |

A user: 
* has many sold products 
* has many reviews
* has one cart

## Products
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|name	     |       string	       |     not null               |
|details      |	    string	       |     not null               |
|seller_id	 |       string	       |     not null, foreign key, indexed               |
|price	     |      decimal(6,2)   |     not null               |
|category	 |       string	       |     not null               |
* A product has many reviews
* A product belongs to a user

## Carts
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|owner_id	     |       integer       |     not null, foreign key, indexed           |
|total_price   	 |       decimal (7,2)	   |     not null       |
|item_count     |	    integer	       |     not null       |
* A User has one cart
* A cart has many cart items

## Cart Items
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|cart_id           |   	integer	       |     not null, foreign key, indexed  |
|product_id	     |       integer       |     not null           |
|total_price   	 |       decimal (7,2)	   |     not null       |
|quantity    |	    integer	       |     not null               |
* a cart item belongs to a cart

## Reviews
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|author_id	     |       integer	       |     not null, foreign key, indexed               |
|product_id	 |       integer	       |     not null, foreign key, indexed               |
|rating      |	    decimal (2,1)	       |     not null               |
* a review belongs to a user
* a review belongs to a product
