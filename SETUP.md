# ProgNet Setup Guide

## Quick Start

### 1. Install Dependencies
```bash
npm run install-all
```

### 2. Database Setup

**No database setup needed!** 🎉

ProgNet uses **SQLite** - a built-in, file-based database that requires **zero configuration**.
- No MySQL installation required
- No database server to run
- Database file is created automatically at `server/prognet.db`
- All tables are created automatically on first run

### 3. Configure Server (Optional)

The `.env` file has been created in `server/.env`. You can customize these settings:

```env
PORT=5000
JWT_SECRET=your_secret_key_here
JWT_EXPIRE=7d
```

**Note:** No database configuration needed! SQLite is built-in and works automatically.

### 4. Start the Application

**Option A: Start both servers together**
```bash
npm run dev
```

**Option B: Start separately**

Terminal 1 (Backend):
```bash
cd server
npm start
```

Terminal 2 (Frontend):
```bash
cd client
npm start
```

### 5. Access the Application

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000/api

## Troubleshooting

### "ECONNREFUSED" Error
- **Problem:** Backend server isn't running
- **Solution:** Make sure the backend server is started (see step 4)

### Database Error
- **Problem:** Can't create or access database file
- **Solutions:**
  1. Make sure the `server/` directory is writable
  2. Check if `server/prognet.db` file exists (it's created automatically)
  3. Delete `server/prognet.db` if corrupted and restart the server
  4. No MySQL or database server needed - SQLite is built-in!

### "Cannot find module" Error
- **Problem:** Dependencies not installed
- **Solution:** Run `npm run install-all` again

### Port Already in Use
- **Problem:** Port 5000 or 3000 is already in use
- **Solution:** 
  - Change `PORT` in `server/.env` for backend
  - Or kill the process using the port:
    ```bash
    # Windows PowerShell
    netstat -ano | findstr :5000
    taskkill /PID <PID> /F
    ```

## First Time Setup Checklist

- [ ] All dependencies installed (`npm run install-all`)
- [ ] Backend server starts without errors (database created automatically)
- [ ] Frontend can connect to backend (no proxy errors)
- [ ] No MySQL or database server needed - SQLite is built-in!

## Creating Your First Admin User

After registering your first account, you can make yourself an admin by:

1. **Using SQLite command line:**
   ```bash
   sqlite3 server/prognet.db
   UPDATE users SET is_admin = 1 WHERE username = 'your_username';
   .quit
   ```

2. **Or use the admin panel** (if you already have an admin account to promote you)

3. **Or edit the database file directly** using any SQLite browser tool

## Need Help?

Check the console output for specific error messages. The server will show detailed error messages if something goes wrong.

