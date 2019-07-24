Welcome to the surf_camp_app Schema. 

| User            | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | primary key      |
| first_name      | string    | not null         |
| last name       | string    | not null         |
| email           | string    | not null, unique |
| session_token   | string    | not null, unique |
| password_digest | string    | not null, unique |
| timestamps      | date      | not null         |


| surfspots   | data-type                | detail                |
|-------------|--------------------------|-----------------------|
| id          | integer                  | primary key           |
| host-id     | integer                  | not null, foreign key |
| title       | string                   | not null, unique      |
| description | string                   | not null              |
| price       | integer                  | not null              |
| location    | string//or link to map?? | not null              |
| timestamps  | date                     | not null              |


| Photos      | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| surfspot-id | integer   | not null, foreign key |
| img url     | string    | not null              |
| timestamp   | date      | not null              |

| Reviews     | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| surfspot-id | integer   | not null, foreign key |
| author-id   | integer   | not null, foreign key |
| body        | text      | not null              |
| timestamp   | date      | not null              |

| Bookings        | data_type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key           |
| surfspot-id     | integer   | not null, foreign key |
| user-id         | integer   | not null, foreign key |
| host-id         | integer   | not null, foreign key |
| check-in        | date      | not null              |
| check- out      | date      | not null              |
| number of guest | integer   | not null              |
| timestamp       | date      | not null              |



