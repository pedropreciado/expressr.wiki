# React Component Hierarchy 

## Functional Component Hierarchy

+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar

+ `Navbar` 
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`
Note: All other components are rendered inside of `MainPage`

## Posts

+ `PostIndexContainer` + `PostIndex`
  + Route: `/#/dashboard`
  + State: `posts`, `users`
  + Components:
    + `PostIndexItem`
      + State: `posts[:id]`, `users[:id]`, `ui`
+ `MainPageIndexContainer` + `PostIndex`
  + Route: `/#/users/:userId`
  + State: `posts`, `users`
  + Components:
    + `PostIndexItem`
      + State: `posts[:id]`, `users[:id]`, `ui`
+ `PostShowContainer` + `PostShow`
  + Route: `/#/posts/:postId`
  + State: `posts[:id]`, `users[:id]`, `ui`
+ `PostFormContainer` + `PostForm`
  + Route: `/#/posts/new`
  + State: `errors.postForm`

## Session

+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State `errors.login`