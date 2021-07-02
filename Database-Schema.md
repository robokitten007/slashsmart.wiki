# Postgres Database Schema
## `users`
|  column name | data type   | details  |
|---|---|---|
|`id`| integer | not null, primary key |
|`name` | string  | not null, indexed, unique  |
|`email`| string  | not null, indexed, unique  |
| `password_digest`  | string  | not null   |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at` | datetime  | not null  |
| `updated_at` | datetime  | not null  |
- index on `name, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
## `friends`
| column name | datatype  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
| `user_id`  | integer  | not null, indexed, foreign key, [:user_id, :friend_id, unique: true]  |
| `friend_id`  | integer  | not null, indexed, foreign key  |
| `created_at` | datetime  | not null  |
| `updated_at` | datetime  | not null  |

- index on `user_id`
- index on `friend_id`
- `user_id` foreign key referencing `users`
- `friend_id` foreign key referencing `users`
- index on `[:user_id, :friend_id, unique: true]`
## `bills`
|column name | data type | details |
|---|---|---|
| `id`  | integer | not null, primary key |
| `author_id`  | integer | not null, indexed, foreign key  |
| `partner_id`  | integer   | not null, indexed, foreign key  |
| `description`  | string  | not null  |
| `category` | string  | |
| `notes`  | text  | |
| `amount`  | integer  | not null   |
| `amount_paid`  | integer  | not null   |
| `created_at` | datetime  | not null  |
| `updated_at` | datetime  | not null  |

- index on `author_id, unique: true`
- index on `partner_id, unique: true`
- `author_id `foreign key referencing `users`
- `partner_id`foreign key referencing `users`

## `comments`
|column name | data type | details |
|---|---|---|
| `id`  | integer | not null, primary key |
| `author_id`  | integer | not null, indexed, foreign key  |
| `transaction_id`  | integer   | not null, indexed, foreign key  |
| `body`  | string  | not null  |
| `created_at` | datetime  | not null  |
| `updated_at` | datetime  | not null  |

- index on `author_id,unique: true`
- index on `transaction_id, unique: true`
- `author_id` foreign key referencing `users`
- `transaction_id` foreign key referencing `bills`