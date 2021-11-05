<iframe width="560" height="315" src='https://dbdiagram.io/embed/618171fed5d522682df5839e'> </iframe>

***

### Users

| column name     | data type | details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| name            | varchar   | not null         |
| username        | varchar   | not null         |
| email           | varchar   | not null, unique |
| hashed_password | bytea     | not null         |
| profile_image   | varchar   |                  |
| location        | varchar   |                  |
| friends         | array     |                  |
| created_at      | timestamp | not null         |
| updated_at      | timestamp | not null         |


### Checkins

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| description | varchar   |              |
| image       | varchar   |              |
| rating      | numeric   |              |
| badge_id    | integer   | not null, fk |
| drink_id    | integer   | not null, fk |
| location_id | integer   | not null, fk |
| user_id     | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `user_id` references `Users` table
* `badge_id` references `Badges` table
* `drink_id` references `Drinks` table
* `location_id` references `Locations` table


### Badges

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| image       | varchar   |              |
| user_id     | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `user_id` references `Users` table

### Drinks

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| description | varchar   | not null     |
| ingredients | array     | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `group_id` references `Group` table
* `owner_id` references `Users` table



### Locations

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| name        | varchar   | not null     |
| description | varchar   | not null     |
| image       | varchar   |              |
| rating      | numeric   |              |
| coordinates | array     | not null     |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

### Comments

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| content     | varchar   | not null     |
| owner_id    | integer   | not null, fk |
| checkin_id  | integer   | not null, fk |
| created_at  | timestamp | not null     |
| updated_at  | timestamp | not null     |

* `owner_id` references `Users` table
* `checkin_id` references `Checkins` table
