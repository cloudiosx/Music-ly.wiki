# Database Schema

![DB Schema](https://res.cloudinary.com/dbtsjperv/image/upload/v1639625373/Music.ly/DB%20Schema/Screen_Shot_2021-12-15_at_10.29.18_PM_pacqfb.png)

## `Users`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
fullName  | varchar | not null
userName  | varchar | not null, unique
emailAddress  | varchar | not null, indexed, unique
hashedPassword  | varchar | not null
photoUrl  | varchar | not null
s3Name  | varchar | not null
verified  | boolean | not null, default=False
created_at  | datetime | not null
updated_at  | datetime | not null
* A User hasMany Videos
* A User hasMany Comments
* A User hasMany Follows
* A User hasMany Likes

## `Videos`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
videoURL  | string | not null
s3Name | string | not null
videoType | string | not null
topic | string | nullable
music | string | nullable
caption  | string | nullable
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* Videos belongsTo a User

## `Hashtags`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
videoId  | integer | not null, foreign key
hashTag  | string | nullable
created_at  | datetime | not null
updated_at  | datetime | not null
* `videoId` references `videos` table
* Hashtags belongsTo A Video

## `Comments`
Column Name  | Data Type | Details
------------- | ------------- | -------------
id  | integer | not null, primary key
userId  | integer | not null, foreign key
videoId  | integer | not null, foreign key
content  | string | not null
likes  | integer | not null
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `videoId` references `videos` table
* Comments belongsTo A User
* Comments belongsTo A Video

## `videoLikes`
Column Name  | Data Type | Details
------------- | ------------- | -------------
userId  | integer | not null, foreign key
videoId  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `videoId` references `videos` table

## `commentLikes`
Column Name  | Data Type | Details
------------- | ------------- | -------------
userId  | integer | not null, foreign key
commentId  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `userId` references `users` table
* `commentId` references `comments` table

## `videoHashtags`
Column Name  | Data Type | Details
------------- | ------------- | -------------
videoId  | integer | not null, foreign key
hashtagId  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `videoId` references `videos` table
* `hashtagId` references `hashtags` table

## `Followers`
Column Name  | Data Type | Details
------------- | ------------- | -------------
personDoingTheFollow  | integer | not null, foreign key
personReceivingTheFollow  | integer | not null, foreign key
created_at  | datetime | not null
updated_at  | datetime | not null
* `personDoingTheFollow` references `users` table
* `personReceivingTheFollow` references `users` table