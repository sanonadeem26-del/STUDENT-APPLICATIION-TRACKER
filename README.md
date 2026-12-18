# 🎓 Student Application Tracker

**An AI-Powered Solution for All Your Requests, All Under One Platform!**

Student Application Tracker is a web-based platform designed to simplify and organize the process of managing student applications. It provides separate interfaces for students and teachers, allowing each user to access a dashboard relevant to their role.

The system aims to make application tracking more organized, accessible, and efficient through centralized application management.

## ✨ Features

### 👨‍🎓 Student Portal
- Dedicated student interface.
- Student dashboard for managing application-related activities.
- Centralized access to student application information.

### 👩‍🏫 Teacher Portal
- Dedicated teacher dashboard.
- Displays the authenticated teacher's information.
- Retrieves applications assigned to the logged-in teacher.
- Displays student names, application types, submission dates, and statuses.
- Shows total applications and pending application statistics.
- Organizes applications by submission date, with the latest appearing first.

### 🗄️ Database Integration
- Supabase integration for backend data storage.
- Relational database structure for students, teachers, and applications.
- Dashboard data retrieved dynamically from Supabase.
- Application records associated with their respective teachers and students.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Vite | Development server and build tool |
| CSS | Styling and responsive UI |
| Supabase | Database and backend services |

## 🗃️ Database Overview

The application uses Supabase as its database solution.

The main database entities include:

- **Students:** Stores student-related information.
- **Teachers:** Stores teacher-related information.
- **Applications:** Stores application records, including their assigned teacher, associated student, application type, submission date, and status.

Relationships between these tables allow teachers to retrieve applications assigned specifically to them.

## 🚀 Future Enhancements

The project can be extended with the following features:

- Student and teacher authentication and authorization.
- Student application submission and tracking.
- Teacher application review and response functionality.
- Application status updates and notifications.
- AI-powered writing assistant to help students prepare application requests.
- Enhanced role-based access control and database security using Supabase Row Level Security (RLS).

## 🎯 Project Objective

The primary objective of Student Application Tracker is to create a centralized platform that improves communication and simplifies application management between students and teachers.

By bringing application-related activities under one platform, the system aims to reduce manual coordination and provide a more structured workflow.

---

**Developed by:**  

© 2024-CE-84 × 2024-CE-61
