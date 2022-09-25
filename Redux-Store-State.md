```js
Store = {
   session: {
      User:{
          UserData(id, username)
      }
   },
   allSongs: {
        songId: {
                songData (title, description, url, imageUrl, createdAt, updatedAt),
                User: {userData of author},
                Album: {
                    albumData (title, description, imageUrl, createdAt, updatedAt),
                    user: {userData of author}
                },
        }
    },
    comments: {
              commentId: {
                    commentData (body, createdAt, updatedAt),
                    user: {userData of author}
              },
    }
}
```