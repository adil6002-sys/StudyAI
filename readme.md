# StudyAI — Individual Contribution: Jyothi Sai Teja

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT  
**Semester:** 5TH SEMESTER  
**Project:** STUDY AI PROJECT  
**Team Member:** Jyothi Sai Teja  
**Role:** Team Member  
**GitHub Branch:** `Jyothi-Sai-Teja`

## 1. Contribution overview

This folder contains the source files associated with the tasks allocated to Jyothi Sai Teja. The file descriptions below explain the purpose of each included file within the integrated StudyAI application. The folder is organized as a focused contribution package; files that are shared by multiple application features may also be present in other members' folders.

## 2. Assigned tasks

| Task ID | Task title | Scope |
|---|---|---|
| **4.5** | **Develop Dashboard and Progress Visualization** | Covers the dashboard presentation of learning activity, quiz performance and progress information. |
| **4.6** | **Implement Firebase Authentication and User Management** | Covers frontend Firebase initialization and the authentication-aware client setup used by the application. |
| **5.1** | **Implement API Integration and Frontend-Backend Communication** | Covers the shared API client and application context used to attach authentication information and share user/application state. |

## 3. Source-code files included

| File | Purpose and functionality |
|---|---|
| `frontend/src/firebase.js` | Initializes the Firebase client application and exports the authentication and Firestore services used by the frontend. |
| `frontend/src/utils/api.js` | Creates the Axios API client, configures the backend base URL and attaches the signed-in user's Firebase ID token to requests. |
| `frontend/src/context/AppContext.jsx` | Maintains shared user, material and generated-content state and coordinates application data refresh behavior. |
| `frontend/src/pages/Dashboard.jsx` | Displays dashboard statistics, quiz performance visualizations and topic-level progress information. |
| `frontend/src/App.css` | Defines application-level layout and component styling used across the frontend. |
| `frontend/src/index.css` | Defines global styles, typography, base element behavior and shared visual foundations. |

## 4. Implementation context

StudyAI is a web-based AI study companion. Its React frontend provides the learner-facing pages and interactions. The Flask backend exposes API endpoints for application operations. The AI-generation service supplies learning content, while Firebase/Firestore provides application data storage. The files in this folder connect to the relevant parts of that overall application according to the assigned task areas.

## 5. Technologies used in the related implementation

- React
- Firebase Authentication
- Cloud Firestore
- Axios
- Chart.js
- react-chartjs-2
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
