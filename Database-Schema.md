## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username | string | not null, unique
| email       | string    | not null, unique |
| hashed_password | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* unique constraint on `email` and `username`
* SQLAlchemy has many `Workouts` association
* SQLAlchemy has many `Entries` association

## `Entries`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| user_id | integer | not null, foreign key |
| body_weight | integer | |
| bench_press | integer | |
| squat | integer | |
| deadlift | integer | |
| created_at | date | not null |
| updated_at | date | not null |
* SQLAlchemy belongs to `Users` association

## `Users_Workouts` join table
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer       | not null, foreign key     |
| workout_id | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |

## `Workouts` 
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| workout_name | string | not null |
| created_by | integer | not null, foreign key |
| created_at | date | not null |
| updated_at | date | not null |
* SQLAlchemy has many `Users` association
* SQLAlchemy has many `Exercises` association

## `Workouts_Exercises` join table
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| workout_id | integer | not null, foreign key |
| exercise_id | integer | not null, foreign key |
| sets | integer | not null |
| repetitions | integer | not null |
| created_at | date | not null |
| updated_at | date | not null |

## `Exercises` 
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| exercise_name | string | not null |
| picture_url | string | |
| created_at | date | not null |
| updated_at | date | not null |
* SQLAlchemy has many `Workouts` association