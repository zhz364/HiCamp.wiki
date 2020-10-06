## users
| column name 	|  data type 	|        details        	|
|---------------|------------	|-----------------------:	|
| id            | integer    	| not null, primary key  	|
| first_name    | string     	| not null               	|
| last_name     | string     	| not null               	|
| username      | string     	| not null               	|
| email         | string     	| not null,index, unique 	|
| session_token | string     	| not null, indexed      	|
| password_digst| string     	| not null               	|
| created_at    | datetime   	| not null               	|
| updated_at    | datetime   	| not null               	|


## spots
| column name 	|  data type 	|        details        	|
|-------------	|------------	|:---------------------:	|
| id          	| integer    	| not null, primary key 	|
| name        	| string     	| not null, unique      	|
| price       	| integer    	| not null, index             	|
| address     	| text       	| not null              	|
| type        	| string     	| not null, index       	|
| image_url   	| string     	| not null              	|
| description 	| text       	|                       	|
| longitude   	| float      	| not null              	|
| latitude    	| float      	| not null              	|
| created_at  	| datetime   	| not null              	|
| capacity    	| integer    	| not null              	|
| updated_at  	| datetime   	| not null              	|

## bookings

