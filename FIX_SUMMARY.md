# Fix for 401 Unauthorized Error

## Problem
The application was getting a `401 Unauthorized` error when calling `GET http://localhost:5001/api/auth/check` from the frontend.

## Root Cause
The issue was with the cookie configuration in `backend/src/lib/utils.js`. The original code used:
- `sameSite: "none"` 
- `secure: process.env.NODE_ENV === "production"` (false in development)

When `sameSite: "none"` is used, modern browsers **require** `secure: true` (HTTPS). However, in local development, we typically use HTTP (not HTTPS), so the cookies were being blocked by the browser.

## Solution Applied
Updated the cookie configuration to use different settings for development vs production:

**Development (HTTP):**
- `sameSite: "lax"` - allows cookies to be sent with same-site requests
- `secure: false` - works with HTTP

**Production (HTTPS):**
- `sameSite: "none"` - allows cross-origin requests
- `secure: true` - required for HTTPS

## Changes Made
✅ **File:** `fullstack-chat-app/backend/src/lib/utils.js`
- Updated `generateToken` function to use conditional cookie settings based on `NODE_ENV`

## Next Steps to Test the Fix

1. **Restart the Backend Server:**
   ```bash
   cd fullstack-chat-app/backend
   npm run dev
   ```

2. **Clear Browser Cookies:**
   - Open DevTools (F12)
   - Go to Application/Storage tab
   - Clear all cookies for localhost:5173 and localhost:5001
   - Or use Ctrl+Shift+Delete to clear browsing data

3. **Restart the Frontend:**
   ```bash
   cd fullstack-chat-app/frontend
   npm run dev
   ```

4. **Test the Application:**
   - Try to sign up with a new account
   - Try to log in with existing credentials
   - Refresh the page - the `/auth/check` endpoint should now work without 401 errors
   - Check browser DevTools Console for any errors

## Verification
After restarting both servers and clearing cookies:
- ✅ The `/auth/check` endpoint should return 200 OK (when logged in)
- ✅ Cookies should be visible in DevTools → Application → Cookies
- ✅ Authentication should persist across page refreshes
- ✅ No 401 errors in the console

## Additional Notes
- Make sure `NODE_ENV` is not set to "production" in your development environment
- The backend should be running on port 5001
- The frontend should be running on port 5173
- CORS is configured to allow credentials from localhost:5173
