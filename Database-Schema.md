Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `SongPosts` association
- Sequelize `hasMany` `Notes` association
<!-- - Sequelize `belongsToMany` `Chirps` through `Likes` as `LikedChirps` association -->

## `SongPosts`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `songPostTitle`       | string   | not null                       |
| `songTitle`           | string    | not null                      |
| `album`               | string    | not null                      |
| `artist`              | string    | not null                      |
| `songLink`            | string    |
| `userInput`          | text    |                        |
| `userId`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `authorId` references `Users` table
- index on `authorId`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Notes` association
- Sequelize `belongsToMany` `Users` through `Likes` as `LikedUsers` association

## `Notes`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `userId`          | integer   | not null, indexed, foreign key |
| `songPostId`      | integer   | not null, indexed, foreign key |
| `userInput`       | string    | not null                       |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- `userId` references `Users` table
- `chirpId` references `Chirps` table
- unique index on `[chirpId, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Chirps` association

