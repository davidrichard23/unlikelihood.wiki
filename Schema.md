## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| portfolio_ids   | array     |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## stocks
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed         |
| ticker      | string    | not null, indexed, unique |
| description | string    |                           |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## portfolios
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| stock_id    | integer   | not null, foreign_key |
| shares      | float     | not null              |
| buy_date    | datetime  | not null              |
| buy_price   | float     | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## watches
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign_key |
| stock_id    | integer   | not null, foreign_key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |