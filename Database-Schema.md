## Users

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| username | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime 	| not null |

* User can have many Channels
* A user can have many subscriptions

## Channel

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| user_id | string | not null, foreign key(user.id) |
| createdAt | datetime 	| not null |

* A channel can have many subscribers


## Subscribe

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key(user.id) |
| channel_id | integer | not null, foreign key(channel.id) |

* A Subscription can have one user
* A Subscription can have one channel


## Videos

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| title | string | not null |
| thumbnail | string | not null|
| channel_id | integer | not null, foreign key (channel.id) |
| game_id | integer | not null, foreign key (game.id) |
| views | integer | not null |
| createdAt | datetime 	| not null |
| updatedAt | datetime 	| not null |

* Videos belong to one channel
* Videos have one Video Info
* Videos have one Game

## Game

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key|
| game | string | not null |

* Game can have many Videos
* Games can have many Game Tags

## Video Info

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| video_id | integer | not null foreign key(video.id) |
| video_path | string | not null|
| likes | integer | not null |
| dislikes | integer | not null |
| description | string | not null |
| createdAt | datetime 	| not null |


* Video info belongs to one video

## Likes

| Column Name | Data Type | Details |
| ----------- | ----------- |  ----------- |
| id | integer | not null, primary key |
| liked | boolean | not null |
| video_id | integer | not null foreign key(video.id)|
| user_id | integer | not null foreign key(user.id) |


* Likes belong to one user
* Likes belongs to one video

## Tags

| Column Name | Data Type | Details |
| ----------- | ---------- | ------ |
| id | integer | not null, primary key|
| tags | string | not null|


* Tags can have many Game Tags

## Game Tags

| Column Name | Data Type | Details |
| ----------- | ---------- | ------ |
| id | integer | not null, primary key|
| game_id | integer | not null, foreign key(game.id)|
| tag_id | integer | not null, foreign key(tag.id)|


* Game Tags has one game
* Game Tags has one tag

