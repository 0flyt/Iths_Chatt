# ithschatt

A real-time chat application built as a group project at IT-Högskolan. Users can register, log in, and send messages that appear instantly for all connected users.

## Features

- Real-time messaging via WebSockets (Socket.io)
- User registration and login with JWT authentication
- Password hashing with Argon2
- GDPR-compliant signup flow with consent handling
- Dark/light mode toggle
- Protected routes — unauthenticated users are redirected
- Responsive UI built with React, Tailwind CSS and shadcn/ui

## Tech Stack

**Frontend**
- React 18, Vite
- Tailwind CSS, shadcn/ui, Radix UI
- React Hook Form + Zod (form validation)
- React Router DOM
- Socket.io-client
- Served via nginx with gzip compression

**Backend**
- Node.js, Express
- Socket.io
- JWT (jsonwebtoken)
- Argon2 (password hashing)
- PostgreSQL (via pg)

## My Contributions

This was a group project where all members shared the developer role. My specific contributions included:

- Signup form with Zod schema validation and React Hook Form
- SQL queries and database schema design
- Route setup (auth routes, message routes, protected routes)
- CORS configuration
- Navbar with client-side navigation using React Router
- Dark/light mode toggle with context-based theming
- Error handling across frontend and backend
- Gzip compression configuration in nginx

## Getting Started

### Prerequisites

- Node.js
- PostgreSQL
- nginx (for production frontend)

### 1. Set up the database

Run the init script to create tables and seed initial data:

```bash
psql -U your_user -d your_database -f init.sql
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file in the `backend` folder:

```
PGURI=postgres://postgres:your_password@localhost:5432/ithschatt
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm run dev
```

The backend runs on `http://localhost:4000`.

### 3. Set up the frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on `http://localhost:5173`.

### 4. Running with Docker (frontend only)

Build and run the frontend Docker image:

```bash
cd frontend
docker build -t ithschatt-frontend .
docker run -p 80:80 ithschatt-frontend
```

nginx is configured to proxy `/api` and `/socket.io/` requests to the backend at port 4000.

## Notes

- Make sure PostgreSQL is running before starting the backend
- The `.env` file is not included in the repo — you need to create it manually
- The `init.sql` file will drop and recreate all tables on each run
