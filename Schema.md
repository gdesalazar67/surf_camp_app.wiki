Welcome to the surf_camp_app Schema. 

| Users            | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | primary key      |
| first_name      | string    | not null         |
| last name       | string    | not null         |
| email           | string    | not null, unique |
| session_token   | string    | not null, unique |
| password_digest | string    | not null, unique |
| zip_code        | integer   | not null         |
| timestamps      | date      | not null         |

add_index :users, session_token\ 
user has_many surfspots\
user has_many reviews \
user has_many bookings \
host has_many bookings


| surfspots   | data-type                | detail                |
|-------------|--------------------------|-----------------------|
| id          | integer                  | primary key           |
| host_id     | integer                  | not null, foreign key |
| title       | string                   | not null, unique      |
| description | string                   | not null              |
| price       | integer                  | not null              |
| lat         | integer                  | not null              |
| long        | integer                  | not null              |
| max_guest   | integer                  | not null              |
| campfire?   | boolean                  | not null              |
| pets?       | boolean                  | not null              |
| toilets?    | boolean                  | not null              |
| showers?    | boolean                  | not null              |
| wifi?       | integer                  | not null              |
| water?      | boolean                  | not null              |
| tent?       | boolean                  | not null              |
| timestamps  | date                     | not null              |

add_index :surfspots, :host_id, :lat, :long, :price, :title\
surfspot belongs_to user\
surfspot has_many photos\
surfspot has_many reviews\
surfspot has_many bookings\
surfspot has_many activities

| Photos      | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| surfspot_id | integer   | not null, foreign key |
| img url     | string    | not null              |
| timestamp   | date      | not null              |

add_index :photos, :surfspot_id\
photos belong_to surfspot


| Reviews     | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| surfspot_id | integer   | not null, foreign key |
| author_id   | integer   | not null, foreign key |
| body        | text      | not null              |
| timestamp   | date      | not null              |

add_index :reviews, surfspot_id, :author_id\
reviews belong_to surfspot\
reviews belong_to user

| Bookings        | data_type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | primary key           |
| surfspot_id     | integer   | not null, foreign key |
| user_id         | integer   | not null, foreign key |
| host_id         | integer   | not null, foreign key |
| check_in        | date      | not null              |
| check_out       | date      | not null              |
| number_of_guest | integer   | not null              |
| timestamp       | date      | not null              |

add_index :bookings, :surfspot_id, :user_id, :host_id\
booking belongs_to surfspot\
booking belongs_to user\
booking belongs_to host

| activities        | data-type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | primary key           |
| surfspot_id       | integer   | not null, foreign_key |
| night_life        | boolean   | not null              |
| restaurants       | boolean   | not null              |
| surf_shop         | boolean   | not null              |
| fishing           | boolean   | not null              |
| hiking            | boolean   | not null              |
| wildlife watching | boolean   | not null              |
| biking            | boolean   | not null              |

add_index: :activities, :surfspot_id\
activity belongs_to surfspot 