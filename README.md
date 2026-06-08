# Curio 🎨

A social media app where you follow **interests**, not just people.  
Built with React + Node.js + MongoDB + Socket.IO.

---

## Project Structure

```
curio/
├── backend/        ← Express API + MongoDB + Socket.IO
│   ├── models/     ← User, Post, Comment, Message
│   ├── routes/     ← auth, users, posts, comments, messages
│   ├── middleware/ ← JWT auth guard
│   └── server.js   ← Entry point
│
└── frontend/       ← React app
    └── src/
        ├── pages/      ← Login, Register, Onboard, Feed, Explore, Profile, Chat, Saved
        ├── components/ ← PostCard, CommentSheet, CreatePost, Layout
        ├── context/    ← AuthContext, ToastContext, SocketContext
        └── utils/      ← api.js, interests.js
```

---

## Features

- 🔐 Register / Login (JWT auth)
- 🌱 Interest-based onboarding (pick 3+)
- 📰 Feed — interest feed + following feed
- ✦ Explore — browse interests, search users
- ❤️ Like, ☆ Save, 💬 Comment on posts
- 📷 Create posts with image uploads
- 👤 User profiles — follow/unfollow
- ✉️ Real-time DMs via Socket.IO
- 📦 Saved posts collection

---

## Setup

### Prerequisites
- Node.js (v18+)
- MongoDB running locally (`mongod`)

---

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env       # Edit .env with your values
npm run dev                # Starts on http://localhost:5000
```

**`.env` values:**
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/curiodb
JWT_SECRET=change_this_to_something_secret
JWT_EXPIRE=7d
CLIENT_URL=http://localhost:3000
```

---

### 2. Frontend

```bash
cd frontend
npm install
npm start                  # Starts on http://localhost:3000
```

> The frontend proxies API calls to `localhost:5000` automatically (set in `package.json`).

---

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/posts/feed` | Interest-based feed |
| GET | `/api/posts/following` | Following feed |
| POST | `/api/posts` | Create post |
| POST | `/api/posts/:id/like` | Like/Unlike |
| POST | `/api/posts/:id/save` | Save/Unsave |
| POST | `/api/comments/:postId` | Add comment |
| GET | `/api/users/:id` | Get profile |
| GET | `/api/users/search/:q` | Search users |
| POST | `/api/users/:id/follow` | Follow/Unfollow |
| GET | `/api/messages/conversations` | Conversations list |
| GET | `/api/messages/:userId` | Chat history |
| POST | `/api/messages/:userId` | Send message |

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, React Router v6 |
| Styling | Pure CSS (custom design system) |
| Backend | Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT (jsonwebtoken + bcryptjs) |
| Real-time | Socket.IO |
| File uploads | Multer |

---

*Built for internship project — Curio.*
