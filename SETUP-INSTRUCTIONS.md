# Feedback Management System - Database Setup Instructions

## 📋 Current Status
✅ phpMyAdmin is running at: http://localhost:8080
✅ Node.js backend dependencies installed
✅ Database schema ready (setup-database.sql)

## 🚀 Next Steps to Complete Setup

### Step 1: Setup MySQL Database via phpMyAdmin
1. **Open phpMyAdmin**: http://localhost:8080
2. **Login Credentials**:
   - Server: `db` (or your MySQL host)
   - Username: `root` 
   - Password: `your_mysql_password`

3. **Create Database**:
   - Click "New" in the left sidebar
   - Create database named: `feedback_management`
   - Collation: `utf8mb4_unicode_ci`

4. **Import Schema**:
   - Select the `feedback_management` database
   - Click "Import" tab
   - Click "Choose File" and select: `backend/setup-database.sql`
   - Click "Import" button

### Step 2: Update Backend Configuration
If your MySQL credentials are different, update the connection in `backend/simple-backend.js`:

```javascript
const db = mysql.createConnection({
  host: 'localhost',
  user: 'your_mysql_username',      // Update this
  password: 'your_mysql_password',  // Update this
  database: 'feedback_management'
});
```

### Step 3: Start the Backend Server
```bash
cd backend
node simple-backend.js
```

### Step 4: Update Frontend API Configuration
Update `frontend/src/services/api.js` to point to the Node.js backend:

```javascript
const API_BASE_URL = 'http://localhost:3001';
```

## 🔧 API Endpoints Available

Once the backend is running, these endpoints will be available:

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Feedback Management
- `GET /api/feedback` - Get all feedback
- `POST /api/feedback` - Submit new feedback
- `PUT /api/feedback/:id` - Update feedback status
- `DELETE /api/feedback/:id` - Delete feedback

### User Management
- `GET /api/users` - Get all users (admin only)
- `GET /api/users/:id` - Get user profile

## 🐳 Alternative: Full Docker Setup

If you prefer to use the Spring Boot backend instead:

1. **Install Java 17+**: Download from Oracle or OpenJDK
2. **Install Maven**: Download from Apache Maven
3. **Update Environment Variables**: Add Java and Maven to PATH
4. **Run Spring Boot**: `mvn spring-boot:run` in the backend directory

## 📊 Database Tables Created

The setup-database.sql will create these tables:
- `users` - User accounts and profiles
- `feedback` - Feedback submissions
- `feedback_categories` - Feedback categories
- `feedback_tags` - Tagging system
- `feedback_comments` - Comments on feedback
- `feedback_attachments` - File attachments
- `feedback_votes` - Voting system
- `user_sessions` - Session management
- `system_settings` - Application settings
- `audit_logs` - Activity tracking

## 🎯 Test the Setup

After completing the setup:
1. Visit phpMyAdmin to verify tables are created
2. Test backend API: `curl http://localhost:3001/api/health`
3. Start frontend: `npm run dev` (in frontend directory)
4. Access application: `http://localhost:5173`

## 🔍 Troubleshooting

**Connection Issues:**
- Verify MySQL is running on port 3306
- Check MySQL credentials in phpMyAdmin and backend config
- Ensure `feedback_management` database exists

**Port Conflicts:**
- Backend runs on port 3001
- Frontend runs on port 5173
- phpMyAdmin runs on port 8080
- MySQL runs on port 3306

---
🚀 **Ready to proceed with Step 1 - Setting up the database via phpMyAdmin!**