# Project Management Tool

A collaborative task management app like Trello or Asana.

## Features

- User authentication (register / login)
- Group projects with membership
- Task cards assigned to users
- Comments and communication inside tasks
- Real-time updates and notifications with WebSockets

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start backend:
   ```bash
   npm run start:backend
   ```
3. Start frontend:
   ```bash
   npm run start:frontend
   ```

## Backend

- `backend/index.js` - main API server
- `backend/db.js` - SQLite database initialization

## Frontend

- `frontend/src` - React app
- `frontend/src/components` - login, dashboard, board, task views
