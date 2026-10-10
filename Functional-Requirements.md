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

# Patient Dashboard and Appointment Management

## 1. Patient Dashboard

After successful login, the system shall redirect the patient to the patient dashboard.

The dashboard shall provide access to the following sections:

- Appointment scheduling.
- My appointments.
- Medical diagnoses and clinical information available to the patient.
- Personal profile.
- Password management.
- Notification preferences.

The interface shall be responsive and display all user-facing content in Spanish.

## 2. Appointment Scheduling

The system shall allow patients to schedule appointments by selecting a medical specialty, a doctor, a date, and an available time.

### 2.1 Specialty and Doctor Selection

- The patient shall select a specialty from a dropdown list.
- After a specialty is selected, the doctor dropdown shall display doctors associated with that specialty.
- The patient shall select a doctor before choosing a date and time.

### 2.2 Date and Time Availability

- The system shall display only dates and times permitted by the selected doctor's schedule.
- Available appointment slots shall follow 30-minute intervals.
- Time slots already assigned to conflicting appointments shall not be offered.
- Past dates and appointment times shall not be available.
- The system shall require a minimum of five hours between the current booking time and the requested appointment start time.
- The backend shall validate availability and booking restrictions before confirming an appointment.
- The system shall prevent concurrent booking requests from reserving the same unavailable time slot.

### 2.3 Appointment Confirmation

Before creating an appointment, the system shall display the selected specialty, doctor, date, and time for the patient to review.

The appointment shall only be created after the patient confirms the request and all required validations succeed.

The system shall display a confirmation message in Spanish after a successful booking.

## 3. My Appointments

The patient shall be able to access a section containing their appointments.

This section shall provide:

- A list of the patient's appointments.
- Appointment details, including specialty, doctor, date, time, and status.
- The total number of appointments.
- The ability to request appointment cancellation.
- The ability to request appointment rescheduling.
- The ability to confirm an appointment when the applicable workflow requires patient confirmation.

The system shall verify that the patient is authorized to access or modify each appointment.

### 3.1 Appointment Cancellation

The patient shall be able to request cancellation of an eligible appointment.

The system shall validate the appointment status and applicable cancellation rules before applying the change.

The system shall update the appointment status and notify the patient according to their notification preferences.

### 3.2 Appointment Rescheduling

The patient shall be able to request a new date and time for an eligible appointment.

The system shall display only available time slots that satisfy the doctor's schedule, the 30-minute intervals, and the minimum five-hour booking restriction.

The new appointment time shall be validated before the change is confirmed.

The system shall prevent conflicting bookings and notify the patient when the rescheduling operation succeeds.

## 4. Medical Diagnoses and Clinical Information

The patient shall be able to consult clinical information that they are authorized to access.

For each available diagnosis, the interface shall display the information recorded by the responsible healthcare professional, when available:

- Diagnosis date.
- Responsible doctor's name.
- Vital signs, including blood pressure and temperature.
- Diagnosis description.
- Treatment instructions.
- Prescription information.
- Additional medical notes.

For example, a diagnosis record may include an acute respiratory infection, treatment instructions such as rest and hydration, a prescription for acetaminophen 500 mg every eight hours, and a recommendation to seek medical follow-up if symptoms persist.

The example above is illustrative and shall not be treated as a predefined diagnosis or prescription.

The interface shall allow the patient to open and close the diagnosis details section.

The system shall not allow patients to modify diagnoses or prescriptions recorded by healthcare professionals.

## 5. Patient Profile

The patient shall be able to access a personal profile containing the following sections.

### 5.1 Personal Information

The profile shall include:

- First name.
- Last name.
- Email address.
- Phone number.
- Date of birth.
- Document type.
- Document number.

Sensitive identity fields shall only be editable according to the application's account management rules.

### 5.2 Medical Information

The profile shall support the display and management of permitted patient information, including:

- Blood type.
- Allergies.
- Existing medical conditions.

Access and modification permissions shall be defined according to the type of information and the application's clinical data rules.

### 5.3 Residential Address

The profile shall include:

- Street address or residential address.
- Department.
- City or municipality.

The municipality selection shall correspond to the selected department.

### 5.4 Emergency Contacts

The patient shall be able to manage emergency contact information.

Each emergency contact shall include:

- First name.
- Last name.
- Phone number.
- Email address.

The system shall validate required fields and contact information formats before saving changes.

## 6. Password Management

The patient profile shall provide a password management section.

### 6.1 Change Password

The authenticated patient shall be able to request a password change by providing:

- Current password.
- New password.
- New password confirmation.

The system shall validate the current password and verify that the new password meets the configured password policy and matches its confirmation.

After the initial validation, the system shall send a verification code to the patient's registered email address.

The patient shall enter the code and submit it for verification.

The password shall only be changed after the verification code is validated successfully.

### 6.2 Forgot Password

The password management section shall provide a "Forgot my password" option.

The recovery workflow shall:

1. Request the user's email address.
2. Provide a "Send email" action.
3. Send a password recovery link to the registered email address, subject to the application's security policies.
4. Allow the user to open the link and enter a new password and its confirmation.
5. Validate the recovery token and password requirements.
6. Change the password only after successful validation.

Recovery links shall expire and shall not be reusable after successful use.

The interface shall display appropriate feedback in Spanish.

## 7. Notification Preferences

The patient shall be able to configure notification preferences through the profile or notification settings section.

### 7.1 Notification Channels

The available channels shall include:

- Email.
- SMS.
- WhatsApp.

The system shall only send notifications through channels that are configured, supported, and authorized for the patient.

### 7.2 Appointment Reminders

The system shall support an appointment reminder scheduled 24 hours before the appointment.

Reminder delivery shall depend on the appointment status, the patient's preferences, and the availability of the configured notification channel.

### 7.3 Notification Events

The patient shall be able to configure preferences for the following events:

- Appointment confirmation.
- Appointment cancellation.
- Appointment rescheduling.
- New diagnosis notification.
- General system updates.

The interface shall provide switches to enable or disable the applicable notification preferences.

The settings page shall include:

- A "Save changes" button.
- A "Cancel" button.

Changes shall only be persisted when the patient selects "Save changes" and the server successfully validates the submitted preferences.

Selecting "Cancel" shall discard unsaved changes.

## 8. Security and Privacy

- Patients shall only access their own appointments and authorized clinical information.
- The backend shall validate permissions for every protected operation.
- Passwords and recovery tokens shall be handled securely.
- Sensitive information shall not be exposed through unauthorized requests.
- Notification preferences shall be associated with the correct patient.
- All submitted profile and appointment data shall be validated by the backend.
- User-facing messages shall be displayed in Spanish.

## 9. Testing Requirements

The patient dashboard shall be tested for:

- Successful login and role-based redirection.
- Specialty and doctor filtering.
- Appointment availability and 30-minute intervals.
- The five-hour minimum booking restriction.
- Prevention of conflicting bookings.
- Appointment confirmation, cancellation, and rescheduling.
- Authorized access to diagnoses.
- Profile validation and emergency contact management.
- Password changes and recovery.
- Notification preference updates.
- Responsive behavior on mobile devices, tablets, and desktop computers.
- Unauthorized access attempts and backend validation failures.