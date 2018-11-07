schema

USERS

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary         |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
indexed on username, email and session token

PROJECTS

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
author_id references USERS, is indexed

PROJECT COMMENTS

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| project_id  | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
indexed on user_id, project_id
user_id references USERS
project_id references PROJECTS