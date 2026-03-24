# 🏥 Patient Registration System

A full-stack Java web application for managing patients and appointments.

## Tech Stack
- **Backend**: Core Java + JDBC + Apache Tomcat (Servlets)
- **Database**: Oracle SQL
- **Frontend**: HTML5, CSS3, Vanilla JavaScript

## Project Structure
```
PatientRegistrationSystem/
├── src/main/
│   ├── java/com/hospital/
│   │   ├── model/          → Patient.java, Appointment.java
│   │   ├── dao/            → PatientDAO.java, AppointmentDAO.java
│   │   ├── servlet/        → PatientServlet.java, AppointmentServlet.java, DashboardServlet.java
│   │   └── util/           → DBConnection.java
│   └── webapp/
│       ├── WEB-INF/        → web.xml
│       ├── css/            → style.css
│       ├── js/             → app.js
│       └── index.html
├── database_schema.sql     → Run this in Oracle SQL first!
└── pom.xml
```

## Setup Instructions

### Step 1 — Database Setup
1. Open Oracle SQL*Plus or SQL Developer
2. Run `database_schema.sql` to create tables + sample data

### Step 2 — Configure DB Connection
Edit `DBConnection.java`:
```java
private static final String URL = "jdbc:oracle:thin:@localhost:1521:XE";
private static final String USERNAME = "your_username";
private static final String PASSWORD = "your_password";
```

### Step 3 — Add Oracle JDBC Driver
- Download `ojdbc8.jar` from Oracle
- Add to `WEB-INF/lib/` folder

### Step 4 — Build & Deploy
```bash
mvn clean package
# Copy PatientRegistrationSystem.war to Tomcat's webapps/ folder
```

### Step 5 — Run
- Start Tomcat
- Open: http://localhost:8080/PatientRegistrationSystem/

## Features
- ✅ Register patients with full details
- ✅ View & search all patients
- ✅ Book appointments with doctors
- ✅ Manage appointment status
- ✅ Dashboard with live stats
- ✅ Delete patients
- ✅ Responsive design
