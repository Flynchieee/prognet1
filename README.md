# ProgNet - Stack Overflow meets Temu Edition

A full-featured social Q&A platform built with React.js and SQLite (built-in database, no setup required!).

## Features

- **User Authentication**: Register, login, and secure JWT-based authentication
- **Profile Management**: Public profiles with customizable bio and avatar
- **Posting System**: Create posts with public or friends-only visibility
- **Friend System**: Add friends by username or email, manage friend requests
- **Voting System**: Upvote and downvote posts
- **Comments**: Comment on posts
- **Admin Panel**: Full admin dashboard with user/post moderation and command execution
- **Modern UI**: Reactive, animated interface with gradient designs

## Tech Stack

### Backend
- Node.js with Express
- SQLite database (built-in, no server needed!)
- JWT authentication
- bcrypt for password hashing

### Frontend
- React.js
- React Router for navigation
- Axios for API calls
- Framer Motion for animations
- React Icons

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- **No database server needed!** SQLite is built-in

### Installation

1. **Install dependencies**:
   ```bash
   npm run install-all
   ```

2. **Configure server (optional)**:
   - The `.env` file is created automatically
   - You can customize `PORT` and `JWT_SECRET` in `server/.env`
   - **No database configuration needed!** SQLite works automatically

3. **Start the application**:
   ```bash
   npm run dev
   ```

   This will start both the backend server (port 5000) and frontend (port 3000).

### Manual Setup

If you prefer to run them separately:

**Backend**:
```bash
cd server
npm install
npm start
```

**Frontend**:
```bash
cd client
npm install
npm start
```

## Database

ProgNet uses **SQLite** - a file-based database that requires **zero setup**!
- Database file: `server/prognet.db` (created automatically)
- No MySQL or database server needed
- All tables are created automatically on first run

Tables include:
- `users` - User accounts and profiles
- `posts` - User posts/questions
- `friendships` - Friend relationships
- `votes` - Post votes
- `comments` - Post comments
- `admin_actions` - Admin action logs

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Users
- `GET /api/users/:id` - Get user profile
- `GET /api/users/me/profile` - Get current user profile
- `PUT /api/users/me/profile` - Update profile
- `GET /api/users/search/:query` - Search users

### Posts
- `GET /api/posts` - Get all posts (with visibility filtering)
- `GET /api/posts/:id` - Get single post
- `POST /api/posts` - Create post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post
- `GET /api/posts/:id/comments` - Get post comments
- `POST /api/posts/:id/comments` - Add comment

### Friends
- `GET /api/friends` - Get friends list
- `POST /api/friends/request` - Send friend request
- `GET /api/friends/requests` - Get pending requests
- `POST /api/friends/accept/:id` - Accept friend request
- `DELETE /api/friends/:id` - Remove friend/reject request

### Votes
- `POST /api/votes/post/:id` - Vote on post
- `GET /api/votes/post/:id` - Get user's vote on post

### Admin
- `GET /api/admin/users` - Get all users
- `DELETE /api/admin/users/:id` - Delete user
- `POST /api/admin/users/:id/make-admin` - Promote to admin
- `POST /api/admin/users/:id/remove-admin` - Remove admin status
- `GET /api/admin/posts` - Get all posts
- `DELETE /api/admin/posts/:id` - Delete post
- `POST /api/admin/execute` - Execute admin command
- `GET /api/admin/actions` - Get admin actions log

## Default Admin

To create an admin user, you can either:
1. Use SQLite command: `sqlite3 server/prognet.db "UPDATE users SET is_admin = 1 WHERE username = 'your_username';"`
2. Use the admin panel to promote a user (if you already have an admin)
3. Use any SQLite browser tool to edit the database

## License

ISC

