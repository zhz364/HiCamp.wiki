## `users`
| column name 	|  data type 	|        details        	|
|-------------	|------------	|:---------------------:	|
| id            | integer    	| not null, primary key  	|
| first_name    | string     	| not null               	|
| last_name     | string     	| not null               	|
| username      | string     	| not null, index, unique               	|
| email         | string     	| not null, indexed, unique 	|
| zip           | integer     	| not null	                |
| session_token | string     	| not null, indexed, unique     	|
| password_digst| string     	| not null               	|
| created_at    | datetime   	| not null               	|
| updated_at    | datetime   	| not null               	|
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `spots`
| column name 	|  data type 	|        details        	|
|-------------	|------------	|:---------------------:	|
| id          	| integer    	| not null, primary key 	|
| title        	| string     	| not null, unique      	|
| host_id       | integer    	| not null, indexed      	|
| price       	| integer    	| not null, indexed             |
| address     	| text       	| not null              	|
| type        	| string     	| not null, indexed       	|
| image_url   	| string     	| not null              	|
| description 	| text       	|                       	|
| longitude   	| float      	| not null              	|
| latitude    	| float      	| not null              	|
| capacity    	| integer    	| not null              	|
| created_at  	| datetime   	| not null              	|
| updated_at  	| datetime   	| not null              	|
* index on `price`, price per night  
* index on `type`, type of the spot (will only be either camping, glamping, or RV_sites)

## `bookings`
| column name     	|  data type 	|        details        	|
|-----------------	|------------	|:---------------------:	|
| id              	| integer    	| not null, primary key 	|
| user_id         	| integer    	| not null, index       	|
| spot_id         	| integer    	| not null, index       	|
| checkin_date    	| string     	| not null              	|
| check_out_date  	| string     	| not null              	|
| number_of_guest 	| integer    	| not null              	|
| total_price 	        | float   	| not null              	|
| created_at      	| datetime   	| not null              	|
| updated_at      	| datetime   	| not null              	|
* `user_id` references users, index on `user_id`
* `spot_id` references spots, index on `spot_id`

## `reviews`
| column name 	|  data type 	|        details        	|
|-------------	|------------	|:---------------------:	|
| id          	| integer    	| not null, primary key 	|
| user_id     	| integer    	|    not null, index    	|
| spot_id     	| integer    	|    not null, index    	|
| body        	| text       	|        not null       	|
| rating      	| integer    	|        not null       	|
| created_at  	| datetime   	|        not null       	|
| updated_at  	| datetime   	|        not null       	|
* `user_id` references users, index on `user_id`
* `spot_id` references spots, index on `spot_id`
