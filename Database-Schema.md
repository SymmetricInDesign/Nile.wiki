# Database Schema

## Users
| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | primary key, not null,    |
| username        | string    | not null, unique, indexed |
| email           | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed         |

## Products
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|name	     |       string	       |     not null               |
|details      |	    string	       |     not null               |
|seller_id	 |       string	       |     not null               |
|price	     |      decimal(6,2)   |     not null               |
|category	 |       string	       |     not null               |

## Carts

## Reviews
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|author_id	     |       string	       |     not null               |
|product_id	 |       string	       |     not null               |
|rating      |	    decimal (2,1)	       |     not null               |
