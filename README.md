Smart School Monitoring and Educational Analytics Platform for Nammadhu Palli Fellowship

Problem Statement :

The Nammadhu Palli Fellowship places fellows in many different schools, but today their activities, school information and progress updates are scattered across separate forms, messages and spreadsheets. Fellowship coordinators and administrators cannot easily see what each fellow has done, which schools are progressing well, and which schools need urgent attention. Reports are prepared by hand, so they are slow, inconsistent and often outdated by the time they are reviewed. As a result, decisions about support, training and resources are made without reliable, current data, and struggling schools may be noticed too late.

Description :

This project is a centralized web-based application that monitors, manages and analyzes the activities and performance of fellows working across different schools. It gives the fellowship one unified system for collecting school-related information, recording daily activities, tracking fellowship progress and generating data-driven reports.

Fellows log in and submit their daily activity details and progress reports through the application. Administrators use an interactive dashboard to monitor school-wise performance and evaluate overall fellowship progress. The platform applies data analytics to the submitted records to identify performance trends, track task completion, highlight schools that require attention, and produce clear insights that support better decision-making.

Key Features :

- Role-based login for fellows and administrators
- School profile management to store and update school-related information
- Daily activity submission form for fellows
- Progress report submission and tracking for each fellow
- Task completion tracking with status per fellow and per school
- Administrator dashboard with school-wise performance charts
- Trend analysis to show performance changes over time
- Automatic highlighting of schools that need attention
- Downloadable reports for fellowship review

Technologies Used :

Component	Recommended tool
Frontend	HTML, CSS, JavaScript, React.js
Backend	Node.js, Express.js
Database	MongoDB
Authentication	Firebase Authentication
AI Integration	Gemini API
Data Analytics	Chart.js
Textbook Search	MongoDB Atlas Vector Search
Version Control	Git and GitHub


 Tools Used :

- Visual Studio Code
- Git and GitHub
- Postman (API testing)
- Figma (UI design)
- Google Sheets (project tracking)

Team Members:

| Name | Roll Number | Role |
|------|-------------|------|
| Vishnuvarthan V |7376252AD373 | Team lead, backend |
| Harini Devi S | 7376252AD178 | Frontend |
| Sri Sabarigiri M | 7376252AD341 | Database, analytics |
| Ruban Sri S | 7376252AD296 | Dashboard and reports |
| Ezhilan A P | 7376251CS180 | Testing, integration |
| Fathima S | 7376251EC115 | UI design, documentation |

---
 Repository Structure :

```text
namma-ai-monitor/
├── README.md
├── docs/
│   └── NAMMA_PALLI_PROJECT_REPORT.pdf
├── datasets/
│   └── Project datasets
├── hardware/
│   └── Circuit diagrams and simulation files
└── prototype final.html
```

 Hardware Implementation :

The attendance management prototype uses ESP32 and RFID technology to identify students and teachers.

 Hardware Components :
- ESP32 DevKit V1
- RFID RC522 Reader
- RFID Cards
- RTC Module
- OLED Display
- MicroSD Card Module
- Buzzer
- Green and Red LEDs

 Attendance Workflow :
1. Scan the RFID card.
2. Read the unique RFID UID.
3. Match the UID with the registered student or teacher.
4. Retrieve date and time using the RTC module.
5. Check for duplicate attendance.
6. Store attendance records in the MicroSD card.
7. Provide feedback through the buzzer and LEDs.

 Simulation :
The hardware attendance workflow was designed and tested using Wokwi Simulator.

 Dataset Documentation :

The `datasets/` directory contains the sample datasets used for student, teacher, management, and attendance management.

 Project Documentation :

The complete project report covering Phase 1 and Phase 2 is available in the `docs/` directory.

 Project Status :
 
**Completed Phases:**
- Phase 1 – AI-Powered Learning and Educational Monitoring.
- Phase 2 – RFID-Based Student and Teacher Attendance Management.

---

## Team EduVision

**Institution:** Bannari Amman Institute of Technology

**Academic Year:** 2026–2027

