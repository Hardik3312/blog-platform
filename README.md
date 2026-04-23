# metoo blogs — Blog Platform with Comments

A full-stack, industry-level blog platform built with React, Node.js, Express, MongoDB, and Tailwind CSS.

## ✨ Features

- 📝 Rich blog post creation with HTML content
- 💬 Nested comments with replies and likes
- ❤️ Post likes and view tracking
- 🔐 JWT authentication
- 🏷️ Tags, categories, and full-text search
- ⭐ Featured posts
- 📊 Author profiles with post stats
- 🌙 Beautiful dark editorial design
- 📱 Fully responsive (mobile-first)
- 🛡️ Rate limiting, helmet, CORS security

## 🚀 Quick Start — All Commands

### Prerequisites
- Node.js >= 18
- MongoDB running locally (or Atlas URI)

---

### Step 1 — Backend setup

```bash
cd backend
npm install
```

Create `backend/.env`:
```env
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/blogplatform
JWT_SECRET=your_super_secret_key_here_make_it_long
JWT_EXPIRE=30d
CLIENT_URL=http://localhost:5173
```

Start backend:
```bash
npm run dev
# ✅ Running at http://localhost:5000
```

---

### Step 2 — Frontend setup

```bash
cd frontend
npm install
npm run dev
# ✅ Running at http://localhost:5173
```

---

### Step 3 — Start MongoDB (Windows)

```bash
# Admin PowerShell:
mkdir C:\data\db
"C:\Program Files\MongoDB\Server\8.2\bin\mongod.exe" --dbpath="C:\data\db"
```

---

## 📡 API Endpoints

### Auth
```
POST /api/auth/register      Register
POST /api/auth/login         Login
GET  /api/auth/me            Get current user
PUT  /api/auth/profile       Update profile
PUT  /api/auth/password      Change password
GET  /api/auth/users/:id     Get user profile + posts
```

### Posts
```
GET    /api/posts            List posts (filter, sort, paginate)
GET    /api/posts/featured   Featured posts
GET    /api/posts/my         My posts (auth)
GET    /api/posts/:slug      Single post
GET    /api/posts/related/:slug  Related posts
POST   /api/posts            Create post (auth)
PUT    /api/posts/:id        Update post (auth)
DELETE /api/posts/:id        Delete post (auth)
PATCH  /api/posts/:id/like   Toggle like (auth)
```

### Comments
```
GET    /api/comments/:postId        Get comments
POST   /api/comments/:postId        Add comment (auth)
PUT    /api/comments/:id            Edit comment (auth)
DELETE /api/comments/:id            Delete comment (auth)
PATCH  /api/comments/:id/like       Like comment (auth)
```

## 🗂️ Project Structure

```
blog-platform/
├── backend/
│   ├── src/
│   │   ├── config/db.js
│   │   ├── controllers/   authController, postController, commentController
│   │   ├── middleware/    authMiddleware, errorMiddleware
│   │   ├── models/        User, Post, Comment
│   │   ├── routes/        authRoutes, postRoutes, commentRoutes
│   │   ├── utils/         generateToken
│   │   ├── app.js
│   │   └── server.js
│   ├── .env
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── components/   Navbar, PostCard, CommentSection, PostForm, Loader
    │   ├── context/      AuthContext
    │   ├── pages/        Home, Login, Register, PostDetails, CreatePost, ...
    │   ├── services/     authService (axios), postService, commentService
    │   ├── App.jsx
    │   └── main.jsx
    ├── tailwind.config.js
    └── package.json
```
