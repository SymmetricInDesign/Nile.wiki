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
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|owner_id	     |       integer       |     not null           |
|total_price   	 |       decimal (7,2)	   |     not null       |
|item_count     |	    integer	       |     not null       |

## Cart Items
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|product_id	     |       integer       |     not null           |
|total_price   	 |       decimal (7,2)	   |     not null       |
|quantity    |	    integer	       |     not null               |

## Reviews
|column name	 |       data type     |  	details             |
|-------------|---------------------|---------------------------|
|id           |   	integer	       |     not null, primary key  |
|author_id	     |       integer	       |     not null               |
|product_id	 |       integer	       |     not null               |
|rating      |	    decimal (2,1)	       |     not null               |
