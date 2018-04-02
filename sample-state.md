<h1>Sample State</h1>

<pre>
{
  entities: {
    photos: {
      1: {
        id: 1,
        userId: 8,
        albumId: 5,
        imgUrl: "http://somesite.com/somepath/somephoto.png"
      },
      2: {
        id: 2,
        userId: 18,
        albumId: 5,
        imgUrl: "http://someothersite.com/someotherpath/someotherphoto.png"
      },
      3: {
        id: 3,
        userId: 118,
        albumId: 5,
        imgUrl: "http://yetanothersite.com/yetanotherpath/yetanotherphoto.png"
      }
    },
    users: {
      8: {
        id: 8,
        username: "northern_lights_enthusiast",
        profilePicUrl: "http://somewebsitewithprofilepics/path8/pic.png"
      }
      18: {
        id: 18,
        username: "anything_nature",
        profilePicUrl: "http://somewebsitewithprofilepics/path18/pic.png"
      },
      118: {
        id: 118,
        username: "portrait_specialist",
        profilePicUrl: "http://somewebsitewithprofilepics/path118/pic.png"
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