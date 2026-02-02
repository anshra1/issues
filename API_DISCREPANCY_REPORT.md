# Backend Issue: Missing userId in Signup Response

**Issue:**
The live server API (`POST /api/v1/auth/signup`) does not send back the `userId`. It only sends a message.

**Expected:**
It should send both the message and the `userId`.

**Root Cause:**
The backend code in this project is correct and sends the `userId`. The problem is likely that the live server is running an old version of the code.

**Consequence:**
The app crashes because it expects the `userId` to be there.
