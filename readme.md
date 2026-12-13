# StudyAI — Individual Contribution: Gunashekar K

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT  
**Semester:** 5TH SEMESTER  
**Project:** STUDY AI PROJECT  
**Team Member:** Gunashekar K 
**Role:** Team Member  
**GitHub Branch:** `Gunashekar K`

## 1. Contribution overview

This folder contains the source files associated with the tasks allocated to Gunashekhar. The file descriptions below explain the purpose of each included file within the integrated StudyAI application. The folder is organized as a focused contribution package; files that are shared by multiple application features may also be present in other members' folders.

## 2. Assigned tasks

| Task ID | Task title | Scope |
|---|---|---|
| **5.2** | **Implement Dashboard and Learning Progress Features** | Covers dashboard and shared-state areas included in this contributor's allocated source-file set. |
| **5.3** | **Implement Backend Data Persistence and Integration** | Covers the Firebase/Firestore storage service and its data persistence helpers. |
| **5.4** | **Perform Integration Support and Feature Verification** | Covers the supplied Groq connectivity utility and the related application areas included in this contribution package. |

## 3. Source-code files included

| File | Purpose and functionality |
|---|---|
| `backend/firebase_service.py` | Contains Firebase/Firestore initialization and data persistence helpers used by the backend. |
| `backend/test_groq.py` | Provides a small Groq connectivity check by requesting a short AI response and printing the result or encountered error. |
| `frontend/src/context/AppContext.jsx` | Contains shared application state used by the upload, quiz, schedule and dashboard pages included in this folder. |
| `frontend/src/pages/Dashboard.jsx` | Displays learning and quiz progress information through dashboard statistics and charts. |
| `frontend/src/pages/Upload.jsx` | Contains the study-material upload workflow interface. |
| `frontend/src/pages/Quiz.jsx` | Contains the quiz interaction and submission interface. |
| `frontend/src/pages/Schedule.jsx` | Contains the study schedule display and task completion interactions. |
| `frontend/src/index.css` | Defines the global styling foundation for the frontend. |

## 4. Implementation context

StudyAI is a web-based AI study companion. Its React frontend provides the learner-facing pages and interactions. The Flask backend exposes API endpoints for application operations. The AI-generation service supplies learning content, while Firebase/Firestore provides application data storage. The files in this folder connect to the relevant parts of that overall application according to the assigned task areas.

## 5. Technologies used in the related implementation

- Python
- Firebase Admin SDK
- Cloud Firestore
- Groq SDK
- React
- JavaScript
- Chart.js
- CSS

## 6. Running the integrated application

These contribution files are intended to be used as part of the complete StudyAI project. To run the integrated application, use the project-level backend and frontend directories.

**Backend (PowerShell):**

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

**Frontend (a separate terminal):**

```powershell
cd frontend
npm install
npm run dev
```

Configure the environment variables and Firebase credentials required by the project in the local environment. Do not add real credentials, API keys or passwords to the repository.

## 7. Configuration and security

The contribution package does not include private environment files, Firebase service-account credentials, API keys, passwords, access tokens, local user databases, installed dependency folders, Python virtual environments or generated build output. These items must remain in the appropriate local or hosting environment and should not be committed to GitHub.

---

**StudyAI — Individual Contribution**
