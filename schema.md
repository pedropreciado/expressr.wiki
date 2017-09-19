# Database Schema

## `users`
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|username|string|not null, indexed|
|email|string|not null, indexed|
|img_url|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `follows`
|column name|data type|details|
|---|---|---|
id|integer|not null|
|follower_id|integer|not null|
|followee_id|integer|not null|

## `posts`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|content|string|not null|
|title|string|not null|
|body|string|not null|
|url|string||
|author_id|integer|not null, indexed, foreign key|
|property|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## `likes`

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|post_id|integer|not null, indexed, foreign key|
|user_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

+ `user_id` references `users`
+ `post_id` references `posts`
+ index on `[:post_id, :user_id], unique:true`
