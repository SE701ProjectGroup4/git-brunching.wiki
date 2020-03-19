Git-brunching is a client-side rendering web-app developed with NodeJS backend and ReactJS frontend. Hosting and all backend functionality such as storage and serverless functions are implemented using Cloud SQL, hosting a mySQL database. 

![BEArchitecture](https://user-images.githubusercontent.com/48301204/77025102-2a8cdc80-69f5-11ea-904e-8e8441cb25eb.jpg)

Cloud SQL hosts the database for the compiled web application. Where the user's activity on the web-app will trigger communication between the application and Cloud SQL. Activities such as getting a list of restaurants, available times, or booking will send requests to Cloud SQL and the appropriate response will be sent back. 

### Storage
The overall functionality of the website is driven by the pre-input restaurant data, the number of tables and available open times they specify, as well as the reservations users create. 

### Reservation and Querying
The reservations made by the users are passed back and forth between the database and the web-app. All functionality is achieved through direct communication to Cloud SQL.
