# US-AUTH-01 — Patient Registration

| **Identifier** | **US-AUTH-01** |
|---|---|
| **Name** | Patient Registration |
| **Description** | As a visitor, I want to register as a patient by providing my personal, identification, contact, health, and account information so that I can securely access SaludVital's patient services. |
| **Acceptance Criteria** | 1. The `first_names` field is required, must contain non-whitespace text, and must not exceed 50 characters.<br>2. The `last_names` field is required, must contain non-whitespace text, and must not exceed 50 characters.<br>3. The `phone_number` field is required, must comply with the supported phone-number format, and must not exceed 15 characters. The same phone number may be used by multiple patient accounts.<br>4. The `date_of_birth` field is required, must use a date input control, must represent a valid calendar date, and must not be later than the current date.<br>5. The `document_type` field is required and must use a single-selection dropdown containing only `CC` (Cédula de Ciudadanía) and `CE` (Cédula de Extranjería).<br>6. The `document_number` field is required, must contain non-whitespace text, and must not exceed 15 characters. Its database column must use `VARCHAR(15)`. The value must comply with the validation rules for the selected document type, and the combination of document type and document number must be unique for each patient account.<br>7. The `department` field is required and must use a single-selection dropdown populated with supported departments. The system must reject unsupported values.<br>8. The `municipality` field is required and must use a single-selection dropdown populated only with municipalities belonging to the selected department. The dropdown must remain unavailable until a department is selected. Changing the department must clear any municipality selection that is no longer valid, and the server must validate the department-municipality relationship before creating the account.<br>9. The `address` field is optional, must not exceed 150 characters, and must use `VARCHAR(150)` in the database where appropriate. Leaving it empty must not prevent registration.<br>10. The `blood_type` field is optional and must use a single-selection dropdown containing only `A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, and `O-`. Unsupported values must be rejected, and leaving the field empty must not prevent registration.<br>11. The `allergies` field is optional, must accept free-form text, and must not exceed 255 characters. Its database column must support up to 255 characters, using `VARCHAR(255)` where appropriate. Leaving it empty must not prevent registration.<br>12. The `existing_conditions` field is optional, must accept free-form text describing existing medical conditions, and must not exceed 255 characters. Its database column must support up to 255 characters, using `VARCHAR(255)` where appropriate. Leaving it empty must not prevent registration.<br>13. The `email` field is required, must contain a valid email address, and must not exceed 100 characters. Its database column must support up to 100 characters, and an email address already associated with an account must be rejected.<br>14. The `password` field is required and must contain at least 10 characters, including at least one uppercase letter, at least three lowercase letters, at least one numeric digit, and at least one special character. Passwords that fail any requirement must be rejected, clear feedback must be provided, and passwords must never be stored as plain text.<br>15. The `confirm_password` field is required, must enforce the same password requirements, and must match the `password` value exactly. Registration must be rejected if the values do not match, and the confirmation must not be stored as a separate credential.<br>16. The form must clearly distinguish required fields from optional fields.<br>17. All submitted values must be validated on both the client and server sides. Client-side validation must not replace server-side validation.<br>18. The system must display clear and specific validation messages for missing, invalid, or oversized values. If validation fails, the patient account must not be created.<br>19. The system should preserve valid form values when displaying validation errors, except for password fields when security requires clearing them.<br>20. The patient account must be created only after all required fields and applicable validation rules pass.<br>21. Optional fields left empty must be stored consistently according to the database design.<br>22. After successful registration, the system must display a confirmation message and provide a clear next step for signing in.<br>23. The system must protect personal and health information against unauthorized access.<br>24. Document and email uniqueness rules must be enforced at the database level where supported, preventing duplicate accounts during concurrent registration attempts. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-AUTH-02 — User Login

| **Identifier** | **US-AUTH-02** |
|---|---|
| **Name** | User Login |
| **Description** | As a registered Patient, Doctor, or Administrator, I want to log in securely so that I can access the features authorized for my role. |
| **Acceptance Criteria** | 1. The system must provide a login form for registered users.<br>2. The user must provide the required credentials to submit the form.<br>3. The system must validate the credentials against the registered account.<br>4. If the credentials are incorrect, the system must deny access and display a generic error message that does not reveal whether the account or password was incorrect.<br>5. The system must not establish an authenticated session when authentication fails.<br>6. When authentication succeeds, the system must establish an authenticated session using the application's approved authentication mechanism.<br>7. The system must identify the authenticated user's assigned role.<br>8. After successful login, the system must redirect the user to the dashboard corresponding to their assigned role: Patient, Doctor, or Administrator.<br>9. The user must not be allowed to select a role in the login form to gain permissions they have not been assigned.<br>10. The system must initialize the inactivity timeout policy when the authenticated session begins.<br>11. The system must not expose passwords, authentication secrets, or sensitive token values in error messages or application logs. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-AUTH-03 — Password Recovery

| **Identifier** | **US-AUTH-03** |
|---|---|
| **Name** | Password Recovery |
| **Description** | As a registered user who has forgotten my password, I want to recover access to my account so that I can sign in again securely. |
| **Acceptance Criteria** | 1. The login page must provide an option to initiate password recovery.<br>2. The system must allow the user to submit the account identifier required by the recovery process.<br>3. The system must display a generic confirmation that does not disclose whether an account exists for the submitted identifier.<br>4. The system must use a secure, time-limited recovery mechanism to authorize a password change.<br>5. Recovery credentials must be unique, unpredictable, and invalidated after use or expiration.<br>6. The system must reject expired, invalid, or previously used recovery credentials.<br>7. The new password must satisfy the application's password requirements.<br>8. The system must request confirmation of the new password and reject the change if the values do not match.<br>9. The system must store the new password securely and must never store it as plain text.<br>10. The system must confirm when the password has been changed successfully.<br>11. The system must not change the password when any required validation fails.<br>12. After recovery, the user must authenticate using the new password.<br>13. The system must handle recovery failures without revealing sensitive account information. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-AUTH-04 — Secure User Logout

| **Identifier** | **US-AUTH-04** |
|---|---|
| **Name** | Secure User Logout |
| **Description** | As an authenticated Patient, Doctor, or Administrator, I want to log out securely or have my session close automatically after inactivity so that my account and personal information remain protected. |
| **Acceptance Criteria** | 1. The system must provide an explicit logout option to authenticated users.<br>2. When the user selects logout, the system must end the authenticated session according to the application's session-management policy.<br>3. The system must clear the client's authentication state and remove locally stored authentication credentials where applicable.<br>4. After logout, the system must redirect the user to the login page or another designated public page.<br>5. The system must prevent access to protected pages and resources after logout unless the user authenticates again.<br>6. The system must automatically log out the user after **3 consecutive minutes (180 seconds) without qualifying activity**.<br>7. The inactivity timeout must apply equally to Patients, Doctors, and Administrators.<br>8. Qualifying user activity must reset the inactivity timer according to the defined session policy.<br>9. Background polling, automatic refreshes, and other system-generated requests must not count as user activity unless explicitly defined by the session policy.<br>10. When the inactivity limit is reached, the system must clear the client's authentication state and redirect the user to the login page.<br>11. A user must not be able to regain access to protected resources simply by navigating backward in the browser after logout or session expiration.<br>12. Logout and automatic expiration must not expose authentication credentials or sensitive personal information.<br>13. The system must provide a clear message when the session expires due to inactivity. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-AUTH-05 — Role-Based Access Control

| **Field** | **Description** |
|---|---|
| **Identifier** | US-AUTH-05 |
| **Name** | Role-Based Access Control |
| **User Story** | As an authenticated user, I want the system to enforce permissions according to my assigned role so that I can access only the features and information authorized for me. |
| **Acceptance Criteria** | 1. The system must recognize the roles Patient, Doctor, and Administrator.<br>2. Each protected feature must require authentication before access is granted.<br>3. The system must verify the user's permissions on the server for every protected operation.<br>4. Patients must not access doctor-only or administrator-only operations unless explicitly authorized by a separate permission.<br>5. Doctors must not access administrator-only operations unless explicitly authorized by a separate permission.<br>6. Administrators must access only the operations permitted by the administrator role and the application's authorization rules.<br>7. Hiding a menu item or button in the interface must not be considered sufficient authorization.<br>8. If an authenticated user attempts an unauthorized operation, the system must deny the request without exposing protected data.<br>9. The system must return or display an appropriate unauthorized or forbidden response according to whether authentication or permission is missing.<br>10. Changing client-side values, URLs, or submitted role information must not grant additional permissions.<br>11. The system must apply the same authorization rules to browser requests and direct requests to protected endpoints. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-AUTH-06 — Authentication Session and Token Validation

| **Field** | **Description** |
|---|---|
| **Identifier** | US-AUTH-06 |
| **Name** | Authentication Session and Token Validation |
| **User Story** | As a user of SaludVital, I want the system to validate my authentication session continuously so that expired, invalid, or inactive sessions cannot be used to access protected resources. |
| **Acceptance Criteria** | 1. The system must validate authentication credentials or tokens before granting access to protected server resources.<br>2. The system must reject expired, invalid, malformed, or incorrectly signed authentication tokens.<br>3. The system must enforce the **3-minute inactivity limit** for Patients, Doctors, and Administrators.<br>4. The inactivity policy must be enforced consistently by the client and the server; client-side timers alone must not be sufficient.<br>5. Qualifying user activity must update the session's last-activity state through the approved session-management mechanism.<br>6. The system must ensure that automatic requests or background activity do not unintentionally keep an inactive session alive.<br>7. When 3 minutes of inactivity have elapsed, the server must reject further protected requests from that session.<br>8. The authentication mechanism must enforce expiration in a way that remains consistent with the inactivity policy, including any required token renewal or server-side session tracking.<br>9. After expiration, the client must clear its authentication state and redirect the user to the login page.<br>10. Requests made with an expired or invalid session must not return protected data or perform protected actions.<br>11. A user must authenticate again before accessing protected resources after session expiration.<br>12. The system must not trust client-provided role, expiration, or last-activity values without appropriate server-side validation.<br>13. Authentication failures must be handled without exposing token contents, secrets, or sensitive implementation details.<br>14. The system must preserve consistent authentication behavior across the Patient, Doctor, and Administrator areas. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-AUTH-07 — Patient Dashboard Access

| **Field** | **Description** |
|---|---|
| **Identifier** | US-AUTH-07 |
| **Name** | Patient Dashboard Access |
| **User Story** | As an authenticated Patient, I want to access my patient dashboard so that I can use the services available to my account. |
| **Acceptance Criteria** | 1. After successful login, a Patient must be redirected to the patient dashboard.<br>2. The dashboard must be accessible only to authenticated users with the Patient role.<br>3. The system must display the patient-facing interface and the features authorized for that role.<br>4. The dashboard must not expose another patient's private information.<br>5. If a Patient attempts to access a doctor-only or administrator-only resource, the system must deny access.<br>6. If the Patient's session is logged out or expires, the system must deny further access to protected dashboard resources.<br>7. After session expiration, the system must redirect the Patient to the login page.<br>8. The dashboard must display an appropriate error or feedback message when required information cannot be loaded.<br>9. Reloading or directly opening a protected dashboard URL must not bypass authentication or authorization. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-AUTH-08 — Doctor Dashboard Access

| **Field** | **Description** |
|---|---|
| **Identifier** | US-AUTH-08 |
| **Name** | Doctor Dashboard Access |
| **User Story** | As an authenticated Doctor, I want to access my doctor dashboard so that I can use the clinical and appointment-management features authorized for my account. |
| **Acceptance Criteria** | 1. After successful login, a Doctor must be redirected to the doctor dashboard.<br>2. The dashboard must be accessible only to authenticated users with the Doctor role.<br>3. The system must display the doctor-facing interface and the features authorized for that role.<br>4. The Doctor must access only patient and appointment information permitted by the application's authorization rules.<br>5. The Doctor must not access administrator-only resources unless explicitly authorized.<br>6. If a Doctor attempts to access a protected resource without the required permission, the system must deny access.<br>7. If the Doctor's session is logged out or expires, the system must deny further access to protected dashboard resources.<br>8. After session expiration, the system must redirect the Doctor to the login page.<br>9. The dashboard must display appropriate feedback when required information cannot be loaded.<br>10. Reloading or directly opening a protected dashboard URL must not bypass authentication or authorization. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-PAT-01 — Book Medical Appointment

| **Field** | **Description** |
|---|---|
| **Identifier** | US-PAT-01 |
| **Name** | Book Medical Appointment |
| **User Story** | As an authenticated Patient, I want to book a medical appointment by selecting a specialty, doctor, date, and available time slot so that I can receive medical care at a convenient time. |
| **Acceptance Criteria** | 1. The system must allow the patient to select an active medical specialty.<br>2. The system must display eligible doctors associated with the selected specialty.<br>3. The patient must be able to select an appointment date based on the doctor's schedule and applicable exceptions.<br>4. Available appointment slots must use 30-minute intervals.<br>5. The system must exclude past dates, past time slots, occupied slots, blocked slots, and unavailable schedule periods.<br>6. The appointment start time must be at least 30 minutes after the booking request is submitted, and the server must enforce this minimum.<br>7. Changing the specialty must clear incompatible doctor, date, and time selections.<br>8. Before booking, the system must display a summary of the specialty, doctor, date, and time.<br>9. The patient must explicitly confirm the booking before the appointment is created.<br>10. The backend must revalidate availability and prevent conflicting or duplicate bookings, including concurrent requests.<br>11. If a slot becomes unavailable, the system must reject the booking and display a clear Spanish message.<br>12. After successful booking, the system must display confirmation and make the appointment available in My Appointments.<br>13. The interface must adapt to mobile, tablet, laptop, and desktop screens.<br>14. Only authenticated patients may create appointments for their own accounts.<br>15. A patient may have no more than two non-cancelled appointments on the same calendar day in Bogotá time, and no more than one non-cancelled appointment per specialty on that day. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-PAT-02 — View and Filter My Appointments

| **Field** | **Description** |
|---|---|
| **Identifier** | US-PAT-02 |
| **Name** | View and Filter My Appointments |
| **User Story** | As an authenticated Patient, I want to view and filter my appointments by status so that I can track upcoming appointments and review their history. |
| **Acceptance Criteria** | 1. The system must display only appointments belonging to the authenticated patient.<br>2. Each appointment must display its specialty, doctor, date, time, and current status.<br>3. The patient must be able to view confirmed appointments.<br>4. The patient must be able to identify appointments that have been rescheduled and see their current scheduled date and time.<br>5. The patient must be able to view cancelled appointments.<br>6. The patient must be able to review attended appointments and their preserved history.<br>7. The interface must provide filters or tabs for the supported appointment statuses: Confirmed, In Progress, Attended, and Cancelled.<br>8. The system must preserve appointment history when an appointment is cancelled or rescheduled.<br>9. The system must display an appropriate empty state when no appointments match the selected filter.<br>10. The patient must be able to open appointment details in an accessible, centered modal when authorized.<br>11. The interface must adapt appointment cards or tables to smaller screens without horizontal overflow.<br>12. The backend must enforce patient ownership for every appointment query.<br>13. For each confirmed future appointment with fewer than three successful reschedules, the patient must have a shortcut in the appointment list that opens the rescheduling page with that appointment selected. The shortcut must not appear for ineligible appointments. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-PAT-03 — Reschedule Medical Appointment

| Identifier | US-PAT-03 |
|---|---|
| **Name** | Reschedule Medical Appointment |
| **Description** | As an authenticated patient, I want to reschedule an eligible appointment so that I can choose another available time when my plans change. |
| **Acceptance Criteria** | 1. Only the authenticated patient who owns the appointment can reschedule it.<br>2. Only confirmed appointments can be rescheduled.<br>3. A confirmed appointment remains eligible for rescheduling while its current scheduled start time is in the future. There is no 24-hour restriction on the original appointment.<br>4. Each appointment can be rescheduled a maximum of three times.<br>5. The patient must keep the same doctor when selecting a new date and time.<br>6. Replacement slots must follow the assigned doctor's availability and start at least 30 minutes after the rescheduling request is submitted.<br>7. The system must reject a slot that is unavailable, conflicts with another appointment, or violates the patient's booking limits.<br>8. When the change is submitted, the server must revalidate ownership, confirmed status, that the original appointment has not started, the three-reschedule limit, the 30-minute minimum for the replacement slot, and slot availability.<br>9. Concurrent requests must not book the same doctor slot.<br>10. Updating the appointment and recording its reschedule history must succeed or fail as one atomic operation.<br>11. The history must preserve the previous and new appointment date and time.<br>12. Before saving, the patient must see a confirmation dialog with the current and proposed appointment times.<br>13. The patient must be able to cancel the confirmation without changing the appointment.<br>14. The system must show success or failure feedback in Spanish in a centered modal.<br>15. After a successful reschedule, the form must clear its selected appointment, date, and time.<br>16. From the dashboard, selecting “Reprogramar cita” for an eligible upcoming appointment must open the form with that appointment selected.<br>17. If the dashboard appointment is not eligible, the system must explain why in a modal without navigating to the rescheduling form.<br>18. The interface must work on mobile without horizontal overflow and use the official SaludVital palette.|
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-PAT-04 — Cancel Medical Appointment

## Acceptance Criteria

| Identifier | US-PAT-04 |
|---|---|
| **Name** | Cancel Medical Appointment |
| **Description** | As an authenticated Patient, I want to cancel an eligible medical appointment so that I can release the reserved time when I can no longer attend. |
| **Acceptance Criteria** | 1. The system must display the cancellation action only for confirmed appointments scheduled at least 24 hours in the future.<br>2. The system must clearly explain that cancellations require at least 24 hours’ notice.<br>3. The patient must confirm the cancellation before the system processes it.<br>4. The backend must use the authenticated patient identity and must not trust a patient identifier supplied by the client.<br>5. The backend must verify appointment ownership, current status, eligibility, and the 24-hour cancellation deadline.<br>6. The system must reject cancellation requests made less than 24 hours before the appointment.<br>7. The system must reject cancellation of appointments that are not confirmed or are not owned by the authenticated patient.<br>8. After successful cancellation, the appointment status must become `Cancelled`.<br>9. The appointment record and its relevant history must be preserved.<br>10. The cancelled time slot must become available according to the existing booking rules.<br>11. The system must display a clear Spanish success message after cancellation.<br>12. If cancellation fails, the system must display a clear Spanish error message and must not report success.<br>13. The cancellation flow and appointment list must work on mobile, tablet, laptop, and desktop screens without horizontal overflow.<br>14. The backend must enforce cancellation rules even when a request bypasses the user interface.|
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


# US-PAT-05 — View Diagnoses and Clinical History

| Identifier | US-PAT-05 |
|---|---|
| **Name** | View Diagnoses and Clinical History |
| **Description** | As an authenticated Patient, I want to consult my diagnoses, prescriptions, and clinical history so that I can understand and review the medical information recorded during my care. |
| **Acceptance Criteria** | 1. The system must allow the patient to access their authorized clinical history.<br>2. The system must display available clinical records associated with the authenticated patient.<br>3. Each record must display applicable information, including date, responsible doctor, diagnosis, treatment, prescription, vital signs, and clinical notes.<br>4. The patient must be able to open and close clinical-record details.<br>5. The system must display an appropriate empty state when no clinical records are available.<br>6. The system must prevent patients from creating, editing, or deleting diagnoses and prescriptions.<br>7. The backend must verify authorization and patient ownership for every clinical-record request.<br>8. The system must not expose another patient's clinical information.<br>9. Sensitive clinical information must not be unnecessarily exposed in logs, URLs, or notification previews.<br>10. The interface must display clinical information clearly on mobile and desktop screens. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-PAT-06 — View and Manage Patient Profile

| Identifier | US-PAT-06 |
|---|---|
| **Name** | View and Manage Patient Profile |
| **Description** | As an authenticated Patient, I want to view and update my permitted personal, contact, location, medical, and emergency-contact information so that my profile remains accurate. |
| **Acceptance Criteria** | 1. The system must display only the profile associated with the authenticated patient.<br>2. The profile must display the patient's available personal, contact, location, medical, and emergency-contact information.<br>3. The patient must be able to update their first and last names, email address, phone number, residential address, department, and municipality.<br>4. The patient must be able to update their blood type, allergies, and existing medical conditions.<br>5. The patient must be able to add, update, and remove their emergency-contact information.<br>6. The patient's date of birth, document type, and document number must be visible but read-only in the patient profile.<br>7. The backend must reject patient profile requests that attempt to change the date of birth, document type, or document number, including requests made directly to the API.<br>8. Changes to the date of birth or document information must be handled through an authorized administrative process.<br>9. The system must not trust a patient or user identifier supplied by the client to select which profile to update.<br>10. The backend must validate submitted values, including required fields, formats, lengths, dates, phone numbers, blood types, and department-municipality combinations.<br>11. The system must enforce email uniqueness when the patient changes their email address and require verification of the new address.<br>12. The system must preserve stored information when an update fails and must display understandable Spanish-language validation feedback.<br>13. The system must confirm successful profile updates in Spanish and display the saved information.<br>14. The patient must be able to view, upload, and remove their profile photo; the backend must validate the image format, file content, and size.<br>15. The backend must enforce authentication, the Patient role, and profile ownership for profile updates and photo operations.<br>16. Patients must not be able to change their account role, account status, password, email-verification status, or profile ownership through the patient profile.<br>17. The interface must be accessible and responsive on mobile, tablet, laptop, and desktop screens without horizontal overflow.<br>18. The interface must use the official SaludVital palette: #123B73, #168DE2, #13B8B0, #36A96B, and #FFFFFF. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


# US-PAT-07 — Configure Notification Preferences

| Identifier | US-PAT-07 |
|---|---|
| **Name** | Configure Notification Preferences |
| **Description** | As an authenticated patient, I want to configure notification channels and their contact destinations so that supported communications can use the channels and contact details I choose. |
| **Acceptance Criteria** | 1. The patient can view only their own saved notification preferences and destinations.<br>2. The interface provides independent switches for SMS, WhatsApp, and email.<br>3. SMS is enabled by default when the patient has no saved channel preferences.<br>4. At least one channel must remain active.<br>5. The patient can configure separate phone numbers for SMS and WhatsApp.<br>6. The patient can configure an email address for notifications, separate from the account login email.<br>7. Updating notification destinations does not change the patient’s profile phone or account login email.<br>8. Appointment reminders, rescheduling updates, and cancellations appear as active, read-only notification types.<br>9. Appointment confirmations and promotions do not appear as configurable notification types.<br>10. Selecting **Save Changes** opens a centered confirmation modal summarizing the selected channels and destinations.<br>11. Canceling the confirmation leaves saved settings unchanged.<br>12. Confirming the save persists the selected channels and destinations for the authenticated patient.<br>13. The backend validates submitted channels, phone numbers, email address, and patient ownership.<br>14. Invalid updates are rejected without partially changing saved settings.<br>15. Successful and failed saves display clear feedback in Spanish in a centered modal.<br>16. The interface is accessible and responsive on mobile, tablet, laptop, and desktop.<br>17. The interface explains that saving preferences does not guarantee message delivery when a channel provider is unavailable or unconfigured. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-PAT-08 — Automate Appointment Notifications

| Identifier | US-PAT-08 |
|---|---|
| **Name** | Automate Appointment Notifications |
| **Description** | As a patient with notification preferences saved, I want appointment reminders and appointment changes sent through the channels I enabled so that I can stay informed without checking the portal. |
| **Acceptance Criteria** | 1. A confirmed appointment scheduled more than 24 hours in advance queues a reminder for 24 hours before its start.<br>2. An appointment booked less than 24 hours in advance does not receive a late reminder.<br>3. Rescheduling sends an update for the new appointment time and replaces any pending reminder for the previous time.<br>4. Canceling an appointment sends a cancellation notice and cancels its pending reminders.<br>5. Notifications are sent only through channels enabled by the patient and to the corresponding saved destinations.<br>6. Provider configuration or approved-template errors are recorded as failed and are not repeatedly retried.<br>7. Transient provider errors are retried according to the configured policy and eventually reach a terminal status.<br>8. Notification history records the event, channel, provider message or operation ID when available, attempt count, and status.<br>9. The scheduler does not send messages while the global delivery switch is disabled.<br>10. Automated tests cover scheduling, preference filtering, stale reminder cancellation, provider errors, and retry behavior.<br>11. Messages do not include appointment reasons, diagnoses, or other clinical details. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-DOC-01 — View Doctor Dashboard

| Identifier | US-DOC-01 |
|---|---|
| **Name** | View Doctor Dashboard |
| **Description** | As an authenticated doctor, I want a clean dashboard showing my key daily metrics, today’s agenda, and next appointment, so that I can quickly understand my workday and open the relevant authorized view. |
| **Acceptance Criteria** | 1. After signing in, a doctor lands on their dashboard and sees a Spanish greeting and today’s appointment count.<br>2. The dashboard shows persisted counts for today’s appointments, active patients, consultations completed during the current week, and average consultation duration.<br>3. The active-patient count is based on unique patients with at least one completed consultation with this doctor in the previous rolling 12 months; each patient is counted once.<br>4. The **Today’s appointments** metric card is clickable across its full surface and opens the authenticated doctor’s agenda.<br>5. The **Active patients** metric card is clickable across its full surface and opens only the doctor’s authorized patient list.<br>6. The **Consultations this week** and **Average duration** metric cards show their values without report or statistics buttons and are not presented as links.<br>7. A **Today’s appointments** section remains visible and lists only appointments assigned to the authenticated doctor, with appointment time, patient name, reason when available, status, and permitted action.<br>8. A **Next appointment** section remains visible when the doctor has a future appointment and shows only the minimum information needed to identify and prepare for it.<br>9. The dashboard does not expose patient phone numbers, email addresses, or clinical history in its summary cards.<br>10. Eligible appointments expose the permitted consultation action; the backend remains responsible for authorization and consultation rules.<br>11. The WhatsApp help/contact panel and **Quick Access** section are absent from the dashboard.<br>12. Metric cards that navigate are keyboard accessible, have visible focus states, and have clear accessible names.<br>13. The dashboard is responsive on mobile, tablet, laptop, and desktop; metrics and appointment sections remain readable and usable.<br>14. Empty states are shown when there are no appointments today or no upcoming appointment.<br>15. All displayed metrics and appointments are scoped to the authenticated doctor; sample mockup values are not hardcoded. |
| **Mockups** | Home doctor dashboard mockup provided by the product owner. |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


# US-DOC-02 — View and Search Doctor Appointments

| Identifier | US-DOC-02 |
|---|---|
| **Name** | View and Search Doctor Appointments |
| **Description** | As an authenticated doctor, I want to view and find appointments assigned to me by date range, status, patient name, or document number, so that I can organize my schedule and locate the appointment I need. |
| **Acceptance Criteria** | 1. Only authenticated users with the Doctor role can access the appointment page and its data.<br>2. The doctor can view only appointments assigned to their authenticated account; client-supplied identifiers cannot change this scope.<br>3. Each appointment displays its date and time, patient name, patient photo when available or initials when no photo exists, appointment reason or type when available, and current status.<br>4. The page displays appointment totals for All, Confirmed, Attended, and Cancelled appointments, with accurate counts for the authenticated doctor.<br>5. The doctor can filter appointments by start date and end date. The system validates the date range and rejects invalid ranges.<br>6. The doctor can filter by Confirmed, Attended, or Cancelled status. “In Progress” is not offered as a filter.<br>7. The doctor can search by patient name or document number, and results update as the doctor types.<br>8. Search and filters apply only to the authenticated doctor’s appointments. Searching does not grant access to the patient’s clinical history.<br>9. The appointment list supports pagination and displays the current page and result range.<br>10. The page displays clear Spanish feedback when appointments are found, when no appointments match the search or filters, or when the doctor has no appointments.<br>11. The page is keyboard accessible and responsive on mobile, tablet, laptop, and desktop.<br>12. This story does not start or complete consultations; those actions belong to their corresponding user stories. |
| **Mockups** | Doctor appointments mockup: `my-appoinments.png` |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-DOC-03 — Start a Medical Consultation

| Identifier | US-DOC-03 |
|---|---|
| **Name** | Start a Medical Consultation |
| **Description** | As an authenticated doctor, I want to start a consultation for an eligible appointment so that I can record the patient's care securely and in an organized manner. |
| **Acceptance Criteria** | 1. The system must allow only the doctor assigned to the appointment to start the consultation.<br>2. A consultation may be started only when the appointment has a status that allows care to begin, according to the system's rules.<br>3. Before starting care, the doctor must be able to access the necessary patient and appointment information.<br>4. When the consultation starts, the system must update the appointment status consistently.<br>5. The system must prevent duplicate consultations from being started for the same appointment.<br>6. If the consultation cannot be started, the system must explain why with a clear message.<br>7. The action must be available from the relevant appointment views.<br>8. Before starting the consultation, the backend must validate the doctor's identity, the appointment assignment, and the appointment status.<br>9. The interface must be accessible and responsive on mobile phones, tablets, and computers. |
| **Mockups** | `my-appoinments.png` |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


# US-DOC-04 — Record and Complete a Medical Consultation

| **Identifier** | **US-DOC-04** |
|---|---|
| **Name** | Record and Complete a Medical Consultation |
| **Description** | As an authenticated doctor, I want to record the clinical information from a consultation and complete it so that the patient's medical history stays up to date and the care provided is documented. |
| **Acceptance Criteria** | 1. Only the doctor assigned to the appointment may record or modify the consultation information.<br>2. The system must associate the clinical record with the correct patient, appointment, and doctor.<br>3. The doctor must be able to complete the clinical fields defined by the system for the consultation.<br>4. The system must validate required fields before saving or completing the consultation.<br>5. The doctor must be able to save information for an in-progress consultation without marking it as complete.<br>6. The doctor must be able to complete the consultation once all required validations pass.<br>7. When the consultation is completed, the appointment and consultation statuses must remain consistent.<br>8. The system must preserve saved information and prevent duplicate records for the same visit.<br>9. Save errors must be displayed with clear messages and, whenever possible, without losing the entered data.<br>10. Before storing information, the backend must validate authorization, ownership, and data consistency.<br>11. The interface must be accessible and responsive on mobile phones, tablets, and computers. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-DOC-05 — Register and Complete a Medical Consultation

| Identifier | US-DOC-05 |
|---|---|
| **Name** | Register and Complete a Medical Consultation |
| **Description** | As an authenticated doctor, I want to record, save, and resume a patient's consultation so that I can document the medical care provided and complete the consultation while preserving its clinical information. |
| **Acceptance Criteria** | 1. The reason for the visit, the patient's current condition, blood pressure, heart rate, temperature, weight, height, and medical evaluation are required to complete the consultation.<br>2. The diagnosis and its notes are optional; the consultation can be completed without a diagnosis.<br>3. Medications, recommendations, and medical orders are optional. If a medication is added, its name, dosage, frequency, and duration are required.<br>4. The doctor must be able to save and retrieve a draft, review the consultation summary, and complete the consultation.<br>5. Upon completion, the consultation and appointment must be updated consistently.<br>6. The consultation start modal must be centered on the screen, and the consultation interface must display the elapsed time since the consultation began.<br>7. Automated tests are deferred until Sprint 7. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/DeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

# US-DOC-06 — View Assigned Patients, Appointments, and Clinical History

| **Identifier** | **US-DOC-06** |
|---|---|
| **Name** | View Assigned Patients, Appointments, and Clinical History |
| **Description** | As an authenticated doctor, I want to search patients connected to my assigned appointments and review their appointments and clinical history, so that I can understand the care already provided and prepare for follow-up. |
| **Acceptance Criteria** | 1. The patient list must contain unique patients related to appointments assigned to the authenticated doctor. Client-supplied doctor IDs must not be allowed to expand access.<br>2. The doctor must be able to search the authorized patient list by name, document number, or phone number. Search results must remain scoped to that doctor.<br>3. Selecting a patient must display that patient's authorized clinical history and appointments without exposing another patient's information.<br>4. The patient detail panel must contain only the **Historial clínico** and **Citas** tabs.<br>5. The patient page must not display the **Registrar paciente**, **Nueva consulta**, **Información**, or **Documentos** actions or sections.<br>6. The appointments tab must show only appointments assigned to the authenticated doctor. The clinical history tab must show completed consultations associated with those appointments.<br>7. The doctor's desktop sidebar and mobile navigation must contain only **Inicio**, **Mis citas**, and **Pacientes**.<br>8. Search, patient selection, empty states, and pagination must provide clear feedback in Spanish and must not unexpectedly clear the selected patient.<br>9. The interface must adapt to mobile phones, tablets, and desktop screens without horizontal overflow and must support keyboard navigation.<br>10. Existing models, associations, authentication, and authorization rules must be reused. Database schema or dependency changes must be made only when a demonstrated need exists. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-ADM-01 — Review Platform Activity from the Administrator Dashboard

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-01 |
| **Name** | Review Platform Activity from the Administrator Dashboard |
| **User Story** | As an authenticated administrator, I want an overview of SaludVital’s users, appointments, doctors, specialties, recent activity, and delivery alerts so that I can monitor day-to-day platform operations. |
| **Acceptance Criteria** | 1. Only authenticated users with the Administrator role can access the dashboard and its data.<br>2. Summary cards show counts from existing records for registered and active users, today’s appointments and completed appointments, active doctors, and pending WhatsApp requests.<br>3. The weekly appointments chart distinguishes scheduled, completed, and cancelled appointments and uses a defined local date range.<br>4. Specialty distribution is calculated from existing appointments and specialties; counts and percentages reconcile with the displayed total.<br>5. Recent activity and system alerts come from existing audit and notification records. The dashboard does not present sample data as real.<br>6. Dashboard responses are bounded and contain only the data the interface needs. They do not expose message content or unnecessary patient information.<br>7. The dashboard follows the supplied desktop and mobile mockups, supports keyboard use, and has no horizontal overflow on phones, tablets, or computers.<br>8. Dates and visible interface text are in Spanish.<br>9. Existing models and dependencies are reused. Schema or dependency changes require a demonstrated need. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-ADM-02 — Monitor WhatsApp Conversations and Appointment Requests

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-02 |
| **Name** | Monitor WhatsApp Conversations and Appointment Requests |
| **User Story** | As an authenticated administrator, I want to review the WhatsApp channel’s configuration, conversations, and appointment requests so that I can monitor incoming requests and chatbot activity on desktop and mobile. |
| **Acceptance Criteria** | 1. Only authenticated users with the Administrator role can access WhatsApp monitoring data.<br>2. The summary shows the WhatsApp integration’s configuration state and counts from existing conversations, messages, and appointment requests.<br>3. Administrators can switch between the summary, conversations, and appointment requests.<br>4. Conversation and request lists are paginated and show only the identifying information needed to distinguish records.<br>5. Message bodies, recipient addresses, credentials, and other sensitive content are not exposed in summaries or lists.<br>6. Request and conversation statuses reflect persisted backend states and appear with Spanish labels.<br>7. The mobile layout has no horizontal overflow, and tabs and controls support keyboard navigation.<br>8. This story is read-only: it does not accept, reject, or create appointments.<br>9. Existing models and dependencies are reused. Schema or dependency changes require a demonstrated need. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


## US-ADM-03 — Manage User Accounts and Roles

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-03 |
| **Name** | Manage User Accounts and Roles |
| **User Story** | As an authenticated administrator, I want to find user accounts, review their status and role, view profile photos, and edit patient or doctor profile information so that account records stay accurate and access to SaludVital remains controlled. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the user management page and its endpoints.<br>2. The account list shows paginated user summaries with name, email, role, status, profile type, and last sign-in when available.<br>3. Administrators can search by name or email and filter by role and status.<br>4. Existing patient and doctor photos appear; missing or unavailable photos fall back to initials.<br>5. Administrators can assign existing roles and activate or deactivate accounts without deleting them.<br>6. The system prevents administrators from removing their own access or disabling the last active administrator.<br>7. Administrators can edit patient and doctor profile fields in a role-specific dialog, including patient emergency contacts and doctor specialty.<br>8. The backend validates and transactionally saves changes, checks uniqueness, records an audit entry, and re-verifies changed email addresses.<br>9. Passwords, verification tokens, and clinical history are not exposed in the user editor.<br>10. The Spanish interface is responsive and supports keyboard navigation. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-ADM-04 — Create Doctor

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-04 |
| **Name** | Create Doctor |
| **User Story** | As an authenticated administrator, I want to register a doctor through a dedicated form so that the doctor can join SaludVital and receive access to the features authorized for their role. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the doctor registration page and its endpoints.<br>2. The Doctors page provides a clearly visible action that opens a dedicated registration page.<br>3. The form includes the personal, contact, and professional fields supported by the current schema and requirements.<br>4. The administrator can assign a specialty from the existing active specialty catalog.<br>5. The form allows the administrator to upload a doctor photo in a supported image format and shows a preview.<br>6. The backend validates required fields, email format, specialty eligibility, photo content, and uniqueness constraints.<br>7. Invalid submissions show understandable errors without discarding all entered information.<br>8. The doctor account and profile are created transactionally using the existing Doctor role and authentication workflow; passwords are never stored in plain text.<br>9. Successful creation shows confirmation, and the doctor appears in the directory when filters allow it.<br>10. The form is responsive, stacks fields on narrow screens, and has no horizontal overflow. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-ADM-05 — View Doctor Details

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-05 |
| **Name** | View Doctor Details |
| **User Story** | As an authenticated administrator, I want to view a doctor's detailed profile so that I can review the information supported by SaludVital and the doctor's schedule configuration. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access doctor details and their endpoints.<br>2. Each doctor in the directory has an action that opens a dedicated profile view.<br>3. The profile displays the doctor's photo or initials, name, email, specialty, account status, and other supported professional information.<br>4. The profile indicates whether a schedule is configured and displays available schedule details using the existing scheduling data.<br>5. The profile provides access to the doctor's edit and status management actions.<br>6. The view does not expose passwords, verification tokens, or other sensitive authentication data.<br>7. Missing doctors return an appropriate not-found response, and errors do not expose stack traces or sensitive details.<br>8. The profile is readable and usable on desktop, tablet, and mobile screens. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-ADM-06 — Edit Doctor Information

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-06 |
| **Name** | Edit Doctor Information |
| **User Story** | As an authenticated administrator, I want to update a doctor's profile information so that professional and contact details remain accurate in SaludVital. |
| **Acceptance Criteria** | 1. Only authenticated administrators can update doctor information.<br>2. The Doctors directory and doctor profile provide an edit action that opens the existing profile editor with current information prefilled.<br>3. Administrators can update fields supported by the schema, including the doctor's name, email, professional information, and specialty.<br>4. System-managed identifiers, passwords, and verification tokens cannot be edited through profile fields.<br>5. The administrator can replace or remove the doctor's photo; the current photo remains intact if saving fails.<br>6. The backend validates required fields, email format, specialty eligibility, and uniqueness constraints.<br>7. Updates are saved transactionally, and successful changes appear in the profile and directory.<br>8. Specialty changes are validated against the existing specialty catalog, and relevant updates are audited without recording credentials.<br>9. Errors are shown without silently discarding the administrator's changes.<br>10. The editor is usable on desktop, tablet, and mobile screens. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-ADM-07 — Activate or Deactivate Doctor

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-07 |
| **Name** | Activate or Deactivate Doctor |
| **User Story** | As an authenticated administrator, I want to activate or deactivate a doctor's account so that I can control the doctor's access and availability according to SaludVital's operational requirements. |
| **Acceptance Criteria** | 1. The Doctors directory and doctor profile display the current account status consistently.<br>2. Administrators can activate or deactivate a doctor through an explicit action.<br>3. Deactivation requires confirmation that explains the immediate loss of access and the effect on future appointments.<br>4. The backend prevents deactivated accounts from accessing protected functionality.<br>5. Deactivation identifies future confirmed appointments for the doctor and cancels only those eligible appointments; past, in-progress, attended, and already-cancelled appointments remain unchanged.<br>6. Each cancelled appointment retains its history, including the administrator responsible and the cancellation reason.<br>7. Patients affected by cancellations are notified through the existing notification infrastructure and their communication preferences; delivery failures follow the existing retry mechanism.<br>8. The account status, appointment cancellations, appointment history, and audit record are updated consistently in a transaction.<br>9. Reactivation restores account status according to existing authentication requirements and does not recreate cancelled appointments.<br>10. The action and confirmation interface work on desktop, tablet, and mobile screens. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

## US-ADM-08 — Assign Specialties to Doctors

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-08 |
| **Name** | Assign Specialties to Doctors |
| **User Story** | As an authenticated administrator, I want to assign an eligible specialty to a doctor so that the doctor is associated with the services they provide in SaludVital. |
| **Acceptance Criteria** | 1. Administrators can select a specialty when registering a doctor and update it through the existing doctor profile editor.<br>2. Specialty options come from the existing specialty catalog and follow its active/inactive rules.<br>3. The backend validates specialty identifiers and rejects nonexistent or ineligible assignments.<br>4. Specialty updates preserve the existing doctor-specialty relationship and database referential integrity.<br>5. The assigned specialty appears in the doctor profile and directory and is used by appointment booking.<br>6. Relevant specialty changes are recorded in the existing audit system with the previous and new specialty identifiers.<br>7. Duplicate assignments are prevented where the data model supports multiple specialties. The current doctor schema supports one specialty per doctor.<br>8. Specialty selection and display remain usable on desktop, tablet, and mobile screens. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-09 — View and Search Medical Specialties

| **Identifier** | **US-ADM-09** |
|---|---|
| **Name** | View and Search Medical Specialties |
| **Description** | As an authenticated administrator, I want to view and search registered medical specialties in SaludVital, so that I can identify available specialties and manage their information. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the medical specialties section and its protected endpoints.<br>2. The system must display specialties stored in the database without using mock data.<br>3. Each specialty must display its name, description when available, and status.<br>4. The administrator must be able to search for specialties by name.<br>5. The administrator must be able to filter specialties by status when applicable.<br>6. The interface must display loading states, empty results, and errors.<br>7. Data must be retrieved from the backend and displayed correctly in Spanish.<br>8. The interface must be responsive across mobile phones, tablets, and desktop computers.<br>9. Queries must respect authorization rules and must not expose unnecessary information. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-10 — Create Medical Specialty

| **Identifier** | **US-ADM-10** |
|---|---|
| **Name** | Create Medical Specialty |
| **Description** | As an authenticated administrator, I want to register a medical specialty so that SaludVital can offer it and associate it with the corresponding doctors. |
| **Acceptance Criteria** | 1. Only authenticated administrators can create medical specialties.<br>2. The form must allow the administrator to enter the name and other fields supported by the existing model.<br>3. The backend must validate required fields and their formats.<br>4. The system must prevent duplicates according to the uniqueness rules defined for medical specialties.<br>5. The information must be saved to the database using the existing architecture.<br>6. If errors occur, the system must inform the administrator without unnecessarily losing the entered data.<br>7. After creation, the new specialty must appear in the catalog.<br>8. The new specialty must integrate with the existing specialty selection mechanism for doctors.<br>9. The form must work correctly on mobile phones, tablets, and desktop computers. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-11 — Edit Medical Specialty

| **Identifier** | **US-ADM-11** |
|---|---|
| **Name** | Edit Medical Specialty |
| **Description** | As an authenticated administrator, I want to modify medical specialty information so that I can keep the SaludVital catalog up to date. |
| **Acceptance Criteria** | 1. Only authenticated administrators can modify medical specialties.<br>2. The form must display the current information for the selected specialty.<br>3. The administrator must be able to modify the fields supported by the existing model.<br>4. The backend must validate the data and prevent duplicates when applicable.<br>5. Changes must be saved to the database and reflected in the catalog.<br>6. Editing a specialty must not improperly alter existing relationships between specialties and doctors.<br>7. Errors must be presented in an understandable manner.<br>8. Relevant changes must be recorded in the existing audit system, if that functionality is available.<br>9. The editing interface must be responsive across different screen sizes. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-12 — Activate or Deactivate Medical Specialty

| **Identifier** | **US-ADM-12** |
|---|---|
| **Name** | Activate or Deactivate Medical Specialty |
| **Description** | As an authenticated administrator, I want to activate or deactivate a medical specialty so that I can control whether it is available for future SaludVital operations without losing related historical information. |
| **Acceptance Criteria** | 1. Only authenticated administrators can change a medical specialty's status.<br>2. The system must display the current status of each specialty.<br>3. Deactivation must require explicit confirmation.<br>4. Deactivation must not physically delete the specialty or its historical relationships.<br>5. Inactive specialties must no longer be available for new assignments or bookings, according to existing business rules.<br>6. The backend must validate specialty status before accepting new assignments.<br>7. Reactivation must allow the specialty to be used again according to existing business rules.<br>8. Relevant changes must be recorded in the audit system when applicable.<br>9. The operation must present errors safely and work on mobile devices and desktop computers. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-13 — View and Search Medical Appointments

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-13 |
| **Name** | View and Search Medical Appointments |
| **Description** | As an authenticated administrator, I want to view, search, and filter medical appointments in SaludVital so that I can monitor scheduled consultations and quickly find specific appointment records. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the medical appointments page and its protected endpoints.<br>2. The system must display appointments retrieved from existing database records without using mock data.<br>3. The page must display summary cards with appointment counts calculated from persisted records and the actual statuses supported by the application.<br>4. The interface must provide filters for date range, appointment status, specialty, and doctor, according to existing business rules.<br>5. Administrators must be able to search for appointments using supported patient-identification fields, such as name or identification document.<br>6. Search, filters, and pagination must work together consistently.<br>7. The appointment list must display the supported information needed to identify each record, including date, time, patient, specialty, doctor, and status.<br>8. The interface must not display the Pending status, including in summary cards, filters, tabs, badges, or status labels.<br>9. The system must display loading states, empty results, and understandable error messages in Spanish.<br>10. Appointment statuses and counts must reflect backend data and existing business rules.<br>11. The page must follow the supplied desktop and mobile reference image and adapt its layout to different screen sizes.<br>12. The interface must support keyboard navigation and must not produce horizontal overflow on mobile devices.<br>13. Existing models, authorization middleware, services, and dependencies must be reused wherever possible. Schema or dependency changes require a demonstrated need. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-14 — View Medical Appointment Details

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-14 |
| **Name** | View Medical Appointment Details |
| **Description** | As an authenticated administrator, I want to view the details of a medical appointment so that I can review its scheduling information, participants, and current status. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access appointment details and their protected endpoints.<br>2. Each appointment in the directory must provide an action to view its details.<br>3. The details view must display the information supported by the existing schema, including appointment date, time, patient, doctor, specialty, and current status.<br>4. Additional appointment information must only be displayed when supported by the existing data model and authorized business rules.<br>5. Appointment status must be retrieved from persisted backend data and displayed using the corresponding Spanish label.<br>6. The interface must not display the Pending status as an available or displayed appointment status.<br>7. The view must not expose passwords, authentication tokens, unrelated clinical history, or unnecessary sensitive information.<br>8. Missing appointments must return an appropriate not-found response.<br>9. Errors must be handled safely without exposing stack traces or sensitive technical information.<br>10. The view must provide access to permitted appointment-management actions when those actions are supported by the application.<br>11. The interface must be responsive and support keyboard navigation.<br>12. Existing appointment, patient, doctor, and specialty models and relationships must be reused. |
| **Mockups** | N/A |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-15 — Create Medical Appointments

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-15 |
| **Name** | Create Medical Appointments |
| **Description** | As an authenticated administrator, I want to create medical appointments for existing patients so that I can schedule consultations according to SaludVital's availability and eligibility rules. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the appointment-creation page and its protected endpoints.<br>2. The appointments page must provide a clearly visible action to open the appointment-creation form.<br>3. The form must allow the administrator to select an existing patient, an eligible specialty, a compatible doctor, and an available date and time.<br>4. Patient, specialty, doctor, and availability options must come from existing application data.<br>5. The backend must validate required fields, record existence, doctor-specialty compatibility, availability, and applicable scheduling constraints.<br>6. The system must prevent conflicting bookings according to existing scheduling rules, including concurrent booking attempts where applicable.<br>7. Appointment creation must follow the existing booking workflow and must not bypass required confirmation or authorization rules.<br>8. The appointment must be saved using the existing data model and persistence architecture.<br>9. The system must not introduce the Pending status or invent new appointment statuses.<br>10. Validation errors must be displayed in understandable Spanish without unnecessarily discarding entered information.<br>11. After successful creation, the appointment must appear in the directory when the current filters allow it.<br>12. The form must be responsive, accessible by keyboard, and usable on mobile devices, tablets, and desktop computers.<br>13. Existing patient-booking functionality and database relationships must remain intact. |
| **Mockups** | Appointment creation form based on the supplied Medical Appointments reference image and existing SaludVital design conventions. |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-16 — Edit and Reschedule Medical Appointments

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-16 |
| **Name** | Edit and Reschedule Medical Appointments |
| **Description** | As an authenticated administrator, I want to edit permitted appointment information and reschedule consultations so that appointment records remain accurate and scheduling conflicts are avoided. |
| **Acceptance Criteria** | 1. Only authenticated administrators can modify appointments through the administrative interface and protected endpoints.<br>2. Eligible appointments must provide an action to open an editing form with the current information prefilled.<br>3. The administrator must be able to modify the appointment fields permitted by the existing business rules.<br>4. Date, time, doctor, or specialty changes must be allowed only when supported by the existing application and appointment lifecycle.<br>5. The backend must validate record existence, required fields, doctor-specialty compatibility, availability, and applicable scheduling constraints.<br>6. Rescheduling must not create conflicting bookings or bypass the existing scheduling rules.<br>7. The backend must reject changes that violate the permitted appointment lifecycle.<br>8. Updates must preserve data integrity and use transactions where necessary.<br>9. Relevant changes must be recorded through the existing audit infrastructure when required by the application's rules.<br>10. If saving fails, the original appointment must remain intact and the administrator must receive an understandable error message.<br>11. Successful changes must be reflected in the appointment details and directory.<br>12. The interface must not introduce or display the Pending status.<br>13. The editing form must be responsive and support keyboard navigation.<br>14. Existing appointment workflows and database relationships must be preserved. |
| **Mockups** | Appointment editing interface based on the supplied Medical Appointments reference image and existing SaludVital design conventions. |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-17 — Manage Medical Appointment Statuses

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-17 |
| **Name** | Manage Medical Appointment Statuses |
| **Description** | As an authenticated administrator, I want to perform permitted appointment-status transitions so that appointment records accurately reflect changes in the consultation lifecycle. |
| **Acceptance Criteria** | 1. Only authenticated administrators can perform appointment-status changes through the administrative interface and protected endpoints.<br>2. The directory and appointment details view must display the current persisted status consistently.<br>3. The system must offer only status transitions permitted by the existing appointment lifecycle and business rules.<br>4. Cancelling an appointment must require explicit confirmation and a cancellation reason when required by existing rules.<br>5. The backend must validate every requested transition and reject invalid or unsupported changes.<br>6. The system must reuse existing appointment status definitions and must not introduce the Pending status.<br>7. Cancelling an appointment must not physically delete the appointment or its historical relationships.<br>8. Where required, the system must record the responsible administrator, timestamp, and cancellation reason through existing persistence and audit mechanisms.<br>9. Patient notifications must use the existing notification infrastructure and communication preferences when required by business rules.<br>10. Notification failures must follow the existing error-handling or retry mechanism.<br>11. Status changes and associated records must remain consistent, using transactions where necessary.<br>12. Repeated requests and concurrent changes must be handled safely.<br>13. The interface must display confirmation and error messages in Spanish and remain responsive on mobile devices and desktop computers.<br>14. Existing cancellation workflows, including those associated with doctor deactivation, must remain consistent. |
| **Mockups** | Status actions and confirmation dialogs based on the supplied Medical Appointments reference image and existing SaludVital design conventions. |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-18 — Export Medical Appointment Records

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-18 |
| **Name** | Export Medical Appointment Records |
| **Description** | As an authenticated administrator, I want to export medical appointment records using the selected filters so that I can review scheduling activity and prepare administrative reports. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the appointment-export functionality and its protected endpoints.<br>2. The appointments page must provide an accessible Export action when export functionality is available.<br>3. The export must respect the supported date range, status, specialty, doctor, and patient-search filters.<br>4. Exported records must match the selected criteria and the directory's filtering rules.<br>5. The export format must follow existing project conventions or an explicitly approved requirement.<br>6. The export must use actual database records and must not include mock data.<br>7. The exported data must exclude passwords, authentication tokens, unrelated clinical history, and unnecessary sensitive information.<br>8. Dates, times, and status labels must follow the application's established locale and timezone conventions.<br>9. The export must not introduce the Pending status or fabricate status values.<br>10. Empty results must be handled without generating misleading sample records.<br>11. Large exports must be handled according to the application's existing performance and resource constraints.<br>12. Authorization and validation must be enforced on the server.<br>13. Errors must be handled safely and communicated in Spanish.<br>14. The Export action must be accessible by keyboard and usable across different screen sizes.<br>15. Existing models, database relationships, and dependencies must be reused wherever possible. |
| **Mockups** | Export action integrated into the supplied Medical Appointments reference design. |
| **Author** | [@DeltaG8109](https://github.com/personalProjectsDeltaG8109) |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-19 — View and Search Doctor Schedules

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-19 |
| **Name** | View and Search Doctor Schedules |
| **User Story** | As an authenticated administrator, I want to view and filter doctor schedules so that I can monitor schedule configuration and upcoming exceptions in SaludVital. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the schedule management page and its protected endpoints.<br>2. The page displays real doctor, availability, and schedule-exception records from the database. The weekly view displays persisted appointments for the selected doctor and week. It must not use mock records or hardcoded statistics.<br>3. Summary cards display:<br>&nbsp;&nbsp;a. **Active doctors:** distinct doctors whose linked user account is active.<br>&nbsp;&nbsp;b. **Doctors with a configured schedule:** distinct active doctors with at least one active availability block whose validity overlaps the selected week.<br>&nbsp;&nbsp;c. **Upcoming exceptions:** active schedule exceptions whose time range overlaps the next seven calendar days in the `America/Bogota` timezone.<br>4. The administrator can search doctors by display name or email and filter schedule results by doctor, specialty, schedule status, and week. Schedule status distinguishes a doctor with an active availability block valid during the selected week from one without a valid block. Weeks run Monday through Sunday in `America/Bogota`.<br>5. Search and filters are validated and applied consistently by the backend.<br>6. Summary cards use their documented calculations and do not use hardcoded values. Doctor, specialty, and schedule-status filters affect the results list; the selected week determines the configured-schedule count.<br>7. The page provides loading, empty, and error states.<br>8. Visible interface text, dates, and status labels are in Spanish.<br>9. The interface follows the supplied SaludVital schedule-management desktop and mobile reference.<br>10. The layout is responsive and has no horizontal overflow on mobile devices.<br>11. Controls support keyboard navigation and accessible names and states.<br>12. Existing doctor, availability, exception, appointment, layout, and authorization implementations are reused wherever possible.<br>13. Schema or dependency changes require a demonstrated technical need. This story does not add schedule editing, exception management, or appointment resolution workflows. |
| **Mockups** | Supplied SaludVital Schedule Management desktop and mobile reference image. |
| **Author** | N/A |


## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-20 — View Weekly Doctor Availability

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-20 |
| **Name** | View Weekly Doctor Availability |
| **Description** | As an authenticated administrator, I want to view a doctor's weekly schedule and availability details so that I can understand their working hours, available slots, breaks, blocked periods, and scheduled appointments. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access the weekly schedule view and its protected endpoints.<br>2. The administrator must be able to select a doctor and navigate between weeks using the existing schedule data.<br>3. The weekly view must display the configured days and time intervals supported by the current scheduling model.<br>4. The weekly view must distinguish persisted appointments, active available time, and active Unavailable exceptions. It must display an exception’s stored reason when available and must not invent breaks or availability states that are not represented by persisted data.<br>5. The schedule must not present invented appointments, time slots, or availability states.<br>6. Selecting a doctor must display the relevant specialty and configured schedule information supported by the existing data model.<br>7. The view must display configured working days and hours. Appointment duration is a system-wide value of 30 minutes and must be shown as informational; it is not configurable per doctor.<br>8. The system must use the application's established date and timezone conventions.<br>9. The weekly schedule must reflect persisted changes and must not expose unnecessary patient information.<br>10. When no schedule exists, the interface must display an understandable empty state rather than fabricated data.<br>11. Visible labels and date information must be in Spanish.<br>12. The desktop view must follow the supplied weekly-grid reference design. On mobile, the grid must adapt to a readable layout without horizontal overflow.<br>13. Controls must be keyboard accessible, and status differences must not rely on color alone.<br>14. Existing scheduling models, appointment relationships, and services must be reused. |
| **Mockups** | Supplied SaludVital Schedule Management desktop and mobile reference image. |
| **Author** | N/A |


## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-21 — Configure Doctor Schedules

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-21 |
| **Name** | Configure Doctor Schedules |
| **Description** | As an authenticated administrator, I want to configure a doctor's working days and hours so that SaludVital can calculate when the doctor is available for appointments. |
| **Acceptance Criteria** | 1. Only authenticated administrators can create or configure doctor schedules.<br>2. The schedule management page must provide a clearly visible action to configure a schedule for an eligible doctor.<br>3. The form must use existing doctor records and support only fields compatible with the current scheduling model.<br>4. The administrator must be able to configure supported working days and working hours. Appointment duration remains the system-wide value of 30 minutes and cannot be configured per doctor.<br>5. The backend must validate required fields, valid time ranges, supported appointment durations, and other existing scheduling constraints.<br>6. The system must reject overlapping availability blocks for the same doctor when their weekdays and validity dates overlap.<br>7. Before saving a schedule that would place future confirmed appointments outside the resulting availability or inside an active Unavailable exception, the system must show those appointments and require explicit confirmation. It must not change the appointments.<br>8. The schedule must be persisted using the existing database architecture and relationships.<br>9. Validation errors must be understandable and must not unnecessarily discard entered information.<br>10. After successful configuration, the schedule must appear in the weekly schedule view and be reflected in relevant availability calculations.<br>11. The operation must not create, cancel, or reschedule appointments unless explicitly required by existing business rules.<br>12. Visible interface text and validation messages must be in Spanish.<br>13. The form must be responsive, keyboard accessible, and consistent with the supplied visual reference.<br>14. Existing models, dependencies, and scheduling workflows must be reused wherever possible. |
| **Mockups** | Schedule configuration form following the supplied SaludVital Schedule Management reference design. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-22 — Edit Doctor Schedules

| **Identifier** | **US-ADM-22** |
|---|---|
| **Name** | Edit Doctor Schedules |
| **Description** | As an authenticated Administrator, I want to edit, add, or delete time slots in a doctor's schedule so that I can keep their working days and hours up to date and prevent new bookings when they are no longer available. |
| **Acceptance Criteria** | 1. Only authenticated Administrators can access schedule editing, deletion, and their corresponding endpoints.<br>2. Each existing time slot provides an edit action that opens a form populated with its current data.<br>3. The Administrator can update the permitted fields and add non-overlapping time slots, including multiple slots on the same day when separated by breaks.<br>4. The Administrator can delete an existing time slot from the effective schedule.<br>5. When a time slot is deleted, it is no longer offered for future appointments; its record and historical references are preserved.<br>6. The backend validates days, effective dates, times, 30-minute limits, and all other existing scheduling constraints.<br>7. The system prevents invalid or conflicting time slots according to the existing rules.<br>8. Before applying an edit or deletion, the system identifies future confirmed appointments that would fall outside the resulting schedule or overlap with an `Unavailable` exception. The Administrator must review the affected appointments and explicitly confirm the change.<br>9. After confirmation, affected future appointments are cancelled using the existing `Cancelled` status.<br>10. Appointments and their historical relationships are preserved. Their records and scheduled times are not deleted, modified, or rescheduled.<br>11. The schedule change, appointment cancellations, history, audit records, and cancellation of pending reminders are processed transactionally using the existing infrastructure.<br>12. Cancellation notifications are queued according to the configured settings and patient preferences. If no notification can be queued, the system informs the Administrator.<br>13. If the transaction fails, the original schedule and affected appointments remain unchanged, and the system displays an understandable error message.<br>14. Schedule changes and deletions are reflected in the schedule view and availability calculations.<br>15. Relevant changes are recorded in the existing audit system.<br>16. All user-facing text, confirmations, and error messages are displayed in Spanish.<br>17. The interface is responsive, keyboard-accessible, and consistent with the reference design.<br>18. Existing scheduling models, relationships, and dependencies are reused. |
| **Mockups** | N/A |
| **Author** | TBD |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-23 — Manage Schedule Exceptions

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-23 |
| **Name** | Manage Schedule Exceptions |
| **Description** | As an authenticated administrator, I want to create, view, edit, and deactivate schedule exceptions so that holidays, vacations, personal leave, and non-working days are reflected in doctor availability. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access schedule exception management and its protected endpoints.<br>2. The system must display existing exceptions retrieved from the database without using mock data.<br>3. Administrators must be able to create and edit exceptions using fields supported by the existing data model.<br>4. Exceptions apply to one doctor. Supported exception types are the existing `Unavailable` and `AdditionalAvailability` values. Reasons such as vacation or personal leave must be stored as the exception description, not introduced as new exception types.<br>5. The backend must validate required fields, valid dates, date ranges, and applicable scheduling constraints.<br>6. Before applying a change that may affect appointments, the system must identify and show the affected future confirmed appointments. Deactivating an `AdditionalAvailability` exception with affected appointments must follow the explicit review and cancellation confirmation workflow defined in US-ADM-29.<br>7. Creating or modifying an exception must never silently delete, cancel, or reschedule appointments. Appointments may be cancelled only after the administrator reviews the affected list and explicitly confirms the US-ADM-29 flow.<br>8. Deactivating an `Unavailable` exception, reactivating an exception, creating an exception, or editing an exception must not cancel appointments.<br>9. Exception types and their behavior must follow existing application rules; unsupported types must not be invented.<br>10. Active exceptions must affect availability calculations according to configured business rules. Inactive exceptions must be excluded from the weekly view and availability calculations.<br>11. Administrators must be able to deactivate and reactivate exceptions without deleting them. The system must persist each state change and record it in the existing audit trail.<br>12. Validation errors must be displayed in understandable Spanish without unnecessarily losing entered information.<br>13. The interface must show loading, empty, and error states.<br>14. The interface must be responsive, keyboard accessible, and consistent with the supplied reference design.<br>15. Existing exception models, services, audit mechanisms, and dependencies must be reused wherever possible. |
| **Mockups** | Upcoming schedule exceptions section in the supplied SaludVital Schedule Management reference image. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-24 — Review Appointments Affected by Schedule Changes

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-24 |
| **Name** | Review Appointments Affected by Schedule Changes |
| **Status** | Withdrawn — not planned |
| **User Story** | Withdrawn from the active product scope. The separate read-only dashboard for reviewing appointments affected by schedule changes or exceptions is no longer required. |
| **Acceptance Criteria** | Not applicable. This story was withdrawn and is not planned for implementation. |
| **Scope Notes** | The affected-appointments panel, summary count, and read-only endpoint were removed from the schedule-management interface. Appointment-impact validation and confirmation within schedule configuration, editing, interval deletion, and exception workflows remain governed by their respective user stories. |
| **Mockups** | The affected-appointments section in the supplied schedule-management reference is not part of the active product scope. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-25 — View and Search Audit Logs

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-25 |
| **Name** | View and Search Audit Logs |
| **Description** | As an authenticated administrator, I want to view audit records in SaludVital so that I can review actions performed in the system and monitor relevant operational activity. |
| **Acceptance Criteria** | 1. Only authenticated users with the Administrator role can access the audit page and its protected endpoints.<br>2. The system must display audit records retrieved from the existing audit storage mechanism.<br>3. Each record must display the date and time, user responsible when available, module, action, and a safe summary of the event.<br>4. The system must use existing audit records and must not generate sample records to populate the interface.<br>5. Action and module labels must be displayed in Spanish when corresponding labels can be mapped from existing event data.<br>6. The system must provide loading, empty, and error states.<br>7. Audit results must be retrieved from the backend and must respect authorization rules.<br>8. The interface must not expose passwords, authentication tokens, credentials, clinical history, or unnecessary personal information.<br>9. The page must follow the supplied SaludVital Audit desktop and mobile reference image.<br>10. The desktop layout must display the records in a readable table; the mobile layout must adapt them into readable cards or another responsive presentation consistent with the reference.<br>11. The interface must not produce horizontal overflow on mobile devices, tablets, or desktop computers.<br>12. Controls must support keyboard navigation and accessible labels.<br>13. Existing models, routes, controllers, services, authorization middleware, and dependencies must be reused wherever possible.<br>14. Schema or dependency changes require a demonstrated technical need. |
| **Mockups** | Supplied SaludVital Audit desktop and mobile reference image. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-26 — Filter and Paginate Audit Logs

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-26 |
| **Name** | Filter and Paginate Audit Logs |
| **Description** | As an authenticated administrator, I want to filter and paginate audit records so that I can find relevant system activity efficiently. |
| **Acceptance Criteria** | 1. Only authenticated administrators can use audit filters and access the corresponding protected endpoints.<br>2. The administrator must be able to filter records by start date, end date, action, and module when those fields are supported by existing audit data.<br>3. The backend must validate filter values and date ranges.<br>4. The system must reject or safely handle invalid date ranges and unsupported filter values.<br>5. Applying filters must return only records matching the selected criteria.<br>6. The results must be paginated by the backend using a supported page size and a consistent ordering, with the most recent records first when the existing audit data supports reliable timestamps.<br>7. The interface must display the current page, available pagination controls, and the number of matching records when the backend can calculate it reliably.<br>8. Changing filters must reset or adjust pagination so that the interface does not request an invalid page.<br>9. The system must display an appropriate empty state when no records match the selected filters.<br>10. Filtered results must not expose sensitive information or bypass authorization rules.<br>11. Dates and visible labels must be displayed in Spanish and follow the application's established date and timezone conventions.<br>12. The filters and pagination must work on desktop, tablet, and mobile layouts without horizontal overflow.<br>13. The interface must follow the supplied reference image and support keyboard navigation.<br>14. Existing audit storage, query services, and dependencies must be reused wherever possible. |
| **Mockups** | Audit filters and pagination shown in the supplied SaludVital Audit reference image. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-27 — View Audit Event Details

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-27 |
| **Name** | View Audit Event Details |
| **Description** | As an authenticated administrator, I want to inspect the details of an audit event so that I can understand what action occurred and identify its associated record when permitted. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access audit event details and their protected endpoints.<br>2. An audit record must provide a clearly accessible action to open its details when the existing data supports a detail view.<br>3. The detail view must display available event information, such as timestamp, responsible user when available, module, action, safe description, and associated record identifier when available.<br>4. When a persisted appointment cancellation event records the cause `AdditionalAvailabilityDeactivated`, the detail view must explain that the appointment was cancelled because the doctor’s additional availability was deactivated. It must show the appointment reference and the patient’s name when available and necessary to identify the affected appointment.<br>5. The responsible administrator must be identified using the safe information available in the audit record. The system must not invent an administrator name or expose their email when only an identifier is available.<br>6. The system must not expose passwords, tokens, credentials, clinical history, or unnecessary personal information. Patient information may be shown only when needed for the cancellation detail described above.<br>7. Before-and-after values and cancellation causes must be displayed only when they exist in the persisted audit record and are safe to disclose. Free-text reasons or unknown fields must not be exposed unless separately approved and validated.<br>8. Missing or inaccessible events must return an appropriate response without exposing stack traces or sensitive implementation details.<br>9. The detail view must respect the same authorization rules as the audit list.<br>10. The interface must display information in Spanish and follow the existing SaludVital design system.<br>11. The detail view must be usable on desktop, tablet, and mobile screens and support keyboard navigation.<br>12. Existing audit models, services, and relationships must be reused wherever possible. |
| **Mockups** | Audit event details view consistent with the supplied SaludVital Audit reference image. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-28 — Record Relevant System Activity

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-28 |
| **Name** | Record Relevant System Activity |
| **Description** | As a system administrator, I want relevant administrative and operational actions to be recorded consistently so that SaludVital maintains a reliable audit trail for authorized review. |
| **Acceptance Criteria** | 1. The implementation must first inspect the existing audit mechanism and identify which relevant operations are already recorded.<br>2. Existing audit records and mechanisms must be reused rather than creating a duplicate audit system.<br>3. Relevant administrative actions must be recorded according to the project's existing audit requirements, including the responsible user when available, timestamp, module, action, and associated record identifier when supported.<br>4. The system must not claim that an action was audited unless the audit record was successfully persisted.<br>5. Audit events must not contain passwords, authentication tokens, credentials, clinical history, or unnecessary personal information.<br>6. Audit event descriptions must be clear and consistent with the existing data model.<br>7. The system must preserve the integrity of audit records and must not allow ordinary administrative actions to silently rewrite or delete historical events.<br>8. Audit failures must be handled according to the existing application's reliability and transaction rules; the implementation must not silently conceal failures when doing so would violate an established audit requirement.<br>9. The implementation must not create duplicate audit events for the same operation.<br>10. Relevant automated tests must verify event creation, responsible-user attribution when available, sensitive-data exclusion, and applicable failure behavior.<br>11. Existing modules must be changed only where necessary to meet the approved audit requirements.<br>12. Existing models, services, middleware, and dependencies must be reused wherever possible. Schema or dependency changes require a demonstrated technical need. |
| **Mockups** | N/A — backend audit behavior supporting the SaludVital Audit interface. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |

### US-ADM-29 — Cancel Appointments When Deactivating Additional Availability

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-29 |
| **Name** | Cancel Appointments When Deactivating Additional Availability |
| **Description** | As an authenticated administrator, I want to review confirmed appointments affected by deactivating an additional availability period and explicitly confirm their cancellation, so that no appointments remain scheduled during a time slot the physician will no longer offer. |
| **Acceptance Criteria** | 1. Only authenticated administrators can deactivate availability exceptions.<br>2. Before deactivating an active `AdditionalAvailability` exception that overlaps with future confirmed appointments, the system must display the affected appointments and explain that confirming the operation will cancel them and queue their notifications.<br>3. The availability exception and appointments must remain unchanged until the administrator explicitly confirms the operation.<br>4. Upon confirmation, the backend must recalculate the affected appointments and cancel only those previously reviewed by the administrator. If the list has changed, the system must display the updated list and request confirmation again.<br>5. The cancellation process must reuse the existing workflow for recording appointment history and audit events, canceling pending reminders, and queuing the existing patient notification.<br>6. Deactivating an `Unavailable` exception or reactivating an exception must not cancel appointments.<br>7. Creating or editing availability exceptions must preserve the current review of affected appointments without canceling them.<br>8. Deactivation and appointment cancellations must be transactional. If the operation fails, the availability exception must remain active and the appointments must remain unchanged.<br>9. Confirmation, success, and error messages must be displayed in Spanish and indicate whether notifications were successfully queued.<br>10. Existing appointment, audit, and notification models and mechanisms must be reused.<br>11. Tests must cover confirmation, changes to the list of affected appointments, cancellations, notifications, and rollback behavior when failures occur. |
| **Mockups** | N/A — backend appointment cancellation behavior supporting the SaludVital administrative interface. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


# US-ADM-30 — View Administrator Profile

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-30 |
| **Name** | View Administrator Profile |
| **User Story** | As an authenticated administrator, I want to view my profile information in one place so that I can review my personal details, account status, role, and access information in SaludVital. |
| **Acceptance Criteria** | 1. Only authenticated users can access their own profile page.<br>2. The profile page must display the authenticated administrator's current profile photo or the existing default avatar or initials when no photo is available.<br>3. The page must display the administrator's full name, email address, assigned role, and account status using persisted data.<br>4. The page must display additional information supported by the existing model, such as phone number, job title, registration date, and last access, when available.<br>5. The profile must provide the Personal Information, Security, and Preferences sections or tabs, according to the existing application architecture.<br>6. The Personal Information section must distinguish editable information from system-managed information.<br>7. The administrator's role, account identifiers, registration date, and other system-managed fields must not be editable through ordinary profile fields.<br>8. The interface must follow the supplied SaludVital profile mockup, including the existing navigation, blue-and-white visual style, spacing, cards, icons, and typography as closely as the current application permits.<br>9. The interface must be in Spanish, including dates, labels, buttons, loading messages, empty states, and errors.<br>10. The page must be responsive on mobile phones, tablets, laptops, and desktop computers, without horizontal overflow.<br>11. The interface must support keyboard navigation and accessible labels.<br>12. The backend must return only the authenticated user's permitted profile information and must not expose passwords, password hashes, tokens, or other authentication secrets.<br>13. The implementation must reuse existing models, routes, services, authentication middleware, and dependencies whenever appropriate. |
| **Mockups** | Supplied administrator profile desktop and mobile mockup. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


---

# US-ADM-31 — Edit Administrator Personal Information

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-31 |
| **Name** | Edit Administrator Personal Information |
| **User Story** | As an authenticated administrator, I want to update my editable personal and contact information so that my profile remains accurate in SaludVital. |
| **Acceptance Criteria** | 1. Only authenticated administrators can update their own profile information through the protected profile functionality.<br>2. The profile must provide a clearly visible Edit action for editable personal information.<br>3. The editing interface must be prefilled with the current persisted information.<br>4. The administrator must be able to update the supported editable fields, such as full name and phone number, according to the existing schema and business rules.<br>5. Email changes must follow the application's existing email validation, uniqueness, and verification requirements. If re-verification is required by the existing authentication workflow, the new email must not be treated as verified until that process is completed.<br>6. The administrator must not be able to change their role, account status, internal identifiers, registration date, or other system-managed fields through this editor.<br>7. The backend must validate submitted data independently of frontend validation.<br>8. Invalid data must produce understandable error messages in Spanish, without unnecessarily discarding the administrator's entered information.<br>9. Changes must be persisted using the existing architecture and reflected in the profile after a successful save.<br>10. If saving fails, the interface must communicate the failure and preserve the current persisted information.<br>11. Relevant profile changes must be recorded in the existing audit system when supported by the current architecture.<br>12. The editor must work on mobile phones, tablets, laptops, and desktop computers.<br>13. The implementation must reuse existing models, validation rules, services, and dependencies whenever possible. |
| **Mockups** | Supplied administrator profile desktop and mobile mockup. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


---

# US-ADM-32 — Manage Administrator Account Security

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-32 |
| **Name** | Manage Administrator Account Security |
| **User Story** | As an authenticated administrator, I want to review and manage the security settings supported by my account so that I can maintain secure access to SaludVital. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access their own account security section.<br>2. The profile must provide a Security section or tab consistent with the supplied mockup and existing application architecture.<br>3. The section must display only security information and actions supported by the current application.<br>4. If password changes are supported, the administrator must be able to submit a password change through the existing secure authentication workflow.<br>5. Password changes must validate the current password when required by the existing security design and validate the new password according to the application's established password rules.<br>6. Passwords must never be stored or logged in plain text. The existing password-hashing mechanism must be reused.<br>7. Passwords, password hashes, authentication tokens, verification tokens, and other secrets must never be returned to the browser as profile data.<br>8. Invalid credentials or invalid password submissions must produce understandable error messages in Spanish.<br>9. A failed password change must not alter the existing password.<br>10. Any session invalidation or reauthentication after a password change must follow the application's existing security policy.<br>11. Relevant security changes must be recorded in the existing audit system without recording passwords, tokens, or other secrets.<br>12. If a security feature is not supported by the existing application, Codex must report the gap rather than inventing a new workflow or silently introducing unnecessary dependencies.<br>13. The interface must be responsive and usable with a keyboard. |
| **Mockups** | Supplied administrator profile mockup; the Security tab must follow the same visual style. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


---

# US-ADM-33 — Upload or Remove Administrator Profile Photo

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-33 |
| **Name** | Upload or Remove Administrator Profile Photo |
| **User Story** | As an authenticated administrator, I want to upload, replace, or remove my profile photo using the camera icon on my avatar so that I can personalize my account without cluttering the profile page with additional photo controls. |
| **Acceptance Criteria** | 1. Only authenticated administrators can upload, replace, or remove their own profile photo through the protected profile functionality.<br>2. The profile photo must appear as a circular avatar in the profile header, consistent with the supplied mockup.<br>3. A camera icon must be positioned over the profile avatar and act as the only entry point for photo management.<br>4. Activating the camera icon must open an accessible menu or equivalent compact interface with the available actions: Upload or change photo, Remove photo when a photo exists, and Cancel or close.<br>5. The page must not contain a separate Photo Profile section at the bottom or duplicate Upload and Remove buttons elsewhere on the page.<br>6. Selecting Upload or change photo must open the device's file selector and allow the administrator to choose an image.<br>7. The frontend and backend must validate supported image formats and file size according to existing project rules. The supplied mockup indicates JPG and PNG with a maximum size of 2 MB; use these limits if they are compatible with the existing upload infrastructure and requirements.<br>8. The interface must show a preview of the selected image before saving when supported by the existing architecture.<br>9. The administrator must explicitly confirm removal before the current profile photo is deleted.<br>10. Uploading or replacing a photo must preserve the current photo if validation, upload, or persistence fails.<br>11. After a successful change, the new photo must appear wherever the application displays the authenticated user's profile photo, using the existing update mechanism.<br>12. After removal, the interface must display the existing default avatar or initials.<br>13. The backend must prevent users from changing another user's photo through the self-service profile endpoints.<br>14. Upload and removal errors must be presented in understandable Spanish without exposing filesystem paths, stack traces, or sensitive implementation details.<br>15. The camera control, menu, file selector, preview, and confirmation flow must be usable on mobile phones, tablets, laptops, and desktop computers, including keyboard navigation and accessible labels.<br>16. The implementation must reuse the existing file storage, upload validation, profile model, routes, services, and dependencies whenever possible. |
| **Mockups** | Supplied administrator profile desktop and mobile mockup. The camera icon is the only entry point for photo management. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


---

# US-ADM-34 — Manage Administrator Profile Preferences

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-34 |
| **Name** | Manage Administrator Profile Preferences |
| **User Story** | As an authenticated administrator, I want to review and update the profile preferences supported by SaludVital so that I can configure my experience according to the options available in the application. |
| **Acceptance Criteria** | 1. Only authenticated administrators can access and modify their own profile preferences.<br>2. The profile must provide a Preferences section or tab consistent with the supplied mockup and existing application architecture.<br>3. The interface must display only preferences that are actually supported by the current application or its existing data model.<br>4. Each editable preference must display its current persisted value when one exists.<br>5. The administrator must be able to change supported preferences using controls appropriate to the type of setting.<br>6. The backend must validate submitted values and reject unsupported or invalid options.<br>7. Preferences must be persisted using the existing architecture when persistence is supported.<br>8. Saving changes must provide clear success or error feedback in Spanish.<br>9. A failed save must not falsely indicate that the preference was updated.<br>10. Preferences must not allow the administrator to change their role, authorization permissions, or other protected account properties.<br>11. If the current application does not implement profile preferences, Codex must document the gap and propose the smallest appropriate solution before introducing a new data model, dependency, or persistent setting.<br>12. The interface must be responsive, keyboard-accessible, and consistent with the SaludVital design. |
| **Mockups** | Supplied administrator profile mockup; the Preferences tab must follow the same visual style. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |


---

# US-ADM-35 — View Additional Administrator Account Information

| **Field** | **Description** |
|---|---|
| **Identifier** | US-ADM-35 |
| **Name** | View Additional Administrator Account Information |
| **User Story** | As an authenticated administrator, I want to review additional information associated with my account so that I can understand my account status and basic access history. |
| **Acceptance Criteria** | 1. Only authenticated administrators can view their own additional account information through the protected profile functionality.<br>2. The profile must display additional fields supported by the existing schema, such as phone number, job title, registration date, and last access, when available.<br>3. Each field must use persisted data rather than sample or hard-coded values.<br>4. Missing optional values must be handled gracefully, using a clear Spanish placeholder or omitting the field when appropriate.<br>5. Dates and times must be formatted consistently with the application's existing locale and timezone rules.<br>6. The page must not invent a job title, registration date, last-access timestamp, or any other missing value.<br>7. System-managed fields must be displayed as read-only and must not be editable through this section.<br>8. The backend must return only fields the authenticated administrator is authorized to view.<br>9. The response must not expose passwords, password hashes, authentication tokens, verification tokens, or unnecessary internal information.<br>10. If the existing schema does not support a particular field, the interface must not present fabricated data. Any proposed schema change must be justified before implementation.<br>11. The information must be readable and correctly arranged on mobile phones, tablets, laptops, and desktop computers.<br>12. The section must follow the supplied SaludVital profile mockup and display its visible interface text in Spanish. |
| **Mockups** | Supplied administrator profile desktop and mobile mockup. |
| **Author** | N/A |

## Revision

| Criteria | Comment | Made by |
|---|---|---|
| Complete |  |  |
| Consistent |  |  |
| Negotiable |  |  |
| Valuable |  |  |
| Estimable |  |  |
| Small |  |  |
| Verifiable |  |  |
