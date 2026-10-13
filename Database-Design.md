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