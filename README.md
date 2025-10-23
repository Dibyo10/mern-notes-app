# MERN Notes App

A simple yet robust note-taking application built using the MERN stack (MongoDB, Express.js, React.js, Node.js). This project showcases essential skills required for modern fullstack web development.

LIVE DEMO: https://mern-notes-app-12s7.onrender.com

IMPORTANT — Manual Build Declaration
This project was developed entirely manually by the maintainer (Dibyo10) without the use of any AI tools, code generators, or automated assistants. Every line of code, configuration, and documentation in this repository was written and reviewed by the maintainer.

## Features

- User authentication
  - Secure registration and login with JWT-based authentication
  - Password hashing using bcryptjs
  - Protected routes for user-specific access
- Notes management
  - Create, read, update, and delete notes
  - Notes are user-specific and private
  - Search notes by title and description
- Frontend
  - React with functional components and hooks (useState, useEffect)
  - React Router for client routing
  - Responsive, minimal UI
  - Local storage for persistent sessions
- Backend
  - Node.js + Express API
  - Modular code structure (routes, models, middleware, config)
  - Mongoose for MongoDB connection and schema validation
- Security & best practices
  - Middleware to protect sensitive endpoints (token verification)
  - Sensitive config stored in `.env` (dotenv)
  - RESTful API design and async/await for non-blocking operations

## Tech Stack

- Frontend: React, React Router, Axios, Vite
- Backend: Node.js, Express, Mongoose
- Database: MongoDB
- Authentication: JWT, bcryptjs
- Environment: dotenv

## Project Structure

The project structure shown below reflects the repository layout and common files found in each folder. File names may vary slightly in your copy; check the repository for exact filenames.

mern-notes-app/
├── backend/                # Node/Express API server
│   ├── config/             # DB connection setup (e.g. db.js)
│   ├── middleware/         # Auth protection middleware (e.g. auth.js)
│   ├── models/             # Mongoose schemas (User.js, Note.js)
│   ├── routes/             # Auth and Notes route handlers (users.js, notes.js)
│   ├── .env.example        # Example environment variables
│   ├── package.json
│   └── server.js           # Entry point for backend server
├── frontend/               # React client app (Vite)
│   ├── public/             # Static assets
│   ├── src/
│   │   ├── components/     # Core UI components (Navbar, NoteModal, etc.)
│   │   ├── pages/          # Page-level components (Home, Login, Register)
│   │   ├── App.jsx         # Main routing and state logic
│   │   └── main.jsx        # React DOM rendering
│   ├── package.json
│   └── vite.config.js
├── .gitignore
└── README.md

## Getting Started (Run Locally)

1. Clone the repo
   ```
   git clone https://github.com/Dibyo10/mern-notes-app.git
   ```

2. Setup backend
   ```
   cd mern-notes-app/backend
   npm install
   ```
   Create a `.env` file in `backend/` and add:
   ```
   MONGO_URI=<your_mongo_connection_string>
   JWT_SECRET=<your_jwt_secret>
   PORT=5000
   ```

3. Setup frontend
   ```
   cd ../frontend
   npm install
   ```

4. Start servers
   - Backend:
     ```
     cd ../backend
     npm start
     ```
   - Frontend (in a new terminal):
     ```
     cd frontend
     npm run dev
     ```

The frontend typically runs on http://localhost:5173 (or the port shown by your dev server) and the backend on http://localhost:5000 (or the PORT in your `.env`). You can also view the live deployment at the link above.

## API Overview

- Auth
  - POST /api/users/register — register new user
  - POST /api/users/login — login and receive JWT
- Notes (protected — require Authorization header `Bearer <token>`)
  - GET /api/notes — list user notes
  - POST /api/notes — create a note
  - PUT /api/notes/:id — update a note
  - DELETE /api/notes/:id — delete a note

(Refer to the `backend/routes` folder for detailed handlers and request/response shapes.)

## Development Notes

- Passwords are hashed before saving (bcryptjs) and compared with helper methods on the user model.
- Protected routes use middleware to validate JWTs and attach the user to requests.
- Frontend stores the JWT in localStorage for session persistence and sends it via Authorization headers using Axios.
- Client-side search/filtering is implemented for quick note lookup.
- The codebase is structured to be modular and easy to extend or audit.

## Why this Project Emphasizes Manual Work

- Every component, route, schema, middleware, and deployment step was implemented manually with deliberate design decisions.
- No AI-assisted code generation or AI-based refactoring tools were used at any stage of development.
- The repository and docs are the result of hands-on development practices, testing, and iterative improvement by the maintainer.

Thank you for checking out the MERN Notes App. The live demo is available at https://mern-notes-app-12s7.onrender.com
