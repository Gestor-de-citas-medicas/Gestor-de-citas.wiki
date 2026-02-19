# Medical Appointment Manager (MAMP)

Product Vision Board:https://eafit-my.sharepoint.com/:x:/g/personal/slafontd_eafit_edu_co/IQC4hcbhBD-gTYB_pcujZ3OHAV5HI4oNZZ5Q9etat8Ti8L4?e=NvIy8s

# 1. Introduction

This Software Requirements Specification (SRS) document describes the functional and non-functional requirements of the Medical Appointment Management Platform (MAMP). The purpose of this document is to define the system’s behavior, constraints, interfaces, and quality attributes in a clear, measurable, and verifiable manner.

This SRS is intended for project stakeholders, developers, instructors, and evaluators. It provides a structured description of what the system shall do, without specifying implementation details. The document follows the ISO/IEC/IEEE 29148 standard for software requirements specification.

---

## 1.1 Product Perspective

The Medical Appointment Management Platform (MAMP) is a web-based system designed to manage medical appointment scheduling within healthcare institutions. The platform centralizes appointment booking, cancellation, rescheduling, and notification processes for patients, doctors, and system administrators.

The system operates as an independent platform that interacts with external services such as email servers (SMTP), SMS gateways, and optional authentication providers. It is designed to support future integration with Electronic Health Record (EHR) systems using standardized REST APIs and HL7 FHIR protocols.

The system operates within the following constraints and interfaces:

a) System Interfaces  
The platform integrates with external notification services, authentication services, and future EHR systems through secure RESTful APIs.

b) User Interfaces  
The system provides a responsive web-based graphical user interface accessible through modern browsers and adaptable to desktop and mobile devices.

c) Hardware Interfaces  
The platform operates on standard computing devices including desktops, laptops, tablets, and smartphones with internet connectivity.

d) Software Interfaces  
The system communicates with a relational database management system and external services through REST APIs using JSON format.

e) Communications Interfaces  
All communications occur over HTTPS using TLS 1.2 or higher encryption.

f) Memory  
Persistent data including users, appointments, schedules, and audit logs are stored in a centralized database with daily backups.

g) Operations  
The system must maintain continuous operation with a minimum uptime of 99.5% and support concurrent users without performance degradation.

h) Site Adaptation Requirements  
The system is designed for healthcare institutions in Colombia and must comply with applicable data protection regulations. Configuration settings allow adaptation to institutional policies without modifying core functionality.

---

## 1.2 Product Functions

The Medical Appointment Management Platform provides functionality for patients, doctors, and administrators.

Patients can create accounts, authenticate securely, book appointments, reschedule or cancel appointments, and receive automated notifications.

Doctors can manage availability schedules, view appointment calendars, confirm or modify bookings, and receive real-time updates.

Administrators can manage users, monitor system activity, enforce security policies, and access audit logs.

The system prevents double-booking and maintains transactional integrity.

---

## 1.3 User Characteristics

The Medical Appointment Manager system is designed to serve three distinct user groups, each with unique characteristics, needs, and technical proficiency levels:

---

### Patients

| Characteristic | Description |
|---------------|------------|
| Age Range | 18-85+ years old, representing diverse generational technology adoption patterns |
| Educational Level | Varied from basic literacy to advanced degrees; system must accommodate users with limited health literacy |
| Technical Expertise | Low to moderate; many users may have limited experience with web applications. |
| Disabilities | Visual impairments, hearing impairments, motor disabilities, cognitive limitations |
| Language | Primarily Spanish-speaking (Colombian context) |
| Usage Context | Access from web in different environments (home, work, on-the-go) |

---

### Doctors

| Characteristic | Description |
|---------------|------------|
| Educational Level | Medical degree and specialized training; high educational attainment |
| Technical Expertise | Moderate to high; familiar with electronic health records and medical software, but time-constrained |
| Work Environment | Fast-paced clinical settings; need quick access to schedule information with minimal interruption to patient care |
| Usage Patterns | Frequent, brief interactions throughout the day; need desktop access for schedule management. |
| Critical Needs | Efficiency in schedule management, quick appointment confirmations, real-time updates, and minimal administrative burden |

---

### System Administrators

| Characteristic | Description |
|---------------|------------|
| Educational Level | Technical or IT background; typically holding degrees in computer science, information systems, or healthcare administration |
| Technical Expertise | High; proficient in system configuration, user management, security protocols, and troubleshooting |
| Responsibilities | System monitoring, user account management, security oversight, data backup, system updates, and technical support |
| Critical Needs | Comprehensive system dashboards, audit logs, user activity reports, and tools for efficient system maintenance |

---

## 1.4 Limitations

The Medical Appointment Manager system operates within the following constraints and limitations that define the boundaries of the development and implementation:

---

### a) Regulatory Policies

- **HIPAA Compliance:** The system must comply with Health Insurance Portability and Accountability Act regulations for protecting patient health information (applicable if operating in the United States or handling US patient data).

- **Colombian Data Protection Law (Law 1581 of 2012):** Must comply with Colombian personal data protection regulations, including requirements for informed consent, data security, and individual rights.

- **GDPR Compliance:** If serving European patients, the system must adhere to General Data Protection Regulation requirements for data privacy and protection.

- **Medical Record Retention:** Must follow local healthcare regulations for appointment record retention periods (typically 7-10 years in Colombia).

---

### b) Hardware Limitations

- **Mobile Device Compatibility:** Must function on smartphones with minimum 2GB RAM and Android 8.0+ or iOS 12+ operating systems.

- **Network Bandwidth:** System must operate efficiently on 3G/4G mobile networks with variable connectivity, assuming minimum 1 Mbps connection speed.

- **Browser Requirements:** Compatible with Chrome 90+, Firefox 88+, Safari 14+, and Edge 90+.

- **Screen Size:** Responsive design must accommodate screens from 320px (mobile) to 2560px (desktop) width.

---

### c) Interfaces to Other Applications

- **Electronic Health Record (EHR) Integration:** Future integration capability required for HL7 FHIR standard communication with existing EHR systems.

- **Email Services:** Integration with SMTP servers for sending appointment confirmations and reminders.

- **SMS Gateway:** Interface with telecommunications providers for SMS notification delivery.

- **Calendar Applications:** Export capability to iCal/ICS format for integration with Google Calendar, Outlook, and Apple Calendar.

---

### d) Parallel Operation

- **Concurrent User Support:** System must support minimum 1,000 concurrent users without performance degradation.

- **Multi-Session Access:** Individual users must be able to access the system from multiple devices simultaneously.

- **Legacy System Coexistence:** During migration period, system must operate in parallel with existing appointment booking methods (phone, in-person) for minimum 6 months.

---

### e) Audit Functions

- **User Activity Logging:** All user actions (login, appointment creation, modification, cancellation) must be logged with timestamp and user identification.

- **Data Access Tracking:** System must maintain audit trails of all patient data access for compliance verification.

- **Change History:** Complete history of appointment modifications must be retained for audit purposes.

- **Audit Log Retention:** Logs must be retained for minimum 3 years and protected from unauthorized modification.

---

### f) Control Functions

- **Role-Based Access Control (RBAC):** System must enforce strict access controls based on user roles (Patient, Doctor, Administrator).

- **Session Management:** User sessions must timeout after 15 minutes of inactivity for security.

- **Concurrent Booking Prevention:** System must prevent double-booking of appointment slots through transaction-level locking.

- **Administrative Override:** Administrators must have capability to modify or cancel appointments in emergency situations with proper audit trail.

---

### g) Signal Handshake Protocols

- **HTTPS Protocol:** All communications must use TLS 1.2 or higher for encrypted data transmission.

- **API Communication:** RESTful API must use standard HTTP status codes and JSON response format.

- **Database Transactions:** ACID compliance required for all database operations to ensure data integrity.

---

### h) Quality Requirements

- **Reliability:** System uptime must be 99.5% or higher (allowing maximum 3.65 hours downtime per month).

- **Performance:** Page load time must not exceed 3 seconds under normal network conditions.

- **Data Accuracy:** Appointment information must maintain 100% accuracy with zero tolerance for data corruption.

- **Error Rate:** System must maintain transaction error rate below 0.1%.

---

### i) Criticality of the Application

- **Healthcare Service Continuity:** System failure could result in missed medical appointments and delayed patient care.

- **Data Sensitivity:** Handles protected health information requiring highest security standards.

- **Business Impact:** System downtime directly affects healthcare provider revenue and patient satisfaction.

- **Recovery Time Objective (RTO):** System must be restored within 4 hours of major failure.

- **Recovery Point Objective (RPO):** Maximum acceptable data loss is 1 hour of transactions.

---

### j) Safety and Security Considerations

- **Data Encryption:** All patient data must be encrypted.

- **Authentication:** Multi-factor authentication required for doctor and administrator accounts.

- **Password Policy:** Passwords must meet minimum complexity requirements (8+ characters, uppercase, lowercase, numbers, special characters).

- **Data Backup:** Daily automated backups with offsite storage; backups must be tested monthly.

- **Penetration Testing:** Annual security assessments by certified third-party security firms.

- **Vulnerability Management:** Security patches must be applied within 30 days of release.

- **Patient Safety:** System must prevent scheduling conflicts that could lead to inadequate patient care (e.g., insufficient appointment duration for specific procedures).

---

### k) Physical/Mental Considerations

- **Visual Accessibility:** Interface must be simple and friendly for the user.

- **Motor Accessibility:** All functions must be operable via keyboard without requiring precise timing or complex gestures.

- **Cognitive Load:** Interface design must minimize cognitive burden with clear navigation, simple language, and progressive disclosure of information.

- **Error Prevention:** Design must include confirmation steps for critical actions (appointment cancellation, rescheduling) to prevent user errors.

- **Help Resources:** Context-sensitive help and user guides must be readily accessible throughout the application.

---

# 2. Specific Requirements

![WhatsApp Image 2026-02-08 at 5 59 44 PM](https://github.com/user-attachments/assets/407ab384-7361-41ca-9d82-d7657807f246)

## 2.1 Functional Requirements

### FR01 – User Registration
The system shall allow patients, doctors, and administrators to register accounts by providing validated required information and assigning an appropriate user role.

### FR02 – Secure Login
The system shall allow registered users to authenticate using valid credentials and shall deny access when credentials are invalid.

### FR03 – Role-Based Access Control
The system shall restrict system functions according to the permissions assigned to each user role.

### FR04 – Doctor Search
The system shall allow patients to search for doctors by specialty and availability.

### FR05 – Real-Time Availability
The system shall display doctor availability updated immediately after appointment modifications.

### FR06 – Working Hours Definition
The system shall allow doctors to define their working days and hours for appointment scheduling.

### FR07 – Schedule Management
The system shall allow doctors to open or block available time slots in their schedules.

### FR08 – Appointment Scheduling
The system shall allow patients to schedule medical appointments using available time slots and shall assign a unique identifier to each appointment.

### FR09 – Conflict Prevention
The system shall reject appointment booking requests when the selected time slot is already assigned.

### FR10 – Past Booking Prevention
The system shall prevent users from scheduling appointments earlier than the current system time.

### FR11 – Time Zone Handling
The system shall store appointment times in Coordinated Universal Time (UTC) and display them in the user’s local time zone.

### FR12 – Appointment Confirmation
The system shall require user confirmation before saving a newly created appointment.

### FR13 – Appointment Cancellation and Rescheduling
The system shall allow users to cancel or reschedule existing appointments and shall update appointment status and availability accordingly.

### FR14 – Confirmation Notifications
The system shall send confirmation notifications to patients and doctors after successful appointment scheduling.

### FR15 – Appointment Status Display
The system shall display the status of each appointment as confirmed, cancelled, or completed.

### FR16 – Appointment Reminders
The system shall send appointment reminders at a configured time before the scheduled appointment.

### FR17 – Change Notifications
The system shall notify affected users after an appointment is modified or cancelled.

### FR18 – Update Personal Information
The system shall allow users to update or delete their personal profile information.

### FR19 – View Upcoming Appointments
The system shall display a list of upcoming appointments ordered chronologically.

### FR20 – Appointment History
The system shall display past appointments separately from upcoming appointments.

---

## 2.2 Usability Requirements

The following usability requirements define measurable effectiveness, efficiency, and satisfaction criteria for the Medical Appointment Management Platform in its intended context of use.

### UR01 – Appointment Booking Efficiency
The system shall allow a patient to complete the appointment booking process in no more than 3 minutes under normal network conditions (minimum 1 Mbps connection).

### UR02 – Navigation Efficiency
The system shall allow users to access the appointment scheduling function within a maximum of three interactions from the main dashboard after login.

### UR03 – Action Feedback
The system shall display a visible confirmation message within 2 seconds after a successful user action, including appointment booking, cancellation, or profile update.

### UR04 – Error Prevention Confirmation
The system shall require explicit user confirmation before cancelling or rescheduling an appointment.

### UR05 – Accessibility via Keyboard
The system shall ensure that all interactive elements can be accessed and operated using keyboard-only navigation.

### UR06 – Readability and Visual Clarity
The system shall display text using a minimum equivalent size of 12px and maintain sufficient contrast between text and background to ensure readability.

---

## 2.3 Logical Database Requirements

The following requirements define the logical structure, usage, integrity, and retention constraints of the data managed by the Medical Appointment Management Platform.

### DBR01 – User Data Storage
The system shall store user information including unique user identifier, full name, email address, role, contact information, and account status.

### DBR02 – Appointment Data Storage
The system shall store appointment records including unique appointment identifier, patient identifier, doctor identifier, date, time, status, and creation timestamp.

### DBR03 – Data Relationships
The system shall maintain a one-to-many relationship between doctors and appointments and between patients and appointments.

### DBR04 – Data Integrity Constraints
The system shall enforce referential integrity between users and appointments to prevent orphan records.

### DBR05 – Availability Data Management
The system shall store doctor availability schedules including working days, start time, end time, and slot duration.

### DBR06 – Audit Log Storage
The system shall store audit logs including user identifier, action performed, affected entity, timestamp, and action result.

### DBR07 – Data Retention Policy
The system shall retain appointment and audit records for a minimum period of 7 years unless otherwise required by applicable regulations.

### DBR08 – Access Control to Data
The system shall restrict access to stored data according to user role permissions.

---

## 2.4 Constraints 

The following constraints define limitations imposed on the design and development of the Medical Appointment Management Platform within the scope of an academic project.

### C01 – Web-Based Platform
The system shall be implemented as a web-based application accessible through modern web browsers.

### C02 – Secure Authentication
The system shall require user authentication before accessing protected system functions.

### C03 – Data Protection
The system shall ensure that user passwords are stored in encrypted or hashed form.

### C04 – Limited Project Scope
The system shall support only three user roles: patient, doctor, and administrator.

### C05 – Academic Infrastructure Limitation
The system shall operate using standard development tools and technologies available for academic use.

### C06 – Database Storage
The system shall store all persistent data in a relational database.

### C07 – Basic Availability
The system shall be available during normal usage conditions without requiring enterprise-level infrastructure.

### C08 – Time Limitation
The system shall be designed to be completed within the academic semester timeframe.

---

# 3. Video
Link to the video: https://www.youtube.com/watch?v=rU8tXfLtqyg
---

# 4. Project Management

## Week 1 Report

### Samuel Echeverri - work report
**What did you do last week?:** Throughout last week, I worked on defining the user characteristics (1.3) and the limitations (1.4).

**What are you going to do this week?:** We will continue with the development and creation of the planned functional requirements, taking into account the top 12 requirements identified in the prioritization activity.

**Are there any obstacles in the way?:** The biggest obstacle so far has been agreeing on a time to meet. Even so, the teamwork flows quite well.

### Santiago Lafont -  work report:
**What did you do last week?:** Last week, i worked on the prioritization activity: i refined the user stories using the template provided and classified them. I made a rationale for each user story, and ranked the top 12 requirements.

**What are you going to do this week?:** Focus on the rest of the user stories that were prioritized, in order to start building the project.

### Estefania Ramirez -  work report:
**What did you do last week?:** I participated in defining the system requirements and contributed to structuring and organizing them. I was also responsible for creating and updating the project Wiki with the documented requirements and related sections.

**What are you going to do this week?:** we are going to continue developing and refining the system requirements to ensure they are clear, complete, and well-structured.

**Are there any obstacles in the way?:** Our main issue was that we had some difficulty setting a time for a weekly meeting, but we sorted that out already.
---


