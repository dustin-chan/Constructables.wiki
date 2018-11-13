## USERS

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary         |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| image_url       | string    | indexed                   |
| description     | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
indexed on username, email and session token
image_url is indexed

## PROJECTS

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| featured       | boolean   | not null              |
| category       | string    | not null              |
| image_url      | string    | not null, indexed     |
| description    | string    | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
user_id references USERS, is indexed
image_url is indexed

## STEPS

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| project_id     | integer   | not null, foreign key |
| body           | string    |                       |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
project_id references PROJECTS, is indexed

## COMMENTS

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| project_id  | string    | not null, indexed, foreign key |
| parent_id   | string    | indexed, foreign key           |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
user_id references USERS, is indexed

## ASSETS

| column name   | data type | details               |
|-------------  |-----------|-----------------------|
| id            | integer   | not null, primary key |
| assetable_id  | integer   | foreign key, indexed  |
| assetable_type| string    | foreign key, indexed  |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
assetable_id references COMMENTS and STEPS, is indexed

## FAVORITES

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| project_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
user_id references USERS, is indexed
project_id references PROJECTS, is indexed

## VIEWS

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| project_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
user_id references USERS, is indexed
project_id references PROJECTS, is indexed

## FOLLOWS

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| follower_id | integer   | not null, foreign key |
| followee_id | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
follower_id and followee_id reference USERS, are indexed

## MESSAGES

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null, foreign key |
| receiver_id | integer   | not null, foreign key |
| body        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
sender_id and receiver_id reference USERS, are indexed