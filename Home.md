RevSpace is a full-stack web application that allows users to register for an Account to make posts on the Social Media Application. Posts can be liked and commented on by other various users. Users are also able to modify their own user profiles.

This wiki provides information on the backend server, the frontend web app, and the system testing for the frontend web app.

This repository houses two sub-repositories:

## revspace-backend
This repository contains the source code for a Maven project that can be used to build the backend web server.

## revspace-frontend
This repository is further subdivided into two additional projects:

### RevSpaceWebApp
This Angular project is the main frontend web app.

To run the web app locally:
1. Clone the revspace-frontend repository
2. Download angular dependencies by running `npm install` in the RevSpaceWebApp subdirectory
3. Run `ng serve` in the RevSpaceWebApp subdirectory to deploy a development server

To build the web app, run `ng build` in the RevSpaceWebApp directory instead, which will generate static web files in `./dist/RevSpaceWebApp`.

By default, `ng serve` runs in development mode, which requires that the [Backend Server](https://github.com/Revature-RevSpace/revspace-backend/wiki) is also running locally, while `ng build` builds in production mode, which will look for the backend server at the production server's URL. See [Environment Configuration](https://github.com/Revature-RevSpace/revspace-application/wiki/Environment-Configuration) for more information on configuring the web app.

### frontend-tests
This Maven project tests a running frontend web app by using Selenium to simulate user interaction with a web browser.