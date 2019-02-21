`Users`

|  column name      |   data type   |    details                    | 
| -------------     | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `Name`            |   string      |  not null, indexed            |
| `email`           |   string      |  not null, indexed, unique    |
| `city`            |   string      |                               |
| `session_token`   |   string      |  not null, indexed, unique    |
| `password_digest` |   string      |  not null                     |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |
* index on `username, unique: true`
* index on `session-token, unique: true`
`has_many :friends`
`has_many: :reviews`
`has_many: :photos`

`Business`

|  column name      |   data type   |    details                    | 
| -------------     | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `review_id`       |   integer     |  not null,                    |
| `title`           |   string      |  not null                     |        
| `address`         |    string     |  not null                     |
| `phone number`    |   integer     |  not null, unique             |
| `description`     |   string      |  not null, indexed            |
| `picture_id`      |  integer      |  not null                     |        
| `link of website` |  string       |  not null                     |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |

* index on user_id
* has_many reviews;
* has_many :pictures

`Reviews`

|  column name      |   data type   |    details                    | 
| -------------     | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `user_id`         |   integer     |  not null, indexed, unique    |
| `business_id`     |   integer     |  not null,                    |
| `review_id`       |   integer     |  not null                     |
| `body`            |   string      |  not null, indexed            |
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |
belongs_to :user
belongs_to :business
has_many :reviews(reviews of reviews)


`Pictures`

|  column name      |   data type   |    details                    | 
| -------------     | ------------- | -------------                 |
| `id`              |   integer     |  not null, primary key        |
| `caption`         |   string      |  not null,                    |
| `business_id`     |   integer     |  not null, indexed, unique    |
| `user_id`         |   integer     |  not null, indexed, unique    | 
| `created_at`      |  datatime     |  not null                     |        
| `updated_at`      |  datatime     |  not null                     |
belongs_to :business
belongs_to :user

