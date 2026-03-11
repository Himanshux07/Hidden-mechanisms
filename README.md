# Backend Notes — Express.js & Node.js

## 1. Basic Backend Request Flow

In Express.js, every request follows this path:

```
Client Request → Route → Middleware → Controller → Database → Response
```

Example:

```
Frontend → /login → verifyJWT middleware → controller → MongoDB → response
```

---

## 2. Request (req) and Response (res)

### req — contains data sent by the client

| Property       | What it holds              |
|----------------|----------------------------|
| `req.body`     | Form / JSON data           |
| `req.params`   | URL parameters (`:id`)     |
| `req.query`    | Query string (`?page=2`)   |
| `req.cookies`  | Cookies from browser       |
| `req.headers`  | Request headers            |
| `req.user`     | User added by auth middleware |

### res — used to send response back

```js
res.status(200)
res.json(data)
res.cookie(name, value)
res.clearCookie(name)
```

---

## 3. JWT Authentication

JWT = JSON Web Token — a signed identity token.

### Creating a token

```js
jwt.sign({ _id: userId }, process.env.ACCESS_TOKEN_SECRET)
```

### Verifying a token

```js
jwt.verify(token, process.env.ACCESS_TOKEN_SECRET)
// returns decoded payload → { _id: userId }
```

Secret is stored in `.env` file — never hardcode it.

---

## 4. Login Authentication Flow

```
User submits email + password
        ↓
Server verifies credentials
        ↓
Generate accessToken + refreshToken
        ↓
Send both tokens as cookies
        ↓
Browser stores cookies
        ↓
On next request → browser sends cookies automatically
        ↓
verifyJWT middleware reads and verifies token
        ↓
User authenticated → controller runs
```

---

## 5. Access Token vs Refresh Token

| Token          | Lifespan | Purpose                            |
|----------------|----------|------------------------------------|
| accessToken    | ~15 min  | Authenticate each request          |
| refreshToken   | ~7 days  | Generate new accessToken when expired |

Why two tokens? If accessToken leaks, damage is limited to 15 minutes.

---

## 6. Cookies

A cookie is small data stored in the browser by the server.

```js
// server sets cookie
res.cookie("accessToken", token, options)

// browser sends it automatically on future requests

// server reads it (needs cookie-parser)
req.cookies.accessToken
```

---

## 7. Cookie Security Options

```js
const options = {
  httpOnly: true,   // JS can't access it → prevents XSS
  secure: true      // only sent over HTTPS
}
```

| Option     | What it does                        | Protects against    |
|------------|-------------------------------------|---------------------|
| `httpOnly` | Blocks document.cookie in browser   | XSS attacks         |
| `secure`   | Cookie only sent over HTTPS         | Man-in-the-middle   |

---

## 8. verifyJWT Middleware

Purpose: protects routes — only authenticated users get through.

```
Request arrives
      ↓
Extract token from cookies or Authorization header
      ↓
No token → 401 Unauthorized
      ↓
jwt.verify(token, secret)
      ↓
Decode userId
      ↓
Find user in DB
      ↓
Attach to req.user
      ↓
Call next() → controller runs
```

---

## 9. Why req.user Exists

`req.user` is NOT built into Express — your auth middleware adds it.

```
verifyJWT runs → req.user = loggedInUser
```

Controllers can then use `req.user._id` for things like:
- Logout
- Update profile
- Create post
- Fetch user-specific data

---

## 10. Logout Flow

```
User clicks logout
      ↓
verifyJWT identifies the user
      ↓
Remove refreshToken from DB
      ↓
Clear cookies
      ↓
User logged out
```

```js
res.clearCookie("accessToken", options)
res.clearCookie("refreshToken", options)
```

---

## 11. dotenv

Loads environment variables from `.env` into `process.env`.

```env
PORT=5000
ACCESS_TOKEN_SECRET=your_secret_here
```

```js
import dotenv from "dotenv"
dotenv.config()

process.env.PORT // "5000"
```

Never commit `.env` to Git — add it to `.gitignore`.

---

## 12. asyncHandler

Wraps async route handlers so you don't need try/catch everywhere.

```js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next)
}
```

Usage:

```js
app.get("/users", asyncHandler(async (req, res) => {
  const users = await User.find()
  res.json(users)
}))
// errors are automatically caught and forwarded
```

---

## 13. ApiError

Custom error class to standardize error responses.

```js
throw new ApiError(401, "Unauthorized")
throw new ApiError(404, "User not found")
```

---

## 14. ApiResponse

Standardizes all success responses.

```js
res.status(200).json(new ApiResponse(200, data, "User logged in"))
```

Output:

```json
{
  "statusCode": 200,
  "data": { ... },
  "message": "User logged in",
  "success": true
}
```

---

## 15. .select() in Mongoose

Exclude sensitive fields from query results.

```js
User.findById(id).select("-password -refreshToken")
// returns user without password and refreshToken
```

`-` prefix means exclude that field.

---

## 16. validateBeforeSave: false

```js
user.refreshToken = newToken
await user.save({ validateBeforeSave: false })
```

Use when updating only one field (like refreshToken) and you don't want Mongoose to re-validate required fields like password.

---

## 17. Pagination

Split large data into pages.

```
GET /users?page=2&limit=10
```

```js
const page = parseInt(req.query.page) || 1
const limit = parseInt(req.query.limit) || 10

const users = await User.find()
  .skip((page - 1) * limit)
  .limit(limit)
```

| Page | Skip | Returns     |
|------|------|-------------|
| 1    | 0    | Items 1–10  |
| 2    | 10   | Items 11–20 |
| 3    | 20   | Items 21–30 |

---

## 18. Higher Order Function

A function that takes a function as argument or returns a function.

```js
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next)
}
```

Other examples: `Array.map()`, `Array.filter()`, `setTimeout(fn, ms)`

---

## 19. Middleware Flow in Express

Middleware runs in order. Each calls `next()` to pass control forward.

```
Request
  ↓
Middleware 1 (cookie-parser)
  ↓ next()
Middleware 2 (verifyJWT)
  ↓ next()
Controller
  ↓
Response
```

If any middleware doesn't call `next()`, the request stops there.

---

## 20. Why Authentication Middleware Matters

| Benefit             | Description                               |
|---------------------|-------------------------------------------|
| Security            | Only verified users access protected routes |
| User identification | Attaches req.user for controllers         |
| Token validation    | Ensures token is valid and not expired    |
| Route protection    | Blocks unauthorized access automatically  |

---

## Summary — Always Think Like This

```
Client Request
      ↓
Route Matching (/api/users/login)
      ↓
Middleware Chain (auth, validation, etc.)
      ↓
Controller Logic (business rules)
      ↓
Database Query (MongoDB via Mongoose)
      ↓
Response to Client
```

Every backend feature follows this exact pattern.
