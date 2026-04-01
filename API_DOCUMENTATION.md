# Internship Management System - API Documentation

## Base URL
All API endpoints are prefixed with `/api`

## Authentication
Most endpoints require authentication via JWT token. Include the token in the Authorization header:
```
Authorization: Bearer <your-token>
```

## Endpoints

### Authentication

#### POST /api/auth/login
Login and get JWT token.

**Request Body:**
```json
{
  "email": "student@gmail.com",
  "password": "student",
  "role": "student"
}
```

**Response:**
```json
{
  "token": "jwt-token-here",
  "user": {
    "id": "user1",
    "email": "student@gmail.com",
    "name": "Student User",
    "role": "student"
  }
}
```

#### POST /api/auth/signup
Register a new user.

**Request Body:**
```json
{
  "email": "newuser@example.com",
  "password": "password123",
  "name": "New User",
  "role": "student"
}
```

**Response:** Same as login response

#### GET /api/auth/verify
Verify JWT token and get current user.

**Headers:** `Authorization: Bearer <token>`

**Response:**
```json
{
  "user": {
    "id": "user1",
    "email": "student@gmail.com",
    "name": "Student User",
    "role": "student"
  }
}
```

### Positions

#### GET /api/positions
Get all internship positions (public).

**Response:** Array of positions

#### GET /api/positions/[id]
Get a specific position by ID.

#### POST /api/positions
Create a new position (requires company or admin role).

**Request Body:**
```json
{
  "title": "Full Stack Developer",
  "description": "Build scalable web applications",
  "location": "Remote",
  "salary": "$25/hr",
  "department": "engineering",
  "deadline": "2024-12-31",
  "companyName": "Tech Corp"
}
```

#### PUT /api/positions/[id]
Update a position (requires ownership or admin role).

#### DELETE /api/positions/[id]
Delete a position (requires ownership or admin role).

#### GET /api/positions/company/[companyId]
Get all positions for a specific company.

### Applications

#### GET /api/applications
Get applications (filtered by role):
- Students see their own applications
- Companies see applications to their positions
- Admins see all applications

**Query Parameters:**
- `studentId` - Filter by student ID
- `companyId` - Filter by company ID

#### GET /api/applications/[id]
Get a specific application.

#### POST /api/applications
Create a new application (student role only).

**Request Body:**
```json
{
  "positionId": "pos1"
}
```

#### PUT /api/applications/[id]
Update an application (status, etc.).

**Request Body:**
```json
{
  "status": "accepted"
}
```

#### DELETE /api/applications/[id]
Delete an application.

### Users

#### GET /api/users
Get all users (admin only).

#### GET /api/users/[id]
Get a specific user (own profile or admin).

#### POST /api/users
Create a new user (admin only).

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "User Name",
  "role": "student",
  "status": "active"
}
```

#### PUT /api/users/[id]
Update a user (own profile or admin).

#### DELETE /api/users/[id]
Delete a user (admin only).

### Evaluations

#### GET /api/evaluations
Get evaluations (filtered by role):
- Students see their own evaluations
- Supervisors see their evaluations
- Admins see all evaluations

**Query Parameters:**
- `studentId` - Filter by student ID
- `supervisorId` - Filter by supervisor ID

#### GET /api/evaluations/[id]
Get a specific evaluation.

#### POST /api/evaluations
Create a new evaluation (supervisor or admin role).

**Request Body:**
```json
{
  "studentId": "user1",
  "positionId": "pos1",
  "period": "Jan 2024 - Apr 2024",
  "dueDate": "2024-04-10"
}
```

#### PUT /api/evaluations/[id]
Update an evaluation (supervisor or admin role).

**Request Body:**
```json
{
  "status": "completed",
  "ratings": {
    "technicalSkills": 5,
    "communication": 4,
    "teamwork": 5,
    "problemSolving": 4,
    "overall": 5
  },
  "comments": "Excellent performance",
  "completedDate": "2024-04-08"
}
```

#### DELETE /api/evaluations/[id]
Delete an evaluation (supervisor or admin role).

## Error Responses

All errors follow this format:
```json
{
  "error": "Error message here"
}
```

**Status Codes:**
- `400` - Bad Request (missing/invalid parameters)
- `401` - Unauthorized (missing/invalid token)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `409` - Conflict (e.g., user already exists)
- `500` - Internal Server Error

## Database

The backend uses a file-based JSON database stored in `data/database.json`. In production, replace this with a proper database (PostgreSQL, MongoDB, etc.).

## Notes

- Passwords are currently stored in plain text for development. In production, use proper password hashing (bcrypt).
- JWT tokens expire after 7 days.
- The default JWT secret is `your-secret-key-change-in-production`. Change this in production!
