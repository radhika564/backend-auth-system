# Backend Authentication System

A modular, production-structured **backend-only** authentication API built with **Node.js**, **Express.js**, **MongoDB Atlas**, **Mongoose**, **bcryptjs**, and **JSON Web Tokens (JWT)**.

No frontend files are included.

---

## Tech Stack

- **Node.js** & **Express.js** (`^5`)
- **MongoDB Atlas** & **Mongoose** (`^9`)
- **bcryptjs** — Password hashing and comparison
- **jsonwebtoken** — JWT signing and verification (`1d` expiration)
- **dotenv** — Environment variable management
- **cors** — Cross-Origin Resource Sharing configuration
- **nodemon** — Auto-reload development server

---

## Project Structure

```text
backend/
├── config/
│   └── db.js                 # MongoDB Atlas connection setup
├── controllers/
│   └── authController.js     # Signup, login, and profile logic
├── middleware/
│   └── authMiddleware.js     # JWT verification middleware
├── models/
│   └── User.js               # Mongoose User schema
├── routes/
│   └── authRoutes.js         # /api/auth route definitions
├── .env.example              # Environment variable template
├── .gitignore                # Git ignore rules
├── package.json              # Scripts and dependencies
├── README.md                 # Documentation and Postman guide
└── server.js                 # Express app entry point
```

---

## Setup Instructions

### 1. Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher (v20/v22 recommended)
- A free [MongoDB Atlas](https://www.mongodb.com/atlas) account

### 2. Set Up MongoDB Atlas

1. Log in to MongoDB Atlas and create a new **Cluster** (the free `M0` tier works great).
2. Under **Database Access**, add a database user with a strong password and **Read and write to any database** permissions.
3. Under **Network Access**, add your current IP address (or `0.0.0.0/0` temporarily for local development/testing — restrict this in production).
4. Click **Connect** on your cluster → **Drivers** → copy the Node.js connection string:
   ```text
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/auth_db?retryWrites=true&w=majority
   ```
5. Replace `<username>` and `<password>` with your database user credentials (URL-encode special characters in the password if needed).

### 3. Install Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Update `.env` with your actual values (never commit `.env` to Git):

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/auth_db?retryWrites=true&w=majority
JWT_SECRET=your_secure_random_secret
```

Optional environment variable:
- `CORS_ORIGIN` — Set to your allowed origin (for example, `https://your-app.example.com`). Defaults to `*` if unset.

To generate a strong random `JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### 5. Run the Server

**Development mode (auto-restart with nodemon):**

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

When configured properly, you will see:

```text
MongoDB connected: cluster0.xxxxx.mongodb.net/auth_db
Server running on port 5000
Health check: http://localhost:5000/api/health
```

---

## API Reference & Postman Testing Examples

Set a Postman base URL variable or use `http://localhost:5000`.

### 1. Health Check

- **Method:** `GET`
- **URL:** `http://localhost:5000/api/health`
- **Auth:** None

**Sample Response (`200 OK`):**

```json
{
  "success": true,
  "status": "ok",
  "database": "connected",
  "uptime": 12.345,
  "timestamp": "2026-12-29T07:40:00.000Z"
}
```

---

### 2. Signup (Register User)

- **Method:** `POST`
- **URL:** `http://localhost:5000/api/auth/signup`
- **Auth:** None
- **Headers:**
  - `Content-Type: application/json`
- **Body (raw → JSON):**

```json
{
  "name": "Alice Doe",
  "email": "alice@example.com",
  "password": "StrongPassword123"
}
```

**Success Response (`201 Created`):**

```json
{
  "success": true,
  "message": "User registered successfully.",
  "user": {
    "id": "67710a3b9c8d1e2f3a4b5c6d",
    "name": "Alice Doe",
    "email": "alice@example.com"
  }
}
```

**Common Error Responses:**
- `400 Bad Request` — Missing required fields, name shorter than 2 characters, invalid email format, or password shorter than 8 characters (or longer than 128 characters).
- `409 Conflict` — An account with this email already exists.

---

### 3. Login

- **Method:** `POST`
- **URL:** `http://localhost:5000/api/auth/login`
- **Auth:** None
- **Headers:**
  - `Content-Type: application/json`
- **Body (raw → JSON):**

```json
{
  "email": "alice@example.com",
  "password": "StrongPassword123"
}
```

**Success Response (`200 OK`):**

```json
{
  "success": true,
  "message": "Login successful.",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "67710a3b9c8d1e2f3a4b5c6d",
    "name": "Alice Doe",
    "email": "alice@example.com"
  }
}
```

> The JWT token expires in **1 day (`24h`)**.

**Common Error Responses:**
- `400 Bad Request` — Missing email/password or invalid email format.
- `401 Unauthorized` — `Invalid email or password.`

**Postman Tip (Optional Auto-Save Token):**
In the Login request's **Scripts → Post-response** tab in Postman, add:

```javascript
const res = pm.response.json();
if (res.token) {
  pm.collectionVariables.set("token", res.token);
}
```

---

### 4. Get Logged-In User Profile (Protected)

- **Method:** `GET`
- **URL:** `http://localhost:5000/api/auth/profile`
- **Auth (in Postman):**
  - Open the **Authorization** tab → select **Bearer Token** → paste the JWT from Login (or `{{token}}`), **OR**
  - Add a header manually:
    - `Authorization: Bearer <your_jwt_token>`

**Success Response (`200 OK`):**

```json
{
  "success": true,
  "user": {
    "id": "67710a3b9c8d1e2f3a4b5c6d",
    "name": "Alice Doe",
    "email": "alice@example.com",
    "createdAt": "2026-12-29T07:41:00.000Z",
    "updatedAt": "2026-12-29T07:41:00.000Z"
  }
}
```

**Common Error Responses:**
- `401 Unauthorized` — Missing token, malformed `Authorization` header, invalid token, or expired token.
- `404 Not Found` — User associated with the token no longer exists.

---

### Quick Negative Tests in Postman

1. **Duplicate Email:** Send the same `POST /api/auth/signup` payload twice → expects `409 Conflict`.
2. **Weak Password:** Send `password: "12345"` to `POST /api/auth/signup` → expects `400 Bad Request`.
3. **Invalid Email:** Send `email: "bad-email"` to `POST /api/auth/signup` → expects `400 Bad Request`.
4. **Wrong Password:** Send an incorrect password to `POST /api/auth/login` → expects `401 Unauthorized`.
5. **Protected Route Without Token:** Send `GET /api/auth/profile` with no `Authorization` header → expects `401 Unauthorized`.
6. **Protected Route With Bad Token:** Send `Authorization: Bearer fake.jwt.token` to `GET /api/auth/profile` → expects `401 Unauthorized`.

---

## Troubleshooting

- **`JWT_SECRET is not defined`:** Create `.env` from `.env.example` and set a non-empty `JWT_SECRET`.
- **`MONGO_URI is not defined`:** Make sure `.env` exists in `backend/` and includes `MONGO_URI`.
- **`MongoDB connection failed` / timeout:** Verify your Atlas username/password (URL-encode special characters like `@`, `#`, `:`), ensure your IP is allowed under **Network Access**, and confirm the URI starts with `mongodb+srv://`.
- **Port already in use:** Change `PORT` in `.env` (for example, `PORT=5001`).
