``````{
    entities: {
        users: {
            0: {
                id: 0,
                email: "jose.orea.15@gmail.com",
                username: "hero4sale15"
      },
            1: {
                id: 1,
                email: "MarissaOrea@gmail.com",
                username: "smitten17",
      },
        },
        songs: {
            0: {
                id: 0,
                title: "Money In The Grave",
                artist: "Drake",
                uploader_id: 3,
                genre: "Hip-Hop",
                aduio_track_url: "www.MoneyInTheGrave/drake/hiphip.com"
                year: 2019
                playlists_ids: [0,1]
                },
            1: {
                id: 0,
                title: "candyshop",
                artist: "50 Cent",
                uploader_id: 12,
                aduio_track_url: "www.candyshop/50cent/hiphip.com",
                genre: "Hip-Hop",   
                playlists_ids: [0,1]             
                },
            2: {
                id: 2,
                title: "Joker & The Thief",
                artist: "Wolfmother",
                uploader_id: 5,
                playlist_ids: [0,1],
                aduio_track_url: "www.Joker&TheThief/wolfmother/rock.com",
                genre: "Rock",
                },
            3: {
                title: "Calma",
                artist: "Farukko",
                uploader_id: 12,
                playlists_ids: [0,1],
                aduio_track_url: "www.Calma/farukko/reggeton.com",
                genre: "Regetton",
                },
        },
        playlists: {
            0: {
                id: 0,
                title: "Turn Up",
                description: "Party Music",
                creator_id: 0,
                song_ids:[]
                },
            1: {
                id: 1,
                title: "Rock Time",
                description: "Highschool Days",
                creator_id: 1,
                song_ids:[]
                },
        },
        comments: {
            0: {
                id: 0,
                authored_id: 1,
                song_id: 0,
                body: "Cool Song",
                },
            1: {
                id: 0,
                authored_id: 2,
                song_id: 1,
                body: "its ok...",
                },
        },
        
    ui: {
        current_song_id: 0, 
        current_playlist_id: 0, 
        loading: true / false,
  },
    errors: {
        login: ["Invalid username or password"],
        playlist: ["Song already on playlist"],
  },
    session: {
        currentUserId: 0,
  },
}
``````