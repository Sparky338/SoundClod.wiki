```js
Store = {
   session: {},
   allSongs: {
        songId: {
                songData (title, description, url, imageUrl, createdAt, updatedAt),
                user: {userData of author},
                album: {
                    albumData (title, description, imageUrl, createdAt, updatedAt),
                    user: {userData of author}
                },
                comments: {
                    commentId: {
                            commentData (body, createdAt, updatedAt),
                            user: {userData of author}
                    },
                    optionalOrderedList: [];
                }
        }
    },
    allAlbums: {
        albumId: {
            albumData (title, description, imageUrl, createdAt, updatedAt),
            user: {userData of author}
        },
        optionalOrderedList: []
    }
}
```