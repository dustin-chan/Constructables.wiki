## USERS

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary         |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| description     | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
indexed on username, email and session token

## PROJECTS

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| featured       | boolean   | not null              |
| category       | string    | not null              |
| description    | string    |                       |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
author_id references USERS, is indexed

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
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
user_id references USERS, is indexed

## PROJECT_COMMENT

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| project_id  | integer   | not null, foreign key |
| comment_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
project_id references PROJECTS, is indexed
comment_id references COMMENTS, is indexed

## PARENT_COMMENT_CHILD_COMMENT

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| id                | integer   | not null, primary key |
| parent_comment_id | integer   | not null, foreign key |
| child_comment_id  | integer   | not null, foreign key |
| created_at        | datetime  | not null              |
| updated_at        | datetime  | not null              |
parent_comment_id and child_comment_id reference COMMENTS, are indexed

## ASSETS

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| step_id     | integer   | foreign key           |
| project_id  | integer   | foreign key           |
| comment_id  | integer   | foreign key           |
| user_id     | integer   | foreign key           |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
step_id references STEPS, is indexed
project_id references PROJECTS, is indexed
user_id references USERS, is indexed
comment_id references COMMENTS, is indexed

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