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

* has many cart items
* has many reviews

## Products
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|name	     |       string	       |     not null               |
|details      |	    string	       |     not null               |
|price	     |      decimal(6,2)   |     not null               |
|category_id	 |       integer	       |     not null, foreign key, indexed               |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* has many reviews
* belongs to a category

## Categories
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|name	     |       string	       |     not null               |
|details      |	    string	       |     not null               |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* has many items

## Cart Items
|column name	 |       data type       |  	          details                |
|----------------|-----------------------|---------------------------------------|
|    id        |   	integer	         |     not null, primary key             |
|  user_id      |   	integer	         |     not null, foreign key, indexed    |
|  product_id  |       integer           |     not null, foreign key, indexed    |
|  quantity    |	    integer	 |     not null                          |
| created_at      | datetime             |          not null                     |
| updated_at      | datetime             |          not null                     |
* belongs to a user
* belongs to a product

## Reviews
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|author_id	     |       integer	       |     not null, foreign key, indexed               |
|product_id	 |       integer	       |     not null, foreign key, indexed               |
|title      |	    string	       |                         |
|body      |	    string	       |                         |
|rating      |	    decimal (2,1)	       |                   |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* belongs to a user
* belongs to a product
