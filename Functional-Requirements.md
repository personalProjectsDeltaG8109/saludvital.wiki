## Patient Registration — Field Validation Rules

### 1. General Validation Requirements

All registration fields shall be required.

The frontend and backend shall validate every submitted value. Backend validation shall remain mandatory even if frontend validation is bypassed.

The system shall enforce input length limits, validate formats, and reject invalid values before creating an account.

Validation messages shall be displayed in Spanish.

### 2. First Name

- Required field.
- Maximum length: 50 characters.
- Must contain only letters and numbers.
- Must support Spanish letters, including accented vowels and `ñ` and `Ñ`.
- Must not contain spaces.
- Must reject punctuation and unsupported special characters.

### 3. Last Name

- Required field.
- Maximum length: 50 characters.
- Must contain only letters and numbers.
- Must support Spanish letters, including accented vowels and `ñ` and `Ñ`.
- Must not contain spaces.
- Must reject punctuation and unsupported special characters.

### 4. Email Address

- Required field.
- Maximum length: 80 characters.
- Must follow a valid email address format.
- Must be unique according to the application's account registration rules.
- The system shall normalize email addresses consistently before checking uniqueness.

### 5. Phone Number

- Required field.
- Must contain numeric digits only.
- Maximum length: 15 digits.
- Must reject alphabetic characters and unsupported symbols.
- Must be validated by both the frontend and backend.
- Must be stored in a way that preserves leading zeros when applicable.

### 6. Date of Birth

- Required field.
- Must be a valid date.
- Must not be later than the current date.
- Invalid or impossible dates shall be rejected.

### 7. Document Type

The document type shall be a required dropdown field with the following options:

- CC — Cédula de ciudadanía.
- CE — Cédula de extranjería.
- TI — Tarjeta de identidad.

Passport (PA) shall not be included in the initial version of SaludVital.

The backend shall reject document types that are not included in the configured list.

### 8. Document Number

- Required field.
- Must contain numeric digits only.
- Maximum length: 15 digits.
- Must reject alphabetic characters, unsupported symbols, and values exceeding the maximum length.
- Must be unique according to the application's document identification rules.

### 9. Residential Department

- Required field.
- Must be selected from a predefined list of supported Colombian departments.
- Arbitrary department values shall not be accepted.
- The selected department shall determine the available municipalities.

### 10. Residential City or Municipality

- Required field.
- The municipality dropdown shall remain disabled until a department is selected.
- The system shall display only municipalities associated with the selected department.
- Changing the department shall clear the previous municipality selection.
- The backend shall validate that the municipality belongs to the selected department.

### 11. Password

- Required field.
- Must contain at least one uppercase letter.
- Must contain at least three lowercase letters.
- Must contain at least one numeric digit.
- Must contain at least one special character.
- Must comply with the configured password length limits.
- Must be securely hashed before storage.

### 12. Confirm Password

- Required field.
- Must satisfy the same password validation rules.
- Must exactly match the password field.
- Must not be stored as a separate account credential.

### 13. Registration Submission

The registration form shall include a "Create account" button.

Before creating the account, the system shall verify that:

- All required fields are completed.
- First name and last name satisfy their character and length restrictions.
- The email address has a valid format and does not conflict with an existing account.
- The phone number and document number contain only numeric digits and respect their maximum lengths.
- The date of birth is valid and not in the future.
- The selected document type is CC, CE, or TI.
- The selected municipality belongs to the selected department.
- The password satisfies all configured complexity requirements.
- The password and confirmation password match.
- The submitted data satisfies all backend validation rules.

The account shall only be created after all required validations succeed.

### 14. Registration Validation Tests

Automated tests shall verify:

- Empty required fields.
- Names containing Spanish accented letters and `ñ`.
- Names exceeding 50 characters.
- Names and surnames containing spaces.
- Names and surnames containing unsupported symbols.
- Email addresses exceeding 80 characters.
- Invalid email formats and duplicate email addresses.
- Phone numbers containing letters or exceeding 15 digits.
- Invalid or future dates of birth.
- Unsupported document types, including PA.
- Document numbers containing letters or exceeding 15 digits.
- Duplicate document numbers.
- Invalid department and municipality combinations.
- Passwords missing any required character category.
- Password confirmation mismatches.
- Attempts to bypass frontend validation.
- Successful registration using valid data.

Both frontend and backend validation shall be covered by automated tests.