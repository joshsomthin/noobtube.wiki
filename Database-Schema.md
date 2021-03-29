## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |
* User can have many Songs
* User can have many Likes
* User can have leave many Comments

## Videos

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title| string | not null |
| video_path | string | not null|
| user_id | integer | not null, foreign key (user.id) |
|views | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |

* Videos belong to one User

## 
