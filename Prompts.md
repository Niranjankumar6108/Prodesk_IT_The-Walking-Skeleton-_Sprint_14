# Prompts – Sprint 14: The Walking Skeleton
## Track B: Full-Stack Authentication MVP

**Developer:** Niranjan Kumar  
**Repository:** [Prodesk_IT_The-Walking-Skeleton-_Sprint_14](https://github.com/Niranjankumar6108/Prodesk_IT_The-Walking-Skeleton-_Sprint_14)

This document records reusable AI prompts for planning, implementing, understanding, debugging, and documenting the authentication MVP. Prompts are organized around the features present in this repository.

---

## 1. Requirements and Architecture

### Prompt 1 – Understand the sprint
> Explain the goals and deliverables of a Track B full-stack authentication walking skeleton. Break the work into small milestones and distinguish required authentication functionality from future enhancements.

### Prompt 2 – Plan the architecture
> Design a minimal full-stack authentication application using React, Vite, React Router DOM, Node.js, Express, MongoDB, Mongoose, bcryptjs, and JWT. Explain the request flow between frontend, backend, database, and protected routes.

### Prompt 3 – Review the folder structure
> Propose a clear beginner-friendly folder structure for this application, separating Express middleware, Mongoose models, API routes, and React frontend files. Keep the implementation small and avoid adding unnecessary frameworks.

---

## 2. Backend Development

### Prompt 4 – Express server
> Create an Express server using dotenv, cors, and express.json. Add a health endpoint, mount authentication routes under `/api/auth` and protected task routes under `/api/tasks`, connect to MongoDB using Mongoose, and validate required environment variables before listening.

### Prompt 5 – User model
> Create a Mongoose User model with name, email, and password fields. Trim and validate the name, normalize and uniquely index the email, exclude the password from normal query results, and enable timestamps.

### Prompt 6 – Registration API
> Implement `POST /api/auth/register`. Validate name, email, and password; require a password of at least eight characters; normalize the email; reject duplicate accounts; hash the password with bcryptjs; save the user; and return a JWT plus public user details without returning the password.

### Prompt 7 – Login API
> Implement `POST /api/auth/login`. Find the account by normalized email, compare the submitted password with the bcrypt hash, return 401 for invalid credentials, and return a signed JWT and public user details after successful authentication.

### Prompt 8 – JWT middleware
> Write Express middleware that reads the Authorization header, requires the Bearer scheme, verifies the JWT using an environment-based secret, attaches the verified payload to the request, and returns 401 for missing, invalid, or expired tokens.

### Prompt 9 – Current-user endpoint
> Implement `GET /api/auth/me` as a protected endpoint. Use the authenticated user ID from the verified JWT to load the user and return only public profile fields.

### Prompt 10 – Protected sample route
> Implement `GET /api/tasks` using the JWT authentication middleware. Return a small sample task payload only after authentication succeeds. Clearly document that this is a protected-route demonstration, not full task CRUD.

---

## 3. Frontend Development

### Prompt 11 – React application structure
> Build a React application with Vite and React Router DOM. Include login, registration, and dashboard routes, and redirect the root route according to whether a token is present.

### Prompt 12 – Authentication forms
> Create reusable login and registration form behavior. Validate required fields in the browser, submit JSON to the matching `/api/auth` endpoint, show API errors, and disable the submit button while a request is in progress.

### Prompt 13 – API helper
> Create a reusable frontend API helper that reads the backend base URL from `VITE_API_URL`, attaches a Bearer token when available, parses JSON responses safely, and handles unsuccessful HTTP responses.

### Prompt 14 – Persist the session
> After successful registration or login, store the JWT and public user information in localStorage. Explain the security trade-offs of localStorage and do not store the user's plain-text password.

### Prompt 15 – Dashboard verification
> Implement a dashboard that calls `GET /api/auth/me` when it loads, displays the authenticated user's public profile, handles an invalid session, and redirects to the login page when authentication fails.

### Prompt 16 – Logout
> Implement logout by removing the token and user information from localStorage and redirecting the browser to the login page.

### Prompt 17 – Styling
> Style the login, registration, and dashboard screens with simple responsive CSS. Keep form labels readable, inputs accessible, and error messages clearly visible.

---

## 4. Environment and Integration

### Prompt 18 – Environment configuration
> Explain how to configure `backend/.env` with PORT, MONGO_URI, JWT_SECRET, JWT_EXPIRES_IN, and CLIENT_URL. Explain how to configure `frontend/.env` with VITE_API_URL. Never expose real secrets in source code or commit them to Git.

### Prompt 19 – Connect frontend and backend
> Help connect the Vite frontend to the Express API. Check the frontend API base URL, backend port, CORS origin, request content type, and Authorization header. Diagnose the issue without replacing working code unnecessarily.

### Prompt 20 – MongoDB troubleshooting
> Troubleshoot a Mongoose connection failure. Check the connection string, database credentials, network access rules, environment-variable loading, and server startup logs. Do not ask me to publish database credentials.

---

## 5. Testing and Debugging

### Prompt 21 – API test plan
> Prepare API test cases for the health check, registration, login, current-user endpoint, and protected task endpoint. Include expected status codes and example request bodies, without claiming a test passed unless its result is provided.

### Prompt 22 – Authentication edge cases
> Review how the API handles missing fields, short passwords, duplicate emails, incorrect credentials, missing Bearer tokens, invalid JWTs, and expired JWTs. Identify gaps and suggest minimal fixes.

### Prompt 23 – Password storage review
> Inspect the registration flow and Mongoose User model. Verify that passwords are hashed before saving and excluded from ordinary query results. Explain how to confirm this safely in the database without exposing a real password.

### Prompt 24 – Frontend session review
> Review the login, registration, dashboard, and logout flow. Check token persistence, current-user verification, error handling, redirects, and behavior after a 401 response.

### Prompt 25 – Code review
> Review this project as a beginner-friendly full-stack authentication MVP. Identify security, reliability, accessibility, and maintainability issues. Separate confirmed issues from optional improvements and avoid changing unrelated working features.

---

## 6. Documentation and GitHub

### Prompt 26 – README documentation
> Write a README for the actual project files. Document only implemented features and real API routes. Include the project overview, stack, folder structure, environment variables, local setup, API reference, authentication flow, security limitations, and a verification checklist.

### Prompt 27 – Development prompts documentation
> Create a Prompts.md file that records prompts for planning, backend implementation, frontend implementation, integration, testing, debugging, and documentation. Keep the prompts aligned with the existing codebase.

### Prompt 28 – GitHub publishing
> Give PowerShell commands to initialize a Git repository, configure the commit author, add project files, create an initial commit, set the main branch, connect the intended GitHub remote, and push. Explain how to check the remote and avoid committing `.env`, credentials, or node_modules.

---

## 7. Suggested Development Workflow

1. Read the sprint requirements and define the minimum working scope.
2. Create the backend and frontend project structure.
3. Configure environment variables and MongoDB connectivity.
4. Implement the User model and registration/login APIs.
5. Add JWT generation and protected-route middleware.
6. Implement the React authentication forms and dashboard.
7. Connect frontend requests to backend endpoints.
8. Test successful and unsuccessful authentication scenarios.
9. Review secret handling and session limitations.
10. Update README.md and Prompts.md to match the actual implementation.
11. Commit the project and push it to the intended GitHub repository.

---

## 8. Responsible Use of AI Assistance

- Provide the relevant source file and error message when asking for debugging help.
- Ask for explanations before applying changes you do not understand.
- Verify generated code locally.
- Do not share passwords, JWT secrets, MongoDB credentials, or private tokens.
- Do not describe a feature as completed until it exists in the code and has been tested.
- Keep documentation consistent with the current repository.
