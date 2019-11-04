# Backend Routes

HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
`GET /api/users` - Retrieve a user

`POST /api/users` - Create new user

### `session`
`POST /api/session` - Log in

`DELETE /api/users` - Log out

### `samples`
`GET /api/samples/:id` - Retrieve all samples

`GET /api/tracks/:id` - Retrieve a sample

### `sample_packs`
`GET /api/sample_packs/:id` - Retrieve all sample packs

`GET /api/sample_packs/:id` - Retrieve a sample pack

### `collections`
`GET /api/collections` - Retrieve a user's playlists

`GET /api/collections/:id` - Retrieve a user's playlist

`POST /api/collections` - Create a new playlist

`PATCH /api/collections/:id` - Update a user's playlist

`DELETE /api/collections/:id` - Delete a user's playlist

### `liked_samples`
`POST /api/samples/:sample_id/liked_samples` like a sample

`DELETE /api/samples/:sample_id/liked_samples` unlike a sample

### `liked_sample_packs`
`POST /api/sample_packs/:sample_pack_id/liked_sample_packs` like a sample pack

`DELETE /api/sample_packs/:sample_pack_id/liked_sample_packs` unlike a sample
