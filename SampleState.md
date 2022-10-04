```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username:'helloWorld',
        email:'programmer@gmail.com',
         },
      2: {
        id: 2,
        username:'camelCase',
        email:'snake_case@gmail.com',
         },
            },
    photos: {
      1: {
         id: 1, 
         photographerId: 2,
         caption: 'Cool Sunset!',
         },
      2: {
         id: 2, 
         photographerId: 1,
         caption: 'Good Morning, NYC!',
         },
            },
    photoComments: {
      1: {
         id: 1, 
         photoId: 1,
         commentorId: 1,
         body:"Sky's on fire"
         },
            },
    photoLikes: {
      1: {
          id: 1,
          likerId: 1,
          photoId: 1
          },
             },
  },
  session: {
     currentUser: 1,
  },
  errors: {
     sessionErrors: ['invalid username', 'invalid password','sign-in to comment'],
  },
}

```