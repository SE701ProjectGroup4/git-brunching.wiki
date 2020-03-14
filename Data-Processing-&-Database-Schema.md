## Cloud SQL
### Set up
Cloud SQL is used to store data in a relational database. To be able to connect to the database, add the database credentials to a '.env' file and add this to /backend.

The database stores information regarding the restaurants, users and reservations. The Express backend provides APIs to access and add to database tables.

## Database Schema
### Entities
* Restaurant: Contains details about the restaurant including its name
* Hours: Contains details about restaurant availability times including opening and closing times (which requires the `restaurantID`)
* TableInfo: Contains details about table information for a restaurant including max guests allowed, status of table (which requires the `restaurantID`)
* Reservation: Contains details about a reservation made by a user for a restaurant including user details, restaurant, and reservation time
* User: Contains details about the user who made the reservation. This cannot exist without a single reservation. 

![DB Schema for Sprint 1](https://i.ibb.co/fnHzcfX/dbschema-10032020.jpg)