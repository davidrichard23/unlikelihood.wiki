## User
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Asset
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed         |
| ticker      | string    | not null, indexed, unique |
| description | string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Portfolio
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| asset_id    | integer   | not null, foreign_key |
| shares      | float     | not null              |
| buy_date    | datetime  | not null              |
| buy_price   | float     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Watchlist
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| asset_id    | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |