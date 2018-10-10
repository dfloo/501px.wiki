```js
{
  entities: {
    pictures: {
      1: {
        id: 1,
        title: "Pics on pics on pics",
        fileName: "my_first_picture",
        location: "the moon",
        likes: 1000000
      }
    },
    users: {
      1: {
        id: 1,
        username: "DevO",
        email: "devin.flood@email.com"
        followersIds: [2, 3, 4],
        followeeIds: [2, 3, 4]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pictureForm: ["Title body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```