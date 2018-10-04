```js
{
  entities: {
    pictures: {
      1: {
        id: 1,
        title: "bluebirds & blueberries",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw"       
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