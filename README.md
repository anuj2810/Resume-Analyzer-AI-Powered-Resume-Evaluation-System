# Resume Analyzer - AI-Powered Resume Evaluation System

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Java](https://img.shields.io/badge/Java-21-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.5-green.svg)
![React](https://img.shields.io/badge/React-19-blue.svg)

## 🚀 Overview

**Resume Analyzer** is a sophisticated, AI-driven application designed to revolutionize the recruitment process. By leveraging the power of **Google Gemini AI**, this system provides instant, detailed evaluations of resumes, extracting key skills, analyzing structure, and offering actionable improvement suggestions to maximize ATS (Applicant Tracking System) compatibility.

This project represents a modern full-stack implementation, combining a robust Spring Boot backend with a dynamic React frontend, delivering a seamless and responsive user experience.

## ✨ Key Features

- **AI-Powered Analysis**: Utilizes Google Gemini AI for deep semantic understanding of resume content.
- **ATS Compatibility Scoring**: Evaluates resumes against common ATS algorithms to ensure high visibility.
- **Skill Extraction**: Automatically identifies and categorizes technical and soft skills.
- **Detailed Reporting**: Generates comprehensive PDF reports with strengths, weaknesses, and improvement areas.
- **Secure Authentication**: Integrated email verification and secure password management via Brevo.
- **Modern UI/UX**: Clean, responsive interface built with React and Vite, featuring intuitive navigation with a global home link.

## 🛠️ Tech Stack

### Backend
- **Framework**: Java Spring Boot 3.5.5
- **Database**: MySQL (Hibernate/JPA)
- **AI Integration**: Google GenAI (Gemini)
- **Security**: Spring Security, OAuth2, JWT
- **Build Tool**: Maven

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: CSS Modules
- **HTTP Client**: Fetch API

## 🔧 Installation & Setup

### Prerequisites
- **Java Development Kit (JDK) 21** or later
- **Node.js** (v18+) and **npm**
- **MySQL Server**

### 1. Clone the Repository
```bash
git clone https://github.com/aryan07mzp/Resume-Analyzer.git
cd Resume-Analyzer
```

### 2. Configure Environment
Update `src/main/resources/application.properties` with your credentials:

```properties
# Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/resume_db
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD

# Google Gemini AI API Key
genKey=YOUR_GEMINI_API_KEY

# Brevo Mail API Key
apiKey=YOUR_BREVO_API_KEY

# Google OAuth Credentials
spring.security.oauth2.client.registration.google.client-id=YOUR_GCP_ID
spring.security.oauth2.client.registration.google.client-secret=YOUR_GCP_SECRET
```

### 3. Build the Application
The frontend is automatically bundled with the backend during the Maven build process.

```bash
# Build the frontend
cd "frontend src"
npm install
npm run build
cd ..

# Build the backend (and package frontend)
./mvnw clean package -DskipTests
```

### 4. Run the Application
```bash
java -jar target/Resume-analyser-1.0.0.jar
```

Access the application at `http://localhost:8080`.

## 📜 Future Roadmap
- [ ] Integration with LinkedIn API for profile syncing.
- [ ] Multi-format resume support (DOCX, TXT).
- [ ] Employer dashboard for bulk resume screening.

## 👨‍💻 Author

**Aryan**
*Senior Software Architect & Full-Stack Developer*

An experienced developer passionate about building scalable, AI-integrated solutions.

---
*Developed for educational and professional demonstration purposes.*
