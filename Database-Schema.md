![dbschema](https://user-images.githubusercontent.com/73143747/177434380-46899bae-6bbd-43df-8786-fe506b0b0b5f.png)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username | string(20) | not null |
| email | email | not null, unique |
| hashedPassword | string | not null, BINARY |
| createdAt | date | not null |
| updatedAt | date | not null |

## `products`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string(100) | not null |
| description | textarea | not null | 
| category | string(100) | not null | 
| price | float | not null | 
| img_one | string(2000) |
| img_two | string(2000) |
| img_three | string(2000) | 
| img_four | string(2000) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| rating | integer | not null |
| body | textarea | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

* `user_id` references `Users` table
* `product_id` references `Products` table


## `orders`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key |
| product_id | integer | not null, foreign key |
| num_of_product | int |
| instructions | string(200) | null |
| createdAt | date | not null |
| updatedAt | date | not null |


* `user_id` references `Users` table
* `product_id` references `Products` table

