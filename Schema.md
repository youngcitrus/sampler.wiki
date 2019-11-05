# Database Schema
## `user`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `image_url`       | string    |                           |

* `user` has many `collections` 
* `user` has many samples he/she has liked (`liked_samples`)
* `user` has many sample packs he/she has liked (`liked_packs`)
* `user` has one `cart`

## `sample`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `file_path` | string    | not null, unique          |
| `pack_id`   | integer   | not null, foreign key     |

* `pack_id` references the `sample_pack` table
* `sample` belongs to a `sample_pack`
* [name, pack_id] unique: true

## `sample_pack`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `image_url`   | string    | not null                  |
| `description` | text      | not null                  |

## `liked_sample`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `sample_id` | integer   | not null, foreign key |

* `user_id` references the `user` table
* `sample_id references the `sample` table
* `liked_sample` belongs to a `user` and a `sample`

## `liked_pack`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `pack_id`   | integer   | not null, foreign key |

* `user_id` references the `user` table
* `pack_id references the `sample_pack` table
* `liked_pack` belongs to a `user` and a `sample_pack`

## `collection`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | text      |                       |
| `user_id`     | integer   | not null, foreign key |

* `[ title, user_id] unique: true`
* `user_id` references the `user` table
* `collection` belongs to a `user`
* `collection` has many `samples`

## `collection_item`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `collection_id` | integer   | not null, foreign key |
| `sample_id`     | integer   | not null, foreign key |

* `collection_id` references `collection` table
* `sample_id` references `sample` table
* `[collection_id, sample_id] unique: true`
* `collection_item` belongs to a `collection` and a `sample`

## `cart`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |

* `user_id` references the `user` table
* `cart` belongs to `user`

## `cart_samples`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `cart_id`   | integer   | not null, foreign key |
| `sample_id` | integer   | not null, foreign key |

* `cart_id` references `cart` table
* `sample_id` references `sample` table
* `[cart_id, sample_id] unique: true`

## `cart_sample_packs`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `cart_id`   | integer   | not null, foreign key |
| `pack_id`   | integer   | not null, foreign key |

* `cart_id` references `cart` table
* `pack_id` references `sample_pack` table
* `[cart_id, pack_id] unique: true`