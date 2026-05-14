# 🎓 InternAI — AI-Powered Internship Management Platform

InternAI is a full-stack web application that connects **students**, **companies**, and **admins** through an intelligent internship management system. It handles everything from internship postings and candidate matching to application tracking and interview scheduling — all in one unified dashboard.

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, React Router v6, Vite |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose ODM) |
| **Auth** | JWT (JSON Web Tokens) + bcryptjs |
| **File Storage** | Cloudinary |
| **Styling** | Custom CSS with theme support (dark/light) |

---

## ✨ Features

### 👤 Three Role System
- **Admin** — Full platform oversight: manage companies, candidates, applications, matches, interviews, and approvals
- **Student** — Browse internships, apply, track matches and interviews, manage profile
- **Company** — Post internships, review applicants, manage matches and interviews, company profile

### 🔑 Auth & Access Control
- JWT-based authentication
- Role-based protected routes
- Company approval workflow (companies must be approved by admin before accessing the portal)

### 📋 Core Modules
- **Dashboard** — Role-specific analytics and activity overview
- **Internship Listings** — Post and browse internship opportunities
- **Applications** — Track and manage applications end-to-end
- **Smart Matching** — AI-assisted candidate-to-internship matching
- **Interviews** — Schedule and manage interview workflows
- **Analytics** — Data insights for admins and companies
- **Approvals** — Admin-controlled company onboarding

---

## 📁 Project Structure

```
internai/
├── internai-backend/
│   ├── src/
│   │   ├── controllers/       # Route handlers (auth, internship, match, interview, etc.)
│   │   ├── models/            # Mongoose models (User, Internship, Application, Match, Interview, etc.)
│   │   ├── routes/            # Express route definitions
│   │   ├── middleware/        # Auth middleware (JWT verification)
│   │   ├── config/            # DB connection, Cloudinary config
│   │   ├── data/              # Database seed script
│   │   └── server.js          # App entry point
│   ├── .env.example
│   └── package.json
│
└── internai-frontend/
    ├── src/
    │   ├── components/
    │   │   ├── layout/        # Sidebar, Topbar, Layout wrapper
    │   │   └── pages/         # All page components by role
    │   ├── store/             # Auth context, Theme context
    │   ├── lib/               # API client, toast notifications, useApi hook
    │   └── App.jsx            # Routes & role-based navigation
    ├── index.html
    └── package.json
```

---

## ⚙️ Getting Started

### Prerequisites
- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account (for file uploads)

---

### 🔧 Backend Setup

```bash
# 1. Navigate to backend
cd internai-backend

# 2. Install dependencies
npm install

# 3. Create your .env file
cp .env.example .env
```

Fill in your `.env`:

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/internai
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=7d
NODE_ENV=development
FRONTEND_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

```bash
# 4. (Optional) Seed the database with sample data
npm run seed

# 5. Start the development server
npm run dev
```

Backend will be running at: `http://localhost:5000`

---

### 🎨 Frontend Setup

```bash
# 1. Navigate to frontend
cd internai-frontend

# 2. Install dependencies
npm install

# 3. Create your .env file
echo "VITE_API_URL=http://localhost:5000" > .env

# 4. Start the development server
npm run dev
```

Frontend will be running at: `http://localhost:5173`

---

## 🌐 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT |
| GET | `/api/dashboard` | Role-based dashboard data |
| GET/POST | `/api/internships` | Browse or post internships |
| GET/POST | `/api/applications` | Manage applications |
| GET/POST | `/api/matches` | Candidate-internship matches |
| GET/POST | `/api/interviews` | Interview scheduling |
| GET | `/api/analytics` | Analytics data |
| GET/PUT | `/api/candidates` | Candidate profiles |
| GET/PUT | `/api/companies` | Company profiles |
| PUT | `/api/approvals` | Admin company approvals |
| GET | `/api/health` | API health check |

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">Built with ❤️ using React + Node.js + MongoDB</p>
