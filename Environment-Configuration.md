## Backend Server

The backend maven project uses the following environment variables:
* DB_URL
  * The URL of the relational database to connect to. Currently only PostgreSQL is supported.
* DB_USERNAME
  * The username for the database
* DB_PASSWORD
  * The password for the database
* SERVER_PORT
  * The port to run the server on. Defaults to 8080 if not specified.
  * Production servers being deployed from Jenkins will generally to use a different port, such as 8081

## Angular Web App

The web app angular project can currently be configured to run or build in development mode or production mode.

```sh
ng serve # serve the frontend test server in development mode
ng serve --configuration=production # serve the frontend test server in production mode
ng build --configuration=development # build the frontend's static files in development mode
ng build # build the frontend's static files in development mode
```

In development mode, the frontend web app looks for the backend API at `localhost:8080`. In production mode, the frontend web app uses the URL of the production server (these URLs are not currently configurable).

## Frontend Tests

The frontend testing maven project uses the following environment variables:

* `WEB_DRIVER_PATH`
  * The path to the selenium web driver executable, e.g. `C:/Program Files/Selenium/geckodriver.exe`
* `WEB_DRIVER_TYPE`
  * Which browser the webdriver will run. Currently allowed values are `FIREFOX` and `CHROME`.
* `WEB_APP_URL`
  * The URL to have the web browser being run by Selenium look for the web app at, e.g. `http://localhost:4200/`