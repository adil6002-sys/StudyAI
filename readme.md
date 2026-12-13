# Jyothi Sai Teja
## StudyAI Project — Individual Contribution

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT

**Semester:** 5th Semester

**Project:** STUDY AI PROJECT

**Team Member:** Jyothi Sai Teja

**Assigned Tasks:**
- 4.5
- 4.6
- 5.1

# StudyAI — Individual Contribution: Jyothi Sai Teja

**Project:** StudyAI — AI-Powered Personalized Learning and Assessment Platform  
**Contribution branch:** `contribution/sai-teja`  
**Role:** Team Member

## 1. Contribution overview

The frontend API client and shared context support integration; Firebase initialization supports authentication. Do not place actual environment files or credentials in this package.

This folder contains a focused copy of the source files most relevant to the assigned tasks, together with this guide. The integrated application remains the canonical version in the team's `main` branch.

## 2. Assigned SkillWallet tasks

| Task ID | Task | What the task covers |
|---|---|---|
| `4.5` | Develop Performance Analytics Dashboard and Responsive UI | Display learning progress, quiz history, performance indicators and dashboard visualizations. |
| `4.6` | Integrate Frontend with Backend Services | Configure frontend API requests and connect application state to backend responses. |
| `5.1` | Prepare Application for Deployment | Prepare frontend configuration for deployment and document environment configuration without exposing secrets. |

## 3. Source-code files included

| File | Explanation |
|---|---|
| `frontend/src/pages/Dashboard.jsx` | Dashboard statistics, quiz performance and topic-level progress display. |
| `frontend/src/utils/api.js` | Axios API client and authentication-token request handling. |
| `frontend/src/firebase.js` | Initializes the Firebase client used by the frontend. |
| `frontend/src/context/AppContext.jsx` | Shares user, material and generated-content state across pages. |
| `frontend/src/App.css` | Application-level component styling. |
| `frontend/src/index.css` | Global styles, design tokens and responsive presentation. |

## 4. How the related code fits together

StudyAI uses a React/Vite frontend to present learning workflows. Frontend requests are sent to the Flask backend through the configured API client. The backend uses Groq for AI-generated learning content and Firebase/Firestore for persistence, with the local JSON fallback implemented in the storage service.

The short `Contribution guide` comment at the top of copied source files explains the purpose of that file in this contribution package. These comments do not change program behavior.

## 5. Technologies relevant to this contribution

- React
- JavaScript
- Axios
- Firebase Web SDK
- Chart.js
- CSS

## 6. Running the integrated project

The contribution folder is a focused code reference, not a standalone deployment. To run the complete application, use the root project structure:

### Backend — PowerShell terminal
```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

### Frontend — second terminal
```powershell
cd frontend
npm install
npm run dev
```

Configure the required environment variables locally before running. Never copy real credentials into this ZIP or commit them to GitHub.

## 7. Testing and completion record

Document only work that was actually performed by the contributor. For each test, record:
- Feature or endpoint tested.
- Input or test condition.
- Expected behavior.
- Actual result.
- Defect found and resolution, if any.
- Date and related Git commit, if available.

Do not describe a suggested test as passed unless it was actually run. The supplied `backend/test_groq.py` is a Groq connectivity check, not a complete automated test suite.

## 8. Security and files intentionally excluded

The package intentionally excludes `.env` files, Firebase service-account JSON files, API keys, passwords, access tokens, `local_db.json`, `node_modules`, Python virtual environments, and generated build folders. Add only safe placeholder configuration examples when needed.

## 9. Individual contribution and attribution

This package maps the assigned tasks to relevant files from the supplied integrated project snapshot. A file's presence in this folder is not proof that one person independently authored every line. Each contributor should describe the changes they personally made and use their own Git commits as evidence of authorship.

---

*StudyAI — Individual Contribution Package*
