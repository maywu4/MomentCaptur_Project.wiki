# Backend Routes

## HTML
- ```GET /``` - ```StaticPagesController#root```

## API Endpoints
```users```
   - ```GET /api/users``` - returns the users information 
   - ```POST /api/users``` - sign up a user

```session```
   - ```POST /api/session``` - log in
   - ```DELETE /api/session``` - log out

```posts```
   - ```GET /api/posts``` - returns posts
   - ```GET /api/posts/:id``` - returns post
   - ```POST /api/posts``` - uploads/post a post
   - ```PATCH /api/posts/:id``` - edit post title or description
   - ```DELETE /api/posts/:id``` - remove a post

```comments```
   - ```GET /api/comments``` - shows comments
   - ```POST /api/comments``` - add a comment
   - ```PATCH /api/comments/:id``` - edit comment
   - ```DELETE /api/comments/:id``` - remove a comment

```likes```
   - ```POST /api/likes``` - like a photo
   - ```DELETE /api/likes/:id``` - un-like a photo


