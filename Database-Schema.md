# Database Schema

## users

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| username        | string        | not null, indexed        |
| email           | string        | not null, indexed, unique|
| password_digest | string        | not null                 |
| session_token   | string        | not null, indexed, unique|
| created_at      | datetime      | not null                 |
| updated_at      | datetime      | not null                 |


## spots

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| owner_id        | integer       | not null, foreign key    |
| address         | string        | not null, indexed, unique|
| category        | string        | not null                 |
| title           | string        | not null                 |
| image_url       | string        | not null                 |
| price           | integer       | not null                 |
| description     | text          | not null                 |
| created_at      | datetime      | not null                 |
| updated_at      | datetime      | not null                 |

## reviews

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| user_id         | integer       | not null, indexed, foreign key    |
| spot_id         | integer       | not null, indexed, foreign key    |
| rating          | integer       | not null                 |
| description     | text          | not null                 |
| created_at      | datetime      | not null                 |
| updated_at      | datetime      | not null                 |

## Bookings

| column name     | data type     | details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| user_id         | integer       | not null, indexed, foreign key    |
| spot_id         | integer       | not null, indexed, foreign key    |
| start_date      | datetime      | not null                 |
| end_date        | datetime      | not null                 |
| created_at      | datetime      | not null                 |
| updated_at      | datetime      | not null                 |