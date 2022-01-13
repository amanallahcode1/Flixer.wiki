## users

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| username    | string    | not null, unique     |
| email       | string    | not null, unique     |
| hPassword   | string    | not null, unique     |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |

## movies

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| name        | string    | not null, unique     |
| director    | string    | not null, unique     |
| date_release| string    | not null, unique     |
| genre       | string    | not null, unique     |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |


## streaming_services

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| name        | string    | not null             |
| num_movies  | integer   | not null, fk         |
| createdAt   | datetime  | not null             |
| updatedAt   | datetime  | not null             |


