# `Users`
| Column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token` | string    | not null                  |
| `create_at`     | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

`has_one_attached :photo`

# `Songs`
| Column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `title`       | string    | not null, indexed, unique |
| `uploader_id` | integer   | not null                  |
| `artist`      | string    | not null                  |
| `genre`       | string    | not null                  |
`has_one_attached :photo`
# `playlist` 
| Column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `creator_id`  | integer   | not null              |
| `description` | string    | not null              |

# `comments`
| Column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| authored_id | integer   | not null              |
| body        | string    | not null              |
| song_id     | integer   | not null              |

#`playlists_joins_table`
| Column name  | data type | details |
|--------------|-----------|---------|
| playlist_id  | integer   |         |
| song_id      | integer   |         |