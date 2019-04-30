
```javascript

{
  users: {
    123: {
      id: "123",
      username: "v3_climber",
      createdAt: "2019-04-04 16:31:57.714047"
    },
    312: {
      id: "312",
      username: "climbing_rocks",
      imageUrl: "https://pixabay.com/images/id-1256218/",
      createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  areas: {
    105708959: {
      id: 105708959,
      authorId: 583,
      name: "California",
      description: "This is a description of California.",
      gettingThere: "See individual climbing areas for specific directions.",
      latitude: 37.744, 
      longitude: -119.581,
      createdAt: "2019-04-04 16:31:57.714047"
    },
    105734045: {
      id: 105734045,
      parentId: 105733965,
      authorId: 583,
      name: "Mortar Rock Bouldering",
      description: "This is a description of Mortar Rock Bouldering.",
      gettingThere: "These are directions to Mortar Rock Bouldering",
      latitude: 37.893,
      longitude: -122.272 ,
      createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  areaComments: {
    106: {
      id: 106,
      areaId: 105734045,
      authorId: 254,
      body: "Beautiful area!",
      createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  areaPhotos: {
    324235: {
      id: 324235,
      areaId: 105734045,
      authorId: 254,
      imageUrl: "https://pixabay.com/images/id-1256218/",
      createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  routes: {
    3246: {
      id: 3246,
      name: "The Ramp",
      firstAscensionist: "John Doe",
      authorId: 312,
      length: 10,
      routeType: "Boulder",
      safety: "Good Protection",
      grade: "V4",
      description: "This is a description about The Ramp",
      gettingThere: "These are directions to The Ramp",
      protection: "Crashpads",
      areaId: 105734045,
      createdAt: "2019-04-04 16:31:57.714047"
    }
    8893: {
      id: 8893,
      name: "Dawn Wall Free",
      firstAscensionist: "Tommy Caldwell and Kevin Jorgeson",
      firstAscent_date: "2015-01-14",
      authorId: 312,
      length: 3000,
      pitches: 32,
      routeType: "Trad",
      safety: "PG-13 Slightly runout",
      grade: "5.14c",
      description: "This is a description about Dawn Wall Free",
      gettingThere: "These are directions to Dawn Wall Free",
      protection: "Full big wall rack. Beaks required.",
      areaId: 105833392,
      createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  routeComments: {
    106: {
      id: 106,
      routeId: 8893,
      authorId: 1268,
      body: "This was a hard climb.",
      createdAt: "2019-04-04 16:31:57.714047"
  },
  routePhotos: {
    2345345: {
    id: 2345345,
    routeId: 8893,
    authorId: 254,
    imageUrl: "https://pixabay.com/images/id-1256218/",
    createdAt: "2019-04-04 16:31:57.714047"
    }
  },
  ui: {
    signInModal: false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    routesForm: ["Length cannot be blank"],
    routeCommentForm: ["Body cannot be blank"],
  },
  session: {currentUserId: 254}
}
```