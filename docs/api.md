# API

Since the Access My Info (AMI) application is a static web application, it does not have a traditional API. However, the application is driven by a JSON data file, and it has an optional backend for tracking statistics.

## JSON Data Structure

The main data for the application is stored in the `static/data/en.json` file. This file contains the following top-level keys:

-   `request_subject_line`: The subject line for the email request.
-   `request_pdf_filename`: The filename for the generated PDF request.
-   `industries`: An array of industry objects.
-   `companies`: An array of company objects.
-   `info_categories`: An array of information category objects.
-   `personal_identifiers`: An array of personal identifier objects.

### Industry Object

```json
{
    "id": "telco",
    "name": "Telecommunications",
    "icon": "img/industries/telecommunications.svg",
    "description": "Your phone call records, web browsing history, geolocation, and device identifiers."
}
```

### Company Object

```json
{
    "name": "Telco 1",
    "id": "Telco1",
    "logo": "img/industries/telecommunications.svg",
    "contact": {
        "title": "The Privacy Manager, Telco 1",
        "has_mail": true,
        "has_email": true,
        "address1": "3rd Floor, Telco1 HQ, P.O. Box 5435",
        "city": "Telco City",
        "region": "TC",
        "postalcode": "123456",
        "country": "",
        "email": "PrivacyManager@telco1.telco"
    },
    "industry": "telco"
}
```

### Info Category Object

```json
{
    "name": "Call logs",
    "id": "call_logs",
    "description": "E.g. numbers dialed, times and dates of calls, call durations, routing information, and any geolocational or cellular tower information associated with the calls)",
    "industries": ["telco"]
}
```

### Personal Identifier Object

```json
{
    "name": "First Name",
    "id": "firstname",
    "description": "Your first name",
    "industries": ["telco", "fitness", "dating"]
}
```

## Statistics API Endpoint

The optional statistics backend has a single API endpoint for tracking the number of requests generated for each company.

### `POST /stats/process_request.php`

This endpoint is used to record a new request. It expects a POST request with the following parameters:

-   `ami_company`: The ID of the company for which the request was generated.
-   `ami_lang`: The language of the request.
-   `ami_hmac`: A HMAC hash of the company ID and a secret token.
-   `ami_stats_token`: A secret token to prevent abuse.

This endpoint will return a JSON response with a single key, `status`, which will be either `success` or `error`.
