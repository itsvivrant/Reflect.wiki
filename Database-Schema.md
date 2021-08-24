![](https://i.imgur.com/DADprZT.png)

## `users`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | not null, primary key |
| email           | String     | not null              |
| first_name      | String     | not null              |
| last_name       | String     | not null              |
| user_name       | String(15) | not null              |
| hashed_password | String(15) | not null, unique      |
| date_of_birth   | String     | not null              |
| created_at      | dateTime   | not null              |
| updated_at      | dateTime   | not null              |


## `happiness` 
| user_id           | Integer    | not null, unique      |
| overall_happiness | Integer    | not null, unique      |
| created_at        | dateTime   | not null              |
| updated_at        | dateTime   | not null              |

* `user_id` references `users` table

## `journals`

| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | not null, primary key |
| user_id         | Integer    | not null, unique      |
| title           | String     | not null              |
| coverUrl        | String     | not null              |
| created_at      | dateTime   | not null              |
| updated_at      | dateTime   | not null              |

* `user_id` references `users` table

## `entries`
| Column Name     | Data Type  | Details               |
|-----------------|------------|-----------------------|
| id              | Integer    | not null, primary key |
| user_id         | Integer    | not null, unique      |
| journal_id      | Integer    | not null, unique      |
| title           | String     | not null              |
| content         | String     | not null              |
| progress        | Boolean    | not null              |
| letter          | Boolean    | not null              |
| visit           | Boolean    | not null              |
| created_at      | dateTime   | not null              |
| updated_at      | dateTime   | not null              |

* `user_id` references `users` table
* `jouranl_id` references `journals` table 
