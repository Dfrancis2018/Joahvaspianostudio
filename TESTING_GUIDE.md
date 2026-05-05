# Joshva's Piano Studio - Complete Testing Guide

## Overview
This document provides comprehensive testing steps for all newly implemented features:
1. **Editable Image Banners** on home page (left/right sides)
2. **Enhanced Admin Login** with success/failure messages
3. **Authentication Guard** to protect admin pages
4. **Banner Management** in admin settings

---

## System Requirements
- Node.js v20+
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Network connectivity (for loading banner images)

---

## Setup Instructions

### 1. Initial Database Setup
```bash
npm run seed
```

Expected output:
```
✓ Database seeded
  Admin login: admin@joshvaspiano.com / Admin@1234
  Student login: priya@example.com / Student@123
  5 courses, 6 clips, 4 testimonials
```

### 2. Start the Server
```bash
npm run dev
# or
npm start
```

Expected output:
```
♪  Joshva's Piano Studio server running
   → http://localhost:3000
   → Admin: http://localhost:3000/admin
   → Health: http://localhost:3000/api/health
```

---

## Test Cases

### ✅ TEST 1: Home Page Structure & Banners
**URL:** `http://localhost:3000`

**Expected Behavior:**
1. Page loads with header navigation
2. Hero section displays with:
   - Eyebrow text: "New cohort opens June 2026"
   - Main heading: "Where craft meets sound"
   - Hero stats below (200+ students, 12 years, 4.9/5 rating)
3. **Left banner area** displays with placeholder text "Left Banner"
4. **Right banner area** displays with placeholder text "Right Banner"
5. Center content is not disturbed
6. Responsive on mobile (banners stack vertically)
7. All other sections load correctly:
   - Music Gallery
   - Courses
   - Testimonials
   - Book Demo
   - Newsletter

**Test Steps:**
```
1. Visit http://localhost:3000
2. Verify hero section with banners visible
3. Scroll through all sections
4. Test responsive design: Resize window to mobile (375px) and tablet (768px)
5. Verify no layout shifts or content overlap
```

---

### ✅ TEST 2: Admin Login - Successful Authentication
**URL:** `http://localhost:3000/admin`

**Credentials:**
- Email: `admin@joshvaspiano.com`
- Password: `Admin@1234`

**Expected Behavior:**
1. Login screen displays with logo
2. Form has Email and Password fields
3. After entering credentials and clicking "Sign in":
   - Button changes to "Signing in…" (disabled state)
   - Success message appears: "✓ Login successful! Redirecting..."
   - Message is visible for ~1 second
   - Page redirects to Dashboard
   - Admin app layout displays with sidebar and dashboard content

**Test Steps:**
```
1. Visit http://localhost:3000/admin
2. Enter admin@joshvaspiano.com in Email field
3. Enter Admin@1234 in Password field
4. Click "Sign in"
5. Verify success message appears
6. Wait for page redirect
7. Verify Dashboard page loads
```

---

### ✅ TEST 3: Admin Login - Failed Authentication
**URL:** `http://localhost:3000/admin`

**Test Case 3A: Invalid Email**
```
Email: wrong@example.com
Password: Admin@1234
```

Expected: Error message "✗ Invalid credentials"

**Test Case 3B: Invalid Password**
```
Email: admin@joshvaspiano.com
Password: wrongpassword
```

Expected: Error message "✗ Invalid credentials"

**Test Case 3C: Empty Fields**
```
Email: (empty)
Password: (empty)
```

Expected: Browser validation message or error on submit

**Expected Behavior:**
1. Error message displays in red
2. Button returns to normal "Sign in" state
3. User remains on login screen
4. Can retry login

**Test Steps:**
```
1. Visit http://localhost:3000/admin
2. Try Case 3A credentials
3. Verify error message
4. Clear and try Case 3B credentials
5. Verify error message
6. Try Case 3C (empty fields)
7. Verify appropriate handling
```

---

### ✅ TEST 4: Authentication Guard - Access Control
**Purpose:** Verify that unauthenticated users cannot access protected pages

**Test Steps:**
```
1. Visit http://localhost:3000/admin directly (without login)
   Expected: See login screen, NOT admin dashboard
   
2. Try to access direct URL: http://localhost:3000/admin?tab=courses
   Expected: See login screen only
   
3. Open browser DevTools → Application → Cookies
   Verify: No 'session' cookie before login
   
4. Complete admin login (from TEST 2)
   Verify: 'session' cookie appears in Application tab
   
5. Navigate between admin tabs (Dashboard, Home, Courses, Gallery, etc.)
   Expected: All pages load without redirect
   
6. Logout by clicking "Sign out" button
   Verify: Session cookie is cleared
   Verify: Redirected back to login screen
```

---

### ✅ TEST 5: Banner Management - Admin Settings
**Prerequisites:** Must be logged in as admin

**URL:** `http://localhost:3000/admin` → Click "Home" tab

**Expected Behavior:**
1. "Home" tab opens Settings page
2. Multiple settings cards visible:
   - Hero Section (eyebrow, title, subtitle)
   - Hero Stats (students, years, rating)
   - Contact & WhatsApp
   - Site Identity
   - **Hero Page Banners** (NEW)

3. Banners card contains:
   - "Left Banner Image URL" text field
   - "Right Banner Image URL" text field
   - Preview section with two columns:
     - Left: "Left Banner Preview" - shows placeholder if empty
     - Right: "Right Banner Preview" - shows placeholder if empty
   - "Save banners" button

**Test Steps - Add Banner Images:**

```
1. Scroll to "Hero Page Banners" section
2. In "Left Banner Image URL" field, enter a valid image URL:
   https://images.unsplash.com/photo-1459749411175-04bf5292ceea?w=400
   
3. In "Right Banner Image URL" field, enter another valid image URL:
   https://images.unsplash.com/photo-1511379938547-c1f69b13d835?w=400
   
4. Observe preview thumbnails update in real-time (optional)
5. Click "Save banners"
6. Verify toast message: "Settings saved" (green, top right)
7. Page should still be in settings
```

**Test Steps - Verify Home Page Updates:**

```
1. Visit http://localhost:3000 (public home page)
2. Check hero section - should now display:
   - Left image on left side
   - Center content unchanged
   - Right image on right side
3. Images should be properly sized (150px width, 400px height on desktop)
4. On mobile (375px), banners stack vertically (200px width, 250px height)
5. Click refresh - images should persist
```

**Test Steps - Update Banners:**

```
1. Go back to /admin → Home tab
2. Change URLs to different image URLs
3. Click "Save banners"
4. Return to home page
5. Verify new images display
6. Test removing banners: Clear both URLs and save
7. Verify banners show placeholder text again
```

---

### ✅ TEST 6: Non-Admin Student Login (Access Control)
**Purpose:** Verify student accounts cannot access admin pages

**Credentials:**
- Email: `priya@example.com`
- Password: `Student@123`

**Expected Behavior:**
1. Can login with these credentials
2. Receives error: "✗ Admin access required. Your account does not have admin privileges."
3. Remains on login screen
4. Cannot access dashboard or any admin pages

**Test Steps:**
```
1. Visit http://localhost:3000/admin
2. Enter priya@example.com
3. Enter Student@123
4. Click "Sign in"
5. Verify error message about admin access
6. Verify redirected back to login screen
7. Try direct URLs like /admin - still see login screen
```

---

### ✅ TEST 7: Admin Navigation & All Pages
**Prerequisites:** Must be logged in as admin

**Test Steps - Dashboard:**
```
1. Click "Dashboard" tab
2. Verify stats cards appear:
   - Courses count
   - Gallery clips count
   - Testimonials count
   - Total demos
   - Newsletter subscribers
3. Verify recent bookings table displays
```

**Test Steps - Home Settings:**
```
1. Click "Home" tab
2. Verify all settings cards load:
   - Hero Section
   - Hero Stats
   - Contact & WhatsApp
   - Site Identity
   - Hero Page Banners (NEW)
3. Make a small change to any field
4. Save and verify success message
```

**Test Steps - Courses:**
```
1. Click "Courses" tab
2. Verify list of 5 courses displays
3. Click edit (pencil icon) on any course
4. Verify edit modal opens
5. Make a change and save
6. Verify update succeeds
7. Close modal
```

**Test Steps - Gallery (Clips):**
```
1. Click "Gallery" tab
2. Verify list of 6 music clips displays
3. Click edit icon on any clip
4. Verify edit modal opens
5. Close modal
```

**Test Steps - Testimonials:**
```
1. Click "Testimonials" tab
2. Verify list of 4 testimonials displays
3. Verify each shows student name, course, rating, and published status
```

**Test Steps - Demos (Bookings):**
```
1. Click "Demos" tab
2. Verify empty state or demo list
3. If bookings exist, verify status dropdown works
```

**Test Steps - Newsletter:**
```
1. Click "Newsletter" tab
2. Verify subscribers list (if any)
```

---

### ✅ TEST 8: Logout & Session Management
**Prerequisites:** Must be logged in as admin

**Test Steps:**
```
1. Click "Sign out" button (bottom of sidebar)
2. Verify redirected to login screen
3. Check DevTools → Application → Cookies
4. Verify 'session' cookie is deleted
5. Verify cannot access admin pages anymore
6. Verify home page is still accessible
```

---

### ✅ TEST 9: Responsive Design - All Devices
**Test on each device size:**

**Desktop (1920px)**
```
✓ Banners visible on left/right of hero
✓ No horizontal scroll
✓ All navigation visible
✓ Layout looks balanced
```

**Tablet (768px)**
```
✓ Navigation becomes hamburger menu or wraps
✓ Banners still visible but may adjust size
✓ Content responsive
✓ No overflow issues
```

**Mobile (375px)**
```
✓ Banners stack vertically above/below hero content
✓ Hamburger menu for navigation
✓ Single column layout
✓ Text readable without horizontal scroll
✓ All buttons accessible
```

**Test Steps:**
```
1. Open DevTools (F12)
2. Click device toolbar (mobile icon)
3. Test at 375px (mobile)
4. Test at 768px (tablet)
5. Test at 1920px (desktop)
6. Verify responsive behavior at each breakpoint
```

---

### ✅ TEST 10: API Endpoints Verification
**Purpose:** Verify backend API endpoints work correctly

**Test with curl or Postman:**

```bash
# Get settings (public)
curl http://localhost:3000/api/settings

# Health check
curl http://localhost:3000/api/health

# Get admin settings (requires auth)
curl -b "session=<token>" http://localhost:3000/api/admin/settings

# Update settings (requires auth)
curl -X PATCH http://localhost:3000/api/admin/settings \
  -H "Content-Type: application/json" \
  -b "session=<token>" \
  -d '{"bannerLeftUrl":"https://example.com/left.jpg"}'
```

**Expected Responses:**
- 200 OK for successful requests
- 401 Unauthorized if no valid session
- 403 Forbidden if not admin
- Settings include bannerLeftUrl and bannerRightUrl fields

---

## Troubleshooting

### Issue: Banners not displaying on home page
**Solution:**
```
1. Check browser console for JavaScript errors
2. Verify image URLs are correct and accessible
3. Check network tab - see if images load
4. Verify settings were saved (check /api/settings endpoint)
```

### Issue: Login always fails
**Solution:**
```
1. Verify default credentials: admin@joshvaspiano.com / Admin@1234
2. Check database file exists: server/data/db.json
3. Run: npm run seed
4. Restart server
```

### Issue: Admin pages inaccessible after login
**Solution:**
```
1. Check browser console for errors
2. Verify session cookie is set
3. Check Network tab - verify /api/auth/me request succeeds
4. Try clearing browser cache and cookies
5. Restart server
```

### Issue: Banner images not updating
**Solution:**
```
1. Clear browser cache (Ctrl+Shift+Delete)
2. Verify URLs are valid (test in browser address bar)
3. Check if images require authentication
4. Verify settings save successfully (check db.json file)
5. Reload home page
```

---

## Performance Testing

**Expected Page Load Times:**
- Home page: < 2 seconds
- Admin login: < 1 second
- Dashboard: < 1.5 seconds
- Settings page: < 1 second

**Test Steps:**
```
1. Open DevTools → Network tab
2. Reload page
3. Check Total load time
4. Verify no failed requests (red status codes)
5. Check image loading times
```

---

## Security Testing

**Test Steps:**
```
1. Try accessing /admin without login
   → Should see login screen only
   
2. Try modifying session cookie in DevTools
   → Should invalidate session
   
3. Try SQL injection in login fields
   → Should be sanitized/validated
   
4. Verify HTTPS headers (in production)
   → Should have Secure flag on cookies
   
5. Try CSRF attack by accessing from different domain
   → Should fail with CORS errors
```

---

## Final Verification Checklist

Before marking all tests as passed:

- [ ] Home page displays with left and right banners
- [ ] Admin login shows success message and redirects
- [ ] Admin login shows error messages on failure
- [ ] Non-authenticated users see login screen only
- [ ] Admin pages are protected from unauthorized access
- [ ] Banner management is accessible in admin Home settings
- [ ] Banner images update on home page after saving
- [ ] All admin pages load without errors
- [ ] Logout clears session and returns to login
- [ ] Responsive design works on mobile, tablet, desktop
- [ ] All API endpoints return correct data
- [ ] No console errors or warnings
- [ ] Database persists data across server restarts

---

## Success Criteria

All tests pass when:

✅ Banners display correctly on home page  
✅ Admin login with authentication working  
✅ Protected pages only visible after login  
✅ Banner management in admin settings  
✅ All functionality works across devices  
✅ No errors in console  
✅ Database persists data  

---

## Contact & Support

For any issues, check:
1. Server logs for errors
2. Browser console (F12) for client-side errors
3. Database file: `server/data/db.json`
4. Network requests in DevTools Network tab

---

**Last Updated:** 2026-05-05  
**Version:** 1.0  
**Status:** Ready for testing
