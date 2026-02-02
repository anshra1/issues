# Backend Issue: Missing userId in Signup Response

**Status:** Confirmed Production Mismatch
**Endpoint:** `POST /api/v1/auth/signup`

## The Problem
The deployed API at `https://api.ablip.org` is behaving differently from the local backend codebase.

### 1. Current Production Response (Incorrect)
The live server returns only a message:
```json
{
  "message": "Signup created. Verify your email with the OTP sent."
}
```
**Error:** The `userId` field is missing.

### 2. Expected Response (Correct)
According to `backend/src/modules/auth/controller.ts`, the response should be:
```json
{
  "message": "Signup created. Verify your email with the OTP sent.",
  "userId": "123e4567-e89b-12d3-a456-426614174000"
}
```

## Impact
The frontend crashes because it relies on the `userId` to navigate to the "Verify Email" screen.

## Root Cause
The production server appears to be running an **older version** of the backend code. The local code correctly includes the `userId` in the response, but the deployed version does not.

## Action Required
**Please deploy the latest backend code to production.**
This will ensure the API returns the `userId`, matching the local codebase and fixing the frontend crash.