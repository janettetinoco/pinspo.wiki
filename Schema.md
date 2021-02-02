## Users
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| age             	| integer   	| not null                  	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|


## Pins
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null, indexed              	|
| description 	| string    	|                                	|
| link        	| string    	|                                	|
| author_id   	| string    	| not null, indexed, foreign key 	|



## Boards
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null, indexed, unique 	|
| age             	| integer   	| not null                  	|
| email           	| string    	| not null, indexed, unique 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|


## Comments
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| content     	| string    	| not null                       	|
| pin_id      	| string    	| not null, indexed, foreign_key 	|
| author_id   	| string    	| not null, indexed, foreign key 	|


## Board Pins
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| pin_id      	| string    	| not null, indexed, foreign_key 	|
| author_id   	| string    	| not null, indexed, foreign key 	|


## People Follows
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| title       	| string    	| not null, indexed              	|
| description 	| string    	|                                	|
| link        	| string    	|                                	|
| author_id   	| string    	| not null, indexed, foreign key 	|

## Board Follows
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| id          	| integer   	| not null, primary key          	|
| user_id     	| integer   	| not null, indexed, foreign key 	|
| board_id    	| integer   	| not null, indexed, foreign key 	|