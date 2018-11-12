## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `projects`
* `GET /api/projects` - return relevant projects filtered by data/params
* `GET /api/project/:id` - returns a project
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

### `favorites`
* `POST /api/projects/:project_id/favorites` - favorite a project
* `DELETE /api/projects/:project_id/likes` - unfavorite a project