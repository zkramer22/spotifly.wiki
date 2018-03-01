### users
  * username          --string
  * email_address     --string
  * password_digest   --string
  * session_token     --string
  * premium           --boolean

### follows
  * follower_id       --integer
  * followee_id       --integer

### tracks
  * name              --string
  * album_id          --integer
  * ord               --integer
  * time              --integer

### artists
  * name              --string

### albums
  * name --string
  * artist_id --integer
  * release_date --date

### playlists
  * name

### keywords
  * word

### playlistKeyword
  * keyword_id
  * playlist_id