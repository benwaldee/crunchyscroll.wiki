![cruncyscroll-schema](https://media.discordapp.net/attachments/586690728751661146/1024105231165952050/unknown.png?width=584&height=774)

## Users

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null                  |
| email       | string    | not null, unique          |
| password    | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Stories

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| body           | text      | not null              |
| title          | string    | not null              |
| img_url        | string    | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

* `user_id` references `users` table

## Lists

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| watchlist     | boolean   | not null              |
| name          | string    | not null              |

* `user_id` references `users` table

## Lists & Stories join table

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| list_id       | integer   | not null, foreign key |
| story_id      | integer   | not null, foreign key |

* `story_id` references `stories` table
* `list_id` references `lists` table

## Reviews

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| story_id      | integer   | not null, foreign key          |
| review        | string    | not null                       |
| stars         | integer   | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users` table
* `story_id` references `stories` table

## Votes

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| review_id     | integer   | not null, foreign key          |
| vote          | boolean   | not null                       |

* `user_id` references `users` table
* `review_id` references `reviews` table
