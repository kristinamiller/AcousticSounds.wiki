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
| audio_url?    | string        | not null                 |
| image_url?    | string        |                          |
| artist_id     | integer       | not null, indexed        |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |

* artist_id references users

## comments

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| body          | text          | not null                 |
| user_id       | integer       | not null                 |
| song_id       | integer       | not null                 |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |

## playlists

| column name   | data type     |details                   |
| ------------- |:-------------:| -----:                   |
| id            | integer       | not null, primary key    |
| title         | string        | not null, indexed        |
| description   | text          |                          |
| user_id       | integer       | not null                 |
| song_id       | integer       | not null                 |
| created_at    | datetime      | not null                 |
| updated_at    | datetime      | not null                 |

* has_many song_ids?
