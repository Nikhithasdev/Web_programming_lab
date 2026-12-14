# Web Programming Lab — Cycle 5

Cycle 5 introduces server-side programming with PHP and database connectivity. The exercises progress from request handling and calculations to form processing, arrays, validation, and MySQL-backed applications.

## Aim

To build server-side web applications with PHP by processing GET and POST requests, validating input, working with arrays, and connecting to MySQL.

## Experiments

| No. | Experiment | Focus |
| ---: | --- | --- |
| 21 | Odd or Even Using GET | Read a number submitted through the GET method. |
| 22 | Factorial Using POST | Process a form submission with the POST method and calculate a factorial. |
| 23 | Electricity Bill | Calculate an electricity bill from user input and tariff slabs. |
| 24 | Form Validation Using PHP | Validate submitted form data on the server. |
| 25 | Cricket Players | Store player names in an array and display them in a table. |
| 26 | Student Array | Organize, sort, and display student names using PHP arrays. |
| 27 | Student Details | Read submitted student information and display the result. |
| 28 | Retrieve Records from a Database | Connect to a database and present records from a table. |
| 29 | Book Details Database Application | Store and display book records with PHP and MySQL. |
| 30 | Login Form with Database | Process login input and check details against a database. |

## Technology Stack

- PHP for server-side processing
- HTML for forms and output
- MySQL for database-backed exercises
- Apache or another PHP-enabled web server

## Getting Started

### Prerequisites

- PHP installed locally or included in a development stack such as XAMPP, MAMP, or WAMP
- MySQL for database exercises (Experiments 28–30)
- A modern web browser

### Run an Exercise

1. Place the project folder in the document root of your local PHP server (for example, XAMPP's `htdocs`).
2. Start the web server. Start MySQL for database exercises.
3. Open the selected exercise through the local server, for example:

   ```text
   http://localhost/<project-folder>/<exercise-folder>/
   ```

4. Follow the page prompts to submit input and view the result.

PHP files must be served through a PHP-enabled web server; opening them directly with a `file://` URL will not execute the PHP code.

### Database Exercises

Configure the MySQL database and tables expected by each database exercise, then update its local database connection settings. Do not commit real passwords or other secrets.

## Learning Outcomes

- Process form data using PHP request variables.
- Validate input and generate server-side responses.
- Organize, sort, and display data with PHP arrays.
- Retrieve and store records using PHP and MySQL.
- Understand the request and response flow between a browser and a server-side application.
