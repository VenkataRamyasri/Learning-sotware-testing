# User Management API Testing – Postman & Newman
## Project Overview
This project focuses on practising REST API testing using Postman and Newman. It covers API request execution, HTTP methods, environment variables, collection management and command-line execution.
## Tools & Technologies
- Postman
- Newman
- Node.js
- npm
- JSONPlaceholder API
## API Methods Practised
- GET – Retrieve all users and individual user details.
- POST – Create a new user.
- PUT – Update existing user information.
## Postman Concepts
- API requests and collections
- HTTP methods and status codes
- Request headers and JSON request bodies
- Environment variables and variable substitution
- Collection and environment export
## Newman Concepts
- Newman installation and version verification
- Collection execution through CMD
- Environment file integration
- CLI and HTML Extra reporting
- Verbose execution
- External test data using CSV/JSON
- Folder-based execution
- Bail option for stopping execution after failures
- Overall and individual request timeouts
- Request delay configuration
- Iteration count configuration
## Project Structure
- `col.json` – Exported Postman collection.
- `env.json` – Exported Postman environment.
- `report.html` – HTML test execution report.
## Sample Newman Commands
```cmd
newman --version
npm install -g newman
npm install -g newman-reporter-htmlextra
newman run "col.json" -e "env.json"
newman run "col.json" -e "env.json" -r cli,htmlextra
newman run "col.json" -e "env.json" --verbose
newman run "col.json" -e "env.json" --iteration-count 3
newman run "col.json" -e "env.json" --delay-request 2000
newman run "col.json" -e "env.json" --timeout-request 5000
```
## API Testing Platform
JSONPlaceholder – https://jsonplaceholder.typicode.com
## Learning Outcomes
- Understanding REST API testing fundamentals.
- Practising HTTP methods and request execution.
- Managing collections and environment variables.
- Executing API tests through the Newman command line.
- Generating and reviewing HTML test execution reports.
## Note
JSONPlaceholder is a practice API. POST and PUT operations return simulated responses and do not permanently modify the database.
