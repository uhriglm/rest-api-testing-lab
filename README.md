# REST API Testing & Troubleshooting Lab

A hands-on REST API testing project built with **Postman** and the **DummyJSON API**.

The project demonstrates practical API testing concepts, including HTTP methods, response validation, authentication, error handling, and automated test assertions using JavaScript.

## Tools & Technologies

- **Postman** — API requests, collection management, and test execution.
- **REST API** — HTTP methods, status codes, headers, and JSON responses.
- **JavaScript** — Automated response assertions using Postman's testing API.
- **DummyJSON** — Public demo API used as the testing target.

## Collection Structure

The collection is organized into three sections:

### 01 - Products
- Retrieve products and validate response structure.
- Handle nonexistent resources and 404 responses.
- Create, update, and delete products.
- Test malformed JSON payloads and 400 responses.
- Compare PUT and PATCH behavior.

### 02 - Authentication
- Authenticate using demo credentials.
- Capture access and refresh tokens dynamically.
- Retrieve an authenticated user profile.
- Validate unauthorized access and invalid tokens.
- Refresh authentication tokens.

### 03 - Users
- Filter users by role.
- Validate query parameters and selected response fields.

## Test Coverage

The collection contains **44 automated test assertions**, covering:

- HTTP status code validation.
- JSON response validation.
- Response structure and required fields.
- Expected values and data types.
- Pagination and query parameters.
- CRUD-style operations.
- Authentication and token handling.
- Negative scenarios and error responses.
- PUT and PATCH request behavior.

All 44 tests passed during the latest Postman Collection Runner execution.

## How to Run

1. Download the Postman collection JSON file from this repository.
2. Open Postman and import the collection.
3. The `baseUrl` collection variable is already configured to `https://dummyjson.com`.
4. Open the Collection Runner and execute the collection.

**Important:** Login must execute before the authenticated user and token refresh requests, because those requests depend on the tokens generated during login.

## PUT vs. PATCH Observation

The project includes experiments comparing PUT and PATCH requests using a partial update payload.

Although PUT conventionally represents resource replacement and PATCH represents partial modification, DummyJSON returned responses retaining existing product fields for both experiments.

This demonstrates why API behavior should be verified through testing rather than assumed from HTTP method definitions alone.

## Limitations

DummyJSON is a public demo API. Write operations such as POST, PUT, PATCH, and DELETE simulate changes and return representative responses, but do not reliably persist modifications to a real backend database.

This project is intended as a practical learning and testing exercise, not a production API integration.
