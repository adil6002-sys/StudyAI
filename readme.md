# K Vikshith Sai
## StudyAI Project — Individual Contribution

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT

**Semester:** 5th Semester

**Project:** STUDY AI PROJECT

**Team Member:** K Vikshith Sai

**Assigned Tasks:**
- 4.1
- 4.2
- 4.3
- 4.4

# StudyAI — Individual Work Documentation

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT  
**Semester:** 5TH SEMESTER  
**Project:** STUDY AI PROJECT  
**Team Member:** K Vikshith Sai  
**GitHub Branch:** `K-Vikshith-Sai`

## My contribution to StudyAI

In this project, I contributed to the development of StudyAI, a web-based AI study companion and assessment platform. The work documented below follows the task allocation for my role. Each section explains the problem addressed, the implementation approach and how that work connects to the complete application.

The descriptions are written around the actual project structure and the source files included with this contribution. Where a task involved planning, deployment configuration or integration rather than one standalone source file, the explanation describes that work in the context of the implemented system.

## Task 4.1 — Develop React Application Structure and Navigation

I worked on the React application foundation that brings the StudyAI pages together. The main entry point creates the React root, enables BrowserRouter for client-side navigation and wraps the application with the shared AppProvider. This gives the pages access to the same application state while allowing the browser URL to represent the current page.

The App component defines the main routes for Home, Upload, Summary, Flashcards, Quiz, Schedule, Dashboard and Profile. It also separates public authentication pages from routes that require a signed-in user. The protected-route logic checks the authentication state and redirects a user who is not signed in to the login page. Public routes prevent an already authenticated user from unnecessarily returning to the login or signup screens.

This structure gives StudyAI one consistent navigation system. Each page can be opened through its route, while the shared layout and context remain available across the learning workflow. The wildcard route also provides a defined destination for an unknown URL rather than leaving the user on an unhandled page.

**Related implementation and project artefacts:** frontend/src/main.jsx; frontend/src/App.jsx.

## Task 4.2 — Develop Study Material and AI Content Pages

I worked on the shared application layout and the navigation elements students use to move between the learning features. MainLayout places the sidebar and profile menu around the active page content. The sidebar provides links to the major StudyAI sections, so the student can move from uploading material to summaries, flashcards, quizzes, schedules and the dashboard without returning to the home page each time.

The Home page acts as the entry point to the learning workflow and introduces the main actions available in StudyAI. The layout keeps the navigation in a consistent location while the page content changes through React Router's outlet. The profile menu provides access to the profile area and sign-out behavior through Firebase Authentication. This makes account navigation part of the application shell rather than something each page has to implement separately.

These components support the material and AI content pages by giving them a consistent place within the application. The detailed upload, summary and flashcard interactions are implemented in their respective feature pages; this task focuses on how students reach those pages and how the overall frontend is organized around them.

**Related implementation and project artefacts:** frontend/src/components/MainLayout.jsx; frontend/src/components/Sidebar.jsx; frontend/src/components/ProfileMenu.jsx; frontend/src/pages/Home.jsx; frontend/src/App.jsx.

## Task 4.3 — Develop Quiz and Adaptive Schedule Pages

I worked on the frontend route and page integration for the quiz and schedule portions of StudyAI. The application route table includes separate destinations for Quiz and Schedule, allowing each feature to maintain its own interface and state while remaining part of the same protected application. The navigation components make both destinations available from the common sidebar.

The quiz workflow is where a student works through questions generated from selected study material, chooses answers and submits them for evaluation. The schedule workflow presents the study plan as daily tasks that can be followed and marked as completed. These feature pages communicate with the backend through the shared API layer and use shared application state to stay connected to the currently selected material and the signed-in user.

The application structure keeps these learning activities consistent with the rest of StudyAI. A student can move from a quiz result to the schedule or dashboard without leaving the authenticated area of the application.

**Related implementation and project artefacts:** frontend/src/App.jsx; frontend/src/components/Sidebar.jsx; related Quiz and Schedule routes.

## Task 4.4 — Develop Quiz and Adaptive Schedule Pages — follow-up task

I handled the follow-up work recorded as Task 4.4 for the quiz and adaptive scheduling interfaces. The task-wise document identifies a numbering discrepancy in the source allocation: the displayed task title is associated with a repeated 4.3 label, while the row identifier for this document is 4.4. I have retained 4.4 as the task ID used in the individual allocation rather than silently renumbering it.

The purpose of this follow-up is to keep the quiz and schedule pages integrated with the shared application state and to present the results of the student's actions clearly. Quiz interaction needs to preserve the selected answers until submission and then make the evaluation result understandable. The schedule interface needs to present the generated daily plan in a readable way and keep task completion controls accessible. These page-level behaviors work alongside the common route and layout structure established for the frontend.

The contribution package contains the application routing, layout, sidebar, profile menu and Home page files for this member. The detailed quiz and schedule page implementations are included in the feature-page contribution set, so this README describes their integration role without claiming those page source files are in this folder.

**Related implementation and project artefacts:** frontend/src/App.jsx; frontend/src/components/MainLayout.jsx; frontend/src/components/Sidebar.jsx; frontend/src/components/ProfileMenu.jsx. Task 4.4 numbering note is preserved from the task-wise document.

## How my work fits into the complete application

My assigned tasks form part of a shared application. The frontend, backend, AI service, authentication and storage components depend on one another, so the result of each task is intended to work with the corresponding modules developed by the other team members. The source files in this contribution folder should therefore be understood as the files related to my assigned responsibilities, not as a separate standalone version of StudyAI.

## Technologies used in my task areas

React, JavaScript, React Router, React Context, Firebase Authentication and Vite.

## Running the integrated project

The contribution files are intended to be used with the complete StudyAI project. For local execution, install the backend requirements and run the Flask application from the `backend` directory. In a separate terminal, install the frontend packages and run the Vite development server from the `frontend` directory. Configure the required environment variables and Firebase credentials locally before starting the services.

Private credentials, API keys, service-account files and local environment files must remain outside the public repository.
