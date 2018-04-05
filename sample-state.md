<h1>Sample State</h1>

<pre>
{
  entities: {
    users: {
      8: {
        id: 8,
        first_name: "Danny"
        last_name: "Peng"
        email: "user8@lotsofusers.com",
        profilePicUrl: "http://somewebsitewithprofilepics/path8/pic.png"
      },
      18: {
        id: 18,
        first_name: "Gabriel"
        last_name: "Talavera"
        email: "user18@lotsofusers.com",
        profilePicUrl: "http://somewebsitewithprofilepics/path18/pic.png"
      },
      118: {
        id: 118,
        first_name: "Herbert"
        last_name: "Pan"
        email: "user118@lotsofusers.com",
        profilePicUrl: "http://somewebsitewithprofilepics/path118/pic.png"
      }
    },
    photos: {
      1: {
        id: 1,
        title: "iceland aurora borealis",
        description: "lights over thingvellir national park",
        userId: 8,
        albumId: 5,
        imgUrl: "http://somesite.com/somepath/somephoto.png"
      },
      2: {
        id: 2,
        title: "aspen maroon bells",
        description: "crappy weather and lack of tripod made for a mediocre photo"
        userId: 18,
        albumId: 15,
        imgUrl: "http://someothersite.com/someotherpath/someotherphoto.png"
      },
      3: {
        id: 3,
        title: "twilight",
        description: "makena beach",
        userId: 118,
        albumId: 25,
        imgUrl: "http://yetanothersite.com/yetanotherpath/yetanotherphoto.png"
      }
    },
    albums: {
      5: {
        id: 5,
        title: "iceland 2016",
        description: "winter is no joke in the frigid scandinavian island",
        ownerId: 8
      },
      15: {
        id: 15,
        title: "denver 2014",
        description: "a very green city during late summer/early autumn",
        ownerId: 18
      },
      25: {
        id: 25,
        title: "maui 2014",
        description: "there is no wrong time to visit this hawaiian island",
        ownerId: 118
      }
    },
    comments: {
      10: {
        id: 10,
        description: "great shot!"
        userId: 18,
        photoId: 1
      },
      11: {
        id: 11,
        description: "that's a great shot!"
        userId: 118,
        photoId: 2
      },
      12: {
        id: 12,
        description: "what a shot!"
        userId: 8,
        photoId: 3
      },
    tags: {
      4: {
        id: 4,
        word: "aurora"
      },
      5: {
        id: 5,
        word: "mountain"
      },
      6: {
        id: 6,
        word: "beach"
      }
    },
    photo_tags: {
      10: {
        id: 10,
        photoId: 1,
        tagId: 4
      },
      11: {
        id: 11,
        photoId: 2,
        tagId: 5
      },
      12: {
        id: 12,
        photoId: 3,
        tagId: 6
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoUploadForm: ["Must attach a valid picture file."],
  },
  session: {
    currentUser: {
      id: 88,
      username: "storm_chaser",
      profilePicUrl: "http://somewebsitewithprofilepics/path88/pic.png"
    }
  }
}
</pre>