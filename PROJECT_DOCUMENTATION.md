# Project Documentation: Access My Info

## 1. General Project Description

Access My Info (AMI) is a web application that helps people create legal requests for copies of their personal information from data operators. It's a step-by-step wizard that generates a personalized formal letter requesting access to the information that an operator stores and utilizes about a person. This project is a placeholder application meant to be customized and deployed by different organizations.

## 2. Customization

To customize the AMI application, you will need to perform the following steps:

*   **Replace Logos:** Replace the placeholder logos in `static/img/logo.png` with your organization's logo.
*   **Update Organization Name:** Search for `{{YOUR ORG}}` in the `static/index.html` file and replace it with your organization's name.
*   **Update Contact Information:** In `static/index.html`, update the contact email address in the "About this project" section.
*   **Update Privacy Policy:** Review and update the privacy policy in the footer of `static/index.html` to comply with your local jurisdiction.
*   **Share Buttons:** Update the share button links in `static/index.html` to point to your organization's social media and share text.

## 3. Data Model

The application's data is stored in `static/data/en.json` (and `fr.json` for the French version). This file contains the following structured information:

*   **Industries:** These are the types of businesses or organizations that users start their request by selecting. Each industry must have a `name`, `id`, `description`, and `icon`.
*   **Companies:** These are the organizations to which the user sends a request. Each company must have a `name`, `id`, `logo`, `contact` information, and be assigned an `industry`.
*   **Info Categories:** These are the types of personal information that companies might hold on people. Each info category must have a `name`, `id`, `description`, and be assigned one or more `industries`.
*   **Personal Identifiers:** These are included in a request so the company can find the requester in their records. Each personal identifier must have a `name`, `id`, `description`, and be assigned one or more `industries`.

## 4. Frontend

The frontend of the application is a static HTML website located in the `static` directory. The main file is `index.html`. The application uses a simple JavaScript-based template engine to populate the HTML with data from the `en.json` file.

The core application logic is located in `static/js/ami_app/`. The main script is `init.js`, which initializes the application, loads the data, and sets up the different stages of the request wizard. The other JavaScript files in this directory handle specific parts of the application, such as company selection, information selection, and request generation.

## 5. Statistics

The application includes an optional feature to track the number of requests created. This feature requires a PHP web server and a MySQL database.

*   **Setup:**
    1.  Create a new MySQL database.
    2.  Copy `stats/private/db/db_connection_template.php` to `stats/private/db/db_connection.php` and edit the new file with your database credentials.
    3.  Execute the `install.sql` script to create the required database tables.
*   **Usage:**
    *   `stats/index.php` displays a simple table of how many stats each company has received.
    *   `stats/process_request.php` is the endpoint that the frontend sends its statistics form data to. You will have to configure `static/index.php` to point to the right URL.
