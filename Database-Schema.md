# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, unique, primary key     |
| `username`        | string    | not null, unique, indexed, length: { minimum: 6 }         |
| `email`           | string    | not null, unique, indexed |
| `img_url`         | string    | default: "default.svg"|             
| `bio`         | text | default: ""                 |             
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

`has_many`: :Comments, :Stories, :Likes, :Bookmarks*

***

## `stories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`               | string    | not null                       |
| `body`               | text | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

`belongs_to`: Author <br>
`has_many` :Likes, :Comments, :bookmarks, :Tags*

+ `author_id` references `users`  

***

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `story_id`        | integer   | not null, indexed, foreign key |             

`belongs_to`: Users, Stories

+ `:user_id` references `users`  
+ `:story_id` references `stories`
+ index on `[:story_id, :user_id], unique: true`

***

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `story_id`        | integer   | not null, indexed, foreign key |             
| `body`               | text | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

`belongs_to` :User, :Story

+ `:user_id` references `users`  
+ `:story_id` references `stories`
+ index on `[:story_id, :user_id], unique: true`

***

## `followings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `followee_id`         | integer   | not null, indexed, foreign key |
| `follower_id`        | integer   | not null, indexed, foreign key |             

`belongs_to` :followee, :follower

+ `:followee_id` references `users`  
+ `:follower_id` references `users`  
+ index on `[:follower_id, :followee_id], unique: true`
+ validates :followee, uniqueness: { scope: :follower }


***

## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `description` | string    | not null, unique                  |

`has_many` :taggings

+ index on `[:description], unique: true`

***

## `taggings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `tag_id`         | integer   | not null, indexed, foreign key |
| `story_id`        | integer   | not null, indexed, foreign key |             

`belongs_to` :story, :tag

+ `:tag_id` references `tags`  
+ `:story_id` references `stories`  
+ index on `[:tag_id, :story_id], unique: true`
+ validates :tag, uniqueness: { scope: :story }


***

## `bookmarks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `story_id`        | integer   | not null, indexed, foreign key |             

`belongs_to` :story, :user

+ `:user_id` references `users`  
+ `:story_id` references `stories`  
+ index on `[:user_id, :story_id], unique: true`
+ validates :user, uniqueness: { scope: :story }
