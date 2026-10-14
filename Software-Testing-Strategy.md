# Software Testing Strategy

## 1. Purpose

This document defines the software testing strategy for SaludVital, a medical appointment management system.

The strategy establishes the testing levels, scope, tools, procedures, and acceptance criteria required to verify that the system meets its functional requirements, protects sensitive information, and maintains the integrity of medical appointment operations.

It serves as a reference for developers and testers throughout the software development lifecycle.

## 2. Testing Objectives

The main objectives of the testing strategy are:

- Verify that the system behaves according to its functional requirements.
- Detect defects before they reach production.
- Validate communication between the frontend, backend, and database.
- Verify authentication, authorization, and access control.
- Ensure the consistency of appointment scheduling, cancellation, and rescheduling.
- Validate error handling and recovery behavior.
- Reduce regressions when new functionality is introduced.
- Establish a consistent process for reporting and resolving defects.

## 3. Testing Principles

The testing process will follow these principles:

- **Early testing:** Validate functionality as soon as it becomes available.
- **Requirement traceability:** Link test scenarios to the corresponding functional requirements.
- **Risk-based testing:** Prioritize critical workflows, security controls, and medical appointment operations.
- **Repeatability:** Use documented test cases and controlled test data to obtain reproducible results.
- **Isolation:** Execute tests in controlled environments without affecting real patient data.
- **Regression prevention:** Re-execute relevant tests after code changes and defect fixes.
- **Evidence-based acceptance:** Consider functionality verified only when the required tests have been executed and their results reviewed.

## 4. Testing Scope

The testing strategy covers the following areas:

- User registration and authentication.
- Role-based access control.
- Patient and doctor management.
- Doctor availability management.
- Appointment scheduling.
- Appointment cancellation and rescheduling.
- Appointment history and authorized information access.
- Administrative operations.
- Notification processing.
- WhatsApp-based appointment management, where implemented.
- Database integrity and transaction consistency.
- Error handling and application reliability.

The exact tests and their implementation status will depend on the functionality available in the current version of SaludVital.

## 5. Testing Levels

The testing process will use several complementary levels.

### 5.1 Unit Testing

Unit tests verify individual functions, methods, and components in isolation.

Examples:

- Registration input validation.
- Authentication and authorization rules.
- Appointment eligibility rules.
- Date and time validation.
- Notification processing logic.

### 5.2 Integration Testing

Integration tests verify that related components work correctly together.

Examples:

- Backend services communicating with the database.
- Authentication middleware protecting routes.
- Appointment operations persisting data correctly.
- Notification services interacting with configured providers.

### 5.3 API Testing

API tests verify endpoint behavior, request validation, response structures, HTTP status codes, and error handling.

Tests should cover valid requests, invalid input, unauthorized requests, missing resources, and unexpected failures.

### 5.4 Functional Testing

Functional tests verify that the implemented features meet their specified requirements.

Each test must define its preconditions, input data, execution steps, and expected result.

### 5.5 End-to-End Testing

End-to-end tests validate complete user workflows across the application's relevant components.

Examples include registering an account, scheduling an appointment, and viewing or canceling an eligible appointment.

### 5.6 Security Testing

Security tests verify authentication, authorization, access restrictions, input handling, and protection against exposure of sensitive information.

### 5.7 Database Testing

Database tests verify relationships, constraints, uniqueness, transaction behavior, and the consistency of stored data.

### 5.8 Regression Testing

Regression tests verify that previously working functionality remains correct after code changes, defect fixes, and feature integration.

### 5.9 Performance and Reliability Testing

Performance and reliability tests evaluate response times, behavior under expected workloads, and the application's handling of failures.

Specific performance thresholds must be defined when supported by the project's requirements and deployment environment.

## 6. Test Environment and Data

Tests must run in a controlled development or testing environment.

The testing process should:

- Use a dedicated test database or isolated test data.
- Avoid real patient information.
- Store credentials and environment secrets securely.
- Prepare reproducible test cases for users, roles, doctors, and appointments.
- Prevent automated tests from sending unintended real notifications.
- Reset or clean up test data when necessary.

## 7. Testing Tools

Testing tools will be selected according to the technologies used in the SaludVital project.

The proposed tools include:

- **Jest:** Unit testing for JavaScript functions, business logic, and backend components.
- **Supertest:** HTTP endpoint testing for the Node.js and Express backend.
- **Postman:** Manual API testing, request validation, and verification of HTTP responses.
- **Pug and HTML:** The rendered pages and user interface will be verified through functional and integration tests, including form validation, navigation, and user interactions.
- **GitHub Actions:** Automated test execution through continuous integration, if configured.

The testing tools must be configured according to the project's actual dependencies and architecture.

Listing a tool in this document does not mean it has already been installed or configured.

## 8. Test Case Matrix

This matrix identifies the main test scenarios required to validate SaludVital's critical functionality.

The scenarios define expected behavior. Their inclusion in this matrix does not mean that the corresponding tests have already been implemented or executed.

| ID | Area | Test Scenario | Expected Result | Priority |
|---|---|---|---|---|
| TC-01 | Registration | Submit valid registration data | The account is created successfully. | High |
| TC-02 | Registration | Submit invalid or incomplete data | The request is rejected and validation feedback is provided. | High |
| TC-03 | Registration | Register using an existing account identifier | The system prevents duplicate registration according to the applicable uniqueness rules. | High |
| TC-04 | Authentication | Sign in with valid credentials | The user is authenticated and receives the appropriate response. | High |
| TC-05 | Authentication | Sign in with invalid credentials | Access is denied and an appropriate error response is returned. | High |
| TC-06 | Authorization | Access a protected resource without authentication | Access is denied. | Critical |
| TC-07 | Authorization | Access a resource without the required role or permission | Access is denied. | Critical |
| TC-08 | Appointments | Schedule an appointment in an available time slot | The appointment is created and stored correctly. | Critical |
| TC-09 | Appointments | Schedule an appointment in an unavailable time slot | The system rejects the conflicting appointment request. | Critical |
| TC-10 | Appointments | Reschedule an eligible appointment with the same doctor | The appointment is updated only if the requested slot remains available and the applicable rules are satisfied. | Critical |
| TC-11 | Appointments | Cancel an appointment according to the applicable cancellation rules | The appointment status is updated correctly and its history is preserved. | High |
| TC-12 | Appointments | Reschedule an appointment when the requested slot is no longer available | The operation is rejected without corrupting the existing appointment. | Critical |
| TC-13 | Doctor Availability | Update a doctor's availability | The new availability is stored and subsequent scheduling operations respect it. | High |
| TC-14 | Database | Attempt to store data that violates a database constraint | The invalid operation is rejected and data integrity is preserved. | Critical |
| TC-15 | Notifications | Process an appointment notification request | The notification is processed according to the configured notification workflow. | High |
| TC-16 | Notifications | Simulate an external notification provider failure | The failure is handled according to the notification retry and error-handling design. | High |
| TC-17 | WhatsApp | Submit an appointment request through WhatsApp | The request is processed according to the configured integration and appointment rules. | High |
| TC-18 | Error Handling | Simulate a backend or database failure | The system handles the failure without exposing sensitive technical information or corrupting data. | High |

### Test Case Requirements

Each test case must define, as applicable:

- Preconditions and required user roles.
- Test input and data setup.
- Execution steps.
- Expected result.
- Actual result.
- Execution status: Not Run, Passed, or Failed.
- Evidence or defect reference when necessary.

### Business Rule Validation

Appointment-related tests must verify the business rules defined in the functional requirements, including appointment eligibility, doctor availability, prevention of conflicting bookings, and consistency of appointment history.

Tests involving WhatsApp and notification providers must distinguish between application logic and external provider behavior.

Specific rules must be taken from the approved functional requirements rather than inferred from this matrix.


## 8. Test Execution Workflow

The standard testing workflow is:

1. Identify the requirement or functionality to validate.
2. Define test scenarios and expected results.
3. Prepare the test environment and data.
4. Execute the relevant tests.
5. Record the results and supporting evidence.
6. Report defects with reproduction steps and severity.
7. Correct the identified defects.
8. Re-run the affected tests.
9. Execute relevant regression tests.
10. Review the results before accepting the functionality.

## 9. Defect Management

Each identified defect should include:

- A descriptive title.
- Steps to reproduce the issue.
- Expected behavior.
- Actual behavior.
- Environment and relevant test data.
- Severity and priority.
- Supporting logs, screenshots, or other evidence when available.

A defect should be considered resolved only after the correction has been reviewed and the relevant test has passed.

## 10. Acceptance Criteria

A feature may be considered ready for acceptance when:

- Its required test cases have been executed.
- Expected results have been verified.
- No unresolved critical defects remain.
- Relevant security and authorization checks have passed.
- Database consistency has been verified where applicable.
- Required regression tests have passed.
- Test results and outstanding limitations have been documented.

Additional acceptance conditions may be established for individual features according to their risks and requirements.

## 11. Strategy Maintenance

This strategy must be reviewed when significant changes are introduced to the system architecture, technology stack, functional requirements, or testing process.

New critical defects and lessons learned from testing should be used to improve the test suite and testing procedures.

## 12. Conclusion

The Software Testing Strategy establishes a consistent approach to verifying the quality, security, reliability, and correctness of SaludVital.

It provides a foundation for designing test cases, prioritizing critical functionality, managing defects, and evaluating whether implemented features satisfy their requirements.