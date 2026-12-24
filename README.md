<div align="center">

# REST API Guide

**A small, readable REST API with cookie-based authentication, built with TypeScript, Express 5 and MongoDB.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9-47A248?logo=mongodb&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19+-5FA04E?logo=nodedotjs&logoColor=white)

[Quick start](#quick-start) · [API](#api) · [How it works](#how-it-works) · [Project structure](#project-structure) · [Limitations](#limitations)

</div>

---

Users can register, log in, list accounts, and update or delete their own. The codebase is about 250 lines, split into routers, middleware, controllers and a database layer, so you can follow a request from start to finish in a few minutes.

## Quick start

You need [Node.js](https://nodejs.org) 20.19 or newer and a MongoDB database, either local or hosted on [MongoDB Atlas](https://www.mongodb.com/atlas).

**1. Clone and install**

```bash
git clone https://github.com/lebedevr/restapiguide.git
cd restapiguide
npm install
```

**2. Start MongoDB**

Skip this step if you already have a database. Otherwise, with Docker:

```bash
docker run -d --name restapiguide-mongo -p 27017:27017 mongo
```

**3. Configure the environment**

```bash
cp .env.example .env
```

| Variable | Description | Example |
| --- | --- | --- |
| `MONGO_URL` | MongoDB connection string | `mongodb://localhost:27017/restapiguide` |
| `SECRET` | Secret used when hashing passwords and session tokens | Output of `openssl rand -hex 32` |

Both are required. Changing `SECRET` later invalidates every existing password.

**4. Run**

```bash
npm start
```

The API is now at `http://localhost:8080` and restarts when you edit a file in `src`.

## API

| Method | Endpoint | Access | JSON body | Description |
| --- | --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | `username`, `email`, `password` | Create an account |
| `POST` | `/auth/login` | Public | `email`, `password` | Log in and receive the session cookie |
| `GET` | `/users` | Logged in | – | List all users |
| `PATCH` | `/users/:id` | Account owner | `username` | Change your username |
| `DELETE` | `/users/:id` | Account owner | – | Delete your account |

| Status | Meaning |
| --- | --- |
| `200` | Success |
| `400` | Missing or invalid input, email already registered, or no account with that email |
| `403` | Wrong password, not logged in, or not the account owner |

### Try it with curl

Register:

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"ada","email":"ada@example.com","password":"s3cret"}'
```

Log in and save the session cookie to `cookies.txt`:

```bash
curl -c cookies.txt -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"s3cret"}'
```

List users:

```bash
curl -b cookies.txt http://localhost:8080/users
```

```json
[
  {
    "_id": "6b2d5b3d9b7d5d44045e25b8",
    "username": "ada",
    "email": "ada@example.com",
    "__v": 0
  }
]
```

Update, then delete, your account, replacing `<id>` with your `_id`:

```bash
curl -b cookies.txt -X PATCH http://localhost:8080/users/<id> \
  -H "Content-Type: application/json" \
  -d '{"username":"lovelace"}'

curl -b cookies.txt -X DELETE http://localhost:8080/users/<id>
```

## How it works

A request to a protected route passes through two checks before it reaches the controller:

```mermaid
flowchart LR
    A[Request] --> B{isAuthenticated}
    B -- "no valid session" --> X[403]
    B -- "valid session" --> C{isOwner}
    C -- "someone else's account" --> X
    C -- "own account" --> D[Controller]
    D --> E[(MongoDB)]
```

- **Registering** generates a random salt and stores it with an HMAC-SHA256 hash of the password.
- **Logging in** recomputes the hash. If it matches, a new session token is saved on the user and sent back in the `ROMAN-AUTH` cookie.
- **`isAuthenticated`** looks up the user who holds that token and attaches them to the request.
- **`isOwner`** compares that user's ID with the `:id` in the URL. It guards `PATCH` and `DELETE`; `GET /users` only needs a login.

## Project structure

```text
src/
├── index.ts         # App setup, server and database connection
├── router/          # Maps endpoints to middleware and controllers
├── middlewares/     # isAuthenticated and isOwner
├── controllers/     # Request handlers
├── db/              # Mongoose schema and queries
└── helpers/         # Salt generation and hashing
```

