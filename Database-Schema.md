## `Users`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null, unique                  |
| password    | string.binary | not null,             |
| email       | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |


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

<img width="1032" alt="Screen Shot 2022-03-04 at 5 09 06 PM" src="https://user-images.githubusercontent.com/89670029/156861245-b7240092-9cac-4fc6-ae0a-8f233ad213ce.png">