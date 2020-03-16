# Cloud SQL
## Overview
Cloud SQL is used as the hosting service for the database. A relational database is used to store all the information related to the web services. The database stores information regarding the restaurants, users and reservations. The Express backend provides APIs to access and add to database tables.

## Set up
### Step 1
Add the database credentials to a '.env' file and add this to /backend. The database credentials can be found pinned on the #backend channel on the group slack page. 

### Step 2
Request you device's public IP to be added on the server. This can be done on the #backend slack group channel.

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