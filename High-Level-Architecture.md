Git-brunching is a client-side rendering web-app developed with NodeJS backend and ReactJS frontend. Hosting and all backend functionality such as storage and serverless functions are provided by Firebase to create an SSOT (single source of truth).

![BEArchitecture](https://i.ibb.co/HNhBQCS/backendarchitecture.jpg)

Firebase responds with the compiled web application.t Where the user's activity on the web-app will trigger communication between the application and Firebase. Activities such as getting a list of restaurants, available times, or booking will send requests to Firebase and the appropriate response will be sent back. 

### Storage
The overall functionality of the website is driven by the pre-input restaurant data, the number of tables and available open times they specify, as well as the reservations users create. 

### Reservation and Querying
The reservations made by the users are passed back and forth between the database and the web-app. The majority of these functionalities are achieved by communicating with API endpoints in the form of [Cloud Functions](https://firebase.google.com/docs/functions) (Google equivalent of AWS Lambda) provided by Firebase. Heavy activities such as creating and pushing the reservation booking onto the database will require a high amount of resources for data processing. Therefore, these processes are achieved through the usage of Cloud functions in the backend. Lighter functionalities such as querying search for existing entries do not require a high amount of resources, therefore it is achieved through direct communication to Firebase. 
