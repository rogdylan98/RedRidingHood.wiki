# **Database Schema**
DB diagram link: [here]


## `users`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| username         | string(30)  | not null, unique          |
| name             | string(100) | not null                  |
| email            | string(320) | not null, unique          |
| hashed_password  | string(255) | not null                  |
| balance          | integer     | defaults at 0             |

## `stocks`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| name             | string(100) | not null                  |
| ticker           | string(100) | not null                  |
| price            | integer     | not null                  |
| description      | string(2200)| not null                  |

## `lists`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| userid           | integer     | not null, fk              |
| name             | string(50)  | not null                  |
| created_at       | datetime    | not null                  |
| updated_at       | datetime    | not null                  |

* userid references `users` table

## `user stocks`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| id               | integer     | not null, primary key     |
| userid           | integer     | not null, fk              |
| stockid          | integer     | not null, fk              |
| shares           | integer     | not null                  |
| share_value      | integer     | not null                  |
| createdAt        | datetime    | not null                  |
| updatedAt        | datetime    | not null                  |


* userid references `users` table
* stockid references `stocks` table


## `list stocks`
| column name      | data type   | details                   |
|------------------|-------------|---------------------------|
| listid           | integer     | not null, fk              |
| stockid          | integer     | not null, fk              |

* listid references `lists` table
* stockid references `stocks` table


[here]: https://dbdiagram.io/d/61ae45ed8c901501c0e3218b