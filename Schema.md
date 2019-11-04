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

## `samples`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `file path` | string    | not null, unique          |
| `pack_id`   | integer   | not null, foreign key     |

## `sample_pack`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `image_url`   | string    | not null                  |
| `description` | text      | not null                  |

## `liked_samples`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `sample_id` | integer   | not null, foreign key |

## `liked_packs`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `pack_id`   | integer   | not null, foreign key |

## `collections`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null, indexed     |
| `description` | text      |                       |
| `user_id`     | integer   | not null, foreign key |

## `collection_items`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `collection_id` | integer   | not null, foreign key |
| `sample_id`     | integer   | not null, foreign key |

## `cart`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |

## `cart_samples`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `cart_id`   | integer   | not null, foreign key |
| `sample_id` | integer   | not null, foreign key |

## `cart_sample_packs`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `cart_id`   | integer   | not null, foreign key |
| `pack_id`   | integer   | not null, foreign key |