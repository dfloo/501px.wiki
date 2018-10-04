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
        tags: [awesome sauce, good times]
      }
    },
    users: {
      1: {
        id: 1,
        username: "DevO"       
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