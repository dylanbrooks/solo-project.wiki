![Schema Photo](https://imgur.com/FhPss1A)

# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
|    bio | string     |   |
| hashedPassword | string.binary | not null, unique
| email |  string | not null, indexed, unique|



# Songs

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
|   title     |  string    | not null |
| userId      |  integer   | not null, foreign Key |


# Comments

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| description |  string    | not null|
| userId      |  integer   | not null, foreign Key |
| songId | integer | not null, foreign Key |