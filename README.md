# Task 6C: Database Integration and User Authentication

A comprehensive Node.js application demonstrating database integration with MongoDB and secure user authentication using JWT tokens.

## Features

- **User Authentication**: Complete registration and login system with JWT tokens
- **Database Integration**: MongoDB integration with Mongoose ODM
- **Secure API Endpoints**: Protected routes with authorization middleware
- **Form Data Management**: Store and retrieve form submissions with proper authorization
- **Role-based Access Control**: User and admin roles with different permissions
- **Security Features**: Rate limiting, CORS, Helmet security headers, input validation
- **Frontend Interface**: Complete web interface for testing all functionality

## Technology Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: bcryptjs, Helmet, CORS, Rate Limiting
- **Validation**: Express Validator
- **Frontend**: Vanilla HTML, CSS, JavaScript

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

## Installation

1. **Clone or download the project**
   ```bash
   cd TASK-6C
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   - Copy `config.env` and update the values:
   ```bash
   # Database Configuration
   MONGODB_URI=mongodb://localhost:27017/task6c_auth
   # For MongoDB Atlas: mongodb+srv://username:password@cluster.mongodb.net/task6c_auth
   
   # JWT Configuration
   JWT_SECRET=your_super_secret_jwt_key_here_make_it_long_and_random
   JWT_EXPIRES_IN=24h
   
   # Server Configuration
   PORT=3000
   NODE_ENV=development
   ```

4. **Start the server**
   ```bash
   # Development mode with auto-restart
   npm run dev
   
   # Production mode
   npm start
   ```

5. **Access the application**
   - Open `http://localhost:3000` in your browser
   - Or access the API directly at `http://localhost:3000/api`

## API Endpoints

### Authentication Endpoints

#### Register User
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

#### Login User
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer <jwt_token>
```

#### Update User Profile
```
PUT /api/auth/profile
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "John Updated",
  "email": "john.updated@example.com"
}
```

### Form Data Endpoints

#### Get All Form Data
```
GET /api/form-data
Authorization: Bearer <jwt_token>

# Query parameters:
?page=1&limit=10&category=technical&status=submitted
```

#### Get Single Form Data
```
GET /api/form-data/:id
Authorization: Bearer <jwt_token>
```

#### Create Form Data
```
POST /api/form-data
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "title": "Technical Support Request",
  "description": "Need help with database integration",
  "category": "technical",
  "data": {
    "priority": "high",
    "issue": "Database connection timeout",
    "environment": "production"
  }
}
```

#### Update Form Data
```
PUT /api/form-data/:id
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "title": "Updated Title",
  "status": "approved"  // Admin only
}
```

#### Delete Form Data
```
DELETE /api/form-data/:id
Authorization: Bearer <jwt_token>
```

#### Get Statistics (Admin Only)
```
GET /api/form-data/stats/overview
Authorization: Bearer <jwt_token>
```

### Health Check
```
GET /api/health
```

## Database Schema

### User Model
```javascript
{
  name: String (required, max 50 chars),
  email: String (required, unique, valid email),
  password: String (required, min 6 chars, hashed),
  role: String (enum: ['user', 'admin'], default: 'user'),
  createdAt: Date,
  updatedAt: Date
}
```

### FormData Model
```javascript
{
  title: String (required, max 100 chars),
  description: String (max 500 chars),
  category: String (enum: ['general', 'technical', 'business', 'personal', 'other']),
  data: Mixed (required, flexible JSON structure),
  status: String (enum: ['draft', 'submitted', 'approved', 'rejected']),
  submittedBy: ObjectId (ref: 'User'),
  submittedAt: Date,
  updatedAt: Date
}
```

## Security Features

1. **Password Hashing**: bcryptjs with salt rounds
2. **JWT Authentication**: Secure token-based authentication
3. **Rate Limiting**: Prevent brute force attacks
4. **CORS Protection**: Configurable cross-origin requests
5. **Helmet Security Headers**: Various HTTP security headers
6. **Input Validation**: Express Validator for request validation
7. **Authorization Middleware**: Role-based access control
8. **Environment Variables**: Sensitive data protection

## Frontend Features

- **Responsive Design**: Mobile-friendly interface
- **Real-time Updates**: Dynamic content loading
- **User Management**: Registration, login, logout
- **Form Submission**: Create and view form data
- **Admin Dashboard**: Statistics and management (admin users)
- **Error Handling**: User-friendly error messages

## Testing the Application

1. **Start the server** and open `http://localhost:3000`

2. **Register a new user** using the registration form

3. **Login** with your credentials

4. **Submit form data** using the form submission interface

5. **View your submissions** in the form data list

6. **Test admin features** by creating an admin user:
   ```javascript
   // In MongoDB or through API, update user role to 'admin'
   ```

## Project Structure

```
TASK-6C/
├── config/
│   └── database.js          # Database connection
├── middleware/
│   └── auth.js             # Authentication middleware
├── models/
│   ├── User.js             # User model
│   └── FormData.js         # Form data model
├── routes/
│   ├── auth.js             # Authentication routes
│   └── formData.js         # Form data routes
├── public/
│   └── index.html          # Frontend interface
├── config.env              # Environment variables
├── package.json            # Dependencies
├── server.js               # Main server file
└── README.md               # Documentation
```

## Error Handling

The application includes comprehensive error handling:

- **Validation Errors**: Input validation with detailed error messages
- **Authentication Errors**: Proper JWT error handling
- **Database Errors**: Mongoose validation and duplicate key errors
- **Rate Limiting**: Request limit exceeded messages
- **Global Error Handler**: Centralized error processing

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| MONGODB_URI | MongoDB connection string | mongodb://localhost:27017/task6c_auth |
| JWT_SECRET | Secret key for JWT tokens | Required |
| JWT_EXPIRES_IN | Token expiration time | 24h |
| PORT | Server port | 3000 |
| NODE_ENV | Environment mode | development |
| RATE_LIMIT_WINDOW_MS | Rate limit window | 900000 (15 min) |
| RATE_LIMIT_MAX_REQUESTS | Max requests per window | 100 |

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For issues or questions, please create an issue in the repository or contact the development team.
