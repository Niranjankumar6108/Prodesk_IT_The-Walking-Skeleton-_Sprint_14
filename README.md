# Sprint 14 – The Walking Skeleton
## Track B: Full-Stack Authentication MVP

A full-stack authentication MVP built with React, Vite, Node.js, Express, MongoDB, Mongoose, bcryptjs, and JSON Web Tokens (JWT).

**Developer:** Niranjan Kumar  
**Repository:** [Prodesk_IT_The-Walking-Skeleton-_Sprint_14](https://github.com/Niranjankumar6108/Prodesk_IT_The-Walking-Skeleton-_Sprint_14)

---

## Project Overview

The Walking Skeleton is a minimal end-to-end application that demonstrates a working authentication flow across a React frontend and an Express backend. A user can create an account, sign in, receive a JWT, and access a dashboard and API endpoint that require authentication.

The backend stores user records in MongoDB. Passwords are hashed before storage, and protected endpoints validate a Bearer token before returning user-specific or protected data.

## Features

- User registration with name, email, and password.
- Email normalization and duplicate-account checks.
- Minimum password length validation (8 characters).
- Password hashing with bcryptjs.
- Login with credential verification.
- JWT creation with a configurable expiration.
- Bearer-token authentication middleware.
- Authenticated-user endpoint (`GET /api/auth/me`).
- Protected task endpoint (`GET /api/tasks`).
- React login, registration, and dashboard screens.
- Session persistence using browser `localStorage`.
- Logout and redirect when the session is invalid.
- Health-check endpoint for the backend.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router DOM, JavaScript, CSS |
| Backend | Node.js, Express 4 |
| Database | MongoDB, Mongoose |
| Authentication | bcryptjs, jsonwebtoken |
| Configuration | dotenv |
| Cross-origin requests | cors |
| Development | nodemon, Git, GitHub |

## Project Structure

```text
Prodesk_IT_The-Walking-Skeleton-_Sprint_14/
├── backend/
│   ├── src/
│   │   ├── middleware/
│   │   │   └── requireAuth.js
│   │   ├── models/
│   │   │   └── User.js
│   │   ├── routes/
│   │   │   ├── auth.routes.js
│   │   │   └── task.routes.js
│   │   └── server.js
│   ├── .gitignore
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── api.js
│   │   ├── main.jsx
│   │   └── style.css
│   ├── .gitignore
│   ├── index.html
│   ├── package.json
│   └── package-lock.json
├── .gitignore
├── README.md
└── Prompts.md
```

## Application Flow

1. A visitor opens the login or registration page.
2. Registration submits a name, email, and password to the backend.
3. The backend validates the input, checks whether the email is already registered, hashes the password, and creates the user in MongoDB.
4. Login checks the submitted password against the stored bcrypt hash.
5. On successful registration or login, the backend returns a JWT and public user details.
6. The frontend stores the token and public user details in `localStorage`.
7. Requests made by the frontend include `Authorization: Bearer <token>` when a token is present.
8. The backend middleware verifies the token before allowing access to protected endpoints.
9. Logout clears the stored token and user details.

## Prerequisites

Install the following before starting:

- Node.js (LTS recommended) and npm.
- MongoDB Atlas account or a reachable MongoDB instance.
- Git (optional, for version control).
- A code editor such as Visual Studio Code.

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/Niranjankumar6108/Prodesk_IT_The-Walking-Skeleton-_Sprint_14.git
cd Prodesk_IT_The-Walking-Skeleton-_Sprint_14
```

### 2. Configure and start the backend

```bash
cd backend
npm install
```

Create a file named `.env` inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret_at_least_32_characters
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
```

Replace the placeholder values with your own MongoDB connection string and a strong random JWT secret. Do not commit `.env` or share its contents.

Start the backend in development mode:

```bash
npm run dev
```

The backend listens on `http://localhost:5000` by default. The server checks that `MONGO_URI` exists and that `JWT_SECRET` contains at least 32 characters before starting.

### 3. Configure and start the frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`.

The frontend API helper uses `http://localhost:5000` by default. To use a different backend URL, create `frontend/.env` with:

```env
VITE_API_URL=http://localhost:5000
```

Restart the Vite development server after changing environment variables.

## API Reference

Default backend base URL: `http://localhost:5000`

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/api/health` | Public | Check whether the API is running |
| POST | `/api/auth/register` | Public | Create a user account |
| POST | `/api/auth/login` | Public | Authenticate an existing user |
| GET | `/api/auth/me` | Protected | Return the authenticated user's public profile |
| GET | `/api/tasks` | Protected | Return the sample protected task payload |

### Register

`POST /api/auth/register`

Request body:

```json
{
  "name": "Your Name",
  "email": "you@example.com",
  "password": "at-least-8-characters"
}
```

A successful registration returns a message, JWT, and public user object. The password is not included in the public response.

### Login

`POST /api/auth/login`

Request body:

```json
{
  "email": "you@example.com",
  "password": "your-password"
}
```

A successful login returns a JWT and public user details. Invalid credentials return `401 Unauthorized`.

### Current user

`GET /api/auth/me`

Required header:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

Returns the public profile associated with the verified token.

### Protected tasks

`GET /api/tasks`

Required header:

```http
Authorization: Bearer YOUR_JWT_TOKEN
```

This endpoint returns a sample task payload to demonstrate that JWT middleware protects an API route. It is not a persistent task-management CRUD implementation.

## Security Notes

- Passwords are hashed with bcryptjs before being saved.
- The User model excludes the password field from normal query results.
- JWTs are signed using the `JWT_SECRET` environment variable.
- Protected routes require a valid Bearer token.
- Invalid or expired tokens are rejected.
- The backend validates required fields and enforces a minimum password length.
- `.env` files and secrets must remain outside version control.

**MVP limitation:** The frontend currently stores the JWT in browser `localStorage`. This is convenient for a learning MVP but is more exposed to JavaScript-accessible attacks than an appropriately configured HTTP-only cookie approach. Consider a cookie-based session design and additional production security controls before using this application with sensitive data.

## Verification Checklist

Use this checklist when testing the application locally:

- [ ] Backend starts after valid MongoDB and JWT environment variables are configured.
- [ ] `GET /api/health` returns an OK status.
- [ ] A new user can register.
- [ ] Registering an already-used email is rejected.
- [ ] Passwords are stored as hashes, not plain text.
- [ ] A user can log in with valid credentials.
- [ ] Invalid credentials are rejected.
- [ ] A successful login stores the returned token in the browser.
- [ ] The dashboard verifies the session using `GET /api/auth/me`.
- [ ] `GET /api/tasks` succeeds with a valid Bearer token.
- [ ] Protected endpoints reject a missing, invalid, or expired token.
- [ ] Logout clears the token and user data.

## Troubleshooting

- **Backend exits because `MONGO_URI` is missing:** create `backend/.env` and set a valid MongoDB connection string.
- **Backend reports an invalid JWT secret:** set `JWT_SECRET` to a random value at least 32 characters long.
- **Frontend cannot reach the backend:** confirm the backend is running and check `VITE_API_URL` and `CLIENT_URL`.
- **MongoDB connection fails:** check the connection string, database user credentials, network access rules, and database availability.
- **A protected request returns 401:** sign in again and confirm the request includes `Authorization: Bearer <token>`.

## Future Enhancements

- Password reset and recovery.
- Email verification.
- Refresh-token flow.
- Role-based authorization.
- User profile management.
- HTTP-only cookie-based authentication.
- Persistent task storage and task CRUD operations.
- Deployment configuration and production monitoring.

## Project Information

- **Project:** Sprint 14 – The Walking Skeleton
- **Track:** Track B – Full-Stack Authentication MVP
- **Developer:** Niranjan Kumar
- **Repository:** [GitHub](https://github.com/Niranjankumar6108/Prodesk_IT_The-Walking-Skeleton-_Sprint_14)

## License

This project is prepared for educational and learning purposes as part of Sprint 14 – The Walking Skeleton.
