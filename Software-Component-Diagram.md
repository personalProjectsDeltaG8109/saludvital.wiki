```mermaid
flowchart TB
    USERS["Users<br/>Patients, Doctors, Administrators"]

    subgraph PRESENTATION["Presentation Layer"]
        UI["Web Interface<br/>Pug, HTML5, Tailwind CSS, JavaScript"]
    end

    subgraph BACKEND["Backend Application - Modular Monolith"]
        EXPRESS["Node.js and Express<br/>Routes and Controllers"]

        SECURITY["Security and Request Handling<br/>JWT, RBAC, Validation, Error Handling"]

        subgraph MODULES["Business Modules"]
            AUTH["Authentication and Users"]
            PATIENTS["Patient Management"]
            DOCTORS["Doctors and Specialties"]
            SCHEDULES["Schedules and Availability"]
            APPOINTMENTS["Appointment Management"]
            MEDICAL["Consultations, Diagnoses<br/>and Prescriptions"]
            NOTIFICATIONS["Notification Management"]
            ADMIN["Administration, Reporting<br/>and Audit Logs"]
        end

        ORM["Data Access Layer<br/>Sequelize ORM and MySQL2"]
    end

    DATABASE[("MySQL Database")]

    subgraph EXTERNAL["External Services"]
        WHATSAPP["WhatsApp Provider"]
        EMAIL["Email Provider"]
        SMS["SMS Provider"]
    end

    USERS --> UI
    UI <-->|"HTTP/HTTPS"| EXPRESS
    EXPRESS --> SECURITY

    SECURITY --> AUTH
    SECURITY --> PATIENTS
    SECURITY --> DOCTORS
    SECURITY --> SCHEDULES
    SECURITY --> APPOINTMENTS
    SECURITY --> MEDICAL
    SECURITY --> NOTIFICATIONS
    SECURITY --> ADMIN

    AUTH --> ORM
    PATIENTS --> ORM
    DOCTORS --> ORM
    SCHEDULES --> ORM
    APPOINTMENTS --> ORM
    MEDICAL --> ORM
    NOTIFICATIONS --> ORM
    ADMIN --> ORM

    ORM <-->|"SQL queries"| DATABASE

    NOTIFICATIONS --> WHATSAPP
    NOTIFICATIONS --> EMAIL
    NOTIFICATIONS --> SMS
