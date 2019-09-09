```javascript...
{
  entities: {
    users: {
      1: {
        id: 1,
        display_name: "kristina",
        email: "kristina@acousticsounds.com"        
      },
      2: {
        id: 2,
        display_name: "bobby",
        email: "bobby@gmail.com"
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Pancho and Lefty",
        description: "They only let him go so long out of kindness I suppose",
        genre: "Country",
        artistId: 2,
      },
      2: {
        id: 2,
        title: "Red Clay Halo",
        description: "I'll take a red clay robe and red clay wings",
        genre: "Bluegrass",
        artistId: 1,
      },
      3: {
        id: 3,
        title: "Tear My Stillhouse Down",
        description: "That old copper kettle was the death of me",
        artistId: 1,
      }
    },

    comments: {
      1: {
        id: 1,
        body: "This track makes me cry"
        userId: 1,
        trackId: 1,
      },
      2: {
        id: 2,
        body: "so relatable!"
        userId: 2,
        trackId: 2,
      },
      
    artists: {
      1: {
        id: 1,
        name: "Gillian Welch"
      }
      2: {
        id: 2,
        name: "Townes Van Zandt"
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
}