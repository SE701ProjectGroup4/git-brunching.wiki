To set up the Cloud SQL database:

1.  Create a MySQL instance via the Google Cloud console
2.  Create a database
3.  Set up a user that the Express backend can use to connect to the database (User tab -> Create user account. Set "Allow any host(%)".)
4.  Add the IPv4 address of the machine that is running the backend to the authorization whitelist (Authorization -> Add network)

Connect to the database with a database editor such as MySQL Workbench to edit database tables.

In the backend, create a .env file containing:

`DB_HOST=<Database IP found on Google SQL Overview>`
`DB_DATABASE=<database name>`
`DB_USER=<username>`
`DB_PASS=<password>`

