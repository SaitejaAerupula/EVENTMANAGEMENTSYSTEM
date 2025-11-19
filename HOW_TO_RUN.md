# 🚀 HOW TO RUN - Complete Step-by-Step Guide

## ⚠️ IMPORTANT: Prerequisites

### **1. Make sure MongoDB is running**

**Windows - Start MongoDB:**
```powershell
net start MongoDB
```

✅ Should show: `The MongoDB service was started successfully.`

---

## 🎯 3-STEP STARTUP PROCESS

---

## **STEP 1: Start Backend Server**

### Open PowerShell Terminal #1

```powershell
# Navigate to backend folder
cd "c:\Users\91756\Desktop\4-1\event management system\backend"

# Start the backend server
npm start
```

### ✅ You should see:
```
🚀 Backend server running on port 5000
📍 API URL: http://localhost:5000
🔌 CORS enabled for frontend
```

**Leave this terminal running!** ← IMPORTANT

---

## **STEP 2: Start Frontend Server**

### Open PowerShell Terminal #2 (NEW TERMINAL)

```powershell
# Navigate to frontend folder
cd "c:\Users\91756\Desktop\4-1\event management system\eventapp"

# Start the React development server
npm start
```

### ✅ You should see:
```
Compiled successfully!

You can now view eventapp in the browser.

  Local:            http://localhost:3002
```

**Important:** The browser should automatically open, or you open it manually.

---

## **STEP 3: Open Browser**

### If browser didn't auto-open, manually go to:
```
http://localhost:3002
```

---

## 📱 Testing Your Application

### **Test 1: Register a New User**

1. Click **Register** button in navbar
2. Fill in the form:
   ```
   Name: Test User
   Email: test@example.com
   Password: password123
   Confirm Password: password123
   ```
3. Click **Register** button
4. Should show "Registration successful" ✅
5. Should redirect to Dashboard
6. Should show "Welcome, Test User!" ✅

### **Test 2: Login**

1. Click **Logout** button
2. Click **Login** in navbar
3. Fill in:
   ```
   Email: test@example.com
   Password: password123
   ```
4. Click **Login** button
5. Should redirect to Dashboard ✅
6. Should show user info ✅

### **Test 3: Try Accessing Dashboard Without Login**

1. Click **Logout**
2. Try visiting: `http://localhost:3002/dashboard`
3. Should redirect to `/login` ✅

### **Test 4: Session Persistence**

1. Login to your account
2. **Close and reopen the browser**
3. Go to `http://localhost:3002/`
4. Should still be logged in! ✅

---

## 🔍 Verify Everything Works

### **Check Backend is Running**
```
Visit: http://localhost:5000/api/health

Should show: { "message": "Backend is running!" }
```

### **Check MongoDB Connection**
Open another terminal:
```powershell
mongosh
use event-management
db.users.find()
```

Should show the users you created during testing.

### **Check Frontend Token**
1. Open browser DevTools: **F12**
2. Go to **Application** tab
3. Look for **LocalStorage**
4. Should see **token** key with JWT value ✅

---

## ⚙️ Troubleshooting

### **Problem: Backend won't start**
```
Error: Cannot find module 'express'
```
**Solution:**
```powershell
cd backend
npm install
npm start
```

### **Problem: MongoDB error**
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution:**
```powershell
net start MongoDB
# Wait 2 seconds, then try again
npm start
```

### **Problem: Port 3000/3002 already in use**
```
Error: Port 3002 is already in use
```
**Solution:**
```powershell
# Stop the old process and start fresh
# Or npm start will ask to use a different port - say yes
```

### **Problem: CORS Error in Browser**
```
Access to XMLHttpRequest blocked by CORS
```
**Solution:**
- Make sure backend is running on port 5000
- Make sure frontend is running on port 3002
- Restart both servers

### **Problem: Login not working**
```
Error: Invalid credentials
```
**Solution:**
- Check email and password are correct
- Make sure you registered first
- Check user exists in MongoDB: `db.users.find()`

---

## 🎯 Quick Command Reference

### **Backend Commands**
```powershell
# Navigate to backend
cd "c:\Users\91756\Desktop\4-1\event management system\backend"

# Start normally (production mode)
npm start

# Start with auto-reload (development mode)
npm run dev

# Install dependencies (if missing)
npm install
```

### **Frontend Commands**
```powershell
# Navigate to frontend
cd "c:\Users\91756\Desktop\4-1\event management system\eventapp"

# Start React development server
npm start

# Build for production
npm run build

# Run tests
npm test

# Install dependencies (if missing)
npm install
```

### **MongoDB Commands**
```powershell
# Start MongoDB service
net start MongoDB

# Stop MongoDB service
net stop MongoDB

# Connect to MongoDB
mongosh

# Inside MongoDB:
use event-management          # Select database
db.users.find()              # Show all users
db.users.findOne()           # Show first user
db.users.deleteMany({})      # Clear all users
```

---

## 📊 What's Running Where?

```
┌─────────────────────────────────────────────────────┐
│ YOUR SYSTEM WHEN RUNNING                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│ MongoDB       → http://localhost:27017             │
│                 (Database - Terminal running)      │
│                                                     │
│ Backend API   → http://localhost:5000              │
│                 (Node.js - Terminal #1 running)    │
│                                                     │
│ Frontend UI   → http://localhost:3002              │
│                 (React - Terminal #2 running)      │
│                 (Open this in browser!)            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 🛑 Stopping Everything

When you're done:

1. **Terminal #1 (Backend):** Press `Ctrl + C`
2. **Terminal #2 (Frontend):** Press `Ctrl + C`
3. **MongoDB:**
   ```powershell
   net stop MongoDB
   ```

---

## ✅ Complete Checklist

Before considering everything working:

- [ ] MongoDB started: `net start MongoDB`
- [ ] Backend running: `npm start` in backend folder (Terminal #1)
- [ ] Frontend running: `npm start` in eventapp folder (Terminal #2)
- [ ] Can access: `http://localhost:3002`
- [ ] Can register a user
- [ ] Can login with credentials
- [ ] Can see dashboard with user info
- [ ] Can logout
- [ ] Cannot access dashboard when logged out
- [ ] Backend health check works: `http://localhost:5000/api/health`

---

## 📝 Environment Files

### **Backend .env** (should already exist)
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/event-management
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

Location: `backend/.env`

---

## 🎯 Most Common Setup

**The normal way to run everything:**

```powershell
# Terminal #1 - Backend
cd "c:\Users\91756\Desktop\4-1\event management system\backend"
npm start

# In another terminal #2 - Frontend
cd "c:\Users\91756\Desktop\4-1\event management system\eventapp"
npm start

# Then open browser
http://localhost:3002
```

---

## 🆘 Need Help?

If something doesn't work:

1. **Check the error message** - read it carefully
2. **Verify MongoDB is running:** `net start MongoDB`
3. **Verify ports are correct:**
   - Backend: 5000
   - Frontend: 3002
4. **Restart everything** - stop and start again
5. **Clear browser cache:** Ctrl + Shift + Delete
6. **Check documentation:**
   - `QUICK_START.md` - 3-step guide
   - `SETUP_GUIDE.md` - detailed setup
   - `PROJECT_OVERVIEW.md` - complete docs

---

## 🎉 Success Indicators

### **Backend Working:**
```
✅ No errors in Terminal #1
✅ Shows "Backend server running on port 5000"
✅ http://localhost:5000/api/health shows success
```

### **Frontend Working:**
```
✅ No errors in Terminal #2
✅ Shows "Compiled successfully!"
✅ Browser opens to http://localhost:3002
✅ Can see login/register links
```

### **Everything Together:**
```
✅ Can register new user
✅ Can login with email/password
✅ Can see dashboard
✅ User info displays
✅ Can logout
✅ Protected routes work
```

---

## 💡 Tips & Tricks

- **Auto-reload on changes:** Use `npm run dev` instead of `npm start` in backend
- **Kill stuck processes:** `npx kill-port 5000` (backend) or `npx kill-port 3002` (frontend)
- **Clear database:** `db.users.deleteMany({})` in mongosh
- **Test API:** Use Postman or curl to test endpoints
- **Check logs:** Look at terminal output for error messages

---

**You're all set! 🚀 Follow the 3 steps above and you're ready to go!**

