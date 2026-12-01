# Use Case Document
## Business Management Application

| Document Information | Details |
|---|---|
| Document Name | Use Case Document |
| Project | Business Management Application |
| Document Type | Business Analysis |
| Version | 1.0 |
| Status | Portfolio Sample |
| Prepared By | Business Analyst |
| Date | December 2026 |

---

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to describe how users interact with the Business Management Application to complete common business tasks.

Use cases define the interactions between system users (actors) and the application. They document the steps required to achieve specific business objectives, including normal workflows, alternative scenarios, and exception handling.

### 1.2 Project Overview

The Business Management Application is a fictional software solution designed to help organizations manage customer information and perform routine customer-management activities.

The application allows authorized users to log in, create customer records, search for existing records, update customer information, and delete records when necessary.

### 1.3 Scope

This document covers the following use cases:

- UC-001: User Login
- UC-002: Create Customer Record
- UC-003: Search Customer Records
- UC-004: Update Customer Record
- UC-005: Delete Customer Record

---

## 2. Actors

An actor is a person or external system that interacts with the application to accomplish a specific task.

| Actor | Description |
|---|---|
| Administrator | Manages application access and oversees system activities. |
| Authorized User | Logs in and performs customer-management activities. |
| Business Management Application | Processes user requests and manages customer records. |

---

## 3. Use Case Diagram

The following diagram illustrates the relationship between application users and the system's primary functions.

```mermaid
flowchart LR
    User[Authorized User]
    Admin[Administrator]

    subgraph System[Business Management Application]
        Login((User Login))
        Create((Create Customer))
        Search((Search Customers))
        Update((Update Customer))
        Delete((Delete Customer))
    end

    User --> Login
    User --> Create
    User --> Search
    User --> Update
    User --> Delete
    Admin --> Login
    Admin --> Search
```

---

## 4. Detailed Use Cases

### UC-001: User Login

**Use Case ID:** UC-001  
**Use Case Name:** User Login  
**Primary Actor:** Authorized User  
**Goal:** Gain authorized access to the application.

**Preconditions:**
- The user has an active account.
- The application is available.
- The user has valid login credentials.

**Trigger:**

The user opens the application and selects the Login option.

**Main Success Scenario:**

1. The user opens the application.
2. The system displays the login screen.
3. The user enters a username and password.
4. The user selects the Login button.
5. The system validates the credentials.
6. The system authenticates the user.
7. The system displays the application dashboard.

**Alternative Scenarios:**

- If the user enters incorrect credentials, the system displays an authentication error.
- If required fields are blank, the system prompts the user to complete them.

**Postconditions:**
- The user is successfully logged in.
- An authenticated session is established.

**Business Rules:**
- Only authorized users may access protected application functions.
- Invalid credentials must not grant access.

---

### UC-002: Create Customer Record

**Use Case ID:** UC-002  
**Use Case Name:** Create Customer Record  
**Primary Actor:** Authorized User  
**Goal:** Add a new customer to the application.

**Preconditions:**
- The user is logged in.
- The user has permission to create customer records.

**Trigger:**

The user selects the Add Customer option.

**Main Success Scenario:**

1. The user opens the customer-management section.
2. The user selects Add Customer.
3. The system displays the customer entry form.
4. The user enters the customer's information.
5. The user selects Save.
6. The system validates the submitted information.
7. The system creates the customer record.
8. The system displays a confirmation message.
9. The new customer appears in the customer list.

**Alternative Scenarios:**

- If required information is missing, the system identifies the incomplete fields.
- If the customer already exists, the system displays a possible duplicate warning.
- If the information is invalid, the system displays an appropriate validation message.

**Postconditions:**
- A new customer record is saved.
- The customer record is available for future searches.

**Business Rules:**
- Required customer fields must be completed.
- Customer records must have a unique customer ID.
- Duplicate records should be flagged for review.

---

### UC-003: Search Customer Records

**Use Case ID:** UC-003  
**Use Case Name:** Search Customer Records  
**Primary Actor:** Authorized User  
**Goal:** Locate an existing customer record.

**Preconditions:**
- The user is logged in.
- Customer records exist in the application.
- The user has permission to view customer records.

**Trigger:**

The user selects the Search Customers option.

**Main Success Scenario:**

1. The user opens the customer-management section.
2. The user selects Search Customers.
3. The system displays the search interface.
4. The user enters a customer name, customer ID, or other supported search criteria.
5. The user selects Search.
6. The system retrieves matching customer records.
7. The system displays the search results.
8. The user selects a customer record to view its details.

**Alternative Scenarios:**

- If no matching records are found, the system displays a No Results Found message.
- If the search field is blank, the system prompts the user to enter search criteria.

**Postconditions:**
- Matching customer records are displayed.
- No customer information is changed.

**Business Rules:**
- Users may only view records they are authorized to access.
- Search results must display relevant customer information.

---

### UC-004: Update Customer Record

**Use Case ID:** UC-004  
**Use Case Name:** Update Customer Record  
**Primary Actor:** Authorized User  
**Goal:** Modify information in an existing customer record.

**Preconditions:**
- The user is logged in.
- The customer record exists.
- The user has permission to update customer information.

**Trigger:**

The user selects an existing customer record and chooses Edit.

**Main Success Scenario:**

1. The user searches for a customer.
2. The system displays matching records.
3. The user selects the appropriate customer record.
4. The user selects Edit.
5. The system displays the current customer information.
6. The user modifies the required fields.
7. The user selects Save.
8. The system validates the updated information.
9. The system saves the changes.
10. The system displays an update confirmation message.

**Alternative Scenarios:**

- If required fields are incomplete, the system prompts the user to correct them.
- If the updated information is invalid, the system displays validation errors.
- If the user cancels the operation, the system discards unsaved changes.

**Postconditions:**
- The customer record reflects the saved changes.
- The system retains the updated customer information.

**Business Rules:**
- Only authorized users may update customer records.
- Required fields must contain valid information.
- The customer ID cannot be changed through the standard update process.

---

### UC-005: Delete Customer Record

**Use Case ID:** UC-005  
**Use Case Name:** Delete Customer Record  
**Primary Actor:** Authorized User  
**Goal:** Remove an existing customer record from active application records.

**Preconditions:**
- The user is logged in.
- The customer record exists.
- The user has permission to delete customer records.

**Trigger:**

The user selects a customer record and chooses Delete.

**Main Success Scenario:**

1. The user searches for a customer.
2. The system displays matching records.
3. The user selects the customer record.
4. The user selects Delete.
5. The system displays a deletion confirmation message.
6. The user confirms the deletion.
7. The system processes the request.
8. The system removes the record from active customer records.
9. The system displays a deletion confirmation message.

**Alternative Scenarios:**

- If the user cancels the deletion, the system retains the customer record.
- If the user does not have deletion permission, the system denies the request.
- If the record cannot be deleted, the system displays an appropriate error message.

**Postconditions:**
- The customer record is no longer available in active customer records.
- The deletion action is recorded according to the application's audit requirements.

**Business Rules:**
- The system must request confirmation before deleting a record.
- Only authorized users may delete customer records.
- Record retention and audit requirements must be followed.

---

## 5. Use Case Summary

| Use Case ID | Use Case Name | Primary Actor | Expected Outcome |
|---|---|---|---|
| UC-001 | User Login | Authorized User | User accesses the application. |
| UC-002 | Create Customer Record | Authorized User | New customer record is created. |
| UC-003 | Search Customer Records | Authorized User | Matching records are displayed. |
| UC-004 | Update Customer Record | Authorized User | Existing customer information is updated. |
| UC-005 | Delete Customer Record | Authorized User | Record is removed from active records. |

---

## 6. Functional Requirements Mapping

The following table connects the use cases to the application's functional requirements.

| Use Case ID | Related Functional Requirement |
|---|---|
| UC-001 | FR-001: User Authentication |
| UC-002 | FR-002: Create Customer Record |
| UC-003 | FR-003: Search Customer Records |
| UC-004 | FR-004: Update Customer Record |
| UC-005 | FR-005: Delete Customer Record |

---

## 7. Assumptions and Dependencies

- Users have valid application accounts.
- User permissions are established before application access.
- Customer information is stored in a centralized database.
- The application validates information before saving changes.
- The application provides appropriate error messages when operations cannot be completed.

---

## 8. Acceptance Criteria

The use cases will be considered complete when:

1. Authorized users can successfully log in.
2. Users with appropriate permissions can create customer records.
3. Users can search for existing customer records.
4. Users with appropriate permissions can update customer information.
5. Users with appropriate permissions can delete customer records.
6. The application displays appropriate confirmation and error messages.
7. Unauthorized users cannot perform restricted operations.

---

## 9. Related Documentation

The following documents provide additional project requirements and supporting information:

- `business-requirements-document.md` — Defines business objectives, scope, and requirements.
- `functional-requirements.md` — Describes the application's functional requirements.
- `process-flow.md` — Illustrates the business processes and system workflows.
- `requirements-traceability-matrix.md` — Maps requirements to design, testing, and validation activities.
- `user-stories.md` — Describes application functionality from the user's perspective.

---

## 10. Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | December 2026 | Initial portfolio sample. |

---

## Portfolio Disclaimer

This document is a fictional portfolio sample created to demonstrate business analysis and technical documentation skills. The Business Management Application is an illustrative project and does not represent work performed for an actual client or organization.
