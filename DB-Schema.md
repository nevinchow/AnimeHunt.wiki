## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| email | varchar(255) | not null, unique |
| username | varchar(100) |not null, unique   |
| hashed_password | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
| profilePic| varchar |

* one user can have many posts
* one user can have many comments 

## `posts`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| userId | int  | not null, unique   |
| upvoteCount | int | 
| downvoteCount | int |
| name | varchar(50) | not null |
| description | varchar(500) | not null |
| imageURL | varchar(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* one post can have many comments 

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | int  | pk, not null, unique  |
| userId | int | not null |
| postId | int | not null |
| description | varchar(255)  | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

![](https://i.gyazo.com/5dbf1bc5d0db92218359b890e682a775.png)

