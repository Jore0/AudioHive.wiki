# HTML
* `GET / StaticPagesController#root`
# API Endpoints
## `users`
* `GET / StaticPagesController#root`:Returns all user data 
* `POST /api/users`: Sign Up
## `Session`
* `POST /api/session:` Sign In
* `DELETE /api/session:` Sign Out
## `songs`
* `GET /api/songs` :Retrieves all notes that belong to the current user
* `GET /api/sons/:id` :Retrieves a song
* `POST /api/songs/` :Creates a song
* `DELETE /api/songs/:id` Delete a song
## `playlists`
* `GET /api/playlists` : Retrieves all playlists that belong to the current user
* `GET /api/playlists/:id` : Retrieves all playlists that belong to this notebook
* `POST /api/playlists/` : Creates a playlist
* `PATCH /api/playlist/:id` : Edit a playlist
* `DELETE /api/playlist/:id` Delete a playlist
## `comments`
* `POST /api/comments/:song_id/comments` Creates a comment
* `DELETE /api/comments/:song_id/comments` Remove a comment
