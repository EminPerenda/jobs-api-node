# Jobs API

A RESTful API for tracking job applications, built with Node.js, Express, and MongoDB. Users can register, log in, and manage their own list of job applications (create, read, update, delete), with each user only able to access their own data.

## Features

- **User authentication** — registration and login with hashed passwords (bcryptjs) and JWT-based sessions
- **Protected job routes** — all job endpoints require a valid Bearer token
- **Per-user data isolation** — each job is tied to the user who created it
- **Input validation** — Mongoose schema validation with descriptive error messages
- **Centralized error handling** — custom error classes mapped to proper HTTP status codes
- **Security middleware** — Helmet, CORS, XSS sanitization, and rate limiting
- **API documentation** — interactive Swagger UI at `/api-docs`

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **Database:** MongoDB with Mongoose
- **Auth:** JSON Web Tokens (jsonwebtoken) + bcryptjs
- **Docs:** swagger-ui-express, yamljs
- **Security:** helmet, cors, xss-clean, express-rate-limit

## Project Structure

```
.
├── app.js                     # App entry point and middleware setup
├── controllers/
│   ├── auth.js                # Register / login logic
│   └── jobs.js                # Job CRUD logic
├── db/
│   └── connect.js             # MongoDB connection
├── errors/
│   ├── custom-api.js          # Base custom error class
│   ├── bad-request.js
│   ├── not-found.js
│   ├── unauthenticated.js
│   └── index.js
├── middleware/
│   ├── authentication.js      # JWT verification middleware
│   ├── error-handler.js       # Centralized error handler
│   └── not-found.js           # 404 handler
├── models/
│   ├── User.js                # User schema, password hashing, JWT signing
│   └── Job.js                 # Job schema
├── routes/
│   ├── auth.js
│   └── jobs.js
└── swagger.yaml                # OpenAPI spec for Swagger UI
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- A MongoDB connection string (local instance or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

1. Clone the repository and install dependencies:

   ```bash
   git clone <your-repo-url>
   cd jobs-api-node-main
   npm install
   ```

2. Create a `.env` file in the project root with the following variables:

   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   JWT_LIFETIME=30d
   PORT=3000
   ```

3. Start the server:

   ```bash
   node app.js
   ```

   The API will be available at `http://localhost:3000`, and Swagger docs at `http://localhost:3000/api-docs` (if wired up in `app.js`).

## API Reference

All routes are prefixed with `/api/v1`.

### Auth

| Method | Endpoint         | Description         | Auth required |
|--------|------------------|----------------------|----------------|
| POST   | `/auth/register` | Register a new user  | No             |
| POST   | `/auth/login`     | Log in and receive a JWT | No         |

**Register / Login request body:**
```json
{
  "name": "bob",
  "email": "bob@example.com",
  "password": "secret"
}
```

**Response:**
```json
{
  "user": { "name": "bob" },
  "token": "<jwt_token>"
}
```

### Jobs

All job routes require an `Authorization: Bearer <token>` header.

| Method | Endpoint      | Description              |
|--------|---------------|---------------------------|
| GET    | `/jobs`       | Get all jobs for the current user |
| POST   | `/jobs`       | Create a new job           |
| GET    | `/jobs/:id`   | Get a single job by ID     |
| PATCH  | `/jobs/:id`   | Update a job by ID         |
| DELETE | `/jobs/:id`   | Delete a job by ID         |

**Job object:**
```json
{
  "company": "Acme Inc",
  "position": "Backend Developer",
  "status": "pending"
}
```

`status` accepts one of: `interview`, `declined`, `pending` (defaults to `pending`).

## Error Handling

Errors are returned as JSON with a descriptive message and the appropriate HTTP status code, for example:

```json
{ "msg": "No job with id 64f1c2b8e421a2b9a4f3d111" }
```

