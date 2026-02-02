# Backend Issue: Missing userId in Signup Response

**Issue:** The deployed signup endpoint (`POST /api/v1/auth/signup`) returns only `{"message": "..."}` but is expected to return `{"message": "...", "userId": "..."}`.

**Expected (based on local code):**
```json
{
  "message": "Signup created. Verify your email with the OTP sent.",
  "userId": "123e4567-e89b-12d3-a456-426614174000"
}
```

**Actual (deployed):**
```json
{
  "message": "Signup created. Verify your email with the OTP sent."
}
```

**Consequence:** Frontend crashes when trying to access `userId` from the response.