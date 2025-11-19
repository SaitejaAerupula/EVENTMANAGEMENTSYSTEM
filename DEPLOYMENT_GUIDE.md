# Event Management Platform - Production Deployment Guide

## Overview
This guide walks through deploying the Event Management Platform to production using:
- **Database**: MongoDB Atlas (cloud)
- **Backend**: Heroku or Railway (Node.js)
- **Frontend**: Vercel (React)
- **Domain**: Custom domain with SSL

**Estimated Time**: 1.5-2 hours
**Current Status**: Ready to deploy (all code complete and tested)

---

## Step 1: MongoDB Atlas Setup (30 minutes)

### 1.1 Create MongoDB Atlas Account
1. Go to https://www.mongodb.com/cloud/atlas
2. Click "Try Free" or "Sign Up"
3. Create account with email/password
4. Verify email address

### 1.2 Create Cluster
1. After login, click "Create a Deployment"
2. Choose "Free" tier (M0 - 512MB storage)
3. Select region closest to your users
4. Cloud Provider: AWS (default)
5. Cluster Name: `event-management-prod`
6. Click "Create"
7. Wait 5-10 minutes for cluster to initialize

### 1.3 Get Connection String
1. Click "Connect" on your cluster
2. Choose "Drivers" tab
3. Select "Node.js" driver
4. Copy the connection string
5. Format: `mongodb+srv://username:password@cluster.mongodb.net/event_management?retryWrites=true&w=majority`

### 1.4 Create Database User
1. In Atlas, go to "Database Access"
2. Click "Add New Database User"
3. Username: `eventapp`
4. Auto-generate password (copy it!)
5. Database User Privileges: "Read and write to any database"
6. Add User

### 1.5 Whitelist IP
1. In Atlas, go to "Network Access"
2. Click "Add IP Address"
3. Enter: `0.0.0.0/0` (allows all IPs - for production, restrict to your server IP)
4. Click "Confirm"

### 1.6 Get Final Connection String
```
mongodb+srv://eventapp:YOUR_PASSWORD@cluster.mongodb.net/event_management?retryWrites=true&w=majority
```

---

## Step 2: Backend Deployment to Heroku (30 minutes)

### 2.1 Prepare Backend
```powershell
cd "c:\Users\91756\Desktop\4-1\event management system\backend"
```

### 2.2 Create Heroku Account & Install CLI
1. Go to https://www.heroku.com/
2. Sign up (free account)
3. Download Heroku CLI: https://devcenter.heroku.com/articles/heroku-cli
4. Install it
5. Verify: `heroku --version`

### 2.3 Login to Heroku
```powershell
heroku login
```
(Opens browser for authentication)

### 2.4 Create Heroku App
```powershell
heroku create event-management-api
```
(Replace with unique app name if taken)

### 2.5 Set Environment Variables
```powershell
heroku config:set MONGODB_URI="mongodb+srv://eventapp:PASSWORD@cluster.mongodb.net/event_management?retryWrites=true&w=majority"
heroku config:set JWT_SECRET="your_jwt_secret_key_here"
heroku config:set NODE_ENV="production"
heroku config:set PORT=5000
```

Optional (for Razorpay):
```powershell
heroku config:set RAZORPAY_KEY_ID="your_key_id"
heroku config:set RAZORPAY_KEY_SECRET="your_key_secret"
```

### 2.6 Update Backend package.json
Ensure `start` script exists in backend/package.json:
```json
"scripts": {
  "start": "node server.js",
  "dev": "nodemon server.js"
}
```

### 2.7 Deploy to Heroku
```powershell
git add .
git commit -m "Prepare for production deployment"
git push heroku main
```

### 2.8 View Backend Logs
```powershell
heroku logs --tail
```

### 2.9 Get Backend URL
Your backend API will be at: `https://event-management-api.herokuapp.com`

---

## Step 3: Frontend Deployment to Vercel (20 minutes)

### 3.1 Prepare Frontend

Update `eventapp/.env.production`:
```
REACT_APP_API_URL=https://event-management-api.herokuapp.com
```

### 3.2 Create Vercel Account
1. Go to https://vercel.com
2. Sign up (GitHub, GitLab, or email)
3. Authorize Vercel to access your GitHub

### 3.3 Import Project to Vercel
1. Click "New Project"
2. Select your GitHub repository
3. Framework: React
4. Root Directory: `eventapp`
5. Environment Variables:
   - Name: `REACT_APP_API_URL`
   - Value: `https://event-management-api.herokuapp.com`
6. Click "Deploy"

### 3.4 Configure Build Settings
If deployment fails, configure:
- Build Command: `npm run build`
- Output Directory: `build`
- Install Command: `npm install`

### 3.5 Get Frontend URL
Your frontend will be at: `https://your-project-name.vercel.app`

---

## Step 4: Configure Backend API URL in Frontend

### 4.1 Update eventapp/src/services/api.js
```javascript
const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000';
```

### 4.2 Redeploy Frontend
```powershell
git add eventapp/src/services/api.js
git commit -m "Update API URL for production"
git push origin main
# Vercel auto-deploys on push
```

---

## Step 5: Connect Backend to Frontend (CORS)

### 5.1 Update backend/server.js
```javascript
const cors = require('cors');

app.use(cors({
  origin: ['https://your-project-name.vercel.app', 'http://localhost:3000'],
  credentials: true
}));
```

### 5.2 Deploy Backend Update
```powershell
git add backend/server.js
git commit -m "Add frontend URL to CORS"
git push heroku main
```

---

## Step 6: Custom Domain Setup (Optional - 15 minutes)

### 6.1 For Vercel Frontend
1. Go to Vercel Project Settings
2. Click "Domains"
3. Enter your domain: `events.yourdomain.com`
4. Vercel generates DNS records
5. Add DNS records to your domain provider
6. Vercel auto-provisions SSL certificate

### 6.2 For Heroku Backend
1. Go to Heroku App Settings
2. Click "Domains"
3. Add domain: `api.yourdomain.com`
4. Add DNS records provided
5. Heroku auto-provisions SSL

### 6.3 Update Frontend Environment
```
REACT_APP_API_URL=https://api.yourdomain.com
```

---

## Step 7: Testing Production System

### 7.1 Test Frontend
1. Go to `https://your-project-name.vercel.app`
2. Create new account
3. Test all features:
   - ✅ Login/Register
   - ✅ Browse vendors
   - ✅ Create booking
   - ✅ Payment flow
   - ✅ View notifications

### 7.2 Test Backend Endpoints
```powershell
# Test with curl or Postman
$headers = @{"Content-Type"="application/json"}

# Register
$body = @{"email"="test@prod.com"; "password"="test123"} | ConvertTo-Json
Invoke-WebRequest -Uri "https://event-management-api.herokuapp.com/api/auth/register" -Method POST -Headers $headers -Body $body

# Login
Invoke-WebRequest -Uri "https://event-management-api.herokuapp.com/api/auth/login" -Method POST -Headers $headers -Body $body
```

### 7.3 Check Database
1. Go to MongoDB Atlas
2. Click "Browse Collections"
3. Verify data being written

---

## Step 8: Monitoring & Maintenance

### 8.1 Heroku Monitoring
```powershell
# View logs
heroku logs --tail

# View app status
heroku status

# Scale dyno (if needed)
heroku dyno:scale web=2
```

### 8.2 Vercel Monitoring
1. Go to Vercel Dashboard
2. Check "Analytics" for traffic
3. Check "Deployments" for build status
4. Check "Logs" for errors

### 8.3 MongoDB Monitoring
1. Go to MongoDB Atlas Dashboard
2. Check cluster status
3. Monitor connections
4. Monitor storage usage

---

## Step 9: Database Migrations (Production)

If you need to update MongoDB schema:

```javascript
// backend/scripts/migrate.js
const mongoose = require('mongoose');
require('dotenv').config();

mongoose.connect(process.env.MONGODB_URI);

// Run migrations
const db = mongoose.connection;
db.on('connected', async () => {
  console.log('Connected to MongoDB');
  
  // Example: Add missing fields
  await User.updateMany({}, { role: 'customer' });
  
  console.log('Migration complete');
  process.exit(0);
});
```

Run before deployment:
```powershell
node backend/scripts/migrate.js
```

---

## Troubleshooting

### Backend not connecting to MongoDB
```
Check:
1. MongoDB URI in Heroku config vars
2. Database user has correct password
3. IP whitelist includes 0.0.0.0/0
4. Cluster is active and running
```

### Frontend getting CORS errors
```
Check:
1. Backend CORS configuration includes frontend URL
2. Both use HTTPS in production
3. Credentials flag is set if needed
4. Preflight requests are handled
```

### Frontend not loading API
```
Check:
1. REACT_APP_API_URL is set in Vercel environment
2. Backend URL is correct and online
3. Network tab in browser DevTools
4. Console for specific error messages
```

### Heroku app crashes
```
Check:
1. heroku logs --tail
2. All required environment variables set
3. MongoDB connection string is valid
4. Node version compatibility
```

---

## Production Checklist

- [ ] MongoDB Atlas cluster created and data migrated
- [ ] Heroku app created and backend deployed
- [ ] Vercel project created and frontend deployed
- [ ] Environment variables set in both platforms
- [ ] CORS configured for frontend domain
- [ ] Database backups configured (MongoDB Atlas)
- [ ] SSL certificates verified (should be automatic)
- [ ] Frontend tested on production URL
- [ ] Backend API tested with real requests
- [ ] Email notifications working (if configured)
- [ ] Razorpay payment working (if configured)
- [ ] Admin dashboard accessible
- [ ] All vendors and bookings data visible
- [ ] Monitor logs for errors
- [ ] Setup error tracking (optional: Sentry)

---

## Post-Deployment

1. **Update DNS Records**: Point domain to Vercel/Heroku
2. **Enable SSL**: Automatic on both platforms
3. **Setup Backups**: Configure MongoDB Atlas backups
4. **Monitor Logs**: Set up alerts for errors
5. **Performance**: Monitor response times and optimize
6. **Security**: Update API keys and secrets regularly

---

## Cost Estimation

- **MongoDB Atlas**: $0/month (free tier M0)
- **Heroku**: $0-50/month (free tier available, $7+/month for production)
- **Vercel**: $0/month (free tier sufficient for most cases)
- **Domain**: $10-15/year

**Total First Month**: ~$20-50 (domain + hosting)

---

## Next Steps

After successful production deployment:

1. Announce platform launch
2. Invite early users
3. Monitor system performance
4. Collect user feedback
5. Plan Phase 2 features
   - Advanced analytics
   - Mobile app
   - Social sharing
   - Loyalty rewards
   - AI recommendations

---

**Deployment Status**: Ready for immediate launch! 🚀
