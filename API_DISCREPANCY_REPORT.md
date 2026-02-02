# API Signup Response Discrepancy Report

**Date:** 2 February 2026
**Status:** Confirmed
**Severity:** High (Causes Frontend Crash)

## Issue Description
There is a version mismatch between the deployed backend API (`https://api.ablip.org`) and the local codebase (`backend/`).

*   **Deployed API**: The live endpoint `POST /api/v1/auth/signup` returns only a `message` field. It **missing** the `userId`.
*   **Local Codebase**: The local file `backend/src/modules/auth/controller.ts` and the architecture diagram `USER_FLOW_DIAGRAMS.md` indicate that the response should include both `message` and `userId`.

## Evidence

### 1. Deployed API Response (via Curl)
Request:
```bash
curl -X POST https://api.ablip.org/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email": "test_user@example.com", "password": "TestPassword123!"}'
```
Response:
```json
{"message":"Signup created. Verify your email with the OTP sent."}
```
*(Note: `userId` is missing)*

### 2. Local Backend Code
File: `backend/src/modules/auth/controller.ts`
```typescript
export async function signup(req: Request, res: Response, next: NextFunction) {
  // ...
  const out = await svc.signupWithPassword(value.email, value.password);
  // Explicitly includes userId
  res.status(201).json({ message: 'Signup created...', userId: out.userId });
}
```

## Impact
The frontend application was configured to expect the `userId` in the signup response to immediately transition the user to the "Verify Email" screen with the correct context.
Because the deployed API returns `null` (or undefined) for this field, the frontend was crashing with a `type 'Null' is not a subtype of type 'String'` error when trying to cast the missing `userId`.

## Fix Implemented (Frontend)
The frontend `VerifyEmailPage` and `AppRouter` have been patched to treat `userId` as nullable (`String?`). This prevents the crash but means the verification flow relies on `email` instead of `userId` until the backend is updated.

## Recommendation
Deploy the latest version of the `backend/` code to the production server (`api.ablip.org`) to ensure the API response matches the codebase and architecture diagrams.
