## `Users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique                  |
| password    | string.binary | not null,             |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |
* index on `email, unique: true`
* index on `username, unique: true`

## `Cars`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| ownerId     | integer   | not null, foreign key |
| name        | string    | not null              |
| description | text      |                       |
| brand       | string    | not null              |
| model       | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| imageURL    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| carId       | integer   | not null, foreign key |
| content     | text      | not null              |
| rating      | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* `userId` references `user` table
* `carId` references `car` table