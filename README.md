# Mini Task Manager

A fullstack task manager built with React, Node.js + Express, and SQLite.

## Features
- View all tasks
- Add a new task
- Mark a task as done / undo
- Edit a task title
- Delete a task
- Filter by All / Pending / Completed
- Task counter (total, pending, completed)
- Timestamps for each task
- Error handling & loading state

---

## Backend

```bash
cd backend
npm install
node server.js
```

Server runs on: http://localhost:3000

---

## Frontend

```bash
cd frontend
npm install
npm run dev
```

App runs on: http://localhost:5173

---

## API Endpoints

| Method | Route         | Description              |
|--------|---------------|--------------------------|
| GET    | /tasks        | Get all tasks            |
| POST   | /tasks        | Create a new task        |
| PUT    | /tasks/:id    | Toggle task completion   |
| PATCH  | /tasks/:id    | Edit task title          |
| DELETE | /tasks/:id    | Delete a task            |

---

## Tech Stack
- **Frontend**: React + Vite
- **Backend**: Node.js + Express
- **Database**: SQLite
