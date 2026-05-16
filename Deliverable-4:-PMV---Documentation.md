## 1. Project Requirements 
 
| ID | Requirement | Status | Sprint | Responsible |
|----|-------------|--------|--------|-------------|
| RF-01 | User log in | Done | Sprint 1 | Adyuer |
| RF-02 | Secure user login | Done | Sprint 1 | Adyuer |
| RF-03 | Allow patients to search for doctors | Done | Sprint 2 | Santiago |
| RF-04 | Display doctors’ real-time availability | Done | Sprint 2 | Santiago |
| RF-05 | Scheduling medical appointments | Done | Sprint 2 | Samuel |
| RF-06 | Prevent scheduling conflicts | Done | Sprint 2 | Samuel |
| RF-07 | Cancel and reschedule appointments | Done| Sprint 3 | Santiago |
| RF-08 | Manage Schedules (Doctors) | Done | Sprint 2 | Estefania |
| RF-09 | Appointment Confirmations | Done | Sprint 3 | Estefania |
| RF-10 | Appointment status | Done | Sprint 3 | Estefania |
| RF-11 | Appointment reminders | Done | Sprint 3 | Santiago |
| RF-12 | Appointment Changes | Done | Sprint 3 | Samuel |
| RF-13 | Update data | Done | Sprint 3 | Samuel |
| RF-14 | View upcoming medical appointments | Pending | Sprint 4 | Santiago |
| RF-15 | Correct booking | Done | Sprint 4 | Samuel |
| RF-16 | Time zone | Pending | Sprint 4 | Estefania |
| RF-17 | Roles | Done | Sprint 1 | Adyuer |
| RF-18 | Doctors work hours | Done | Sprint 2 | Estefania |
| RF-19 | Save appointment creations | Done | Sprint 3 | Adyuer |
| RF-20 | Appointment history | Done | Sprint 3 | Santiago |


We also added 4 new backlog items related to features, bugs, and tasks focused on fixes and improvements to be implemented within the application.

### New Backlog Items

| ID | Type | Title | Status |
|----|------|-------------------------------|---------|
| #22 | Bug | Correct calendar view | Backlog |
| #23 | Task | Correct availability search and booking flow | Backlog |
| #24 | Bug | Center schedule manager form | Backlog |
| #25 | Feature | Doctor can decline appointments | Backlog |


## 2. System design
### 2.1 Deployment View
 
<img width="1022" height="1388" alt="image" src="https://github.com/user-attachments/assets/985a297f-38e1-4554-aa71-02c1abe4b046" />
 
**Technologies used:**
 
| **Layer** | **Technology** | **Version** |
|-----------|---------------|-------------|
| Server Infrastructure | GCP Server (Google Cloud Platform) | — |
| Operating System | Linux | — |
| Package Manager | pip | — |
| Version Control | git | — |
| Backend Framework | Django | 6 |
| Programming Language | Python | — |
| Database | SQLite3 | — |
| Image Processing | Pillow | — |
| AI SDK | Gemini (SDK/API) | — |
| Data Visualization | matplotlib | — |
| Frontend | HTML5 | 5 |
| Frontend Styling | CSS3 | 3 |
| Frontend API | Node.js (API) | — |
| CSS Framework | Bootstrap | — |
| API Architecture | REST API (Django Endpoints) | — |
| Email Service | Gmail SMTP | — |
| AI Service | Gemini Server | — |
| Client | Browser on Windows / macOS | — |
| Communication Protocol | HTTPS | TLS |
 
---
 
### 2.2 Implementation View
 
<img width="2760" height="1260" alt="image" src="https://github.com/user-attachments/assets/551bef5f-8ac1-4e53-83f4-c9d10879f5b4" />

---
 
### 2.3 Data Model
 
<img width="1134" height="707" alt="image" src="https://github.com/user-attachments/assets/71575507-659a-4b5f-9116-cf911298ff36" />
 
---

## 3. Usability Analysis

Usability analysis performed with three users interacting with the solution.

**User 1:** María Fernanda Ríos, 34 years old, patient. Moderate digital skills.  
**User 2:** Dr. Andrés Molina, 45 years old, general practitioner. Familiar with medical software, limited time during the workday.  
**User 3:** Camila Torres, 22 years old, university student and occasional patient. High digital proficiency, expects fast and intuitive interfaces.

| **Comment / Observation** | **Possible Improvement Action** | **Improvement Implemented (Yes / No)** |
|---|---|---|
| María Fernanda found the doctor search by specialty very intuitive and was able to book her first appointment in under two minutes without any assistance. She also appreciated receiving an email confirmation immediately after scheduling, which gave her confidence that the appointment was correctly registered. | Keep the streamlined search-and-book flow as the primary entry point for patients and maintain automatic confirmation notifications active by default. | Yes — the booking flow and automatic email confirmation were preserved and deployed in the final version. |
| Dr. Andrés highlighted that configuring his working hours and blocking specific slots saved him significant administrative time compared to his previous manual process. He also noted that real-time availability updates were accurate, preventing the double-booking issues he had experienced before. | Retain the schedule management panel in a prominent location within the doctor's dashboard and continue enforcing real-time slot locking at the transaction level. | Yes — the schedule management view is accessible from the main navigation and transaction-level locking is implemented and validated in the backend. |
| Camila found the appointment history section very useful for reviewing past visits and appreciated the clear separation between upcoming and past appointments. She also noted that the cancellation process was straightforward and that she was notified immediately after cancelling, confirming the change had been applied. | Keep the two-tab structure (upcoming / history) as the default layout and ensure cancellation notifications remain fast, combining an in-app status update with an email notification. | Yes — the dual-tab layout and combined cancellation notification (in-app + email) were finalized and deployed in the last sprint. |

---

## 4. Current Status

The repository is active and the current implementation is available in the **`master`** branch. All features described in this wiki are already implemented and functional within the codebase. Refer to the repository directly for the latest source code, commit history, and `README.md` setup instructions.

---

## 5. Video

https://youtu.be/deVEV9g7elg

---

## 6. Project Management

### 6.1 Backlog

https://github.com/orgs/Gestor-de-citas-medicas/projects/2

---

### 6.2 Weekly meetings

Our project managers weren't able to schedule meetings during this sprint due to academic load. We communicated in a group chat via whatsapp. There we let them know what we had done each week, also the difficulties we had during the development of the project and set goals for every week.
Here is a summary of what was discussed in the chat each week: https://drive.google.com/drive/folders/1mkQ-Plb6ycJiYeJgVzTSqpfzfikg_jfh?usp=sharing

---

### 6.3 Retrospective

Our team was able to fulfill our assigned tasks, and we had both good communication and quick response during the past few weeks. We were able to solve most of the issues we had during the final sprint. There are still some problems in the platform, like the chatbot not being able to process data all the time, but that's mainly due to it being a free model. There is room for improvement and scalability, like implementing real authentication for doctor's registration and medical history, also there are some minor bugs that we couldn't solve due to time constraints, but these didn't affect the system's functionality. Overall there was good performance and everyone did their part accordingly. 

---






