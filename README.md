# Project Management Tool

A collaborative project management application inspired by Trello and Asana. Users can create projects, manage tasks, collaborate with team members, track progress, and communicate within task boards.

## Features

* User Registration & Login
* Create and Manage Projects
* Project Boards
* Task Cards
* Assign Tasks to Team Members
* Task Status Management (To Do, In Progress, Done)
* Comments & Discussions
* Team Collaboration
* JWT Authentication
* Responsive UI

### Bonus Features

* Real-Time Updates using WebSockets
* Notifications
* Activity Logs
* Due Dates & Priorities

## Tech Stack

### Frontend

* React.js
* Vite
* Tailwind CSS
* Axios
* React Router

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT
* bcrypt.js
* Socket.IO

## Project Structure

```text
project-management-tool/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── sockets/
│   │   └── server.js
│   └── package.json
│
├── .gitignore
├── README.md
└── package.json
```

## Database Collections

### Users

* Name
* Email
* Password
* Role
* Assigned Tasks

### Projects

* Project Name
* Description
* Members
* Owner
* Created Date

### Tasks

* Project ID
* Title
* Description
* Assigned User
* Priority
* Status
* Due Date

### Comments

* Task ID
* User ID
* Comment Text
* Created Date

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd project-management-tool
```

### Install Dependencies

```bash
yarn install
```

### Start Frontend

```bash
yarn workspace frontend dev
```

### Start Backend

```bash
yarn workspace backend dev
```

### Run Both Services

```bash
yarn dev
```

## Environment Variables

### Backend (.env)

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:5000
```

## API Endpoints

### Authentication

* POST /api/auth/register
* POST /api/auth/login

### Projects

* POST /api/projects
* GET /api/projects
* GET /api/projects/:id
* PUT /api/projects/:id
* DELETE /api/projects/:id

### Tasks

* POST /api/tasks
* GET /api/tasks
* PUT /api/tasks/:id
* DELETE /api/tasks/:id
* PATCH /api/tasks/status/:id

### Comments

* POST /api/comments
* GET /api/comments/:taskId

## Future Enhancements

* Kanban Drag & Drop
* File Attachments
* Project Analytics
* Calendar View
* Email Notifications
* Team Roles & Permissions
* AI Task Suggestions

## License

This project was developed for educational and learning purposes.
