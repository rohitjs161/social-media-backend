# VideoTube Backend

A RESTful API backend for a video streaming platform built with **Express.js**, **MongoDB**, and **Node.js**. This project provides complete authentication, user management, and video content handling features.

---

## 🎯 Project Overview

VideoTube Backend is a complete backend system for a video streaming application. It handles user authentication, profile management, video uploads (via Cloudinary), and content organization with features like playlists, subscriptions, likes, and comments.

---

## ✨ Features

### User Management
- **User Registration**: Create new user accounts with avatar and cover image uploads
- **User Authentication**: Login/Logout with JWT token-based authentication
- **Password Management**: Change password functionality with security checks
- **User Profiles**: Manage user account details and view channel profiles
- **Avatar & Cover Image**: Upload and update user profile images via Cloudinary
- **Watch History**: Track user's watched videos

### Content Management
- **Videos**: Upload and manage video content
- **Playlists**: Create and organize videos in playlists
- **Subscriptions**: Subscribe to channels
- **Likes**: Like/Unlike videos and comments
- **Comments**: Add and manage comments on videos
- **Tweets**: Share text updates

### Security
- **JWT Authentication**: Secure access and refresh token-based authentication
- **Password Encryption**: Bcrypt-based password hashing
- **CORS Protection**: Cross-Origin Resource Sharing configured
- **Request Validation**: Input validation for all endpoints

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Node.js |
| **Framework** | Express.js v4.21.2 |
| **Database** | MongoDB with Mongoose v8.9.3 |
| **Authentication** | JWT (jsonwebtoken) |
| **Password Security** | Bcrypt |
| **File Upload** | Multer & Cloudinary |
| **CORS** | CORS middleware |
| **Cookie Management** | Cookie-parser |
| **Environment** | Dotenv |
| **Development** | Nodemon |

---

## 📁 Project Structure

```
backend_project/
├── src/
│   ├── app.js                      # Express app configuration
│   ├── index.js                    # Application entry point
│   ├── constants.js                # Project constants (DB name)
│   ├── controllers/
│   │   └── user.controller.js      # User business logic
│   ├── models/
│   │   ├── user.model.js           # User schema & methods
│   │   ├── video.model.js          # Video schema
│   │   ├── comment.model.js        # Comment schema
│   │   ├── like.model.js           # Like schema
│   │   ├── playlist.model.js       # Playlist schema
│   │   ├── subscription.model.js   # Subscription schema
│   │   └── tweet.model.js          # Tweet schema
│   ├── routes/
│   │   └── user.routes.js          # User endpoints
│   ├── middelwares/
│   │   ├── auth.midelware.js       # JWT verification
│   │   └── multer.middleware.js    # File upload configuration
│   ├── db/
│   │   └── index.js                # MongoDB connection
│   └── utils/
│       ├── apiError.js             # Custom error handler
│       ├── apiResponse.js          # Standardized response format
│       ├── asyncHandler.js         # Async/await error wrapper
│       └── cloudinary.js           # Cloudinary upload service
├── public/                         # Static files
├── package.json
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites
- **Node.js** (v14 or higher)
- **npm** or **yarn**
- **MongoDB** (Local or MongoDB Atlas)
- **Cloudinary Account** (for file uploads)

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd backend_project
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Create Environment File
Create a `.env` file in the project root:
```bash
cp .env.example .env
```

### Step 4: Configure Environment Variables
Edit `.env` and add your configuration (see [Environment Variables](#environment-variables) section).

### Step 5: Run the Project
```bash
npm run dev
```

The server will start at `http://localhost:8000` (or your specified PORT).

---

## 🔐 Environment Variables

Create a `.env` file with the following variables:

```env
# Server
PORT=8000
CORS_ORIGIN=http://localhost:3000

# Database
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net
DB_NAME=videotube

# JWT Secrets
ACCESS_TOKEN_SECRET=your_access_token_secret_key
ACCESS_TOKEN_EXPIRY=7d
REFRESH_TOKEN_SECRET=your_refresh_token_secret_key
REFRESH_TOKEN_EXPIRY=30d

# Cloudinary
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

---

## 📡 API Endpoints

### Base URL
```
http://localhost:8000/api/v1
```

### User Routes (`/users`)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|----------------|
| POST | `/register` | Register new user | ❌ |
| POST | `/login` | Login user | ❌ |
| POST | `/logout` | Logout user | ✅ |
| POST | `/refresh-token` | Refresh access token | ❌ |
| POST | `/change-password` | Change password | ✅ |
| GET | `/current-user` | Get current user details | ✅ |
| PATCH | `/update-account` | Update account details | ✅ |
| PATCH | `/avatar` | Update user avatar | ✅ |
| PATCH | `/cover-image` | Update cover image | ✅ |
| GET | `/c/:username` | Get channel profile | ✅ |
| GET | `/history` | Get watch history | ✅ |

### Request/Response Examples

**Register User:**
```bash
POST /api/v1/users/register
Content-Type: multipart/form-data

{
  "username": "johndoe",
  "email": "john@example.com",
  "fullName": "John Doe",
  "password": "securePassword123",
  "avatar": <file>,
  "coverImage": <file> (optional)
}
```

**Login User:**
```bash
POST /api/v1/users/login

{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

---

## 💾 Database Models

### User Model
```javascript
{
  username: String (unique, lowercase),
  email: String (unique),
  fullName: String,
  avatar: String (Cloudinary URL),
  coverImage: String (Cloudinary URL),
  watchHistory: [ObjectId ref: Video],
  password: String (hashed),
  refreshToken: String,
  timestamps: true
}
```

### Other Models
- **Video**: Stores video metadata and URLs
- **Comment**: Video comments with user references
- **Like**: Likes on videos and comments
- **Playlist**: Grouped videos
- **Subscription**: Channel subscriptions
- **Tweet**: Short text updates

---

## 🔑 Key Features Implementation

### JWT Authentication
- Access tokens expire in 7 days
- Refresh tokens expire in 30 days
- Tokens stored in HTTP-only cookies for security

### Password Security
- Passwords hashed using bcrypt with 10 salt rounds
- Password comparison using `bcrypt.compare()`

### File Uploads
- Avatar and cover images uploaded to Cloudinary
- Multer handles local file storage temporarily
- Maximum file size: 16KB for JSON/URL-encoded requests

### Error Handling
- Centralized error handling with custom `apiError` class
- Async/await wrapper (`asyncHandler`) for error catching
- Standardized API responses with `apiResponse` class

### CORS Configuration
```javascript
- Origin: Configured via CORS_ORIGIN environment variable
- Credentials: Enabled for cookie-based authentication
```

---

## 🧪 Testing API Endpoints

Use **Postman** or **Thunder Client** with the following:

1. **Set Base URL**: `http://localhost:8000/api/v1`
2. **Register a user**: POST `/users/register`
3. **Login**: POST `/users/login` (Cookie will be set automatically)
4. **Access protected routes**: GET `/users/current-user` (will use the cookie)

---

## 📝 Development Scripts

```bash
# Start development server with nodemon
npm run dev

# Install dependencies
npm install

# Add a new dependency
npm install <package-name>

# Add dev dependency
npm install --save-dev <package-name>
```

---

## 🔍 Middleware Details

### Authentication Middleware (`auth.midelware.js`)
- Verifies JWT tokens from cookies or headers
- Validates token expiry and signature
- Attaches user information to request object

### Multer Middleware (`multer.middleware.js`)
- Handles file uploads (avatar, cover image)
- Sets upload destination to `public/temp`
- Validates file types and sizes

---

## 🚨 Error Handling

All endpoints return standardized error responses:

```javascript
{
  statusCode: 400,
  data: null,
  message: "Error description",
  success: false,
  errors: []
}
```

---

## 📈 Future Enhancements

- [ ] Video upload and processing
- [ ] Video streaming with HLS/DASH
- [ ] Recommendation algorithm
- [ ] Real-time notifications
- [ ] Video analytics and metrics
- [ ] Admin dashboard
- [ ] Rate limiting
- [ ] API documentation with Swagger
- [ ] Unit and integration tests
- [ ] Docker containerization

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

---

## 📄 License

This project is licensed under the **ISC License** - see the LICENSE file for details.

---

## 👤 Author

**Rohit Kumar**

---

## 📧 Support

For issues, questions, or suggestions, please open an issue on the repository.

---

## 🔗 Related Resources

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB & Mongoose](https://mongoosejs.com/)
- [JWT Authentication](https://jwt.io/)
- [Cloudinary Upload](https://cloudinary.com/)
- [Bcrypt Security](https://github.com/kelektiv/node.bcrypt.js)

---
 
**Status**: Active Development
