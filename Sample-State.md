```js
{
  entities: {
    pictures: {
      1: {
        id: 1,
        title: "Pics on pics on pics",
        file_name: "my_first_picture",
        location: "the moon",
        views: 1000000,
        likes: 1000000
      }
    },
    users: {
      1: {
        id: 1,
        username: "DevO",
        email: "devin.flood@email.com"
        followers_ids: [2, 3, 4],
        followee_ids: [2, 3, 4]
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