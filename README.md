# 🎓 UNIverse

A comprehensive University Management System built with Spring Boot and Angular. UNIverse streamlines academic operations by providing a unified platform for students, faculty, and administrators.

## Demo Video

> **Note**: If the video below does not play, you can [download/watch it directly here](assets/demo_video/Demo_video_UNIverse.mp4).

<video width="100%" controls>
  <source src="assets/demo_video/Demo_video_UNIverse.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Features

### For Students
- View enrolled courses and materials
- Submit assignments and track deadlines
- Access grades and academic progress
- Receive announcements and event notifications

### For Faculty (Doctors & TAs)
- Manage assigned courses
- Create and grade assignments
- Upload lecture materials
- Post announcements

### For Supervisors
- Coordinate courses across departments
- Manage faculty assignments
- View system performance metrics
- Oversee department operations

## Screenshots

### Authentication

<p align="center">
  <img src="assets/ui/auth/01_login.png" width="45%" alt="Login">
  <img src="assets/ui/auth/02_choose_account.png" width="45%" alt="Choose Account Type">
</p>

<details>
<summary><b>Sign-up flows</b> (click to expand)</summary>

**Student**

<p align="center">
  <img src="assets/ui/auth/03_student_sign_up_1.png" width="24%" alt="Student Sign Up 1">
  <img src="assets/ui/auth/04_student_sign_up_2.png" width="24%" alt="Student Sign Up 2">
  <img src="assets/ui/auth/05_student_sign_up_3.png" width="24%" alt="Student Sign Up 3">
  <img src="assets/ui/auth/06_student_sign_up_4.png" width="24%" alt="Student Sign Up 4">
</p>

**Doctor**

<p align="center">
  <img src="assets/ui/auth/07_doctor_sign_up_1.png" width="32%" alt="Doctor Sign Up 1">
  <img src="assets/ui/auth/08_doctor_sign_up_2.png" width="32%" alt="Doctor Sign Up 2">
  <img src="assets/ui/auth/09_doctor_sign_up_3.png" width="32%" alt="Doctor Sign Up 3">
</p>

**Supervisor**

<p align="center">
  <img src="assets/ui/auth/10_supervisor_sign_up_1.png" width="19%" alt="Supervisor Sign Up 1">
  <img src="assets/ui/auth/11_supervisor_sign_up_2.png" width="19%" alt="Supervisor Sign Up 2">
  <img src="assets/ui/auth/12_supervisor_sign_up_3.png" width="19%" alt="Supervisor Sign Up 3">
  <img src="assets/ui/auth/13_supervisor_sign_up_4.png" width="19%" alt="Supervisor Sign Up 4">
  <img src="assets/ui/auth/14_supervisor_sign_up_5.png" width="19%" alt="Supervisor Sign Up 5">
</p>

</details>

### Student

<p align="center">
  <img src="assets/ui/roles/student/01_student_dashboard.png" width="45%" alt="Student Dashboard">
  <img src="assets/ui/roles/student/02_student_courses.png" width="45%" alt="Student Courses">
  <img src="assets/ui/roles/student/03_course_materials.png" width="45%" alt="Course Materials">
  <img src="assets/ui/roles/student/04_assignments.png" width="45%" alt="Assignments">
  <img src="assets/ui/roles/student/05_grades.png" width="45%" alt="Grades">
  <img src="assets/ui/roles/student/06_announcements.png" width="45%" alt="Announcements">
  <img src="assets/ui/roles/student/07_student_profile.png" width="45%" alt="Student Profile">
</p>

### Doctor

<p align="center">
  <img src="assets/ui/roles/doctor/01_doctor_dashboard.png" width="45%" alt="Doctor Dashboard">
  <img src="assets/ui/roles/doctor/02_doctor_courses.png" width="45%" alt="Doctor Courses">
  <img src="assets/ui/roles/doctor/03_manage_materials.png" width="45%" alt="Manage Materials">
  <img src="assets/ui/roles/doctor/04_manage_assignments.png" width="45%" alt="Manage Assignments">
  <img src="assets/ui/roles/doctor/05_grade_submissions.png" width="45%" alt="Grade Submissions">
  <img src="assets/ui/roles/doctor/06_doctor_profile.png" width="45%" alt="Doctor Profile">
</p>

### Supervisor

<p align="center">
  <img src="assets/ui/roles/supervisor/01_supervisor_dashboard.png" width="45%" alt="Supervisor Dashboard">
  <img src="assets/ui/roles/supervisor/02_manage_faculty.png" width="45%" alt="Manage Faculty">
  <img src="assets/ui/roles/supervisor/03_manage_courses.png" width="45%" alt="Manage Courses">
  <img src="assets/ui/roles/supervisor/04_performance_metrics.png" width="45%" alt="Performance Metrics">
</p>

## Tech Stack

### Backend
- **Java 17+** with **Spring Boot 3.x**
- **Spring Data JPA** for persistence
- **H2 Database** (development) / MySQL/PostgreSQL (production)
- **RESTful API** architecture

### Frontend
- **Angular 17+**
- **TypeScript**
- **Responsive design**

## Quick Start

### Prerequisites
- Java 17 or higher
- Maven 3.8+
- Node.js 18+ and npm

### Backend Setup
```bash
# Navigate to backend directory
cd backend

# Build the project
mvn clean install

# Run the application
mvn spring-boot:run
```

The API will be available at `http://localhost:8080/api`

### Frontend Setup
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
ng serve
```

The application will be available at `http://localhost:4200`

## API Endpoints

| Resource | Endpoint | Description |
|----------|----------|-------------|
| Students | `/api/students` | Student management |
| Courses | `/api/courses` | Course operations |
| Doctors | `/api/doctors` | Faculty management |
| TAs | `/api/teaching-assistants` | TA management |
| Supervisors | `/api/supervisors` | Admin operations |

## Database Console

Access the H2 database console at: `http://localhost:8080/api/h2-console`

## Project Structure

```
UNIverse/
├── backend/                 # Spring Boot application
│   ├── src/main/java/
│   │   ├── controller/      # REST controllers
│   │   ├── service/         # Business logic
│   │   ├── repository/      # Data access layer
│   │   ├── model/           # Entity classes
│   │   └── config/          # Configuration files
│   └── pom.xml
├── frontend/                # Angular application
│   ├── src/
│   │   ├── app/             # Components & services
│   │   └── assets/          # Static assets
│   └── package.json
└── README.md
```

## Documentation

- **[Backend Setup Guide](BACKEND_SETUP.md)** - Detailed backend configuration
- **[Implementation Summary](IMPLEMENTATION_SUMMARY.md)** - Technical documentation

---

⭐ **UNIverse** - Empowering Education Through Technology
