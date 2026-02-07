# Task Trek Frontend

This is the frontend for Task Trek, a task management app built with React.js and Vite.

## Features
- Add, edit, update status, trash, and delete tasks and reminders
- Responsive UI with navigation sidebar and top navbar
- Calendar view with day-wise filtering of tasks and reminders
- Category-based task filtering
- Progress tracking (overall and by category)
- Trash/archive for soft-deleted items
- Forms for adding/editing tasks and reminders
- Modern UI with icons and interactive elements

## Main Components
- **Navbar:** Search bar (WIP), date card, user icon (future auth)
- **Sidebar:** Home, Tasks, Categories, Reminders, Calendar, Trash
- **Task/Reminder Cards:** Display details and provide action icons
- **Forms:** For adding/editing tasks and reminders
- **Calendar:** Monthly view, click to filter by day

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- npm
- Vite (if not globally installed)

### Setup & Run
1. Navigate to the frontend app directory:
   ```sh
   cd Frontend/todo-app
   ```
2. Install dependencies:
   ```sh
   npm install
   ```
3. Start the development server:
   ```sh
   npm run dev
   ```
4. Open [http://localhost:5173/](http://localhost:5173/) in your browser.

### Notes
- The frontend expects the backend API to be running on `http://localhost:8080`.
- Some features (search, authentication) are under development.

## Data
- Example data for Postman is provided in `Frontend/json-data/`.

---

For more details on features and UI, see the main project README.
