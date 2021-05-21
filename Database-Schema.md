![db-diagram](https://github.com/r-w-chen/sc-clone/blob/main/db-diagram/soundcloud-clone.png)

## Users

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|email|varchar|not null, unique|
|userName|varchar|not null, unique|
|profileImg|varchar||
|coverImg|varchar||
|hashedPassword|varchar|not null, binary string|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

## Songs

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|audio|varchar|not null|
|genre|varchar(30)|not null|
|userId|integer|not null|
|hashedPassword|varchar|not null, binary string|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|
* userId references Users table

## Comments

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|content| varchar(1000)|not null|
|userId|integer|not null, unique|
|songId|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|
* userId references Users table
* songId references Songs table

## Follows

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|followerId| integer|not null|
|userFollowedId|integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|
* followerId references Users table
* userFollowedId references Users table

## Bonus: Likes
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId| integer|not null|
|songId|integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

*userId references Users table
*songId references Songs table

## Bonus: Playlists

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|title| varchar(100) |not null|
|userId|integer|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

*userId references Users