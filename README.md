# Access My Info (AMI)

Access My Info (AMI) is a web application that helps people create legal requests for copies of their personal information from data operators. AMI is a step-by-step wizard that results in the generation of a personalized formal letter requesting access to the information that an operator stores and utilizes about a person.

This is a placeholder application meant to be customized. For a full guide on running an Access My Info campaign, check out [https://accessmyinfo.org](https://accessmyinfo.org).

- [Architecture](#architecture)
- [Setup](#setup)
- [Running Locally](#running-locally)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](./docs/contributing.md)

## Architecture

The application is a static HTML, CSS, and JavaScript application. The core application logic is in the `static/` directory. The application uses a JSON file (`static/data/en.json`) to populate the user interface with industries, companies, and data types.

An optional statistics tracking feature is available, which requires a PHP and MySQL backend. The code for this feature is in the `stats/` directory.

### Architecture Diagram (ASCII)

```
+---------------------+      +---------------------+      +---------------------+
|      User           |----->|   Static Frontend   |<---->|  Optional Backend   |
| (Web Browser)       |      | (HTML/CSS/JS)       |      | (PHP/MySQL)         |
+---------------------+      +---------------------+      +---------------------+
                                     |
                                     |
                             +-------v-------+
                             |  JSON Data    |
                             | (static/data) |
                             +---------------+
```

For more details, see the [architecture documentation](./docs/architecture.md).

## Setup

### Static Application

1.  Clone this repository:
    ```bash
    git clone https://github.com/OpenEffect/access-my-info.git
    ```
2.  Navigate to the `static` directory:
    ```bash
    cd access-my-info/static
    ```

### Optional Statistics Backend

1.  You will need a web server with PHP and MySQL.
2.  Create a new MySQL database.
3.  Copy `stats/private/db/db_connection_template.php` to `stats/private/db/db_connection.php`.
4.  Update the new `db_connection.php` file with your database credentials.
5.  Execute the `install.sql` script in your MySQL database to create the required tables.

## Running Locally

### Static Application

You can serve the `static` directory using any simple web server. For example, using Python's built-in web server:

```bash
# From the static/ directory
python3 -m http.server
```

Then open your web browser to `http://localhost:8000`.

### Optional Statistics Backend

If you have a local PHP development environment (like MAMP, WAMP, or XAMPP), you can configure it to serve the `static` directory. Make sure to use `index.php` instead of `index.html` in the `static` directory.

## Testing

There is no automated test suite for this project. To test the application:

1.  Run the application locally.
2.  Open the application in your web browser.
3.  Manually go through the steps of creating a request.
4.  Verify that the request is generated correctly.
5.  If you are using the statistics backend, verify that the request is logged in the database.

## Deployment

To deploy the application, simply copy the contents of the `static` directory to your web server. If you are using the statistics backend, you will also need to deploy the `stats` directory and configure your web server to run PHP scripts.
