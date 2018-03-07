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
| `album_id`     | integer       |                  |   fk    |
| `ord`          | integer       |                  |
| `time`         | time          | not null         |
***

### artists
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `name`         | string        | not null, unique |         |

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

### follows
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `follower_id`  | integer       | not null         |   fk    |
| `playlist_id`  | integer       | not null         |   fk    |
***

### track_playlist
| field name     | data type     | constraints      | details |
|----------------|---------------|------------------|---------|
| `track_id`     | integer       | not null         |   fk    |
| `playlist_id`  | integer       | not null         |   fk    |
***