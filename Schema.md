# Users
| column name  | data type  |  details |
|---|---|---|
| id  |  integer |  not null, primary key |
|  username |  string | not null, indexed, unique  |
| email  |  string | not null, indexed, unique  |
| avatar | string | not null
| password_digest  |  string | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime |  not null |
* index on username, unique: true
* index on session_token, unique: true

# Channels
| column name  | data type  |  details |
|---|---|---|
| id  |  integer |  not null, primary key |
|  title |  string | not null  |
| description  |  text |   |
| is_direct  |  boolean | not null  |
| is_private  |  boolean | not null  |
| creator_id  | integer  | not null, indexed, foreign_key  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime |  not null |
* belongs_to User

# Messages
| column name  | data type  |  details |
|---|---|---|
| id  |  integer |  not null, primary key |
|  body |  text | not null  |
| author_id  |  integer | not null, indexed, foreign_key  |
| channel_id  |  integer | not null, indexed, foreign_key  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime |  not null |
* belongs_to User
* belongs_to Channel

# Subscriptions
| column name  | data type  |  details |
|---|---|---|
| id  |  integer |  not null, primary key |
|  channel_id |  integer | not null, indexed, foreign_key  |
| user_id  |  integer | not null, indexed, foreign_key  |
| created_at  |  datetime | not null  |
| updated_at  |  datetime |  not null |
* belongs_to Channel
* belongs_to User
