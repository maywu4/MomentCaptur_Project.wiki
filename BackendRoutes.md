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

```photos```
   - ```GET /api/photos``` - returns relevant photos
   - ```GET /api/photos/:id``` - returns photo
   - ```POST /api/photos``` - uploads/post a photo
   - ```PATCH /api/photos/:id``` - edit photo caption
   - ```DELETE /api/photos/:id``` - remove a photo

```comments```
   - ```GET /api/comments``` - shows comments
   - ```POST /api/comments``` - add a comment
   - ```PATCH /api/comments/:id``` - edit comment
   - ```DELETE /api/comments/:id``` - remove a comment

```likes```
   - ```POST /api/likes``` - like a photo
   - ```DELETE /api/likes/:id``` - un-like a photo


