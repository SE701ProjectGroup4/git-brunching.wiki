You've just forked the main repository, you've set up a working branch and you're ready to start development. (Well, you should be if you've followed the [git workflow](https://github.com/SE701Group3/git-brunching/wiki/Git-Workflow))

The next thing you need to do is set up your dev environment in order to be able to view the web app and run tests.

As the front and backend of this application are developed in javascript, the primary tool that youll need to install is Node.js, a dependency manager for JavaScript projects. We reccomend downloading the LTS version of node from [here.](https://nodejs.org/en/)

## Installing dependencies
Once you've downloaded node, you'll need to install all of the required libraries by using `npm i` in both the frontend and backend folders on your chosen command line tool.

Once you've got these modules installed, you're all set up!

## Running the backend

All of these commands should be run at the ./backend directory
#### Production

`$ npm start`

- This will build then run the project for production.
- The connection address will be displayed in the console.

#### Development

`$ npm run dev`

- This will build the project for development use.
- Nodemon will monitor the project files and automatically restart the server whenever new changes are saved.
- The connection address will be displayed in the console.

#### Testing

`$ npm run test`

- Run all unit tests and display a report.

#### Linting

`$ npm run lint`

- This will inspect all files and report any linting issues.
- This project follows the popular [Airbnb style guide.](https://github.com/airbnb/javascript)

`$ npm run lintfix`

- Attempts to autofix any linting violations.  
  \*Note. This may not be able to fix everything. Which means you will need to manually fix them.

Before making a pull request. Please ensure your code passes all tests and linting.  
Prettier is an optional extension for most common IDE's. This will help with formatting/linting as you code.

## Running the front end

#### Development
To start the frontend, you'll only need to run `npm run start` at the ./frontend directory.

#### Linting
You can also run `npm run lint` to see all code style issues. See [Airbnb style guide.](https://github.com/airbnb/javascript)