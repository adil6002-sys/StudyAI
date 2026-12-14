# StudyAI — Individual Work Documentation

**Institution:** BALLARI INSTITUTE OF TECHNOLOGY AND MANAGEMENT  
**Semester:** 5TH SEMESTER  
**Project:** STUDY AI PROJECT  
**Team Member:** Anusha S.K  
**GitHub Branch:** `Anusha-SK`

## My contribution to StudyAI

In this project, I contributed to the development of StudyAI, a web-based AI study companion and assessment platform. The work documented below follows the task allocation for my role. Each section explains the problem addressed, the implementation approach and how that work connects to the complete application.

The descriptions are written around the actual project structure and the source files included with this contribution. Where a task involved planning, deployment configuration or integration rather than one standalone source file, the explanation describes that work in the context of the implemented system.

## Task 3.1 — Develop Flask REST API Endpoints

I worked on the Flask API layer that connects the React application to the server-side StudyAI features. The Flask application is initialized with CORS support so requests from the separately hosted frontend can reach it. The routes are organized around the main student operations: checking backend health, uploading study material, generating summaries, generating and retrieving flashcards, generating quizzes, submitting quiz answers, creating a study schedule, retrieving progress and deleting an account.

Each route receives the relevant request data, calls the appropriate service or storage function and returns a JSON response. For example, the upload route receives a multipart form request, extracts the submitted content and saves a material record. The summary and flashcard routes load the requested material and pass its content to the AI-generation functions. Quiz routes create a quiz record and later retrieve it for evaluation. The progress route gathers the user's saved learning records and prepares the information needed by the dashboard.

This API layer keeps the browser separate from Python implementation details. The frontend only needs to know the endpoint, the expected request fields and the JSON response; the Flask application coordinates the underlying AI, file-processing and storage operations.

**Related implementation and project artefacts:** backend/app.py — Flask initialization and /api routes.

## Task 3.2 — Integrate Groq AI Service

I worked on separating AI generation from the Flask route handlers by placing the Groq integration in a dedicated service module. The service reads its API key from the backend environment and configures the model used by the application. The Flask routes call specific functions for summaries, flashcards, quizzes and study schedules instead of building separate AI requests inside every endpoint.

The service prepares a prompt for each learning task. A summary prompt asks the model to organize the supplied material into a concise explanation. The flashcard function asks for question-and-answer pairs and uses the requested card count. The quiz function varies its instructions according to the selected quiz format, while the schedule function asks for a day-by-day plan. Keeping these prompts in one module makes it easier to maintain consistent output expectations across the application.

The AI response is not treated as trusted application data automatically. The service includes response extraction and JSON handling so structured outputs can be converted into data that the frontend and storage layer can use. The model name and generation settings are configured in the service, which also centralizes the interaction with the external AI provider. The API key remains on the backend and is not exposed in React code.

**Related implementation and project artefacts:** backend/groq_service.py — generate_ai_response(), truncate_content(), extract_json(), generate_summary(), generate_flashcards(), generate_quiz() and generate_study_schedule().

## Task 3.3 — Implement Firebase and Local Storage Integration

I worked on the backend storage layer so that the application features could save and retrieve records without each API route needing to know the details of the database. The Firebase service initializes the Firebase Admin SDK and attempts to connect to Firestore using the configured service-account credentials. When Firestore is available, the service uses it for persistent records. A local JSON file is also supported as a fallback for local development.

The storage module provides shared operations for saving a record, retrieving a record by ID, listing records for a user, updating a record and deleting a user's records. The application uses separate collections for data such as materials, summaries, flashcards and quizzes. Records carry a user ID so that retrieval and deletion can be scoped to the signed-in account.

This design keeps database operations in one place. The Flask routes call the storage helpers and do not need to duplicate Firestore document handling or JSON-file logic. The local fallback is useful for development, but it should not be mistaken for durable production storage on a hosting filesystem that may be temporary.

**Related implementation and project artefacts:** backend/firebase_service.py — Firebase initialization, local JSON fallback, save_data(), get_data(), get_all_data(), update_data() and delete_user_data().

## Task 3.4 — Implement Backend Validation and Error Handling

I worked on the checks that protect the backend when it receives incomplete, invalid or unauthorized requests. Protected API routes use a shared authentication decorator. It reads the Bearer token from the Authorization header, verifies the Firebase ID token and stores the verified UID on the Flask request context. If the token is missing, invalid or expired, the request is rejected before the protected operation continues.

The backend also checks ownership before returning a saved material or quiz. The helper used for this purpose retrieves the requested record and compares its user ID with the authenticated UID. This prevents a user from requesting another user's material simply by supplying a different record ID. Upload handling checks the supported file types, required subject, minimum text length and maximum request size. Quiz generation validates the quiz format and question count before asking the AI service to create questions.

The route handlers return JSON error messages with appropriate HTTP status codes for common failures, such as missing authentication, unsupported formats, missing records and invalid options. Exceptions from processing, AI generation or storage are caught and returned as controlled error responses. These checks make the API more predictable for the frontend and reduce the risk of exposing data across accounts.

**Related implementation and project artefacts:** backend/app.py — require_auth(), get_owned_data(), extract_text(), request validation and route-level exception handling.

## How my work fits into the complete application

My assigned tasks form part of a shared application. The frontend, backend, AI service, authentication and storage components depend on one another, so the result of each task is intended to work with the corresponding modules developed by the other team members. The source files in this contribution folder should therefore be understood as the files related to my assigned responsibilities, not as a separate standalone version of StudyAI.

## Technologies used in my task areas

Python, Flask, Flask-CORS, Groq Python SDK, Firebase Admin SDK, Cloud Firestore, PyPDF2 and python-docx.

## Running the integrated project

The contribution files are intended to be used with the complete StudyAI project. For local execution, install the backend requirements and run the Flask application from the `backend` directory. In a separate terminal, install the frontend packages and run the Vite development server from the `frontend` directory. Configure the required environment variables and Firebase credentials locally before starting the services.

Private credentials, API keys, service-account files and local environment files must remain outside the public repository.
