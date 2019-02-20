USERS

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| id              |   integer     |  not null, primary key        |
| username        |   string      |  not null, indexed            |
| email           |   string      |  not null, indexed, unique    |
| password_digest |   string      |  not null                     |
| session_token   |   string      |  not null, indexed, unique    |
| created_at      |  datatime     |  not null                     |        
| updated_at      |  datatime     |  not null                     |

* index on username, unique: true;
* index on session-token, unique: true;

|  column name    |   data type   |    details                    | 
| -------------   | ------------- | -------------                 |
| id              |   integer     |  not null, primary key        |
| username        |   string      |  not null, indexed            |
| email           |   string      |  not null, indexed, unique    |
| password_digest |   string      |  not null                     |
| session_token   |   string      |  not null, indexed, unique    |
| created_at      |  datatime     |  not null                     |        
| updated_at      |  datatime     |  not null                     |