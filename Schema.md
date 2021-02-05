## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`        	| string    	| not null, indexed, unique 	|
| `age`             	| integer   	| not null                  	|
| `email`           	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|


## `pins`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `title`       | string    	| not null, indexed              	|
| `description` | string    	|                                	|
| `link`        | string    	|                                	|
| `author_id`   | integer    	| not null, indexed, foreign key 	|

* `author_id` references `users` as belongs_to user



## `boards`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `title`       | string    	| not null, indexed              	|
| `description` | string    	|                                	|
| `author_id`   | integer    	| not null, indexed, foreign key 	|

* `author_id` references `users` as belongs_to user

## `comments`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `content`     | string    	| not null                       	|
| `pin_id`      | integer    	| not null, indexed, foreign_key 	|
| `author_id`   | integer   	| not null, indexed, foreign key 	|

* `author_id` references `users` as belongs_to user
* `pin_id` references `pins` as belongs_to pin




## `board_pins`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `pin_id`      | integer    	| not null, indexed, foreign_key 	|
| `board_id`   	| integer    	| not null, indexed, foreign key 	|

* `board_id` references `boards`
* `pin_id` references `pins`



## `user_follows`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `follower_id` | integer    	| not null, indexed, foreign key       	|
| `followed_id` | integer    	| not null, indexed, foreign key 	|

* `follower_id` references `users`
* `followed_id` references `users`

## `board_follows`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          | integer   	| not null, primary key          	|
| `user_id`     | integer   	| not null, indexed, foreign key 	|
| `board_id`    | integer   	| not null, indexed, foreign key 	|

* `user_id` references `users`
* `pin_id` references `pins`
