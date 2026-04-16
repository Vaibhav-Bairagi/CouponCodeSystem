===============================
Coupon System - Assignment
===============================

🔹 Tech Stack:
- ASP.NET Core 8 Web API
- Entity Framework Core
- SQL Server
- JWT Authentication
- HTML + JavaScript (Basic UI)

--------------------------------

🔹 Project Flow:

1. User Registration
- API: POST /api/auth/register
- User registers with Name, Email, Password
- Password is hashed using BCrypt
- Wallet is automatically created with balance = 0

--------------------------------

2. User Login (JWT Authentication)
- API: POST /api/auth/login
- User logs in using Email & Password
- JWT Token is generated and returned
- Token is stored in browser (localStorage)

--------------------------------

3. Authentication Flow
- All secure APIs use JWT token
- Token is passed in Authorization Header:
  Bearer <token>
- UserId is extracted from token (Claims)

--------------------------------

4. Wallet Check
- API: GET /api/wallet
- Returns wallet balance of logged-in user

--------------------------------

5. Coupon Redemption
- API: POST /api/coupon/redeem?code=XYZ

Flow:
✔ Coupon validated (exists, not expired, not used)
✔ Row locking used (UPDLOCK) for concurrency
✔ Duplicate request handled (Idempotency)
✔ Wallet balance updated
✔ Transaction created
✔ Coupon marked as redeemed

--------------------------------

6. Admin Reconcile
- API: POST /api/admin/reconcile
- Fixes inconsistent coupon states

--------------------------------

7. Frontend (UI)
- login.html → User login
- index.html → Wallet + Coupon operations
- Token-based authentication used
- Redirect after login

--------------------------------

🔹 Key Features:
✔ JWT Authentication
✔ Secure APIs
✔ Concurrency handling (UPDLOCK)
✔ Idempotent transactions
✔ Clean architecture
✔ Basic UI for demo

--------------------------------

🔹 How to Run:

1. Update Connection String in appsettings.json
2. Run SQL Server
3. Run project (Visual Studio)
4. Open:
   https://localhost:<port>/login.html
5. Register → Login → Test APIs via UI

--------------------------------

🔹 Notes:
- JWT Key must be at least 32 characters
- Ensure same user login while testing wallet

--------------------------------

Assignment Completed Successfully
