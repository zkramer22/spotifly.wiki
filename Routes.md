## frontend
* /login
* /signup
* /account
* /home/featured
* /home/genres
* /home/new-releases
* /home/discover
* /music/playlists
* /music/daily-mix
* /music/tracks
* /music/artists
* /music/albums
* /search/recent
* /search/results
* /search/tracks
* /search/artists
* /search/albums
* /search/playlists

## backend
### users
* GET /api/users
* POST /api/users

### tracks
* GET /api/tracks
* GET /api/users/:id/tracks

### artists
* GET /api/artists
* GET /api/users/:id/artists

### albums
* GET /api/albums
* GET /api/users/:id/albums

### playlists
* GET /api/playlists
* GET /api/users/:id/playlists
* POST /api/users/:id/playlists
* PATCH /api/users/:id/playlists/:playlist_id
* DELETE /api/users/:id/playlists/:playlist_id

