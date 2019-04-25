    {
      users: {
        123: {
          id: "123",
          username: "v3_climber",
          created_at: "2019-04-04 16:31:57.714047"
        },
        312: {
          id: "312",
          username: "climbing_rocks",
          image_url: "https://pixabay.com/images/id-1256218/",
          created_at: "2019-04-04 16:31:57.714047"
        }
      },
      areas: {
        105708959: {
          id: 105708959,
          author_id: 583,
          name: "California",
          description: "This is a description of California.",
          getting_there: "See individual climbing areas for specific directions.",
          latitude: 37.744, 
          longitude: -119.581,
          created_at: "2019-04-04 16:31:57.714047"
        },
        105734045: {
          id: 105734045,
          parent_id: 105733965,
          author_id: 583,
          name: "Mortar Rock Bouldering",
          description: "This is a description of Mortar Rock Bouldering.",
          getting_there: "These are directions to Mortar Rock Bouldering",
          latitude: 37.893,
          longitude: -122.272 ,
          created_at: "2019-04-04 16:31:57.714047"
        }
      },
      area_comments: {
        106: {
          id: 106,
          area_id: 105734045,
          author_id: 254,
          body: "Cool climb!",
          created_at: "2019-04-04 16:31:57.714047"
        }
      },
      area_photos: {
        324235: {
          id: 324235,
          area_id: 105734045,
          author_id: 254,
          image_url: "https://pixabay.com/images/id-1256218/",
          created_at: "2019-04-04 16:31:57.714047"
        }
      },
      routes: {
        3246: {
          id: 3246,
          name: "The Ramp",
          first_ascensionist: "John Doe",
          author_id: 312,
          length: 10,
          route_type: "Boulder",
          safety: "Good Protection",
          grade: "V4",
          description: "This is a description about The Ramp",
          getting_there: "These are directions to The Ramp",
          protection: "Crashpads",
          area_id: 105734045,
          created_at: "2019-04-04 16:31:57.714047"
        }
        8893: {
          id: 8893,
          name: "Dawn Wall Free",
          first_ascensionist: "Tommy Caldwell and Kevin Jorgeson",
          first_ascent_date: "2015-01-14",
          author_id: 312,
          length: 3000,
          pitches: 32,
          route_type: "Trad",
          safety: "PG-13 Slightly runout",
          grade: "5.14c",
          description: "This is a description about Dawn Wall Free",
          getting_there: "These are directions to Dawn Wall Free",
          protection: "Full big wall rack. Beaks required.",
          area_id: 105833392,
          created_at: "2019-04-04 16:31:57.714047"
        }
      },
      route_comments: {
        106: {
          id: 106,
          route_id: 8893,
          author_id: 1268,
          body: "This was a hard climb.",
          created_at: "2019-04-04 16:31:57.714047"
      },
      route_photos: {
        2345345: {
        id: 2345345,
        route_id: 8893,
        author_id: 254,
        image_url: "https://pixabay.com/images/id-1256218/",
        created_at: "2019-04-04 16:31:57.714047"
        }
      },
      ui: {
        signInModal: false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        routes_form: ["Length cannot be blank"],
        route_comment_form: ["Body cannot be blank"],
      },
      session: {currentUserId: 254}
    }