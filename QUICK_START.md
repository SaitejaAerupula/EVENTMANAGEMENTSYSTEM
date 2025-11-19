# 🚀 QUICK START - 3 Steps to Run Everything

## **BEFORE YOU START**
Make sure MongoDB is installed and running!

### Windows - Start MongoDB:
```powershell
net start MongoDB
```

---

## **Step 1: Start Backend (Terminal 1)**

```powershell
cd "c:\Users\91756\Desktop\4-1\event management system\backend"
npm start
```

✅ You should see:
```
🚀 Backend server running on port 5000
📍 API URL: http://localhost:5000
```

---

## **Step 2: Start Frontend (Terminal 2)**

```powershell
cd "c:\Users\91756\Desktop\4-1\event management system\eventapp"
npm start
```

✅ You should see:
```
Compiled successfully!
You can now view eventapp in the browser.
Local: http://localhost:3002
```

---

## **Step 3: Open Browser**

Go to: **http://localhost:3002/**

---

## ✅ Test It!

1. Click "Register"
2. Fill form:
   - Name: Test User
   - Email: test@example.com
   - Password: password123
   - Confirm: password123
3. Click "Register"
4. You're on Dashboard!
5. Click "Logout"
6. Click "Login"
7. Enter credentials
8. Welcome back!

---

## 🧪 Verify Everything Works

### Check Backend Health
```
Go to: http://localhost:5000/api/health
Should show: { "message": "Backend is running!" }
```

### Check MongoDB
```powershell
mongosh
use event-management
db.users.find()
```

### Check Frontend Token
1. Open Browser DevTools (F12)
2. Go to "Application" tab
3. Look for "token" in LocalStorage
4. Should show JWT token when logged in

---

## ⚠️ Troubleshooting

### Backend won't start
```
Solution: npm install
```

### MongoDB error
```
Solution: net start MongoDB
```

### Port already in use
```
Backend: Change PORT in .env
Frontend: npm start will ask for different port
```

### CORS error
```
Solution: Make sure both servers are running
Backend: http://localhost:5000
Frontend: http://localhost:3002
```

---

## 🛑 Stop Everything

1. Press `Ctrl+C` in backend terminal
2. Press `Ctrl+C` in frontend terminal
3. Stop MongoDB: `net stop MongoDB` (Windows)

---

## 📞 Need Help?

- Backend errors? Check: `backend/README.md`
- Frontend errors? Check browser console (F12)
- Database errors? Verify MongoDB is running

---

**Happy Coding! 🎉**
