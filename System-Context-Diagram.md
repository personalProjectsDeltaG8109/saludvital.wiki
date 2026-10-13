
```mermaid

flowchart LR

    subgraph PEOPLE["Users (People)"]
        direction TB

        PATIENT["Patient<br/>Books and manages appointments"]

        DOCTOR["Doctor<br/>Manages availability and views appointments"]

        ADMIN["Administrator<br/>Manages users and system operations"]

        GUEST["Unauthenticated User<br/>Registers and signs in"]
    end

    subgraph SYSTEM["SaludVital System"]
        direction TB

        SV["SaludVital<br/><br/>Medical Appointment<br/>Management System"]
    end

    subgraph SERVICES["External Services"]
        direction TB

        WA["WhatsApp Provider<br/>Sends and receives WhatsApp messages"]

        EMAIL["Email Provider<br/>Sends email notifications"]

        SMS["SMS Provider<br/>Sends SMS notifications"]
    end

    PATIENT -->|"Registration, profile management<br/>and appointment requests"| SV
    SV -->|"Appointment status<br/>and notifications"| PATIENT

    DOCTOR -->|"Manage availability<br/>and view assigned appointments"| SV
    SV -->|"Assigned appointments<br/>and authorized information"| DOCTOR

    ADMIN -->|"User management<br/>and system administration"| SV
    SV -->|"Administrative information<br/>and operation results"| ADMIN

    GUEST -->|"Registration and login requests"| SV
    SV -->|"Public pages and authentication responses"| GUEST

    SV -->|"Appointment messages"| WA
    WA -->|"Incoming messages and delivery events"| SV

    SV -->|"Send email notifications"| EMAIL
    EMAIL -->|"Delivery status, if available"| SV

    SV -->|"Send SMS notifications"| SMS
    SMS -->|"Delivery status, if available"| SV

    style PEOPLE fill:#fff,stroke:#000,stroke-width:1px
    style SYSTEM fill:#fff,stroke:#000,stroke-width:2px
    style SERVICES fill:#fff,stroke:#000,stroke-width:1px

    style PATIENT fill:#fff,stroke:#000,color:#000
    style DOCTOR fill:#fff,stroke:#000,color:#000
    style ADMIN fill:#fff,stroke:#000,color:#000
    style GUEST fill:#fff,stroke:#000,color:#000
    style SV fill:#fff,stroke:#000,color:#000,stroke-width:2px
    style WA fill:#fff,stroke:#000,color:#000
    style EMAIL fill:#fff,stroke:#000,color:#000
    style SMS fill:#fff,stroke:#000,color:#000

    linkStyle default stroke:#000,stroke-width:1.5px,color:#000
