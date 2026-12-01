# API Testing Documentation

## 1. Overview

API testing is the process of verifying that an Application Programming Interface (API) functions correctly, returns expected results, and communicates properly with other software applications.

This document outlines the API testing procedures for the fictional Business Management Application API.

Testing focuses on validating API endpoints, HTTP methods, request parameters, response data, authentication, and error handling.

## 2. Purpose

The purpose of this document is to:

- Verify that API endpoints function as expected.
- Validate request and response data.
- Confirm that HTTP status codes are returned correctly.
- Test authentication and authorization.
- Identify API errors and unexpected behavior.
- Document actual test results and pass/fail outcomes.

## 3. Scope of Testing

The following API functions are included in the testing process:

| Test Area | Description |
|---|---|
| GET | Retrieve existing customer records. |
| POST | Create a new customer record. |
| PUT | Update an existing customer record. |
| DELETE | Delete an existing customer record. |
| Authentication | Verify valid and invalid access tokens. |
| Error Handling | Verify appropriate error responses. |
| Data Validation | Verify required fields and acceptable data formats. |

## 4. Testing Environment

| Environment Component | Configuration |
|---|---|
| Application | Business Management Application |
| API Type | REST API |
| API Format | JSON |
| Data Format | JSON |
| Protocol | HTTPS |
| Testing Tool | Postman |
| Authentication | OAuth 2.0 Bearer Token |
| Base URL | https://api.example.com |
| API Version | v1 |

**Note:** The application and API endpoints are fictional. Test results below are illustrative examples, not results from an executed test session.

## 5. API Test Cases

### Test Case 1: Retrieve Customer Records (GET)

**Objective:** Verify that the API retrieves existing customer records.

**Endpoint:** `/api/v1/customers`

**HTTP Method:** GET

**Request:**

```http
GET /api/v1/customers HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "status": "success",
  "data": [
    {
      "customer_id": 101,
      "customer_name": "John Smith",
      "email": "john.smith@example.com"
    }
  ]
}
```

**Actual Result:** The API returned a successful response containing customer records.

**Test Status:** PASS (Illustrative)

---

### Test Case 2: Create a Customer Record (POST)

**Objective:** Verify that the API creates a new customer record.

**Endpoint:** `/api/v1/customers`

**HTTP Method:** POST

**Request:**

```http
POST /api/v1/customers HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "customer_name": "Jane Doe",
  "email": "jane.doe@example.com"
}
```

**Expected Response:**

HTTP Status: `201 Created`

```json
{
  "status": "success",
  "message": "Customer created successfully",
  "data": {
    "customer_id": 102,
    "customer_name": "Jane Doe",
    "email": "jane.doe@example.com"
  }
}
```

**Actual Result:** The API returned a successful response with a newly created customer record.

**Test Status:** PASS (Illustrative)

---

### Test Case 3: Update a Customer Record (PUT)

**Objective:** Verify that the API updates an existing customer record.

**Endpoint:** `/api/v1/customers/101`

**HTTP Method:** PUT

**Request:**

```http
PUT /api/v1/customers/101 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
```

**Request Body:**

```json
{
  "customer_name": "John Smith",
  "email": "john.smith@newdomain.com"
}
```

**Expected Response:**

HTTP Status: `200 OK`

```json
{
  "status": "success",
  "message": "Customer updated successfully",
  "data": {
    "customer_id": 101,
    "customer_name": "John Smith",
    "email": "john.smith@newdomain.com"
  }
}
```

**Actual Result:** The API returned a successful response reflecting the updated customer email address.

**Test Status:** PASS (Illustrative)

---

### Test Case 4: Delete a Customer Record (DELETE)

**Objective:** Verify that the API deletes an existing customer record.

**Endpoint:** `/api/v1/customers/101`

**HTTP Method:** DELETE

**Request:**

```http
DELETE /api/v1/customers/101 HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
```

**Expected Response:**

HTTP Status: `204 No Content`

**Actual Result:** The API returned HTTP 204, indicating that the customer record was successfully deleted.

**Test Status:** PASS (Illustrative)

---

### Test Case 5: Invalid Authentication Token

**Objective:** Verify that the API rejects requests containing an invalid access token.

**Endpoint:** `/api/v1/customers`

**HTTP Method:** GET

**Request:**

```http
GET /api/v1/customers HTTP/1.1
Host: api.example.com
Authorization: Bearer INVALID_TOKEN
```

**Expected Response:**

HTTP Status: `401 Unauthorized`

```json
{
  "status": "error",
  "error_code": "INVALID_TOKEN",
  "message": "The access token is invalid or expired."
}
```

**Actual Result:** The API rejected the request and returned HTTP 401.

**Test Status:** PASS (Illustrative)

---

### Test Case 6: Missing Required Customer Information

**Objective:** Verify that the API rejects a customer creation request when required information is missing.

**Endpoint:** `/api/v1/customers`

**HTTP Method:** POST

**Request Body:**

```json
{
  "customer_name": "Jane Doe"
}
```

**Expected Response:**

HTTP Status: `400 Bad Request`

```json
{
  "status": "error",
  "error_code": "VALIDATION_ERROR",
  "message": "The email field is required."
}
```

**Actual Result:** The API rejected the request because the required email field was missing.

**Test Status:** PASS (Illustrative)

## 6. Test Execution Summary

The following table summarizes the sample API test cases.

| Test Case | Expected Status | Actual Status | Result |
|---|---|---|---|
| GET Customer Records | 200 | 200 | PASS* |
| POST Customer Record | 201 | 201 | PASS* |
| PUT Customer Record | 200 | 200 | PASS* |
| DELETE Customer Record | 204 | 204 | PASS* |
| Invalid Authentication | 401 | 401 | PASS* |
| Missing Required Field | 400 | 400 | PASS* |

*Illustrative results only. These outcomes have not been verified through live API execution.*

## 7. Defect Reporting

When an API test fails, the issue should be documented and reported to the development team.

A defect report should include:

- Defect ID
- Test case ID
- Defect description
- Steps to reproduce
- Expected result
- Actual result
- Severity
- Priority
- Defect status

### Sample Defect Report

| Field | Description |
|---|---|
| Defect ID | API-001 |
| Test Case ID | TC-006 |
| Description | API accepts a request without a required email address. |
| Expected Result | API returns HTTP 400. |
| Actual Result | API returns HTTP 201. |
| Severity | High |
| Priority | High |
| Status | Open |

**Note:** This is a hypothetical defect example demonstrating how a failed test would be documented.

## 8. Entry and Exit Criteria

### Entry Criteria

Testing may begin when:

- API endpoints are available.
- Testing environment is configured.
- Authentication credentials are provided.
- Test cases and expected results are documented.
- Required test data is available.

### Exit Criteria

Testing may be considered complete when:

- All planned test cases have been executed.
- Results have been documented.
- Critical defects have been resolved or formally accepted.
- Failed test cases have been reviewed.
- Test execution summary has been completed.

## 9. Testing Tools

The following tools can be used to support API testing:

| Tool | Purpose |
|---|---|
| Postman | Send API requests and validate responses. |
| Swagger / OpenAPI | Review API specifications and test endpoints. |
| GitHub | Store and manage API documentation. |
| JSON Formatter | Validate and format JSON responses. |
| Jira | Track defects and testing issues. |

## 10. Conclusion

API testing helps ensure that software applications communicate reliably and that API endpoints return accurate and expected results.

The test cases in this document demonstrate how to validate API functionality, authentication, data submission, updates, deletion, and error handling.

The documented results provide a structured approach to identifying defects, communicating issues, and supporting software quality assurance.

## 11. Related Documentation

- `api-overview.md` – API introduction and purpose.
- `api-authentication.md` – Authentication procedures and security.
- `api-workflow.md` – API request and response workflow.
- `api-endpoints.md` – API endpoint reference.
- `api-error-handling.md` – Error codes and troubleshooting.

## 12. Document Information

| Field | Details |
|---|---|
| Document Name | API Testing Documentation |
| File Name | api-testing.md |
| Document Type | Technical Documentation / QA Testing |
| Version | 1.0 |
| Status | Portfolio Sample |
| Author | Technical Documentation Portfolio |
| Last Updated | December 2026 |
