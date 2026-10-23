# User Stories

## US-AUTH-01 — Patient Registration

**User Story**

As a visitor, I want to register as a patient by providing my personal, identification, contact, health, and account information so that I can securely access SaludVital's patient services.

### Acceptance Criteria

#### 1. First Names

1. The `first_names` field must be required.
2. The field must accept text with a maximum length of 50 characters.
3. The system must reject empty values and values containing only whitespace.
4. The system must reject values exceeding 50 characters.

#### 2. Last Names

5. The `last_names` field must be required.
6. The field must accept text with a maximum length of 50 characters.
7. The system must reject empty values and values containing only whitespace.
8. The system must reject values exceeding 50 characters.

#### 3. Phone Number

9. The `phone_number` field must be required.
10. The field must accept a phone number with a maximum length of 15 characters.
11. The system must validate the phone number against the supported phone-number format.
12. The same phone number must be allowed in multiple patient accounts.
13. The system must reject values exceeding 15 characters or values that do not comply with the supported format.

#### 4. Date of Birth

14. The `date_of_birth` field must be required.
15. The field must use a date input control.
16. The system must accept only valid calendar dates.
17. The system must reject dates later than the current date.

#### 5. Document Type

18. The `document_type` field must be required.
19. The field must use a single-selection dropdown.
20. The dropdown must offer only the following options:
    - `CC` — Cédula de Ciudadanía.
    - `CE` — Cédula de Extranjería.
21. The system must reject document types outside the supported options.

#### 6. Document Number

22. The `document_number` field must be required.
23. The field must accept a maximum of 15 characters.
24. The corresponding database field must use `VARCHAR(15)`.
25. The system must reject empty values, values containing only whitespace, and values exceeding 15 characters.
26. The document number must comply with the validation rules for the selected document type.
27. The combination of document type and document number must not already belong to another patient account.

#### 7. Department

28. The `department` field must be required.
29. The field must use a single-selection dropdown populated with supported departments.
30. The system must reject values that do not correspond to valid department options.

#### 8. Municipality

31. The `municipality` field must be required.
32. The field must use a single-selection dropdown populated with municipalities belonging to the selected department.
33. The municipality dropdown must remain disabled or unavailable until a department is selected.
34. When the user selects a department, the system must display only the municipalities associated with that department.
35. When the department changes, the system must clear any previously selected municipality that is no longer valid.
36. The system must validate the department-municipality relationship on the server before creating the account.

#### 9. Residential Address

37. The `address` field must be optional.
38. The field must accept text with a maximum length of 150 characters.
39. The corresponding database field must support a maximum length of 150 characters, using `VARCHAR(150)` where appropriate.
40. The system must reject values exceeding 150 characters.
41. Leaving the field empty must not prevent registration.

#### 10. Blood Type

42. The `blood_type` field must be optional.
43. The field must use a single-selection dropdown.
44. The dropdown must offer the eight standard blood types: A+, A-, B+, B-, AB+, AB-, O+, and O-.
45. The system must reject unsupported blood-type values.
46. Leaving the field empty must not prevent registration.

#### 11. Allergies

47. The `allergies` field must be optional.
48. The field must allow the patient to enter free-form text.
49. The field must accept a maximum of 255 characters.
50. The corresponding database field must support a maximum length of 255 characters, using `VARCHAR(255)` where appropriate.
51. The system must reject values exceeding 255 characters.
52. Leaving the field empty must not prevent registration.

#### 12. Existing Medical Conditions

53. The `existing_conditions` field must be optional.
54. The field must allow the patient to enter free-form text describing existing medical conditions.
55. The field must accept a maximum of 255 characters.
56. The corresponding database field must support a maximum length of 255 characters, using `VARCHAR(255)` where appropriate.
57. The system must reject values exceeding 255 characters.
58. Leaving the field empty must not prevent registration.

#### 13. Email Address

59. The `email` field must be required.
60. The field must accept a maximum of 100 characters.
61. The corresponding database field must support a maximum length of 100 characters.
62. The system must validate the email address format.
63. The system must reject email addresses exceeding 100 characters.
64. An email address already associated with an account must not be accepted for a new registration.

#### 14. Password

65. The `password` field must be required.
66. The password must contain at least 10 characters.
67. The password must contain at least one uppercase letter.
68. The password must contain at least three lowercase letters.
69. The password must contain at least one numeric digit.
70. The password must contain at least one special character.
71. The system must reject passwords that fail any of these requirements.
72. The system must provide clear feedback about the password requirements.
73. The password must never be stored as plain text.

#### 15. Confirm Password

74. The `confirm_password` field must be required.
75. The confirmation field must enforce the same password requirements as the `password` field.
76. The `confirm_password` value must match the `password` value exactly.
77. The system must reject registration when the values do not match.
78. The system must not store the confirmation password as a separate credential.

#### 16. General Registration Validation

79. The form must clearly distinguish required fields from optional fields.
80. The system must validate submitted values on both the client and server sides.
81. Client-side validation must not replace server-side validation.
82. The system must display clear and specific validation messages for missing, invalid, or oversized values.
83. If validation fails, the system must not create the patient account.
84. The system should preserve valid form values when displaying validation errors, except for password fields when security requires clearing them.
85. The system must create the patient account only after all required fields and applicable validation rules pass.
86. Optional fields left empty must be stored consistently according to the database design.
87. After successful registration, the system must display a confirmation message and provide a clear next step for signing in.
88. The system must protect personal and health information against unauthorized access.
89. The system must enforce document and email uniqueness rules at the database level where supported, preventing duplicate accounts during concurrent registration attempts.

## US-AUTH-02 — User Login

**User Story**

As a registered Patient, Doctor, or Administrator, I want to log in securely so that I can access the features authorized for my role.

**Acceptance Criteria**

1. The system must provide a login form for registered users.
2. The user must provide the required credentials to submit the form.
3. The system must validate the credentials against the registered account.
4. If the credentials are incorrect, the system must deny access and display a generic error message that does not reveal whether the account or password was incorrect.
5. The system must not establish an authenticated session when authentication fails.
6. When authentication succeeds, the system must establish an authenticated session using the application's approved authentication mechanism.
7. The system must identify the authenticated user's assigned role.
8. After successful login, the system must redirect the user to the dashboard corresponding to their role: Patient, Doctor, or Administrator.
9. The system must not allow the user to choose a role in the login form to gain permissions they have not been assigned.
10. The system must initialize the inactivity timeout policy when the authenticated session begins.
11. The system must not expose passwords, authentication secrets, or sensitive token values in error messages or application logs.

## US-AUTH-03 — Password Recovery

**User Story**

As a registered user who has forgotten my password, I want to recover access to my account so that I can sign in again securely.

**Acceptance Criteria**

1. The login page must provide an option to initiate password recovery.
2. The system must allow the user to submit the account identifier required by the recovery process.
3. The system must display a generic confirmation that does not disclose whether an account exists for the submitted identifier.
4. The system must use a secure, time-limited recovery mechanism to authorize a password change.
5. Recovery credentials must be unique, unpredictable, and invalidated after use or expiration.
6. The system must reject expired, invalid, or previously used recovery credentials.
7. The new password must satisfy the application's password requirements.
8. The system must request confirmation of the new password and reject the change if the values do not match.
9. The system must store the new password securely and must never store it as plain text.
10. The system must confirm when the password has been changed successfully.
11. The system must not change the password when any required validation fails.
12. After recovery, the user must authenticate using the new password.
13. The system must handle recovery failures without revealing sensitive account information.

## US-AUTH-04 — Secure User Logout

**User Story**

As an authenticated Patient, Doctor, or Administrator, I want to log out securely or have my session close automatically after inactivity so that my account and personal information remain protected.

**Acceptance Criteria**

1. The system must provide an explicit logout option to authenticated users.
2. When the user selects logout, the system must end the authenticated session according to the application's session-management policy.
3. The system must clear the client's authentication state and remove locally stored authentication credentials where applicable.
4. After logout, the system must redirect the user to the login page or another designated public page.
5. The system must prevent access to protected pages and resources after logout unless the user authenticates again.
6. The system must automatically log out the user after **3 consecutive minutes (180 seconds) without qualifying activity**.
7. The inactivity timeout must apply equally to Patients, Doctors, and Administrators.
8. Qualifying user activity must reset the inactivity timer according to the defined session policy.
9. Background polling, automatic refreshes, and other system-generated requests must not count as user activity unless explicitly defined by the session policy.
10. When the inactivity limit is reached, the system must clear the client's authentication state and redirect the user to the login page.
11. A user must not be able to regain access to protected resources simply by navigating backward in the browser after logout or session expiration.
12. Logout and automatic expiration must not expose authentication credentials or sensitive personal information.
13. The system must provide a clear message when the session expires due to inactivity.

## US-AUTH-05 — Role-Based Access Control

**User Story**

As an authenticated user, I want the system to enforce permissions according to my assigned role so that I can access only the features and information authorized for me.

**Acceptance Criteria**

1. The system must recognize the roles Patient, Doctor, and Administrator.
2. Each protected feature must require authentication before access is granted.
3. The system must verify the user's permissions on the server for every protected operation.
4. Patients must not access doctor-only or administrator-only operations unless explicitly authorized by a separate permission.
5. Doctors must not access administrator-only operations unless explicitly authorized by a separate permission.
6. Administrators must access only the operations permitted by the administrator role and the application's authorization rules.
7. Hiding a menu item or button in the interface must not be considered sufficient authorization.
8. If an authenticated user attempts an unauthorized operation, the system must deny the request without exposing protected data.
9. The system must return or display an appropriate unauthorized or forbidden response according to whether authentication or permission is missing.
10. Changing client-side values, URLs, or submitted role information must not grant additional permissions.
11. The system must apply the same authorization rules to browser requests and direct requests to protected endpoints.

## US-AUTH-06 — Authentication Session and Token Validation

**User Story**

As a user of SaludVital, I want the system to validate my authentication session continuously so that expired, invalid, or inactive sessions cannot be used to access protected resources.

**Acceptance Criteria**

1. The system must validate authentication credentials or tokens before granting access to protected server resources.
2. The system must reject expired, invalid, malformed, or incorrectly signed authentication tokens.
3. The system must enforce the **3-minute inactivity limit** for Patients, Doctors, and Administrators.
4. The inactivity policy must be enforced consistently by the client and the server; client-side timers alone must not be sufficient.
5. Qualifying user activity must update the session's last-activity state through the approved session-management mechanism.
6. The system must ensure that automatic requests or background activity do not unintentionally keep an inactive session alive.
7. When 3 minutes of inactivity have elapsed, the server must reject further protected requests from that session.
8. The authentication mechanism must enforce expiration in a way that remains consistent with the inactivity policy, including any required token renewal or server-side session tracking.
9. After expiration, the client must clear its authentication state and redirect the user to the login page.
10. Requests made with an expired or invalid session must not return protected data or perform protected actions.
11. A user must authenticate again before accessing protected resources after session expiration.
12. The system must not trust client-provided role, expiration, or last-activity values without appropriate server-side validation.
13. Authentication failures must be handled without exposing token contents, secrets, or sensitive implementation details.
14. The system must preserve consistent authentication behavior across the Patient, Doctor, and Administrator areas.

## US-AUTH-07 — Patient Dashboard Access

**User Story**

As an authenticated Patient, I want to access my patient dashboard so that I can use the services available to my account.

**Acceptance Criteria**

1. After successful login, a Patient must be redirected to the patient dashboard.
2. The dashboard must be accessible only to authenticated users with the Patient role.
3. The system must display the patient-facing interface and the features authorized for that role.
4. The dashboard must not expose another patient's private information.
5. If a Patient attempts to access a doctor-only or administrator-only resource, the system must deny access.
6. If the Patient's session is logged out or expires, the system must deny further access to protected dashboard resources.
7. After session expiration, the system must redirect the Patient to the login page.
8. The dashboard must display an appropriate error or feedback message when required information cannot be loaded.
9. Reloading or directly opening a protected dashboard URL must not bypass authentication or authorization.

## US-AUTH-08 — Doctor Dashboard Access

**User Story**

As an authenticated Doctor, I want to access my doctor dashboard so that I can use the clinical and appointment-management features authorized for my account.

**Acceptance Criteria**

1. After successful login, a Doctor must be redirected to the doctor dashboard.
2. The dashboard must be accessible only to authenticated users with the Doctor role.
3. The system must display the doctor-facing interface and the features authorized for that role.
4. The Doctor must access only patient and appointment information permitted by the application's authorization rules.
5. The Doctor must not access administrator-only resources unless explicitly authorized.
6. If a Doctor attempts to access a protected resource without the required permission, the system must deny access.
7. If the Doctor's session is logged out or expires, the system must deny further access to protected dashboard resources.
8. After session expiration, the system must redirect the Doctor to the login page.
9. The dashboard must display appropriate feedback when required information cannot be loaded.
10. Reloading or directly opening a protected dashboard URL must not bypass authentication or authorization.

## US-AUTH-09 — Administrator Dashboard Access

**User Story**

As an authenticated Administrator, I want to access the administrator dashboard so that I can manage the system using the permissions assigned to my role.

**Acceptance Criteria**

1. After successful login, an Administrator must be redirected to the administrator dashboard.
2. The dashboard must be accessible only to authenticated users with the Administrator role.
3. The system must display the administrative features authorized for that role.
4. The system must validate administrator permissions on the server before performing protected operations.
5. Patients and Doctors must not access administrator-only resources.
6. Modifying client-side data or directly entering an administrator URL must not grant administrator permissions.
7. If the Administrator's session is logged out or expires, the system must deny further access to protected dashboard resources.
8. After session expiration, the system must redirect the Administrator to the login page.
9. The dashboard must display appropriate feedback when required information cannot be loaded.
10. Reloading or directly opening a protected dashboard URL must not bypass authentication or authorization.
11. Administrative actions must be performed only when the authenticated user has the required permissions.

## US-PAT-01 — Book Medical Appointment

### User Story

As an authenticated Patient, I want to book a medical appointment by selecting a specialty, doctor, date, and available time slot so that I can receive medical care at a convenient time.

### Acceptance Criteria

1. The system must allow the patient to select an active medical specialty.
2. The system must display eligible doctors associated with the selected specialty.
3. The patient must be able to select an appointment date based on the doctor's schedule and applicable exceptions.
4. Available appointment slots must use 30-minute intervals.
5. The system must exclude past dates, past time slots, occupied slots, blocked slots, and unavailable schedule periods.
6. The appointment start time must be at least 30 minutes after the booking request is submitted, and the server must enforce this minimum.
7. Changing the specialty must clear incompatible doctor, date, and time selections.
8. Before booking, the system must display a summary of the specialty, doctor, date, and time.
9. The patient must explicitly confirm the booking before the appointment is created.
10. The backend must revalidate availability and prevent conflicting or duplicate bookings, including concurrent requests.
11. If a slot becomes unavailable, the system must reject the booking and display a clear Spanish message.
12. After successful booking, the system must display confirmation and make the appointment available in My Appointments.
13. The interface must adapt to mobile, tablet, laptop, and desktop screens.
14. Only authenticated patients may create appointments for their own accounts.
15. A patient may have no more than two non-cancelled appointments on the same calendar day in Bogotá time, and no more than one non-cancelled appointment per specialty on that day.

### UI/UX Notes

- Provide a clear step-by-step booking flow.
- Display available slots using readable selection controls.
- Use the SaludVital primary color (#123B73) and secondary color (#168DE2).
- Provide loading, success, error, and empty states.

### Priority

High

## US-PAT-02 — View and Filter My Appointments

### User Story

As an authenticated Patient, I want to view and filter my appointments by status so that I can track upcoming appointments and review their history.

### Acceptance Criteria

1. The system must display only appointments belonging to the authenticated patient.

2. Each appointment must display its specialty, doctor, date, time, and current status.

3. The patient must be able to view confirmed appointments.

4. The patient must be able to identify appointments that have been rescheduled and see their current scheduled date and time.

5. The patient must be able to view cancelled appointments.

6. The patient must be able to review attended appointments and their preserved history.

7. The interface must provide filters or tabs for the supported appointment statuses: Confirmed, In Progress, Attended, and Cancelled.

8. The system must preserve appointment history when an appointment is cancelled or rescheduled.

9. The system must display an appropriate empty state when no appointments match the selected filter.

10. The patient must be able to open appointment details in an accessible, centered modal when authorized.

11. The interface must adapt appointment cards or tables to smaller screens without horizontal overflow.

12. The backend must enforce patient ownership for every appointment query.

13. For each confirmed future appointment with fewer than three successful reschedules, the patient must have a shortcut in the appointment list that opens the rescheduling page with that appointment selected. The shortcut must not appear for ineligible appointments.

### UI/UX Notes

- Provide clear status labels and distinguish them using both text and visual styling.
- On desktop, use a structured list or table.
- On mobile, use compact appointment cards.
- Provide a clear action to open appointment details.

### Priority

High

## US-PAT-03 — Reschedule Medical Appointment

### User Story

As an authenticated patient, I want to reschedule an eligible appointment so that I can choose another available time when my plans change.

### Scope

- Allow patients to reschedule their own confirmed appointments.
- Keep the same doctor when changing the appointment date or time.
- Preserve the appointment history when a reschedule succeeds.
- Cancellation and changing doctors are out of scope for this story.

### Acceptance Criteria

1. Only the authenticated patient who owns the appointment can reschedule it.
2. Only confirmed appointments can be rescheduled.
3. A confirmed appointment remains eligible for rescheduling while its current scheduled start time is in the future. There is no 24-hour restriction on the original appointment.
4. Each appointment can be rescheduled a maximum of three times.
5. The patient must keep the same doctor when selecting a new date and time.
6. Replacement slots must follow the assigned doctor's availability and start at least 30 minutes after the rescheduling request is submitted.
7. The system must reject a slot that is unavailable, conflicts with another appointment, or violates the patient's booking limits.
8. When the change is submitted, the server must revalidate ownership, confirmed status, that the original appointment has not started, the three-reschedule limit, the 30-minute minimum for the replacement slot, and slot availability.
9. Concurrent requests must not book the same doctor slot.
10. Updating the appointment and recording its reschedule history must succeed or fail as one atomic operation.
11. The history must preserve the previous and new appointment date and time.
12. Before saving, the patient must see a confirmation dialog with the current and proposed appointment times.
13. The patient must be able to cancel the confirmation without changing the appointment.
14. The system must show success or failure feedback in Spanish in a centered modal.
15. After a successful reschedule, the form must clear its selected appointment, date, and time.
16. From the dashboard, selecting “Reprogramar cita” for an eligible upcoming appointment must open the form with that appointment selected.
17. If the dashboard appointment is not eligible, the system must explain why in a modal without navigating to the rescheduling form.
18. The interface must work on mobile without horizontal overflow and use the official SaludVital palette.

### UI/UX Notes

- Show progress for appointment selection, new date and time, confirmation, and result.
- Keep completed progress steps visually filled.
- Use Spanish for all patient-facing messages.

### Out of Scope

- Cancelling an appointment.
- Changing the assigned doctor.
- Doctor and administrator workflows.
- Feature-specific automated tests before Sprint 7, except checks required by GitHub Actions for a pull request or merge.

### Technical Constraints

- Code, filenames, folders, and comments must be in English.
- Patient-facing text must be in Spanish.
- Preserve the official palette: #123B73, #168DE2, #13B8B0, #36A96B, #FFFFFF.


# US-PAT-04 — Cancel Medical Appointment

## User Story

As an authenticated Patient, I want to cancel an eligible medical appointment so that I can release the reserved time when I can no longer attend.

## Scope

- Allow patients to cancel only their own confirmed appointments.
- Require cancellation at least 24 hours before the scheduled start time.
- Ask the patient to confirm before processing the cancellation.
- Preserve the appointment record and cancellation history.
- Make the cancelled appointment slot available again according to the existing booking rules.
- Show cancellation feedback in Spanish.
- Cancellation notifications through email, SMS, or WhatsApp are out of scope until the corresponding delivery services are implemented.

## Acceptance Criteria

1. The system must display the cancellation action only for confirmed appointments scheduled at least 24 hours in the future.
2. The system must clearly explain that cancellations require at least 24 hours’ notice.
3. The patient must confirm the cancellation before the system processes it.
4. The backend must use the authenticated patient identity and must not trust a patient identifier supplied by the client.
5. The backend must verify appointment ownership, current status, eligibility, and the 24-hour cancellation deadline.
6. The system must reject cancellation requests made less than 24 hours before the appointment.
7. The system must reject cancellation of appointments that are not confirmed or are not owned by the authenticated patient.
8. After successful cancellation, the appointment status must become `Cancelled`.
9. The appointment record and its relevant history must be preserved.
10. The cancelled time slot must become available according to the existing booking rules.
11. The system must display a clear Spanish success message after cancellation.
12. If cancellation fails, the system must display a clear Spanish error message and must not report success.
13. The cancellation flow and appointment list must work on mobile, tablet, laptop, and desktop screens without horizontal overflow.
14. The backend must enforce cancellation rules even when a request bypasses the user interface.

## UI/UX Notes

- Show a confirmation dialog before cancellation.
- Explain the 24-hour cancellation restriction clearly.
- Visually distinguish cancelled appointments from upcoming appointments.
- Use Spanish for all patient-facing messages.
- Follow the official SaludVital palette:
  - Primary: `#123B73`
  - Secondary: `#168DE2`
  - Teal: `#13B8B0`
  - Wellness: `#36A96B`
  - Background: `#FFFFFF`

## Out of Scope

- Rescheduling appointments.
- Cancelling appointments less than 24 hours before their scheduled start.
- Doctor or administrator cancellation workflows.
- Email, SMS, or WhatsApp cancellation notifications until notification delivery is implemented.
- Feature-specific automated tests before Sprint 7, except checks required by GitHub Actions for a pull request or merge.

## Priority

High


## US-PAT-05 — View Diagnoses and Clinical History

### User Story

As an authenticated Patient, I want to consult my diagnoses, prescriptions, and clinical history so that I can understand and review the medical information recorded during my care.

### Scope

- Display completed consultations associated with the authenticated patient.
- Show clinical information only when it is available for a consultation.
- Keep the patient view read-only. Authorized healthcare professionals are responsible for creating or modifying clinical records.
- Display medical documents only when they are supported by the system and associated with the consultation.
- Do not include workflows for creating, editing, or deleting clinical records.

### Acceptance Criteria

1. The system must allow an authenticated patient to access their authorized clinical history.
2. The system must display only completed consultations associated with the authenticated patient.
3. Each consultation must display its date, responsible doctor, and specialty when available.
4. The consultation details must display recorded diagnoses, treatments, prescriptions, vital signs, and clinical notes when available.
5. Prescription details must include the available medication, dosage, frequency, duration, and instructions.
6. The patient must be able to open and close consultation details.
7. The system must display a clear Spanish-language empty state when the patient has no completed consultations.
8. The system must display a clear Spanish-language message when no consultations match the selected search or filter.
9. The patient view must not allow patients to create, edit, or delete diagnoses, treatments, prescriptions, or other clinical records.
10. The backend must enforce authentication, patient role authorization, and ownership for every clinical-history request.
11. The system must not expose another patient's clinical information, including when a request is modified or sent directly.
12. Sensitive clinical information must not be unnecessarily exposed in URLs, application logs, or notification previews.
13. The interface must present clinical information clearly on mobile, tablet, and desktop screens without horizontal overflow.
14. Status, category, or other clinical information must not be communicated by color alone.

### UI/UX Notes

- Use readable consultation cards or expandable sections.
- Separate diagnosis, treatment, prescription, and consultation-note information where applicable.
- Display vital signs and other optional fields only when they have recorded values.
- Display documents only when supported and available for the consultation.
- Use clear Spanish-language labels and messages.

### Out of Scope

- Creating, editing, or deleting clinical records.
- Doctor and administrator workflows for managing clinical records.
- Displaying medical documents until document storage and consultation associations are supported.

### Priority

High

## US-PAT-06 — Manage Patient Profile

### User Story

As an authenticated Patient, I want to view and update my permitted personal, contact, and medical profile information so that my information remains accurate and up to date.

### Acceptance Criteria

1. The system must display the authenticated patient's permitted profile information.
2. The profile must display applicable personal details, including name, email, phone number, date of birth, document information, department, and municipality.
3. The profile must display permitted medical information, including blood type, allergies, and existing conditions.
4. The profile must support permitted address and emergency-contact information.
5. The patient must be able to edit fields they are authorized to change.
6. The system must validate all submitted values on the backend.
7. The system must enforce email and document uniqueness rules where applicable.
8. The system must validate emergency-contact information.
9. The system must reject invalid updates and display understandable Spanish validation messages.
10. The system must preserve existing information when an update fails.
11. The system must confirm successful updates.
12. The backend must enforce restrictions on sensitive identity and medical fields.

### UI/UX Notes

- Organize profile information into clear sections.
- Provide Edit, Save Changes, and Cancel actions.
- Keep the layout responsive and accessible.
- Clearly identify required fields and validation errors.

### Priority

High

## US-PAT-07 — Configure Notification Preferences

### User Story

As an authenticated Patient, I want to enable or disable WhatsApp, email, and SMS notifications independently so that I can choose how SaludVital communicates appointment updates and other supported events.

### Acceptance Criteria

1. The system must display the patient's saved notification preferences.
2. The interface must provide independent switches for WhatsApp, email, and SMS.
3. The patient must be able to enable or disable each supported channel independently.
4. Changing one channel must not unintentionally change the settings of the other channels.
5. The interface must provide Save Changes and Cancel actions.
6. Saving must persist the selected preferences.
7. Canceling must discard unsaved changes and restore the previously saved values.
8. The system must respect saved preferences when sending supported appointment confirmations, reminders, cancellations, rescheduling updates, new-diagnosis notifications, and general system updates.
9. Appointment reminders must follow the configured 24-hour reminder rule.
10. The system must not send through unavailable, unsupported, or unauthorized channels.
11. Notification delivery failures must be handled according to the configured retry policy without uncontrolled duplicate notifications.
12. The system must display clear Spanish feedback after saving or when an error occurs.
13. The interface must remain usable on mobile and desktop screens.

### UI/UX Notes

- Use separate, accessible switches for WhatsApp, email, and SMS.
- Display a descriptive label and short explanation for each channel.
- Do not rely on switch color alone to communicate whether a channel is enabled.
- Keep the Save Changes and Cancel actions visible and usable on small screens.

### Priority

High