# Incapables Database Schema
![](https://i.ibb.co/Wzbs0QQ/Incapables-Schema.png)

# `users`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique | 
| hashed_password | string | not null | 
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
| user_id | integer | not null, foreign key | 
| category_id | integer | foreign key | 
| title | string | not null | 
| content | text | not null | 
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |

# `images`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key | 
| project_id | integer | foreign key | 
| image | string | not null | 
| content | text | not null | 
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |

# `comments`
| column name | datatype | details |
|-|-|-|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key | 
| project_id | integer | not null, foreign key | 
| content | string | not null |
| createdAt | datetime | not null | 
| updatedAt | datetime | not null |












