# 🚀 Event Management System - Complete Setup Guide

## 📋 What's Been Created

### **Frontend** (React + Bootstrap)
✅ React app with authentication  
✅ Bootstrap UI components  
✅ React Router for navigation  
✅ JWT token storage  

### **Backend** (Node.js + Express + MongoDB)
✅ Express REST API  
✅ MongoDB database connection  
✅ User authentication (Register/Login)  
✅ JWT token generation & validation  
✅ Password hashing with bcryptjs  

---

## 🛠️ Installation & Setup

### **Step 1: Install MongoDB**

#### Option A: Local MongoDB (Recommended for Development)
1. Download from: https://www.mongodb.com/try/download/community
2. Install and start MongoDB service
3. Verify it's running: http://localhost:27017 (should show error - that's normal)

#### Option B: MongoDB Atlas (Cloud - Free)
1. Go to: https://www.mongodb.com/cloud/atlas
2. Create a free account
3. Create a new cluster
4. Get connection string
5. Update `.env` file with your connection string

### **Step 2: Start Backend Server**

```bash
# Navigate to backend folder
cd "c:\Users\91756\Desktop\4-1\event management system\backend"

# Start the server
npm start

# Or use development mode (auto-reload on changes)
npm run dev
```

**Expected Output:**
```
🚀 Backend server running on port 5000
📍 API URL: http://localhost:5000
🔌 CORS enabled for frontend
```

### **Step 3: Start Frontend**

```bash
# In a NEW terminal, navigate to frontend
cd "c:\Users\91756\Desktop\4-1\event management system\eventapp"

# Start React app
npm start
```

**Expected Output:**
```
Compiled successfully!
You can now view eventapp in the browser.
Local: http://localhost:3002
```

---

## 📂 Project Structure

```
event management system/
├── backend/                    # Node.js + Express API
│   ├── config/
│   │   └── db.js              # MongoDB connection
│   ├── models/
│   │   └── User.js            # User schema
│   ├── middleware/
│   │   └── auth.js            # JWT validation
│   ├── routes/
│   │   └── authRoutes.js      # Auth endpoints
│   ├── .env                   # Environment variables
│   ├── .gitignore
│   ├── package.json
│   ├── server.js              # Main server file
│   └── README.md
│
└── eventapp/                   # React Frontend
    ├── src/
    │   ├── context/
    │   │   ├── AuthContext.js  # Auth state management
    │   │   └── ProtectedRoute.js
    │   ├── pages/
    │   │   ├── Home.js
    │   │   ├── Login.js
    │   │   ├── Register.js
    │   │   └── Dashboard.js
    │   ├── services/
    │   │   └── api.js          # API client (Axios)
    │   ├── App.js
    │   └── index.js
    ├── public/
    ├── package.json
    └── README.md
```

---

## 🔌 API Endpoints

### **Register**
```
POST http://localhost:5000/api/auth/register

Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

### **Login**
```
POST http://localhost:5000/api/auth/login

Body:
{
  "email": "john@example.com",
  "password": "password123"
}
```

### **Get Current User**
```
GET http://localhost:5000/api/auth/me

Header:
Authorization: Bearer <token>
```

### **Health Check**
```
GET http://localhost:5000/api/health
```

---

## 🧪 Testing the Full System

### **Test 1: Register a New User**
1. Open http://localhost:3002/register
2. Fill in:
   - Name: John Doe
   - Email: john@example.com
   - Password: password123
   - Confirm: password123
3. Click Register
4. Should redirect to Dashboard
5. Should show "Welcome, John Doe!"

**Backend Check:**
- New user created in MongoDB
- JWT token generated and stored
- Password hashed

### **Test 2: Login**
1. Click Logout
2. Go to http://localhost:3002/login
3. Enter: john@example.com / password123
4. Should redirect to Dashboard

### **Test 3: Protected Route**
1. While logged out, try http://localhost:3002/dashboard
2. Should redirect to login page

### **Test 4: Data Persistence**
1. Close browser
2. Reopen http://localhost:3002/
3. Should still be logged in (token in localStorage)

---

## 📡 How Frontend Connects to Backend

### **In `src/services/api.js`:**
```javascript
const API_BASE_URL = 'http://localhost:5000/api';

// All requests use this base URL
// Token automatically added to headers
```

### **In `src/context/AuthContext.js`:**
```javascript
// Uses authAPI.register() and authAPI.login()
// These call the backend API endpoints
// Saves token and user data locally
```

---

## ⚙️ Environment Variables

### **Backend `.env`**
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/event-management
JWT_SECRET=your_super_secret_jwt_key
NODE_ENV=development
```

### **Change JWT Secret in Production!**
Before deploying, change `JWT_SECRET` to a strong random key.

---

## 📊 How Authentication Works

```
1. User enters credentials
        ↓
2. Frontend sends to Backend API
        ↓
3. Backend validates & hashes password
        ↓
4. Backend generates JWT token
        ↓
5. Frontend receives token and saves to localStorage
        ↓
6. Frontend sends token with every request
        ↓
7. Backend validates token
        ↓
8. User stays logged in even after refresh
```

---

## 🐛 Troubleshooting

### **Backend won't start**
```
Error: Cannot find module 'express'
Solution: Run: npm install
```

### **MongoDB connection error**
```
Error: connect ECONNREFUSED 127.0.0.1:27017
Solution: 
- Ensure MongoDB is running
- Or use MongoDB Atlas cloud URL
```

### **CORS error on frontend**
```
Access to XMLHttpRequest blocked by CORS
Solution: Backend has CORS enabled, check:
- Backend running on port 5000
- Frontend on port 3002
- Check api.js baseURL
```

### **Token not working**
```
401 Unauthorized
Solution:
- Token may have expired (7 days)
- Login again to get new token
- Check localStorage has token
```

---

## 🚀 Next Features to Add

1. **Booking Model & Routes**
   - Create booking
   - View bookings
   - Cancel booking

2. **Vendor Management**
   - Add vendors (halls, photographers, etc)
   - Search vendors
   - Filter by category

3. **Reviews & Ratings**
   - Add review
   - Rate service
   - Display average rating

4. **Payment Integration**
   - Stripe or Razorpay
   - Payment processing
   - Invoice generation

5. **Email Notifications**
   - Booking confirmation
   - Status updates
   - Reminders

---

## 📝 Command Reference

### **Backend Commands**
```bash
cd backend
npm install          # Install dependencies
npm start           # Run production
npm run dev         # Run with auto-reload
```

### **Frontend Commands**
```bash
cd eventapp
npm install         # Install dependencies
npm start          # Run development server
npm run build      # Build for production
```

### **Database**
```bash
# MongoDB service (Windows)
net start MongoDB

# MongoDB CLI
mongosh
```

---

## ✅ Checklist

Before deploying:
- [ ] MongoDB running (local or cloud)
- [ ] Backend running on port 5000
- [ ] Frontend running on port 3002
- [ ] Can register new user
- [ ] Can login with credentials
- [ ] Token saved in localStorage
- [ ] Can access dashboard when logged in
- [ ] Cannot access dashboard when logged out
- [ ] Can logout successfully

---

## 🎉 You're All Set!

Your Event Management System is now **fully functional** with:
- ✅ Frontend (React + Bootstrap)
- ✅ Backend (Express + MongoDB)
- ✅ Authentication (JWT + Password Hashing)
- ✅ Database (MongoDB)

**Next Step:** Add booking features or choose another feature to build! 🚀

For questions or issues, check the backend README.md file.
