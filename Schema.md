`Users`

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `username`        |   string      |  not null, indexed            |
| `email`           |   string      |  not null, indexed, unique    |
| `password_digest` |   string      |  not null                     |
| `session_token`   |   string      |  not null, indexed, unique    |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |

* index on username, unique: true;
* index on session-token, unique: true;

`Business`

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `user_id`         |   integer     |  not null, indexed            |
| `review_id`       |   integer     |  not null,                    |
| `title`           |   string      |  not null                     |        
| `address`         |    string     |  not null                     |
| `phone number`    |   integer     |  not null, unique             |
| `description`     |   string      |  not null, indexed            |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |
* index on user_id
* has_many  reviews;

`Reviews`

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `user_id`         |   integer     |  not null, indexed, unique    |
| `business_id`     |   integer     |  not null,                    |
| `review_id`       |   integer     |  not null                     |
| `body`            |   string      |  not null, indexed            |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |

`Pictures`

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `caption`         |   string      |  not null,                    |
| `business_id`     |   integer     |  not null, indexed, unique    |
| `user_id`         |   integer     |  not null, indexed, unique    | 
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |