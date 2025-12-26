# Mindmingle - Quick Setup Guide

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v4.4 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **Git** - [Download](https://git-scm.com/downloads)

## Step-by-Step Setup

### 1. Clone/Navigate to Project

```bash
cd mindmingle
```

### 2. Backend Setup

#### Install Dependencies
```bash
cd backend
npm install
```

#### Configure Environment Variables
The `.env` file is already created. Update it with your own credentials if needed:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/mindmingle
JWT_SECRET=mindmingle_secret_key_2024_change_this_in_production
CLIENT_URL=http://localhost:3001
```

**For OAuth (Optional):**
- Get Google OAuth credentials from [Google Cloud Console](https://console.cloud.google.com/)
- Get Facebook OAuth credentials from [Facebook Developers](https://developers.facebook.com/)
- Update `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `FACEBOOK_APP_ID`, `FACEBOOK_APP_SECRET`

#### Start MongoDB
In a new terminal:
```bash
mongod
```

#### Start Backend Server
```bash
npm run dev
# or
npm start
```

The backend will run on: **http://localhost:3000**

### 3. Frontend Setup

Open a new terminal:

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Start Frontend
```bash
npm start
```

The frontend will automatically open on: **http://localhost:3001**

## Testing the Application

### 1. Create an Account
1. Navigate to http://localhost:3001
2. Click "Sign Up"
3. Fill in the form:
   - Name: Test User
   - Email: test@example.com
   - Password: Test123 (must have uppercase, lowercase, and number)
4. Click "Sign Up"

### 2. Explore Features

#### Dashboard
- View your wellness statistics
- Access quick actions

#### Mindfulness Exercises
- Browse 8 pre-loaded exercises
- Filter by category and difficulty
- View detailed instructions

#### Track Mood
- Select your current mood
- Set intensity level
- Add triggers and notes
- View mood history with charts

#### Set Goals
- Create wellness goals
- Track progress
- Set target dates

#### Peer Support
- Share anonymous messages
- Respond to community messages
- Like helpful posts

#### Reminders
- Set reminders for exercises
- Choose frequency (Daily, Weekly, Custom)
- Toggle reminders on/off

## Troubleshooting

### MongoDB Connection Error
```bash
# Check if MongoDB is running
ps aux | grep mongod

# Start MongoDB
mongod
```

### Port Already in Use
```bash
# Change ports in:
# - backend/.env (PORT=3001)
# - frontend/package.json (proxy: "http://localhost:3001")
```

### Dependencies Issues
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### OAuth Not Working
OAuth requires proper callback URLs configured in Google/Facebook consoles:
- Google: http://localhost:3000/api/v1/auth/google/callback
- Facebook: http://localhost:3000/api/v1/auth/facebook/callback

## API Testing with Postman/Thunder Client

### 1. Sign Up
```
POST http://localhost:3000/api/v1/auth/signup
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "Test123",
  "name": "Test User"
}
```

### 2. Login
```
POST http://localhost:3000/api/v1/auth/login
Content-Type: application/json

{
  "email": "test@example.com",
  "password": "Test123"
}
```
Copy the `token` from the response.

### 3. Get Mindfulness Exercises
```
GET http://localhost:3000/api/v1/mindfulness-exercises
Authorization: Bearer <your_token>
```

### 4. Track Mood
```
POST http://localhost:3000/api/v1/mood-tracking
Authorization: Bearer <your_token>
Content-Type: application/json

{
  "mood": "Happy",
  "intensity": 7,
  "notes": "Had a great day!",
  "triggers": ["Exercise", "Weather"]
}
```

## Default Test Credentials

For development, you can use:
- **Email:** test@example.com
- **Password:** Test123

## Features Checklist

- [x] User Authentication (Email/Password)
- [x] OAuth (Google/Facebook) - requires credentials
- [x] Mindfulness Exercises (8 exercises)
- [x] Mood Tracking with Charts
- [x] Goals Management
- [x] Anonymous Peer Support
- [x] Reminder Management
- [x] Mobile Responsive Design
- [x] Web Accessibility
- [x] Input Validation
- [x] Error Handling

## Production Deployment

### Environment Variables
Update these for production:
- Change `JWT_SECRET` to a strong random string
- Use MongoDB Atlas for cloud database
- Update `CLIENT_URL` to your production domain
- Set `NODE_ENV=production`

### Build Frontend
```bash
cd frontend
npm run build
```

### Security Recommendations
- Use HTTPS in production
- Enable rate limiting
- Add helmet middleware
- Configure CORS properly
- Use environment-specific configs
- Regular security updates

## Git Commands

```bash
# View commit history
git log --oneline

# Create a new branch
git checkout -b feature/your-feature

# Check status
git status

# Add changes
git add .

# Commit
git commit -m "Your message"

# Push to remote
git push origin main
```

## Support

If you encounter any issues:
1. Check this guide
2. Review the main README.md
3. Check console logs in browser DevTools
4. Check terminal output for backend errors
5. Ensure MongoDB is running

## Next Steps

1. ✅ Set up the application
2. ✅ Test all features
3. 📝 Customize the design
4. 🎨 Add your branding
5. 🚀 Deploy to production
6. 📊 Monitor user feedback
7. 🔧 Add new features

---

Happy coding! 🚀




