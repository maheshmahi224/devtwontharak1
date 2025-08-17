# Task Manager API

A simple Task Manager REST API built with Express.js, MongoDB (Mongoose), JWT authentication, and request validation using Joi.

## Features
- User signup and login
- JWT-based auth for protected routes
- CRUD for tasks (title, completed)
- Validation for request bodies
- Health check at `/health`

## Setup
1) Install dependencies
```
npm install
```
2) Create `.env` (see `.env.example`)
3) Start server
```
npm start
```

## Environment Variables
- `MONGO_URI` Mongo connection string
- `JWT_SECRET` Secret for signing JWTs
- `PORT` Optional, defaults to 5000

## Endpoints
- `POST /api/users/signup`
- `POST /api/users/login`
- `GET /api/tasks` (auth)
- `POST /api/tasks` (auth)
- `GET /api/tasks/:id` (auth)
- `PUT /api/tasks/:id` (auth)
- `DELETE /api/tasks/:id` (auth)
- `GET /health`

