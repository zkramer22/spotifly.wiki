### users
| field name       | data type     | constraints      | details          |
|------------------|---------------|------------------|------------------|
| `username`       |    string     | not null, unique |                  |
| `email_address`  |    string     | not null, unique |                  |
| `password_digest`|    string     | not null         |                  |
| `session_token`  |    string     | not null, unique |                  |
| `premium `       |    boolean    | not null         | default = false  |
***
### tracks
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null         | 
| `album_id`     | integer       | not null         |   fk    |
| `ord`          | integer       | not null         |
| `time`         | time          | not null         |
***
### artists
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null, unique |         |
* do i need a "user_id" for this table?
***
### albums
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null         |         |
| `artist_id`    | integer       | not null         |   fk    |
| `release_date  | date          | not null         |         |
***
### playlists
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null         |         |
| `creator_id`   | integer       | not null         |   fk    |
***
### genres
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null, unique |         |
***
### keywords
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `word`         | string        | not null, unique |         |
***
### follows
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `follower_id`  | integer       | not null         |   fk    |
| `followee_id`  | integer       | not null         |   fk    |
***
### track_artist
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `track_id`     | integer       | not null         |   fk    |
| `artist_id`    | integer       | not null         |   fk    |
  * artist_id
***
### track_keyword
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `track_id`     | integer       | not null         |   fk    |
| `keyword_id    | integer       | not null         |   fk    |
***
### track_playlist
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `track_id`     | integer       | not null         |   fk    |
| `playlist_id`  | integer       | not null         |   fk    |
***
### playlist_keyword
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `keyword_id`   |   integer     | not null         |   fk    |
| `playlist_id`  |   integer     | not null         |   fk    |
***
