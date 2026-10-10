## Patient Registration — Field Validation Rules

### 1. General Validation Requirements

The patient registration form shall require all fields to be completed.

The frontend and backend shall validate all submitted data. The backend shall reject invalid data even if frontend validation is bypassed.

The system shall enforce maximum input lengths, validate data formats, normalize input where appropriate, and use parameterized database operations to prevent malformed requests and SQL injection.

Validation errors shall be displayed in Spanish, clearly identifying the field that requires correction.

### 2. First Name

- Required field.
- Must contain only letters and numbers.
- Must reject special characters and invalid symbols.
- Maximum length: 50 characters.
- Leading and trailing whitespace shall be rejected or removed before validation.

### 3. Last Name

- Required field.
- Must contain only letters and numbers.
- Must not contain spaces.
- Must reject special characters and invalid symbols.
- Maximum length: 50 characters.

### 4. Email Address

- Required field.
- Must follow a valid email address format.
- Must not exceed 254 characters.
- Must be unique according to the application's account registration rules.
- The system shall reject malformed email addresses.
- Email addresses shall be normalized consistently before uniqueness checks.

### 5. Phone Number

- Required field.
- The input shall accept numeric digits only.
- Alphabetic characters and other unsupported characters shall be rejected.
- Maximum length: 15 digits.
- The backend shall validate the submitted value independently of the frontend input type.

Phone numbers shall be stored and processed consistently so that leading zeros are not lost.

### 6. Date of Birth

- Required field.
- Must use a valid date value.
- The date must not be later than the current date.
- Invalid or impossible dates shall be rejected.

### 7. Document Type

- Required field.
- The document type shall be selected from a dropdown list.
- The available options shall be:
  - CC — Cédula de ciudadanía.
  - CE — Cédula de extranjería.
  - TI — Tarjeta de identidad.
  - PA — Pasaporte.

The system shall not accept arbitrary document types outside the configured list.

### 8. Document Number

- Required field.
- Must contain numeric digits only under the initial registration rules.
- Maximum length shall depend on the selected document type, with a maximum of 14 digits.
- The system shall reject empty values, alphabetic characters, unsupported symbols, and values exceeding the applicable length limit.
- Duplicate document numbers shall be prevented according to the application's uniqueness rules.

Document-specific length limits shall be confirmed before implementation, particularly for CC, CE, TI, and PA.

### 9. Residential Department

- Required field.
- The department shall be selected from a predefined dropdown list containing the supported Colombian departments.
- The user shall not be able to submit an arbitrary department value.
- The selected department shall determine the available municipalities.

### 10. Residential City or Municipality

- Required field.
- The municipality dropdown shall initially remain disabled until a department is selected.
- When a department is selected, the system shall display only the municipalities associated with that department.
- When the selected department changes, the municipality selection shall be cleared and the available municipalities shall be refreshed.
- The backend shall verify that the selected municipality belongs to the selected department.

### 11. Password

- Required field.
- Must contain at least one uppercase letter.
- Must contain at least three lowercase letters.
- Must contain at least one numeric digit.
- Must contain at least one special character.
- Must comply with the configured password length limits.
- Passwords shall never be stored in plain text and shall be hashed using a secure password-hashing algorithm.

### 12. Confirm Password

- Required field.
- Must comply with the same password validation rules.
- Must exactly match the password field.
- The form shall display an appropriate validation message when the passwords do not match.

The confirmation password shall not be stored separately as an account credential.

### 13. Form Submission

The registration form shall include a "Create account" button.

Before creating the account, the system shall verify that:

- Every required field is completed.
- All values comply with their validation rules.
- The email address and document number do not conflict with existing records.
- The selected municipality belongs to the selected department.
- The password satisfies the configured security policy.
- The password and confirmation password match.

If any validation fails, the system shall reject the registration and display appropriate error messages in Spanish.

The account shall only be created after all required validations succeed.

### 14. Validation Testing

The registration workflow shall be tested for:

- Empty required fields.
- Invalid first and last names.
- Inputs exceeding maximum lengths.
- Invalid email formats.
- Duplicate email addresses and document numbers.
- Non-numeric phone and document number inputs.
- Invalid or future dates of birth.
- Unsupported document types.
- Invalid department and municipality combinations.
- Passwords missing any required character category.
- Password confirmation mismatches.
- Attempts to bypass frontend validation.
- Successful registration with valid data.

Both frontend and backend validation shall be covered by automated tests.