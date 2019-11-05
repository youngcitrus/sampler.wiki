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
`GET /api/sample_packs/:id/samples` - Retrieve all samples from a sample pack 

### `sample_packs`
`GET /api/sample_packs/:id` - Retrieve all sample packs

`GET /api/sample_packs/:id` - Retrieve a sample pack

### `collections`
`GET /api/collections` - Retrieve a user's collections

`GET /api/collections/:id` - Retrieve a user's collection

`POST /api/collections` - Create a new collection

`PATCH /api/collections/:id` - Update a user's collection

`DELETE /api/collections/:id` - Delete a user's collection

### `liked_samples`
`POST /api/samples/:sample_id/liked_samples` - Like a sample

`DELETE /api/samples/:sample_id/liked_samples` - Unlike a sample

### `liked_sample_packs`
`POST /api/sample_packs/:sample_pack_id/liked_sample_packs` - Like a sample pack

`DELETE /api/sample_packs/:sample_pack_id/liked_sample_packs` - Unlike a sample
