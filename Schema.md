# Database Schema

## users

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| username      | string        | not null, indexed, unique|
| email         | string        | not null, indexed, unique|
|password_digest| string        | not null,                |
|session_token  | string        | not null, indexed, unique|
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## songs

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| title         | string        | not null, indexed        |
| description   | text          |                          |
| genre         | string        |                          |
| artist_id     | integer       | not null, indexed, foreign key |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |



## comments

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| body          | text          | not null                 |
| user_id       | integer       | not null                 |
| song_id       | integer       | not null                 |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |



## artists

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| name          | string        | not null                 |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |
