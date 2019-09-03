> ```{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Pancho and Lefty",
        description: "They only let him go so long out of kindness I suppose",
        artistId: 2,
      },
      2: {
        id: 2,
        title: "Red Clay Halo",
        description: "I'll take a red clay robe and red clay wings",
        artistId: 1,
      },
      3: {
        id: 3,
        title: "Tear My Stillhouse Down",
        description: "That old copper kettle was the death of me",
        artistId: 1,
      }
    },
    users: {
      1: {
        id: 1,
        username: "gillian_welch",
        email: "gillian@gmail.com"
        authoredSongIds: [2, 3],        
      },
      2: {
        id: 2,
        username: "townes_van_zandt",
        email: "townes@gmail.com"
        authoredSongIds: [1],    
      }
    },
    comments: {
      1: {
        body: "This song makes me cry"
        userId: 1,
        songId: 1,
      },
      2: {
        body: "so relatable!"
        userId: 2,
        songId: 2,
      },
    playlists: {
      1: {
        title: "Real Country Music"
        userId: 1,
        songIds: [1,2,3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}`