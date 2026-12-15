# API Test Automation: User Management (Postman)

## Objective
To build an automated API test suite using Postman to validate CRUD (Create, Read, Update, Delete) operations on a user management endpoint.

## Test Coverage
- POST: Create user with valid data (Expected: 201 Created).
- POST: Create user with missing required fields (Negative test).
- GET: Retrieve existing user (Expected: 200 OK).
- GET: Retrieve non-existent user (Expected: 404 Not Found).
- PUT: Update user details (Expected: 200 OK).
- DELETE: Delete user (Expected: 204 No Content).

## Assertions Implemented
- Status code verification.
- Response body validation (verifying user name and ID).
- Response time verification (<500ms).
- Content-Type verification (application/json).

## Artifacts
- `User_API_Collection.json`: Exported Postman collection containing all requests and JavaScript assertions.
- `Runner_Results_Screenshot.png`: Screenshot of the Postman Collection Runner showing all tests passing.

## Tools Used
Postman (Collection Runner, JavaScript Assertions).
