# 🤖 AI-Powered Code Review Assistant

A production-ready full-stack SaaS platform that automatically reviews GitHub Pull Requests using AI, detects security vulnerabilities, bugs, and performance issues, and displays analytics on a professional dashboard.

> Built with MERN Stack + Groq AI + GitHub Webhooks + Socket.io

---

## 🚀 Features

- **AI Code Review** — Groq LLaMA 3.3 70B analyzes every PR file for bugs, security issues, and performance problems
- **GitHub Webhook Integration** — Auto-triggered on PR open/update events
- **Real-Time Updates** — Socket.io pushes live review status to the dashboard
- **JWT Authentication** — Secure register/login with protected routes
- **Analytics Dashboard** — Charts, severity breakdowns, repository quality scores
- **Notifications** — Instant alerts for critical vulnerabilities and completed reviews
- **Multi-language Support** — JS, TS, Python, Java, Go, Rust, PHP, and more

---

## 🏗️ Project Structure

```
ai-code-review/
├── backend/
│   ├── config/         # MongoDB connection
│   ├── controllers/    # Route handlers
│   ├── middleware/     # Auth + error handling
│   ├── models/         # Mongoose schemas
│   ├── routes/         # Express routes
│   ├── services/       # Groq AI + GitHub API + Review logic
│   ├── sockets/        # Socket.io handler
│   └── server.js
└── frontend/
    └── src/
        ├── components/ # Layout + UI components
        ├── context/    # Auth + Socket contexts
        ├── pages/      # All page components
        ├── services/   # Axios + Socket.io clients
        └── utils/      # Helper functions
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Groq API key — [console.groq.com](https://console.groq.com)
- GitHub Personal Access Token (scopes: `repo`, `admin:repo_hook`)

### 1. Clone & Install

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Configure Environment Variables

**backend/.env**
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/ai-code-review
JWT_SECRET=your_super_secret_jwt_key
GROQ_API_KEY=gsk_xxxxxxxxxxxxxxxxxxxx
GITHUB_WEBHOOK_SECRET=your_webhook_secret
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxx
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

**frontend/.env**
```env
VITE_API_URL=http://localhost:5000/api
VITE_SOCKET_URL=http://localhost:5000
```

### 3. Run Development Servers

```bash
# Terminal 1 — Backend
cd backend
npm run dev

# Terminal 2 — Frontend
cd frontend
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

---

## 🔗 GitHub Webhook Setup

1. Deploy backend to Render (or use ngrok for local testing)
2. Register and log in to the app
3. Go to **Settings** → add your GitHub token
4. Go to **Repositories** → click **Sync GitHub**
5. Enter your backend URL and click **Connect Webhook** on any repo
6. Create a Pull Request on GitHub — AI review starts automatically!

### Local Testing with ngrok
```bash
ngrok http 5000
# Use the https URL as your backend webhook URL
```

---

## 🌐 Deployment

### Backend → Render
1. Push `backend/` to a GitHub repo
2. Create a new Web Service on [render.com](https://render.com)
3. Set all environment variables from `.env`
4. Deploy — Render auto-detects Node.js

### Frontend → Vercel
1. Push `frontend/` to a GitHub repo
2. Import to [vercel.com](https://vercel.com)
3. Set environment variables:
   - `VITE_API_URL` = `https://your-backend.onrender.com/api`
   - `VITE_SOCKET_URL` = `https://your-backend.onrender.com`
4. Deploy

---

## 📡 API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/github-token` | Save GitHub token |
| GET | `/api/repositories` | List repositories |
| POST | `/api/repositories/sync` | Sync from GitHub |
| POST | `/api/repositories/:id/webhook` | Connect webhook |
| DELETE | `/api/repositories/:id/webhook` | Disconnect webhook |
| GET | `/api/pullrequests` | List PRs (paginated) |
| GET | `/api/pullrequests/:id` | PR details + reviews |
| POST | `/api/pullrequests/:id/review` | Trigger AI review |
| GET | `/api/analytics/dashboard` | Dashboard stats |
| GET | `/api/analytics/reviews` | Review analytics |
| GET | `/api/analytics/notifications` | Notifications |
| POST | `/api/webhooks/github` | GitHub webhook receiver |

---

## 🔌 Socket.io Events

| Event | Direction | Description |
|-------|-----------|-------------|
| `pr:new` | Server → Client | New PR received |
| `pr:reviewing` | Server → Client | AI review started |
| `pr:completed` | Server → Client | Review finished |
| `pr:failed` | Server → Client | Review failed |
| `notification:new` | Server → Client | New notification |
| `dashboard:refresh` | Server → Client | Refresh dashboard data |

---

## 🤖 AI Analysis

Uses **Groq API** with `llama-3.3-70b-versatile` model.

Detects:
- 🔒 Security vulnerabilities (SQL injection, XSS, hardcoded secrets)
- 🐛 Bugs and logic errors
- ⚡ Performance bottlenecks
- 🧹 Code smells and bad practices
- ✅ Clean code suggestions

Each issue includes: type, severity, explanation, and suggested fix.

---

## 📊 Database Models

- **User** — Auth credentials + GitHub token
- **Repository** — GitHub repo metadata + stats
- **PullRequest** — PR data + review status + AI summary
- **Review** — Per-file AI analysis with issues array
- **Notification** — User alerts and events

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS, Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI | Groq API (LLaMA 3.3 70B) |
| Real-time | Socket.io |
| Auth | JWT |
| GitHub | REST API + Webhooks |
| Deploy | Vercel (FE) + Render (BE) |
