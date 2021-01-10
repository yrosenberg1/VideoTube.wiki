# Postgres Database Schema

# `users`
|    column name   	| data type 	| details                   	|
|:----------------:	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `username`         	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token` 	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* index on `username`, unique: `true`
* index on `email`, unique: `true`
* index on `session_token`, unique: `true`
 # ` videos`
|  column name  	| data type 	| details                        	|
|:-------------:	|-----------	|--------------------------------	|
| `id`          	| integer   	| not null, primary key 	|
| `uploader_id` 	| integer   	| not null, indexed, foreign_key 	|
| `title`       	| string    	| not null                       	|
| `description` 	| string    	|                                	|
| `created_at`  	| datetime  	| not null                       	|
| `updated_at`  	| datetime  	| not null                       	| 
* index on `uploader_id`
