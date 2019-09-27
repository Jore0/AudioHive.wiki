The components are organized as follows:

* `Root`
  * `App`
    * `Nav`
    * `Main`

The following routes, defined in `App`, will render components to the right of `Nav`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/tracks`
  * `TracksIndex`
  * `TrackShow`
* `/tracks/:trackId`
  * `TrackShowIndex`
* `/playlists`
  * `PlaylistsIndex`
  * `PlaylistsShow`
* `/playlists/:playlistId`
  * `PlayListsIndexItem`
* `/playlists/new`
  * `PlaylistsForm`
* `/Playlists/:playlistId/edit`
  * `PlaylistsForm`

