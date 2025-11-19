# 🎯 System Architecture Diagram

## Full Stack Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    USER BROWSER                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         React Frontend (Port 3002)                   │   │
│  │  ┌────────────────┐  ┌──────────────────────────┐   │   │
│  │  │   React Pages   │  │  Bootstrap UI Components │   │   │
│  │  │ - Home         │  │ - Forms, Buttons, Cards │   │   │
│  │  │ - Login        │  │ - Responsive Layout    │   │   │
│  │  │ - Register     │  │ - Alert Messages       │   │   │
│  │  │ - Dashboard    │  │                        │   │   │
│  │  └────────────────┘  └──────────────────────────┘   │   │
│  │           ↓                                          │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │    React Context (AuthContext)               │   │   │
│  │  │ - User state management                      │   │   │
│  │  │ - Token storage (localStorage)               │   │   │
│  │  │ - Login/Register functions                   │   │   │
│  │  │ - useAuth hook                               │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  │           ↓                                          │   │
│  │  ┌──────────────────────────────────────────────┐   │   │
│  │  │    Axios API Client (src/services/api.js)   │   │   │
│  │  │ - BASE_URL: http://localhost:5000/api       │   │   │
│  │  │ - Auto JWT token injection                  │   │   │
│  │  │ - Request/Response interceptors             │   │   │
│  │  └──────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────┘   │
│                      │ HTTP/CORS │                           │
└──────────────────────┼──────────┼────────────────────────────┘
                       ↓          ↑
                   JSON API    Response
                   
┌──────────────────────────────────────────────────────────────┐
│              Node.js Backend (Port 5000)                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Express Server (server.js)                 │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  Routes & Middleware                            │  │   │
│  │  │  ┌──────────────────────────────────────────┐  │  │   │
│  │  │  │ POST /api/auth/register                  │  │  │   │
│  │  │  │  - Validate input                        │  │  │   │
│  │  │  │  - Hash password (bcryptjs)             │  │  │   │
│  │  │  │  - Create user in DB                    │  │  │   │
│  │  │  │  - Generate JWT token                   │  │  │   │
│  │  │  │  - Return token + user data             │  │  │   │
│  │  │  └──────────────────────────────────────────┘  │  │   │
│  │  │  ┌──────────────────────────────────────────┐  │  │   │
│  │  │  │ POST /api/auth/login                     │  │  │   │
│  │  │  │  - Validate credentials                 │  │  │   │
│  │  │  │  - Compare password hash                │  │  │   │
│  │  │  │  - Generate JWT token                   │  │  │   │
│  │  │  │  - Return token + user data             │  │  │   │
│  │  │  └──────────────────────────────────────────┘  │  │   │
│  │  │  ┌──────────────────────────────────────────┐  │  │   │
│  │  │  │ GET /api/auth/me                         │  │  │   │
│  │  │  │  - Verify JWT token (middleware)        │  │  │   │
│  │  │  │  - Return user data                     │  │  │   │
│  │  │  │  - Protected route                      │  │  │   │
│  │  │  └──────────────────────────────────────────┘  │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  │           ↓                                          │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  Middleware (middleware/auth.js)               │  │   │
│  │  │  - Extract JWT from header                     │  │   │
│  │  │  - Verify token signature                      │  │   │
│  │  │  - Attach user ID to request                   │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  │           ↓                                          │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │  User Model (models/User.js)                   │  │   │
│  │  │  - Schema validation                           │  │   │
│  │  │  - Email uniqueness                            │  │   │
│  │  │  - Password hashing hooks                      │  │   │
│  │  │  - Password comparison method                  │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                      ↓ Mongoose ORM ↑                        │
└──────────────────────┼──────────────┼───────────────────────┘
                       ↓              ↑
                   Query/Save    Documents
                       
┌──────────────────────────────────────────────────────────────┐
│              MongoDB Database                                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Collection: users                                   │   │
│  │  ┌────────────────────────────────────────────────┐  │   │
│  │  │ {                                               │  │   │
│  │  │   _id: ObjectId,                                │  │   │
│  │  │   name: "John Doe",                             │  │   │
│  │  │   email: "john@example.com",                    │  │   │
│  │  │   password: "$2a$10$hashed_password_here",     │  │   │
│  │  │   createdAt: ISODate("2025-11-16T...")         │  │   │
│  │  │ }                                               │  │   │
│  │  │ {                                               │  │   │
│  │  │   _id: ObjectId,                                │  │   │
│  │  │   name: "Jane Smith",                           │  │   │
│  │  │   email: "jane@example.com",                    │  │   │
│  │  │   password: "$2a$10$different_hash_here",      │  │   │
│  │  │   createdAt: ISODate("2025-11-16T...")         │  │   │
│  │  │ }                                               │  │   │
│  │  └────────────────────────────────────────────────┘  │   │
│  │  Indexes: unique(email)                             │   │
│  │  Connection: mongodb://localhost:27017              │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

---

## Authentication Flow

```
┌─────────────┐
│ User Action │
└──────┬──────┘
       │
       ├─ Click Register
       │     ↓
       │  ┌──────────────────────────────┐
       │  │ Register Form                │
       │  │ - Name: John Doe             │
       │  │ - Email: john@example.com    │
       │  │ - Password: pass123          │
       │  │ - Confirm: pass123           │
       │  └──────────┬───────────────────┘
       │             ↓
       │  ┌──────────────────────────────┐
       │  │ Frontend Validation          │
       │  │ ✓ All fields filled          │
       │  │ ✓ Passwords match            │
       │  │ ✓ Password length >= 6       │
       │  └──────────┬───────────────────┘
       │             ↓
       │  ┌──────────────────────────────┐
       │  │ POST /api/auth/register      │
       │  └──────────┬───────────────────┘
       │             ↓
       │  ┌──────────────────────────────┐
       │  │ Backend Processing           │
       │  │ 1. Validate input            │
       │  │ 2. Check email uniqueness    │
       │  │ 3. Hash password (bcrypt)    │
       │  │ 4. Save to MongoDB           │
       │  │ 5. Generate JWT token        │
       │  └──────────┬───────────────────┘
       │             ↓
       │  ┌──────────────────────────────┐
       │  │ Response                     │
       │  │ {                            │
       │  │   token: "eyJhbGc...",       │
       │  │   user: {                    │
       │  │     id: "123...",            │
       │  │     name: "John Doe",        │
       │  │     email: "john@..."        │
       │  │   }                          │
       │  │ }                            │
       │  └──────────┬───────────────────┘
       │             ↓
       │  ┌──────────────────────────────┐
       │  │ Frontend Actions             │
       │  │ 1. Save token to localStorage│
       │  │ 2. Update auth context       │
       │  │ 3. Redirect to /dashboard    │
       │  └──────────┬───────────────────┘
       │             ↓
       │         ✅ Success
       │
       └─ Click Login
             ↓
          Similar flow...
          But: verify password hash
                instead of saving new
```

---

## Protected Route Access

```
User navigates to /dashboard
        ↓
┌─────────────────────────┐
│ ProtectedRoute.js       │
│ Checks: isAuthenticated │
└────┬────────────────────┘
     │
     ├─ If false
     │   ↓
     │  ┌──────────────────┐
     │  │ Redirect to /login
     │  └──────────────────┘
     │
     └─ If true
         ↓
        ┌──────────────────┐
        │ Render Dashboard │
        └──────────────────┘
```

---

## Data Flow During Login

```
┌──────────────────────────────────────────────────────────────┐
│ LOGIN PROCESS                                                │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  Frontend                 Backend              Database     │
│  ────────                 ───────              ────────     │
│     │                        │                    │         │
│  1. User fills form          │                    │         │
│     │                        │                    │         │
│  2. Submit (POST /api/auth/login)                │         │
│     │─────────────────────────→                  │         │
│     │                        │                    │         │
│     │                     3. Validate input      │         │
│     │                        │                    │         │
│     │                     4. Find user           │         │
│     │                        ├───────────────→   │         │
│     │                        │ Query: {email}    │         │
│     │                        ←───────────────    │         │
│     │                        │ Returns: user doc │         │
│     │                        │                    │         │
│     │                     5. Compare passwords   │         │
│     │                        │ bcrypt.compare()  │         │
│     │                        │                    │         │
│     │                     6. Generate JWT       │         │
│     │                        │ jwt.sign()        │         │
│     │                        │                    │         │
│  7. Receive response         │                    │         │
│     ←─────────────────────────                   │         │
│     │ {token, user}          │                    │         │
│     │                        │                    │         │
│  8. Save token locally       │                    │         │
│     │ localStorage           │                    │         │
│     │                        │                    │         │
│  9. Update auth state        │                    │         │
│     │ setIsAuthenticated()   │                    │         │
│     │                        │                    │         │
│ 10. Redirect to /dashboard   │                    │         │
│     │                        │                    │         │
│ 11. Request with token       │                    │         │
│     │─ Auth: Bearer token ──→│                    │         │
│     │                        │ Verify token      │         │
│     │                        │ (auth middleware) │         │
│     │ ←────────────────────  │                    │         │
│     │ Response (200 OK)      │                    │         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## File Organization

```
Event Management System/
│
├── 📄 QUICK_START.md              ← 3-step fast guide
├── 📄 SETUP_GUIDE.md              ← Detailed setup
├── 📄 PROJECT_OVERVIEW.md         ← Complete docs
├── 📄 COMPLETION_SUMMARY.md       ← This summary
│
├── 📁 backend/                    (Node.js API)
│   ├── 📄 server.js               (Express app)
│   ├── 📁 config/
│   │   └── 📄 db.js               (MongoDB connection)
│   ├── 📁 models/
│   │   └── 📄 User.js             (User schema)
│   ├── 📁 routes/
│   │   └── 📄 authRoutes.js       (Auth endpoints)
│   ├── 📁 middleware/
│   │   └── 📄 auth.js             (JWT middleware)
│   ├── 📄 .env                    (Env variables)
│   ├── 📄 .gitignore
│   ├── 📄 package.json
│   └── 📄 README.md
│
└── 📁 eventapp/                   (React Frontend)
    ├── 📁 src/
    │   ├── 📄 App.js              (Main component)
    │   ├── 📄 index.js            (Bootstrap import)
    │   ├── 📁 pages/
    │   │   ├── 📄 Home.js
    │   │   ├── 📄 Login.js
    │   │   ├── 📄 Register.js
    │   │   └── 📄 Dashboard.js
    │   ├── 📁 context/
    │   │   ├── 📄 AuthContext.js
    │   │   └── 📄 ProtectedRoute.js
    │   ├── 📁 services/
    │   │   └── 📄 api.js
    │   └── 📁 styles/
    │       └── 📄 index.css
    ├── 📁 public/
    ├── 📄 package.json
    └── 📄 README.md
```

---

## Ports & URLs

```
┌────────────────┬──────────────┬─────────────────────────┐
│ Service        │ Port         │ URL                     │
├────────────────┼──────────────┼─────────────────────────┤
│ MongoDB        │ 27017        │ mongodb://localhost:...│
│ Backend API    │ 5000         │ http://localhost:5000   │
│ Frontend React │ 3002         │ http://localhost:3002   │
│ API Endpoint   │ 5000/api     │ http://localhost:5000/api
└────────────────┴──────────────┴─────────────────────────┘
```

---

## Security Flow

```
┌─────────────────────────────────────────────────────────┐
│ SECURITY LAYERS                                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ Layer 1: Password Storage                              │
│ ─────────────────────────────                          │
│ Plain password → bcryptjs → Hashed password            │
│                  (10 rounds)                            │
│                                                         │
│ Layer 2: Password Verification                         │
│ ──────────────────────────────                         │
│ Entered password → bcrypt.compare() → Stored hash     │
│                                                         │
│ Layer 3: Authentication Token                          │
│ ──────────────────────────────                         │
│ User data → JWT.sign() → Token (expires: 7 days)      │
│ Secret key: JWT_SECRET from .env                       │
│                                                         │
│ Layer 4: Protected Routes                              │
│ ─────────────────────────                              │
│ Token in header → Middleware verifies → Access granted │
│                                                         │
│ Layer 5: Protected Endpoints                           │
│ ────────────────────────────                           │
│ GET /api/auth/me → Requires valid token               │
│                                                         │
│ Layer 6: CORS Protection                               │
│ ─────────────────────────                              │
│ Only whitelisted origins can access API               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## Deployment Architecture (Optional)

```
┌─────────────────────────────────────────────────────────┐
│ PRODUCTION DEPLOYMENT                                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ FRONTEND (Vercel/Netlify)                              │
│ ┌─────────────────────┐                                │
│ │ React App (SPA)     │                                │
│ │ Built & Deployed    │                                │
│ │ https://yourapp.com │                                │
│ └─────────────────────┘                                │
│          │ HTTPS                                       │
│          ↓                                              │
│ BACKEND (Railway/Heroku)                               │
│ ┌─────────────────────┐                                │
│ │ Express API         │                                │
│ │ Running on cloud    │                                │
│ │ api.yourapp.com     │                                │
│ └─────────────────────┘                                │
│          │ HTTPS                                       │
│          ↓                                              │
│ DATABASE (MongoDB Atlas)                               │
│ ┌─────────────────────┐                                │
│ │ MongoDB Cloud       │                                │
│ │ Replicated & Backed │                                │
│ │ cluster.mongodb.net │                                │
│ └─────────────────────┘                                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 🎯 Key Takeaways

```
✅ Frontend
   - React with hooks
   - Bootstrap UI
   - Context for state
   - Protected routes
   - Axios API client

✅ Backend
   - Express server
   - RESTful API
   - JWT authentication
   - Password hashing
   - MongoDB integration

✅ Database
   - MongoDB
   - User schema
   - Indexes
   - Validation

✅ Security
   - Password hashing
   - JWT tokens
   - Protected routes
   - CORS
   - Input validation
```

---

*This architecture is production-ready and scalable!* 🚀
