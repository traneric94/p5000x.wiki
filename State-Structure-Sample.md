```js
{
  entities {
    users: {
      1: {
        id: 1,
        username: getSchwifty,
        image_url: '/link/to/image/',
        photos: [own photo id numbers],
        followers: [ follower id numbers],
        likes: [liked photo id numbers ]
      },
      2: {
        id: 2,
        username: p90x,
        image_url: '/link/to/image/',
        photos: [own photo id numbers],
        followers: [ follower id numbers],
        likes: [liked photo id numbers ]
      },
    }
    photos: {
      1: {
        id: 1,
        title: 'Title of photo',
        author_id: 1,
        description: 'this is the photo that user1 took',
        image_url: '/link/to/image/'
      }
      2: {
        id: 2,
        title: 'Title of photo',
        author_id: 2,
        description: 'this is the photo that user2 took',
        image_url: '/link/to/image/'
      }
    }
    likes: {
      1: {
        id: 1,
        photo_id: 1,
        user_id: 1
      },
      2: {
        id: 2,
        photo_id: 2,
        user_id: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photo_form: ["Title cannot be blank"]
  },
  session: { currentUserId: 1 }
}
```
