# StudyAI — Individual Contribution: Mohammed Adil

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT  
**Semester:** 5TH SEMESTER  
**Project:** STUDY AI PROJECT  
**Team Member:** Mohammed Adil  
**Role:** Team Lead  
**GitHub Branch:** `Mohammed-Adil`

## 1. Contribution overview

This folder contains the source files associated with the tasks allocated to Mohammed Adil. The file descriptions below explain the purpose of each included file within the integrated StudyAI application. The folder is organized as a focused contribution package; files that are shared by multiple application features may also be present in other members' folders.

## 2. Assigned tasks

| Task ID | Task title | Scope |
|---|---|---|
| **1.1** | **Analyse Project Requirements and Define System Scope** | Defines the purpose of StudyAI, its intended users, supported learning workflows, functional requirements and project boundaries. |
| **1.2** | **Select Technologies and Design System Architecture** | Describes the selected frontend, backend, AI service and data-storage technologies, and how the components communicate. |
| **1.3** | **Configure Development Environment and External Services** | Covers the project manifests and configuration files used to prepare frontend dependencies, backend dependencies, local development and hosting. |
| **5.5** | **Complete Final Validation and Project Demonstration** | Covers integration readiness, final project checks and preparation of the deployed application for demonstration. |

## 3. Source-code files included

| File | Purpose and functionality |
|---|---|
| `frontend/package.json` | Lists the React application dependencies and npm scripts used for development and production builds. |
| `frontend/index.html` | Provides the browser document shell and the root element into which the React application is mounted. |
| `frontend/vite.config.js` | Configures Vite and enables the React plugin during development and builds. |
| `frontend/vercel.json` | Defines the Vercel rewrite used so browser navigation to React client-side routes is served by the application. |
| `backend/requirements.txt` | Lists the Python packages required by the Flask backend and its integrations. |

## 4. Implementation context

StudyAI is a web-based AI study companion. Its React frontend provides the learner-facing pages and interactions. The Flask backend exposes API endpoints for application operations. The AI-generation service supplies learning content, while Firebase/Firestore provides application data storage. The files in this folder connect to the relevant parts of that overall application according to the assigned task areas.

## 5. Technologies used in the related implementation

- React
- Vite
- npm
- Python package management
- Flask
- Vercel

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
