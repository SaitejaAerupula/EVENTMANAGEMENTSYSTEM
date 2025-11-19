# 🧪 Step-by-Step Testing Guide

## Prerequisites ✅

- ✅ Backend running on http://localhost:5000
- ✅ Frontend running on http://localhost:3000
- ✅ MongoDB connected
- ✅ All servers compiled successfully

---

## Test 1: Customer Registration Flow (5 mins)

### Steps:
1. Open browser → http://localhost:3000
2. Click "Register" in navbar
3. Fill form:
   ```
   Name:              John Doe
   Email:             customer@test.com
   Password:          password123
   Confirm Password:  password123
   ```
4. Click "Register"

### Expected Result:
- ✅ Form validates (error if passwords don't match)
- ✅ Request sent to backend
- ✅ Password hashed in database
- ✅ JWT token generated
- ✅ Auto-redirected to Dashboard
- ✅ User logged in (see Logout button)

### Verification:
```javascript
// Check in browser console
localStorage.getItem('user')
localStorage.getItem('token')
// Should show user object with token
```

---

## Test 2: Login Flow (3 mins)

### Steps:
1. Click "Logout" button
2. Verify redirected to Home page
3. Click "Login" in navbar
4. Fill form:
   ```
   Email:    customer@test.com
   Password: password123
   ```
5. Click "Login"

### Expected Result:
- ✅ Authentication successful
- ✅ Token retrieved
- ✅ Auto-redirected to Dashboard
- ✅ User data shown

---

## Test 3: Browse Vendors (5 mins)

### Steps:
1. Click "Service Providers" in navbar
2. See service type dropdown (Photographer selected)
3. See input for city
4. Enter: `Delhi`
5. Click "Search"

### Expected Result:
- ✅ Vendor grid loads (may be empty if no vendors exist)
- ✅ Shows "No vendors found" if empty (this is OK for first test)
- ✅ Each vendor card shows:
   - Business name
   - Owner name
   - Rating stars
   - Location
   - Price range
   - Booking count
   - View Profile button

### If vendors exist, click a card:
- ✅ Modal opens with full profile
- ✅ Shows: Business details, reviews, ratings
- ✅ Close button works
- ✅ Can try different filters

---

## Test 4: Register as Vendor (10 mins)

### Steps:
1. Logout from customer account
2. Click "Become a Vendor" in navbar
3. Fill Personal Information:
   ```
   Full Name:         Jane Smith
   Email:             vendor@test.com
   Password:          vendor123456
   Confirm Password:  vendor123456
   Phone:             9876543210
   ```
4. Fill Business Information:
   ```
   Business Name:     Professional Photography
   Service Type:      Photographer
   Description:       Professional wedding and event photography
   City:              Mumbai
   State:             Maharashtra
   ```
5. Set Pricing:
   ```
   Min Budget:        15000
   Max Budget:        150000
   Response Time:     within-24-hours
   ```
6. Click "Register as Service Provider"

### Expected Result:
- ✅ All form fields validate
- ✅ Success message shown
- ✅ Redirected to Dashboard
- ✅ Vendor profile created in database

### Verification:
```javascript
// Check MongoDB
use event-management
db.vendors.find({ businessName: "Professional Photography" })
// Should return vendor document
```

---

## Test 5: Search for Newly Created Vendor (5 mins)

### Steps:
1. Open new browser tab
2. Go to http://localhost:3000
3. Register as new customer (different email)
4. Click "Service Providers"
5. Select "Photographer" type
6. Enter "Mumbai" as city
7. Click "Search"

### Expected Result:
- ✅ Vendor "Professional Photography" appears in results
- ✅ Shows Jane Smith as owner
- ✅ Shows 0 completed bookings
- ✅ No rating yet (or 0)
- ✅ Click vendor card to see full profile

---

## Test 6: Create Booking (5 mins)

### Steps:
1. Login as customer
2. Go to Dashboard (should show empty bookings table)
3. Scroll down to "Create Booking" form
4. Fill form:
   ```
   Event Name:  Marriage Reception
   Date:        (Select future date using calendar)
   Type:        Wedding
   Guests:      250
   Venue:        Grand Ballroom
   Budget:       150000
   Notes:        Need photography and catering services
   ```
5. Click "Create Booking"

### Expected Result:
- ✅ Form validates (error if date is past)
- ✅ Form submits successfully
- ✅ Booking appears in table above
- ✅ Shows correct details
- ✅ Status shows "Pending"
- ✅ "Pay Now" button appears
- ✅ Notification created (check bell icon)

### Verification:
```javascript
// Check localStorage
localStorage.getItem('bookings')
// Or check Dashboard - booking should appear
```

---

## Test 7: Make Payment (Razorpay) (5 mins)

### Prerequisites:
- Razorpay configured in `.env` with test keys (see note below)
- OR just test the flow without actual payment

### Steps:
1. In Dashboard booking table
2. Find your booking
3. Click "Pay Now" button

### Expected Result (If Razorpay Configured):
- ✅ Modal opens with order details
- ✅ Shows amount and event name
- ✅ "Continue to Payment" button appears
- ✅ Click button → Razorpay popup opens
- ✅ Use test card: `4111 1111 1111 1111`
- ✅ Enter any future expiry (e.g., 12/25)
- ✅ Enter any CVC (e.g., 123)
- ✅ OTP: Any 6 digits
- ✅ Payment processes
- ✅ Modal closes
- ✅ Booking status changes to "Paid"
- ✅ Notification sent

### Expected Result (If Razorpay NOT Configured):
- ✅ Modal shows error (this is expected)
- ✅ See "Payment gateway not configured" or similar
- ✅ This doesn't affect other tests

### Note on Razorpay Keys:
If you want to test payments:
1. Go to https://dashboard.razorpay.com
2. Sign up with email
3. Go to Settings → API Keys
4. Copy Key ID and Key Secret
5. Edit `backend/.env`:
   ```
   RAZORPAY_KEY_ID=your_key_id
   RAZORPAY_KEY_SECRET=your_key_secret
   ```
6. Restart backend
7. Try payment again

---

## Test 8: View Notifications (5 mins)

### Steps:
1. After creating booking (or payment), stay in Dashboard
2. Look for notification bell icon in navbar (top right)
3. See red badge with number (unread count)
4. Click bell icon
5. See dropdown with recent notifications

### Expected Result:
- ✅ Bell shows unread count
- ✅ Dropdown shows notification entries
- ✅ Each entry shows: icon, title, message, time
- ✅ See "Mark as Read" button
- ✅ See "Delete" button
- ✅ "View all" link appears

### Clicking "View all":
1. Taken to /notifications page
2. See full notification center
3. Tab options: All, Unread, Read
4. Multiple notifications listed
5. Can filter by tabs
6. Can delete or mark as read

### Expected Result:
- ✅ Page loads with all notifications
- ✅ Filtering works (click tabs)
- ✅ Unread count shows
- ✅ Timestamp shows for each
- ✅ Stats section shows totals

---

## Test 9: Update Booking (3 mins)

### Steps:
1. In Dashboard booking table
2. Find a booking
3. Click "Edit" button (if available)

### Expected Result:
- ✅ Modal opens with booking details
- ✅ Form is pre-filled with current data
- ✅ Can change fields
- ✅ Can save changes
- ✅ Booking updates in table

### Note:
If Edit button not visible, that's OK - shows only key features are working

---

## Test 10: Delete Booking (2 mins)

### Steps:
1. In Dashboard booking table
2. Find a booking
3. Click "Delete" button

### Expected Result:
- ✅ Confirmation asked
- ✅ Booking removed from table
- ✅ Database updated
- ✅ Notification sent (optional)

---

## Test 11: Multiple Bookings (5 mins)

### Steps:
1. Create 3-4 different bookings with different details
2. See all in table
3. Try filtering/sorting if available

### Expected Result:
- ✅ All bookings visible in table
- ✅ Each has correct details
- ✅ Can interact with each independently

---

## Test 12: Switch Between Customer and Vendor (5 mins)

### Steps:
1. Open 2 browser windows (or incognito window)
2. Window 1: Login as customer
3. Window 2: Login as vendor
4. Customer: Browse vendors
5. Vendor: See profile (if they check)

### Expected Result:
- ✅ Both can login simultaneously
- ✅ Different dashboards/pages
- ✅ Different permissions work

---

## Test 13: Error Handling (5 mins)

### Test Validation:
1. In registration form, leave fields empty
2. Click submit

### Expected Result:
- ✅ Error message appears
- ✅ Specifies which field is missing
- ✅ Form not submitted

### Test Wrong Credentials:
1. Go to login
2. Enter email: test@wrong.com
3. Enter password: wrongpassword
4. Click login

### Expected Result:
- ✅ Error: "Invalid email or password"
- ✅ Not logged in
- ✅ Still on login page

### Test SQL Injection (Optional):
1. In login email field, enter: `' OR '1'='1`
2. Try to login

### Expected Result:
- ✅ Email validation catches this
- ✅ Error shown
- ✅ Not vulnerable

---

## Test 14: Protected Routes (3 mins)

### Steps:
1. Try to access /dashboard without logging in
2. URL bar: http://localhost:3000/dashboard

### Expected Result:
- ✅ Page not displayed
- ✅ Redirected to /login
- ✅ Cannot access protected pages without auth

---

## Test 15: Responsive Design (5 mins)

### Steps:
1. Open http://localhost:3000 in browser
2. Press F12 (Developer Tools)
3. Click device toggle (phone icon)
4. Select "iPhone 12"

### Expected Result:
- ✅ Page responsive
- ✅ Navigation collapses to menu
- ✅ Tables scroll horizontally
- ✅ Forms stack properly
- ✅ All elements visible

### Try different sizes:
- ✅ Mobile (375px)
- ✅ Tablet (768px)
- ✅ Desktop (1920px)

---

## Summary Report Template

```
┌─────────────────────────────────────────┐
│     EVENT MANAGEMENT SYSTEM TEST REPORT │
└─────────────────────────────────────────┘

Date: _______________
Tester: _______________

CORE FEATURES:
☐ Registration         PASS / FAIL
☐ Login               PASS / FAIL
☐ Browse Vendors      PASS / FAIL
☐ Create Booking      PASS / FAIL
☐ Payment Processing  PASS / FAIL
☐ View Notifications  PASS / FAIL
☐ Vendor Registration PASS / FAIL

FUNCTIONALITY:
☐ Form Validation     PASS / FAIL
☐ Error Handling      PASS / FAIL
☐ Database Saving     PASS / FAIL
☐ Protected Routes    PASS / FAIL
☐ Responsive Design   PASS / FAIL

PERFORMANCE:
☐ Page Load Speed     PASS / FAIL
☐ API Response Time   PASS / FAIL
☐ DB Query Speed      PASS / FAIL

ISSUES FOUND:
1. _______________
2. _______________
3. _______________

NOTES:
_______________
_______________

OVERALL: ✅ PASS / ❌ FAIL
```

---

## If Tests Fail

### Backend Error
```powershell
# Check if backend is running
netstat -ano | findstr :5000

# If not, restart
cd backend && npm start
```

### Frontend Error
```powershell
# Check if frontend is running
netstat -ano | findstr :3000

# If not, restart
cd eventapp && npm start
```

### Database Error
```powershell
# Check MongoDB
Get-Service MongoDB

# If stopped, start it
Start-Service MongoDB
```

### API Connection Error
- Check browser console (F12)
- Look for CORS errors
- Verify both servers running
- Clear browser cache

### Payment Modal Error
- Razorpay keys not configured
- See Test 7 for setup instructions
- Not critical for other features

---

## Success Checklist

When all tests pass, you'll have verified:
- ✅ User authentication works
- ✅ Database operations work
- ✅ API calls work
- ✅ Frontend pages render
- ✅ Form validation works
- ✅ Error handling works
- ✅ Notifications work
- ✅ Payments work (if configured)
- ✅ UI is responsive
- ✅ Security measures in place

**Congratulations! Your platform is production-ready!** 🎉

---

## Next Steps After Testing

1. **Fix any issues found**
2. **Configure email notifications** (optional)
3. **Add more test data** (vendors, bookings)
4. **Build Admin Dashboard** (next phase)
5. **Deploy to production** (final phase)

---

**Estimated Testing Time: 45 minutes to 1 hour**
**Expected Result: All tests PASS** ✅
