## Postgresql Database Schema
----------------------------

### `users`
----------------------------

|column name      |data type |details|   
|-----------------|----------|-------|
|`id`             | integer  | not null, primary key     |   
|`email`            | string   | not null, indexed, unique |  
|`session_token`    | string   | not null, indexed, unique |
|`password_digest`  | string   | not null                  |  
|`name`             | string   | not null                  |      
|`bio`              | string   |                           |    
|`created_at`       | datetime | not null                  |    
|`updated_at`       | datetime | not null                  |  

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `name`

### `blogs`
----------------------------

|column name      |data type |details|   
|-----------------|----------|-------|
|`id`               | integer  | not null, primary key          |   
|`author_id`      | integer  | not null, foreign key, indexed |  
|`title`             | string  | not null, indexed, limit: 60   |      
|`description`      | string   | not null, limit: 255           |    
|`created_at`       | datetime | not null                       |    
|`updated_at`       | datetime | not null                       |

* `author_id` references `users`
* `index on [:author_id, :title], unique: true`


### `posts`
----------------------------

|column name      |data type |details|   
|-----------------|----------|-------|
|`id`               | integer  | not null, primary key          |   
|`author_id`      | integer  | not null, foreign key, indexed | 
|`blog_id`        | integer  | not null, foreign key, indexed |  
|`title`            | string   | not null, indexed, limit: 200  |      
|`subtitle`         | string   | limit: 200                     |  
|`body`             | string   | not null                       |    
|`created_at`       | datetime | not null                       |    
|`updated_at`       | datetime | not null                       |  

* index on `author_id`
* index on `blog_id`
* `author_id` references `users`
* `blog_id` references `blogs`


### `comments`
----------------------------

|column name      |data type |details|   
|-------------------|----------|-------|
|`id`                 | integer  | not null, primary key          |   
|`body`               | string   | not null                       |   
|`commenter_id`     | integer  | not null, foreign key, indexed |  
|`parent_comment_id`| integer  | foreign key, indexed           |  
|`created_at`         | datetime | not null                       |    
|`updated_at`         | datetime | not null                       |  

* index on `commenter_id`
* index on `parent_comment_id`
* `commenter_id` references `users`
* `parent_comment_id` references `comments`

### `subscriptions`
----------------------------

|column name      |data type |details|   
|-------------------|----------|-------|
|`id`                 | integer  | not null, primary key          |   
|`subscriber_id`    | integer  | not null, foreign key, indexed |  
|`blog_id`          | integer  | not null, foreign key, indexed |  
|`created_at`         | datetime | not null                       |    
|`updated_at`         | datetime | not null                       |  

* index on `[:blog_id, :subscriber_id], unique: true`
* `subscriber_id` references `users`
* `blog_id` references `blogs`

### `likes`
----------------------------

|column name      |data type |details|   
|-------------------|----------|-------|
|`id`                 | integer  | not null, primary key          |   
|`liker_id`         | integer  | not null, foreign key, indexed |  
|`post_id`          | integer  | not null, foreign key, indexed |  
|`created_at`         | datetime | not null                       |    
|`updated_at`         | datetime | not null                       |  

* index on `[:liker_id, :post_id], unique: true]`
* `liker_id` references `users`
* `post_id` references `posts`
