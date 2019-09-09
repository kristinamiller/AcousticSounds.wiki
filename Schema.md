
# Database Schema

## `users`

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| `id`            | integer       | not null, primary key    |
| `display_name`      | string        |  |
| `first_name`      | string        |  |
| `last_name`      | string        |  |
| `city`      | string        |  |
| `country`      | string        |  |
| `bio`      | string        |  |
| `email`         | string        | not null, indexed, unique|
|`password_digest`| string        | not null              |
|`session_token`  | string        | not null, indexed, unique|
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` comments

## `tracks`

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| `id`            | integer       | not null, primary key    |
| `title`         | string        | not null, indexed        |
| `description`   | text          |                          |
| `genre_id`         | integer        |   foreign key      |
| `artist_id`     | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |

* `has_many` comments

## `comments`

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| `id`            | integer       | not null, primary key    |
| `body`          | text          | not null                 |
| `user_id`       | integer       | not null, foreign key    |
| `track_id`       | integer       | not null, foreign key    |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |



## `artists`

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| `id`            | integer       | not null, primary key    |
| `name`          | string        | not null                 |
| `genre_id`         | integer        |   foreign key      |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |

* `has_many` tracks

## `genres`

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| `id`            | integer       | not null, primary key    |
| `name`          | string        | not null                 |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |

* `has_many` tracks
* `has_many` artists
