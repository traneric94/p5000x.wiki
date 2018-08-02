```js
{
  entities {
    users: {
      1: {
        id: 1
        username: getSchwifty
        image_url: '/link/to/image/'
        photos: [photo id numbers],
        followers: [ follower id numbers],
        following: [following user id numbers ]
      },
      2: {
        id: 2
        username: p90x
        image_url: '/link/to/image/'
        photos: [photo id numbers],
        followers: [ follower id numbers],
        following: [following user id numbers ]
      },
    }
    photos: {
      1: {
        id: 1
        author_id: 1
        description: 'this is the photo that user1 took'
        image_url: '/link/to/image/'
      }
      2: {
        id: 2
        author_id: 2
        description: 'this is the photo that user2 took'
        image_url: '/link/to/image/'
      }
    }
  }
}
```
