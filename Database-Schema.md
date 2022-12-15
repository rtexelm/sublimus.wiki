# Postgres Database Schema

## `users`

| Column Name       | Data Type | Details                   |
|-------------------|:---------:|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique:true`
- index on `session_token, unuqie:true`
- `has_many wishlisted_films`
- `has_one wishlist`

## `films`

| Column Name   | Data Type | Details                   |
|---------------|:---------:|---------------------------|
| `id`          |  integer  | not null, primary key     |
| `title`       |   string  | not null, indexed, unique |
| `director`    |   string  | not null                  |
| `year`        |  integer  | not null, indexed         |
| `description` |    text   | not null                  |
| `price`       |   string  | not null                  |
| `created_at`  |  datetime | not null                  |
| `updated_at`  |  datetime | not null                  |

- index on `title, unique:true`
- index on `year`
- `has_many :cart_items` 

## `cart_items`

| Column Name  | Data Type | Details                        |
|--------------|:---------:|--------------------------------|
| `id`         |  integer  | not null, primary key          |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `film_id`    |  integer  | not null, indexed, foreign key |
| `quantity`   |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

- `user_id` references `users`
- `film_id` references `films`
- index on `[:film_id, :user_id], unique: true`
- `belongs_to user`
- `belongs_to film`

// Composite index on `film_id` to `user_id` prohibits multiple instances of the same film in a cart