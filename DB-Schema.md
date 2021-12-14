# Database Schema

## `Users`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
name  | string | not null
username  | string | not null, unique
email  | string | not null, indexed, unique
hashedPassword  | string | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* User hasMany Videos
* User hasMany Comments
* User hasMany Follows
* User hasMany Likes


## `Comments`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
comment  | integer | not null
userId  | integer | not null, foreign key
photoId | integer | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `photoId` references `photos` table
* Comments belongsTo User
* Comments belongsTo Photos

## `Likes`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
photoId  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `photoId` references `photos` table
* Likes belongsTo User
* Likes belongsTo Posts

## `Videos`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
videoURL  | string | not null
caption  | string | not null
awsKey | string | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* Posts belongsTo User

## `Follows`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
followerId  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `followerId` references `users` table
* Follow belongsTo User