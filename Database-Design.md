## Identity and User Profile Entities

### `roles`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `name` | `VARCHAR(30)` | Not null, unique |
| `description` | `VARCHAR(255)` | Nullable |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

Initial roles are `Patient`, `Doctor`, and `Administrator`.

### `users`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `role_id` | `INT UNSIGNED` | Foreign key to `roles.id`, not null |
| `email` | `VARCHAR(80)` | Not null, unique |
| `password_hash` | `VARCHAR(255)` | Not null |
| `is_active` | `BOOLEAN` | Not null, default `TRUE` |
| `last_login_at` | `DATETIME` | Nullable, UTC convention |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

Each account must have exactly one role. The application must update `last_login_at` only after successful authentication and must prevent inactive accounts from authenticating. Passwords must never be stored in plaintext.

### `patients`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `user_id` | `INT UNSIGNED` | Nullable, unique foreign key to `users.id` |
| `first_name` | `VARCHAR(50)` | Not null |
| `last_name` | `VARCHAR(50)` | Not null |
| `phone` | `VARCHAR(15)` | Not null |
| `date_of_birth` | `DATE` | Not null |
| `document_type` | `VARCHAR(20)` | Not null |
| `document_number` | `VARCHAR(15)` | Not null |
| `department` | `VARCHAR(100)` | Not null |
| `municipality` | `VARCHAR(100)` | Not null |
| `blood_type` | `VARCHAR(3)` | Nullable |
| `allergies` | `TEXT` | Nullable |
| `existing_conditions` | `TEXT` | Nullable |
| `address` | `VARCHAR(255)` | Nullable |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

A unique composite constraint must be defined on `(document_type, document_number)`.

A patient record may exist without a web account. When `user_id` is not null, it must reference an account with the `Patient` role. Identity verification is required before associating an existing patient record with a newly created account.

### `doctors`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `user_id` | `INT UNSIGNED` | Not null, unique foreign key to `users.id` |
| `specialty_id` | `INT UNSIGNED` | Not null, foreign key to `specialties.id` |
| `professional_information` | `TEXT` | Nullable |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

Each doctor profile must reference an account with the `Doctor` role. The initial model supports one primary specialty per doctor.

### Integrity Rules

- Email addresses must be normalized consistently before uniqueness validation.
- Patient identity uniqueness is enforced by document type and document number.
- Phone numbers and document numbers are stored as strings to preserve leading zeros.
- A user account may be associated with at most one patient profile.
- Each doctor profile must be associated with exactly one user account.
- Role-to-profile compatibility must be validated by the backend.
- Sensitive profile data must be accessible only to authorized users.
- Account deactivation must not automatically delete patient records, doctor profiles, clinical records, or audit history.


## Specialties and Doctor Availability

### `specialties`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `name` | `VARCHAR(100)` | Not null, unique |
| `description` | `VARCHAR(255)` | Nullable |
| `is_active` | `BOOLEAN` | Not null, default `TRUE` |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

Inactive specialties must not be offered for new appointments. Deactivating a specialty must preserve historical appointments and clinical records.

### `doctor_availability`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `doctor_id` | `INT UNSIGNED` | Not null, foreign key to `doctors.id` |
| `day_of_week` | `TINYINT UNSIGNED` | Not null, values 1–7 |
| `start_time` | `TIME` | Not null |
| `end_time` | `TIME` | Not null |
| `valid_from` | `DATE` | Not null |
| `valid_until` | `DATE` | Nullable |
| `is_active` | `BOOLEAN` | Not null, default `TRUE` |
| `created_at` | `DATETIME` | Not null |
| `updated_at` | `DATETIME` | Not null |

The weekday numbering is Monday = 1 through Sunday = 7.

The general business-hours window is 07:00–19:00 in `America/Bogota`. Weekly availability must fall within this window. Multiple availability blocks may be defined for the same doctor and weekday to represent breaks or split shifts.

The effective availability must account for the applicable date range, active status, schedule exceptions, existing appointments, and booking rules.

### `doctor_schedule_exceptions`

| Column | MySQL Type | Constraints |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key, auto-increment |
| `doctor_id` | `INT UNSIGNED` | Not null, foreign key to `doctors.id` |
| `start_at` | `DATETIME` | Not null, UTC convention |
| `end_at` | `DATETIME` | Not null, UTC convention |
| `exception_type` | `ENUM('Unavailable', 'AdditionalAvailability')` | Not null |
| `reason` | `VARCHAR(255)` | Not null |
| `created_by` | `INT UNSIGNED` | Not null, foreign key to `users.id` |
| `created_at` | `DATETIME` | Not null |

An `Unavailable` exception blocks appointments during its interval. An `AdditionalAvailability` exception represents additional availability subject to the general business-hours policy.

### Availability and Integrity Rules

- `end_time` must be later than `start_time`.
- `valid_until`, when present, must not precede `valid_from`.
- Exception end timestamps must be later than their start timestamps.
- Availability must not extend outside the general business-hours window.
- Overlapping weekly availability blocks for the same doctor must be rejected or normalized.
- Overlapping unavailability exceptions must be handled consistently.
- All generated appointment slots must satisfy the 30-minute duration, five-hour advance booking requirement, doctor availability, and concurrency rules.
- Schedule changes must identify affected future appointments and cancel only those that become incompatible with the updated schedule.
- Administrative schedule changes must record the responsible actor, reason, timestamp, and affected appointments in the audit trail.
- Historical appointments and clinical records must not be deleted when availability or specialty records are deactivated.
- Availability validation and appointment changes must be performed transactionally where required to preserve consistency.




### Patient Document Type

The patient registration form must provide a selection control with exactly two options:

- `CC`: Colombian citizenship identity card.
- `CE`: Foreign resident identity card.

The `patients.document_type` column will use `ENUM('CC', 'CE') NOT NULL`.

The `patients.document_number` column will use `VARCHAR(15) NOT NULL`.

A unique composite constraint must be defined on `(document_type, document_number)`. The backend must validate the allowed document types and document number format.

### Account Deactivation and Data Retention

User accounts must be deactivated rather than physically deleted when they have associated records that must be retained.

The `users.is_active` field controls whether an account may authenticate. Deactivation must not automatically delete patient profiles, doctor profiles, appointments, consultations, clinical records, or audit logs.

Foreign-key deletion rules must preserve historical and clinical integrity. Cascading deletion must not be applied indiscriminately to clinical or audit records.

Personal data deletion or anonymization must follow the approved data-retention policy and applicable legal requirements. Deactivation alone does not authorize indefinite retention of every personal-data field.







## Business Hours and Time Zone Policy

### General Business Hours

SaludVital's general medical appointment window is **07:00 to 19:00 Colombia local time (`America/Bogota`)**. Individual doctors may have narrower availability periods within this window.

Appointments have a standard duration of 30 minutes. Therefore, the latest standard appointment start time is 18:30, allowing the appointment to end by 19:00.

The system must not offer appointment slots outside the doctor's effective availability. Effective availability is determined by the doctor's configured schedule, applicable schedule exceptions, existing appointments, and the general business-hours window.

### Date and Time Handling

- Store appointment and consultation timestamps consistently in UTC.
- Convert timestamps to `America/Bogota` when displaying local appointment times and applying local business-hour rules.
- Use a consistent time source for all booking, cancellation, and rescheduling calculations.
- Do not rely on the application server's default time zone.
- Store recurring weekly schedules using local time-of-day values and an explicit applicable time zone.

### Booking Advance Time

A patient may book an appointment only when its start time is at least five elapsed hours after the booking request time.

The backend must validate this rule when creating an appointment, including requests received through WhatsApp.

### Patient Cancellation and Rescheduling

Patients may cancel or reschedule an appointment when at least 24 elapsed hours remain before its scheduled start time.

Rescheduling must preserve the same doctor and revalidate the requested slot's availability and all booking rules atomically.

Administrative schedule changes follow separate rules: only future appointments made incompatible by the change are cancelled, and the affected actions must be recorded in the audit trail.

### Automated WhatsApp Appointment Service

The WhatsApp integration is an automated bot, not a manual appointment-processing workflow.

The bot must guide patients through supported operations, verify identity when required, collect the necessary appointment information, and invoke backend operations. The backend remains responsible for authorization, identity checks, business rules, availability validation, and database consistency.

A patient may have a patient record without a web account. However, a patient record alone does not authorize access to appointment information or protected operations.

The identity-verification process uses the patient's document number and a temporary verification code delivered to the previously registered and verified WhatsApp number. Verification codes must expire, have attempt limits, and never be stored in plaintext.

### WhatsApp Data Model

The following entities support the automated workflow:

- `whatsapp_verifications`: temporary identity-verification records, expiration, verification status, and attempt limits.
- `whatsapp_conversations`: conversation state and activity timestamps.
- `whatsapp_messages`: message direction, provider message identifier, processing or delivery status, and timestamps.
- `whatsapp_appointment_requests`: requested appointment details and the request lifecycle.

Incoming provider events must be processed idempotently to prevent duplicate operations. Outgoing notifications and messages must support delivery-status tracking and controlled retries.

The bot must not transmit clinical history, diagnoses, prescriptions, or other unnecessary sensitive medical information through WhatsApp.

The production integration will use the WhatsApp Business Cloud API. A mock or simulator may be used during development and testing.

### Security and Auditability

All appointment operations initiated by WhatsApp must pass through the same backend business rules used by the web application.

The system must record relevant appointment lifecycle changes, administrative actions, and security events without logging passwords, verification codes, access tokens, or unnecessary clinical information.

## WhatsApp Message Retention Policy

The initial retention policy for WhatsApp data is:

- **Message content:** retain for 30 days, then delete or anonymize the content.
- **Technical message metadata:** retain for 90 days, then delete when no longer necessary.
- **Verification codes:** retain only as long as required for verification; invalidate and remove expired verification records according to the cleanup policy.
- **Appointment requests and appointment history:** follow their own retention policies.
- **Audit records:** follow a separate retention policy based on operational, security, and applicable legal requirements.

These retention periods are initial design decisions and must be reviewed against applicable data protection and record-retention requirements before production deployment.

The `whatsapp_messages` entity must separate temporary message content from technical metadata so content can be deleted without unnecessarily losing delivery and processing traceability.

A scheduled cleanup process must enforce retention rules. Passwords, access tokens, and verification codes must never be stored in plaintext or unnecessarily included in application logs.

## Date and Time Storage Policy

SaludVital uses `America/Bogota` as its business time zone.

- Recurring weekly availability uses MySQL `TIME` columns, interpreted as local time in `America/Bogota`.
- Appointment timestamps, schedule exceptions, and consultation timestamps use MySQL `DATETIME` columns with an explicit UTC storage convention.
- The application must explicitly convert between UTC and `America/Bogota` when storing, retrieving, displaying, and validating timestamps.
- The five-hour booking advance requirement and the 24-hour patient cancellation and rescheduling requirement are calculated using elapsed time.
- The general appointment window is 07:00–19:00 local time.
- Standard appointments last 30 minutes. The latest standard appointment start time is 18:30 when the appointment must finish by 19:00.
- Database and application time-zone settings must be configured consistently to prevent unintended conversions.

MySQL `DATETIME` does not store time-zone information. Therefore, the application and database integration must enforce the documented UTC convention.