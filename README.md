# Smart Complaint System

A citizen grievance management system. Citizens can file and track complaints, and officers can review, update and report on them.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express
- **Database:** MongoDB (Mongoose)
- **Auth:** JWT, bcryptjs
- **File uploads:** Multer

## Project Structure
```
smart_complaint_system/
├── backend/        # Express API (controllers, models, routes, middleware, seed)
├── css/            # Stylesheets
├── js/             # Frontend scripts
├── index.html
├── citizen-dashboard.html
├── officer-dashboard.html
├── complaints.html
└── reports.html
```

## Setup

### 1. Install dependencies
```bash
cd backend
npm install
```

### 2. Configure environment
Create `backend/.env` (see `backend/.env.example`):
```
PORT=5000
NODE_ENV=development
JWT_SECRET=your_secret_here
JWT_EXPIRES_IN=7d
CLIENT_URL=http://127.0.0.1:5500
MAX_FILE_SIZE=5242880
UPLOAD_PATH=uploads
MONGO_URI=your_mongodb_connection_string
```

### 3. (Optional) Seed sample data
```bash
npm run seed
```

### 4. Run the backend
```bash
npm run dev
```

### 5. Open the frontend
Open `index.html` with VS Code Live Server, or in your browser.

## Scripts
| Command | Description |
|---|---|
| `npm start` | Run the server |
| `npm run dev` | Run with nodemon (auto-reload) |
| `npm run seed` | Add sample data |
| `npm run seed:fresh` | Reset and re-seed the database |
