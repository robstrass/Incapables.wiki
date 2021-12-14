# Incapables Database Schema
![](https://i.ibb.co/WnFB8Wh/Incapables-Schema.png)

# `users`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique | 
| hashedPassword | string | not null | 
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |

# `categories`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| category | string | not null |

# `projects`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key | 
| categoryId | integer | not null, foreign key | 
| title | string | not null | 
| content | text | not null | 
| image | string | |
| videoUrl | string | |
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |

# `comments`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key | 
| projectId | integer | not null, foreign key | 
| content | string | not null |
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |












