# Quick Start Guide - Joshva's Piano Studio

## Getting Started in 5 Minutes

### Step 1: Initialize Database (First Time Only)
```bash
npm run seed
```

**Output:**
```
✓ Database seeded
  Admin login: admin@joshvaspiano.com / Admin@1234
  Student login: priya@example.com / Student@123
```

### Step 2: Start the Server
```bash
npm run dev
```

**Output:**
```
♪  Joshva's Piano Studio server running
   → http://localhost:3000
   → Admin: http://localhost:3000/admin
```

### Step 3: View the Application
- **Public Site:** http://localhost:3000
- **Admin Panel:** http://localhost:3000/admin

---

## Login with Default Credentials

**Admin Account:**
- Email: `admin@joshvaspiano.com`
- Password: `Admin@1234`

**Student Account (for testing):**
- Email: `priya@example.com`
- Password: `Student@123`

---

## Add Banner Images to Home Page

### From Admin Panel:
1. Go to http://localhost:3000/admin
2. Login with admin credentials
3. Click **"Home"** tab in sidebar
4. Scroll to **"Hero Page Banners"** section
5. Enter image URLs:
   - **Left Banner:** Any accessible image URL
   - **Right Banner:** Any accessible image URL

**Example URLs:**
```
https://images.unsplash.com/photo-1459749411175-04bf5292ceea?w=400
https://images.unsplash.com/photo-1511379938547-c1f69b13d835?w=400
```

6. Click **"Save banners"**
7. Go to http://localhost:3000 and refresh to see images

---

## What's New? 

### ✨ Editable Image Banners
- **Where:** Home page hero section
- **What:** Images on left and right sides of main content
- **How to Edit:** Admin → Home tab → Hero Page Banners section
- **Responsive:** Stacks vertically on mobile

### ✨ Enhanced Login
- **Success Message:** Shows "Login successful" before redirect
- **Error Messages:** Clear error feedback on failed login
- **Admin Only:** Non-admin accounts cannot access dashboard

### ✨ Protected Admin Pages
- **What:** Only admins can see Dashboard, Courses, Settings, etc.
- **How:** Session-based authentication with cookies
- **Security:** Non-authenticated users see login screen only

---

## File Locations

```
C:\Project\Dominic_AI\Claude\JoshvaPianoStudio-main/
├── public/
│   ├── index.html              ← Home page (updated with banners)
│   ├── css/styles.css          ← Styles (added banner styles)
│   ├── js/app.js               ← Public app (loads banners)
│   └── admin/
│       ├── index.html
│       └── admin.js            ← Admin panel (enhanced login)
├── server/
│   ├── config/
│   │   └── db.js               ← Database (added banner fields)
│   └── routes/
│       └── settings.js         ← Settings API (validates banners)
├── TESTING_GUIDE.md            ← Detailed test cases
├── IMPLEMENTATION_SUMMARY.md   ← Technical details
└── QUICK_START.md              ← This file
```

---

## Testing the New Features

### Test 1: View Banners
```
1. Go to http://localhost:3000
2. See "Left Banner" and "Right Banner" placeholders
3. Hero content in center is unchanged
```

### Test 2: Login with Success Message
```
1. Go to http://localhost:3000/admin
2. Enter: admin@joshvaspiano.com / Admin@1234
3. See: "✓ Login successful! Redirecting..."
4. Auto-redirects to Dashboard in 1 second
```

### Test 3: Add Banner Images
```
1. In admin panel, go to Home tab
2. Scroll to "Hero Page Banners"
3. Enter image URLs
4. Click "Save banners"
5. Go to public home page
6. See images on left and right!
```

### Test 4: Access Control
```
1. Try logging in with student account
2. See error: "Admin access required"
3. Cannot access dashboard
```

---

## Common Issues & Solutions

### Issue: Page shows "Left Banner" placeholder
**Solution:** Enter image URLs in admin settings → Home → Hero Page Banners

### Issue: Can't login
**Solution:** Verify credentials are exactly:
- Email: `admin@joshvaspiano.com`
- Password: `Admin@1234`

### Issue: Images not showing after saving
**Solution:**
1. Refresh home page (Ctrl+F5 for hard refresh)
2. Verify URLs are correct
3. Check image accessibility (paste URL in browser address bar)

### Issue: Admin pages don't load after login
**Solution:**
1. Clear browser cache
2. Try in incognito/private window
3. Check browser console (F12) for errors
4. Restart server

---

## Database File

**Location:** `server/data/db.json`

This file stores all data including:
- Users
- Courses
- Clips
- Testimonials
- Bookings
- Newsletter
- **Settings (with banner URLs)**

**To reset:** Run `npm run seed` again

---

## Important Notes

✅ **No new dependencies** - Uses existing libraries  
✅ **Fully responsive** - Works on mobile, tablet, desktop  
✅ **Backward compatible** - All existing features work  
✅ **Secure** - Admin pages protected by authentication  
✅ **Easy to maintain** - Clear code structure  

---

## Next Steps

1. **Run the server:** `npm run dev`
2. **View home page:** http://localhost:3000
3. **Login to admin:** http://localhost:3000/admin
4. **Add banner images:** Home tab → Hero Page Banners
5. **Test all features:** Follow `TESTING_GUIDE.md`

---

## Support

For detailed information, see:
- `IMPLEMENTATION_SUMMARY.md` - What changed and why
- `TESTING_GUIDE.md` - Complete test cases
- `public/admin/admin.js` - Admin panel source code
- `server/routes/settings.js` - Settings API documentation

---

**Ready to test?** Start with Step 1 above! 🎹
