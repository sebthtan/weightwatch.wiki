## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| firstName | string | not null |
| lastName | string | not null|
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* Sequelize `hasMany` `Bookings` association
* Sequelize `hasMany` `Reviews` association
* Sequelize `hasOne` `Hosts` association

## `Hosts`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId | integer | not null, foreign key |
* `userId` references `Users` Table
* Sequelize `hasMany` `Listings` association
* Sequelize `hasOne` `Users` association
