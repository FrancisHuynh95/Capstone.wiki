# **Database Schema**

## `users`

| column name | data type | details                   |
|------------------|-----------|---------------------------|
| id               | integer   | not null, primary key     |
| first_name       | string    | not null,                 |
| last_name        | string    | not null                  |
| username         | string    | not null, unique          |
| email            | string    | not null, unique          |
| hashed_password  | string    | not null,                 |
| profile_image    | string    | not null,                 |

## `products`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| product_url | string    | not null              |
| user_id     | integer   | not null, foreign Key |
| price       | integer   | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `uploader_id` references `users` table

## `playlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | string    | not null, foreign Key |
| name          | integer   | not null              |
| playlist_image| integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `user_id` references `users` table

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| review        | string    | not null, foreign key          |
| star_rating   | integer   | not null, foreign key          |
| user_id       | datetime  | not null              |

* `user_id` references `users` table


## `cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| product_id    | integer   | not null, foreign key          |
| user_id       | integer   | not null, foreign key          |

* `user_id` references `users` table
* `product_id` referenced `product` table

* `user_id` references `users` table
* `song_id` references `songs` table
* `song_id` and `user_id` are unique combinations 