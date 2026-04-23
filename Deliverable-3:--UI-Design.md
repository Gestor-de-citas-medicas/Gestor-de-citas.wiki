# Deliverable 3:  UI Design

---

## 1. System Architecture

### 1.1 Deployment Diagram

<img width="1022" height="1388" alt="image" src="https://github.com/user-attachments/assets/d28731ca-8eb5-4901-bc5c-3763b3117963" />

---

### 1.2 Component Diagram
<img width="1380" height="630" alt="mamp_component_diagram_v2" src="https://github.com/user-attachments/assets/26e2f398-6126-4939-84a4-89a1d123300f" />



---

### 1.3 Data Model

<img width="1134" height="707" alt="image" src="https://github.com/user-attachments/assets/72816109-38d8-4ec4-a5e1-b6a6d18d5f0a" />

---

## 2. Brand Design

### 2.1 Logo
<img width="163" height="124" alt="image" src="https://github.com/user-attachments/assets/d7c3fe9b-8c80-48b6-a725-245b8339ff45" />

The system's visual identity is built around a clean, clinical aesthetic. The primary isotype is a hospital icon (`🏥`) rendered inside a solid **Medical Blue** rounded square, used consistently in the application header and browser tab.

**Wordmark:**

```
🏥  MAMP
     Medical Appointment Platform
```
### 2.2 Main interfaces
#### Login

<img width="1919" height="896" alt="image" src="https://github.com/user-attachments/assets/fb5fb684-0d9f-430a-951b-b39c1062b6ff" />

---

#### Appointments

<img width="1818" height="267" alt="image" src="https://github.com/user-attachments/assets/cca804fd-a6a5-4439-869c-2d3c55a35f8d" />

<img width="1141" height="543" alt="image" src="https://github.com/user-attachments/assets/68b21bd1-7727-4411-80eb-750f5ac4911a" />

---

#### Edit profile

<img width="457" height="333" alt="image" src="https://github.com/user-attachments/assets/3fbbf1d3-dc68-4f5b-9598-6956ba81405c" /> (paciente)

<img width="334" height="369" alt="image" src="https://github.com/user-attachments/assets/ed5446a4-63cf-4044-a5bc-852e9a7643f5" /> (doctor)

---

#### Calendar (Doctor)

<img width="1916" height="727" alt="image" src="https://github.com/user-attachments/assets/6f293350-801f-4e54-8a38-35d3706a838c" />

---

#### Appointments (Doctor)

<img width="1815" height="321" alt="image" src="https://github.com/user-attachments/assets/4b6cf0ed-91ac-4865-964e-455d9b3fa9b4" />

---

### 2.3 Slogan

> *“Connecting patients and doctors, seamlessly.”*

---

### 2.4 Color Palette

The color palette is defined as CSS custom properties in `templates/base.html` and applied consistently across every view, component, and email template in the system.


---

### 2.5 Typography

| Role | Font Family | Weights Used |
|---|---|---|
| Display / Headings | DM Serif Display | Regular, Italic |
| Body / UI | DM Sans | 300, 400, 500, 600 |
| Icons | Font Awesome 6 | Solid, Regular |

---

### 2.6 Appointment Status Badge Colors

| Status | Color | Hex | Meaning | 
|---|---|---|---|
| **Pending** | Amber | `#eab308` | Awaiting doctor confirmation |
| **Confirmed** | Medical Blue | `#0284C7` | Confirmed by the doctor |
| **Completed** | Green | `#22c55e` | Appointment successfully attended |
| **Cancelled** | Alert Red | `#EF4444` | Appointment was cancelled |

---

## 3. Current Status

The repository is active and the current implementation is available in the **`master`** branch. All features described in this wiki are already implemented and functional within the codebase. Refer to the repository directly for the latest source code, commit history, and `README.md` setup instructions.

---

## 4. Video

- https://www.youtube.com/watch?v=5zs_d4NxEXQ

---

## 5. Proyect Management


## 5.1 Backlog

- https://github.com/orgs/Gestor-de-citas-medicas/projects/2

---

## 5.2 Weekly meetings

1. https://teams.microsoft.com/l/meetingrecap?driveId=b%21D9NrZ1tQj0mQdvhC4stVt0Doiu8w0_NMliDoK3Ev1eyqjy7Tir6eTZXVCFyndsQp&driveItemId=01UGSDWWBN2UJEM3QMOJHYVR5CVLEDXGTI&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQAt1RJGbgxyT4rHoqrIO5poAfrdIPYSfLWIm7iT0edACO0&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQAt1RJGbgxyT4rHoqrIO5poAfrdIPYSfLWIm7iT0edACO0&iCalUid=040000008200E00074C5B7101A82E00807EA031050EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&masterICalUid=040000008200E00074C5B7101A82E0080000000050EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&threadId=19%3Ameeting_OTFhZTVlNDYtZGY3ZS00NmMzLWFmMjgtZTI5YmVkMWY0YzMw%40thread.v2&organizerId=0e004212-61ba-4de4-9ce7-fd0e346313f9&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=8caade41-6162-40c0-8e31-7b159d542134&threadType=Meeting&meetingType=Recurring&subType=RecapSharingLink_RecapChiclet

2. https://teams.microsoft.com/l/meetingrecap?driveId=b%21D9NrZ1tQj0mQdvhC4stVt0Doiu8w0_NMliDoK3Ev1eyqjy7Tir6eTZXVCFyndsQp&driveItemId=01UGSDWWAMIIDMRW6K5FGKWKDD3BNL7UGS&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQAMQgbI28rpTKsoY9hav9DSAQUztwETXvDVOsKctVfjlos&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQAMQgbI28rpTKsoY9hav9DSAQUztwETXvDVOsKctVfjlos&iCalUid=040000008200E00074C5B7101A82E00807EA031750EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&masterICalUid=040000008200E00074C5B7101A82E0080000000050EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&threadId=19%3Ameeting_OTFhZTVlNDYtZGY3ZS00NmMzLWFmMjgtZTI5YmVkMWY0YzMw%40thread.v2&organizerId=0e004212-61ba-4de4-9ce7-fd0e346313f9&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=95c27868-40c6-40a5-a9c8-7293c547a4fe&threadType=Meeting&meetingType=Recurring&subType=RecapSharingLink_RecapChiclet

3. https://teams.microsoft.com/l/meetingrecap?driveId=b%21D9NrZ1tQj0mQdvhC4stVt0Doiu8w0_NMliDoK3Ev1eyqjy7Tir6eTZXVCFyndsQp&driveItemId=01UGSDWWE3NOLZN7MU3RGYWCONQQIMF4G4&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQCba5eW_ZTcTYsJzYQQwvDcAa88FEKRW7vib76RtIkNAoY&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQCba5eW_ZTcTYsJzYQQwvDcAa88FEKRW7vib76RtIkNAoY&iCalUid=040000008200E00074C5B7101A82E00807EA040650EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&masterICalUid=040000008200E00074C5B7101A82E0080000000050EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&threadId=19%3Ameeting_OTFhZTVlNDYtZGY3ZS00NmMzLWFmMjgtZTI5YmVkMWY0YzMw%40thread.v2&organizerId=0e004212-61ba-4de4-9ce7-fd0e346313f9&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=e94b4139-5097-42bb-aae5-f8f737da50f8&threadType=Meeting&meetingType=Recurring&subType=RecapSharingLink_RecapChiclet

4. https://teams.microsoft.com/l/meetingrecap?driveId=b%21D9NrZ1tQj0mQdvhC4stVt0Doiu8w0_NMliDoK3Ev1eyqjy7Tir6eTZXVCFyndsQp&driveItemId=01UGSDWWH3XKOAJF6H5NFI2M3XFG2LU7BR&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQD7upwEl8frSo0zdym0unwxAbKBiRoFsqnkdg0QBoKGGW4&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Fasrodriguo_eafit_edu_co%2FIQD7upwEl8frSo0zdym0unwxAbKBiRoFsqnkdg0QBoKGGW4&iCalUid=040000008200E00074C5B7101A82E00807EA040D50EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&masterICalUid=040000008200E00074C5B7101A82E0080000000050EFAF6A94AADC010000000000000000100000005C793AE676793E4688FB1934693E9617&threadId=19%3Ameeting_OTFhZTVlNDYtZGY3ZS00NmMzLWFmMjgtZTI5YmVkMWY0YzMw%40thread.v2&organizerId=0e004212-61ba-4de4-9ce7-fd0e346313f9&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=a7b9ae35-da11-4570-8d87-275163029609&threadType=Meeting&meetingType=Recurring&subType=RecapSharingLink_RecapChiclet

---

## 5.3 Sprint Retrospective

- We should continue working with a modular structure (accounts, appointments, search) and testing features step by step. Using Git with clear commits is also a good practice to keep.
- We should start validating changes before integrating them and show clearer error messages. Planning updates beforehand would also help avoid breaking existing features.
- We should stop making large untested changes and avoid replacing working code with temporary fixes. We also need to stop fixing multiple issues at once without verifying each step.

