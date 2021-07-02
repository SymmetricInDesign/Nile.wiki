# Database Schema

## Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key, not null,    |
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed         |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* has many sold products 
* has many reviews
* has one cart

## Products
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|name	     |       string	       |     not null               |
|details      |	    string	       |     not null               |
|seller_id	 |       integer       |     not null, foreign key, indexed               |
|price	     |      decimal(6,2)   |     not null               |
|category	 |       string	       |     not null               |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* has many reviews
* belongs to a user

## Carts
|column name	  |      data type      |  	        details                |
|-----------------|---------------------|--------------------------------------|
|  id             |   	integer	        |     not null, primary key            |
|  owner_id	  |     integer         |     not null, foreign key, indexed   |
| created_at      |    datetime         | not null                             |
| updated_at      |    datetime         | not null                             |

* has one owner
* has many cart items

## Cart Items
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|cart_id           |   	integer	       |     not null, foreign key, indexed  |
|product_id	     |       integer       |     not null           |
|total_price   	 |       decimal (7,2)	   |     not null       |
|quantity    |	    integer	       |     not null               |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* belongs to a cart

## Reviews
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|author_id	     |       integer	       |     not null, foreign key, indexed               |
|product_id	 |       integer	       |     not null, foreign key, indexed               |
|rating      |	    decimal (2,1)	       |     not null               |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* belongs to a user
* belongs to a product
