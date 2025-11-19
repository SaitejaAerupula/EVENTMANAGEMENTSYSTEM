# Frequently Asked Questions (FAQ)

## 🚀 Getting Started

### Q: How do I install the project?
**A:** Follow the Quick Start guide:
```bash
# Backend
cd backend && npm install && npm start

# Frontend (in another terminal)
cd eventapp && npm install && npm start
```
See [QUICK_START.md](./QUICK_START.md) for detailed steps.

### Q: What are the system requirements?
**A:** 
- Node.js 18 or higher
- MongoDB 5 or higher
- npm or yarn
- 500MB disk space

### Q: Do I need MongoDB installed locally?
**A:** For development, yes. For production, use MongoDB Atlas (free tier available).

### Q: What if I don't have MongoDB running?
**A:** Start MongoDB with:
```bash
# Windows
net start MongoDB

# macOS (with Homebrew)
brew services start mongodb-community

# Linux
sudo service mongod start
```

---

## 🔐 Authentication & Security

### Q: How do I reset my password?
**A:** Currently, email-based password reset is on the roadmap. For now, contact the admin or register a new account.

### Q: Are my credentials safe?
**A:** Yes! We use:
- bcryptjs with 10 salt rounds for password hashing
- JWT tokens with 7-day expiry
- CORS configuration to prevent unauthorized access
- Input validation on all endpoints

### Q: How long are JWT tokens valid?
**A:** 7 days from login. Tokens auto-refresh on page reload.

### Q: What if my JWT token expires?
**A:** You'll be automatically logged out and redirected to login page.

---

## 🎯 Features & Functionality

### Q: How do I become a vendor?
**A:** 
1. Click "Become a Vendor" in navigation
2. Fill out vendor registration form
3. Select service category
4. Submit for verification
5. Admin approves your profile

### Q: Can I change my service type?
**A:** Yes, update your vendor profile anytime.

### Q: How are vendors rated?
**A:** Customers can rate vendors 1-5 stars after completing a booking.

### Q: Can I have multiple service types?
**A:** Currently, one primary service type. Multi-type support coming in Phase 2.

### Q: How do bookings work?
**A:** 
1. Select event type and details
2. Optionally select preferred vendor
3. Confirm booking
4. Make payment
5. Event confirmed

### Q: Can I modify a booking?
**A:** Yes, before payment. After payment, contact support for changes.

### Q: Can I cancel a booking?
**A:** Yes, cancellations are allowed with refund processing.

---

## 💳 Payments

### Q: What payment methods are supported?
**A:** Currently Razorpay (supports UPI, cards, wallets in India). International options coming soon.

### Q: Is payment processing secure?
**A:** Yes, we use Razorpay's PCI-compliant gateway. Your card details never touch our servers.

### Q: How do refunds work?
**A:** Admins process refunds through the admin dashboard. Refunds appear in 3-5 business days.

### Q: I didn't receive my refund?
**A:** Contact support with your transaction ID for investigation.

### Q: Can I save payment methods?
**A:** Not yet, coming in Phase 2.

---

## 🔔 Notifications

### Q: How do I turn off notifications?
**A:** Settings coming in Phase 2. Currently, all notifications are sent.

### Q: Why am I not receiving email notifications?
**A:** Admin needs to configure SMTP credentials in .env file. Demo mode sends only in-app notifications.

### Q: Can I receive notifications via SMS?
**A:** Not currently, but planned for Phase 2.

---

## 🐛 Troubleshooting

### Q: Backend won't start - "Address already in use"
**A:** Another process is using port 5000:
```bash
# Find and kill process
Get-Process -Id (Get-NetTCPConnection -LocalPort 5000).OwningProcess | Stop-Process
```

### Q: Frontend shows "Cannot connect to server"
**A:** Check if backend is running:
```bash
# Backend should be running on localhost:5000
curl http://localhost:5000/api/health
```

### Q: "MongoDB connection failed"
**A:** Ensure MongoDB is running and connection string is correct in .env

### Q: "Cannot find module" error
**A:** Reinstall dependencies:
```bash
rm -rf node_modules package-lock.json
npm install
```

### Q: Form submission fails silently
**A:** Check browser console (F12) for error messages and backend logs.

### Q: Vendor search returns no results
**A:** 
- Ensure vendors are registered in database
- Correct service type is selected
- Vendor profile is verified

### Q: "Access Denied" for admin features
**A:** Ensure logged-in user has admin role. Use admin credentials:
```
Email: admin@test.com
Password: test@123
```

---

## 📊 Data & Database

### Q: How do I clear all data?
**A:** 
```bash
# Connect to MongoDB
mongo event_management

# Clear collections
db.users.deleteMany({})
db.vendors.deleteMany({})
db.bookings.deleteMany({})
```

### Q: Can I export data?
**A:** Yes, MongoDB Compass or command line:
```bash
mongoexport --db event_management --collection bookings --out bookings.json
```

### Q: How much data can the app handle?
**A:** Current setup handles 10,000+ bookings. For larger scale, use MongoDB Atlas M10+.

### Q: How do I backup my database?
**A:** MongoDB Atlas auto-backups daily. Local backups:
```bash
mongodump --db event_management --out ./backups
```

---

## 🚀 Deployment

### Q: How do I deploy to production?
**A:** Follow [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) for MongoDB Atlas, Heroku, and Vercel setup.

### Q: What's the cost of deployment?
**A:** 
- MongoDB Atlas: Free tier (512MB)
- Vercel: Free tier
- Heroku: Free tier (limited) or ~$7/month
- **Total: ~$0-7/month initially**

### Q: How do I setup a custom domain?
**A:** See deployment guide section 5. Point DNS records to Vercel/Heroku, auto-SSL provided.

### Q: Do I need a paid plan to go live?
**A:** No! You can use free tiers for all services.

### Q: How do I monitor production issues?
**A:** Check service dashboards:
- Vercel: Dashboard > Deployments
- Heroku: App logs via CLI
- MongoDB: Atlas dashboard

---

## 👥 Admin Features

### Q: How do I become an admin?
**A:** Contact database admin for role update. In development:
```bash
# Connect to MongoDB
mongo event_management
db.users.updateOne({email: "your@email.com"}, {$set: {role: "admin"}})
```

### Q: What can admins do?
**A:** 
- View platform statistics
- Manage users (suspend/activate)
- Verify vendors
- Monitor all bookings
- Track payments
- View analytics

### Q: How do I manage vendor verification?
**A:** Admin dashboard > Vendors tab > Click "Verify" button

### Q: Can I suspend users?
**A:** Yes, from Users tab. Suspended users can't login.

---

## 📱 Mobile & Responsive Design

### Q: Is the app mobile-friendly?
**A:** Yes! Fully responsive Bootstrap design works on all devices.

### Q: Do you have a native mobile app?
**A:** Not yet, coming in Phase 2 (React Native).

### Q: Why is it slow on mobile?
**A:** 
- Check internet speed
- Clear browser cache
- Disable unnecessary extensions
- Try different browser

---

## 🔄 Updates & Versioning

### Q: How often is the app updated?
**A:** Major updates quarterly, bug fixes as needed.

### Q: Will my data be preserved after updates?
**A:** Yes, database migrations handle updates safely.

### Q: How do I update the app locally?
**A:**
```bash
git pull origin main
npm install
npm start
```

---

## ✨ Phase 2 Features

### Q: When are new features coming?
**A:** Phase 2 planned for Q1 2025. See [NEXT_STEPS.md](./NEXT_STEPS.md) for roadmap.

### Q: Can I request a feature?
**A:** Yes! Open an issue on GitHub with details.

### Q: Planned features include?
**A:**
- Mobile app (React Native)
- Advanced analytics
- Loyalty rewards
- Real-time chat
- Social sharing
- AI recommendations

---

## 🤝 Support & Contribution

### Q: How do I report a bug?
**A:** Open issue on GitHub with:
- Bug description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

### Q: Can I contribute?
**A:** Yes! See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

### Q: How do I join the development team?
**A:** Excellent question! Fork the repo, submit PRs, and engage with issues.

### Q: Who maintains this project?
**A:** [Your Name/Organization] with community support.

---

## 📚 Learning Resources

### Q: Where do I learn more about the tech stack?
**A:** 
- React: [react.dev](https://react.dev)
- Node.js: [nodejs.org](https://nodejs.org)
- MongoDB: [mongodb.com/docs](https://mongodb.com/docs)
- Express: [expressjs.com](https://expressjs.com)

### Q: Can I use this as a learning project?
**A:** Absolutely! It's designed to teach full-stack development. All code is well-documented.

### Q: Is there a tutorial for the code?
**A:** See [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) for comprehensive documentation.

---

## ❓ Still Have Questions?

- Check [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) for detailed docs
- Review [ARCHITECTURE.md](./ARCHITECTURE.md) for system design
- Open an issue on GitHub
- Check [CONTRIBUTING.md](./CONTRIBUTING.md) for contribution questions

---

**Last Updated**: 2024  
**Version**: 2.0
