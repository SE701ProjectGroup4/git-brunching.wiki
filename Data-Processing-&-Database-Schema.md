# Cloud SQL
## Overview
Git-Brunching is a client-side rendering web-app developed with NodeJS backend and React frontend. Hosting and all backend functionality such as storage and serverless functions are implemented using Cloud SQL, hosting a mySQL database to store all information related to the web-app. The database stores information regarding the restaurants, users and reservations. The Express backend provides APIs to access and add to database tables.

![BEArchitecture](https://user-images.githubusercontent.com/48301204/77025467-109fc980-69f6-11ea-9d1b-f1990eb1668d.jpg)

## Database Schema
### Entities
* Restaurant: Contains details about the restaurant including its name
* Hours: Contains details about restaurant availability times including opening, closing times and the days the restaurant is open (which requires the `restaurantID`).
* TableInfo: Contains details about table information for a restaurant including max guests allowed, status of table (which requires the `restaurantID`)
* Reservation: Contains details about a reservation made by a user for a restaurant including user details, restaurant, and reservation time
* User: Contains details about the user who made the reservation. This cannot exist without a single reservation. 

![Restaurant DB Schema](https://user-images.githubusercontent.com/48301693/76732905-9805f680-67c4-11ea-9982-924fff10967b.png)

[DB schema diagram](https://dbdiagram.io/d/5e6b61044495b02c3b88336e)

![DB Schema for Sprint 1](https://i.ibb.co/fnHzcfX/dbschema-10032020.jpg)