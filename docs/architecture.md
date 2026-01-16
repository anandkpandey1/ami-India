# Architecture

The Access My Info (AMI) application is a single-page web application that is primarily a static HTML, CSS, and JavaScript application. The core application logic is located in the `static/` directory.

## Frontend

The frontend is built with vanilla JavaScript and the [Tachyons CSS framework](https://tachyons.io/). The application is a step-by-step wizard that guides the user through the process of creating a formal letter to request their personal information from a company.

The application's UI is dynamically generated based on the data in the `static/data/en.json` file. This file contains a list of industries, companies, and the types of information that can be requested.

### Key Files

-   `static/index.html`: The main HTML file for the application.
-   `static/js/ami_app/init.js`: Initializes the application, loads the data, and sets up the different stages of the wizard.
-   `static/js/ami_app/template_engine.js`: A simple template engine that is used to render the UI based on the data from the JSON file.
-   `static/data/en.json`: The JSON file that contains all the data for the application.

### Data Flow

1.  When the user opens the application, the `amiApp.initialize()` function in `init.js` is called.
2.  The application loads the data from `static/data/en.json`.
3.  The `template_engine.js` is used to render the different stages of the wizard based on the loaded data.
4.  As the user goes through the wizard, their selections are stored in the `amiApp.request` object.
5.  In the final stage, the `request.js` file is used to generate the formal letter based on the user's selections.

## Backend (Optional)

The application includes an optional backend for tracking statistics about the number of requests generated for each company. The backend is built with PHP and MySQL.

### Key Files

-   `stats/process_request.php`: This is the API endpoint that the frontend calls to record a new request.
-   `stats/private/db/db_connection.php`: This file contains the database connection details.
-   `stats/install.sql`: This file contains the SQL schema for the statistics database.

When the statistics feature is enabled, the frontend will send a POST request to `stats/process_request.php` when a user generates a request. This endpoint will then insert a new record into the `ami_stats` table in the database.
