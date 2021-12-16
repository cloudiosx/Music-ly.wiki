# Database Schema

![DB Schema](https://res.cloudinary.com/dbtsjperv/image/upload/v1639624611/Music.ly/DB%20Schema/Screen_Shot_2021-12-15_at_10.15.38_PM_unxmiu.png)

## `Users`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
fullName  | varchar | not null
userName  | varchar | not null, unique
emailAddress  | varchar | not null, indexed, unique
hashedPassword  | varchar | not null
photoUrl  | varchar | not null
awsKey  | varchar | not null
verified  | boolean | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* A User hasMany Videos
* A User hasMany Comments
* A User hasMany Follows
* A User hasMany Likes


## `Comments`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
videoId  | integer | not null, foreign key
userId  | integer | not null, foreign key
comment  | string | not null
likes  | integer | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `videoId` references `videos` table
* Comments belongsTo A User
* Comments belongsTo A Video

## `Likes`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
videoId  | integer | foreign key
commentId  | integer | foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `videoId` references `videos` table
* `commentId` references `comments` table
* Likes belongsTo a User
* Likes belongsTo a Video
* Likes belongsTo a Comment

## `Videos`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
videoURL  | string | not null
awsKey | string | not null
videoType | string | not null
topic | string | not null
music | string | not null
caption  | string | not null
hashTags | string | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* Videos belongsTo a User

## `Followers`
Column Name  | Data Type | Details
------------- | ------------- | -------------
personDoingTheFollow  | integer | not null, foreign key
personReceivingTheFollow  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `personDoingTheFollow` references `users` table
* `personReceivingTheFollow` references `users` table
* Followers belongsTo User