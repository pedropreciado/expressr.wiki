# Sample State

```
{
  posts: {
       1: {
         id: 1,
         body: "dank memes",
         author: {
           id: 11,
           username: "topramen",
           img_url: "https://images-na.ssl-images-amazon.com/images/I/A13waxBxEWL._SX355_.jpg"
         }
         likes: 12,
         content: "text",
         // current_user_likes allows us to know whether to post or delete a user's like!
         current_user_likes: false
       },
       2: {
         id: 2,
         body: "When nobody helps you on a group project",
         url: "// image url"
         author: {
           id: 23,
           username: "soccerguy94",
           img_url: "http://www.bmysl.org/_uploads/57f6aca5626dcd71524f9628/soccer.jpg"
         }
         likes: 45,
         content: "image",
         current_user_likes: true
       },
       3: {
         id: 3,
         body: "i put the hot in photo",
         author_id: {
           id: 25,
           username: "lemonhead",
           img_url: "https://www.organicfacts.net/wp-content/uploads/2013/05/Lemon3-1020x765.jpg"
         },
         content: "text",        
         likes: 16,
         current_user_likes: true
       },
  users: {
       11: {
         id: 11,
         username: "topramen",
         img_url: "https://images-na.ssl-images-amazon.com/images/I/A13waxBxEWL._SX355_.jpg"
       }
       23: {
         id: 23,
         username: "soccerguy94",
         img_url: "http://www.bmysl.org/_uploads/57f6aca5626dcd71524f9628/soccer.jpg"
       },
       25: {
         id: 25,
         username: "lemonhead",
         img_url: "https://www.organicfacts.net/wp-content/uploads/2013/05/Lemon3-1020x765.jpg"
       }
     }
   },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["post fields cannot be blank"],
  },
  session: {
    currentUser: {
      id: 57,
      username: "candyskull",
      img_url: "https://i.pinimg.com/736x/6b/e6/89/6be689108f94a717e1495ef914439370--free-adult-coloring-pages-mandala-coloring-pages.jpg"
    }
  }
}
```