# Mindmingle - Project Structure

## Overview
```
mindmingle/
├── backend/              # Node.js/Express backend
├── frontend/             # React frontend
├── README.md            # Main documentation
├── SETUP_GUIDE.md       # Setup instructions
└── .gitignore          # Git ignore file
```

## Backend Structure

```
backend/
├── config/
│   └── passport.js                    # OAuth configuration
├── controllers/
│   ├── authController.js              # Authentication logic
│   ├── mindfulnessController.js       # Mindfulness exercises logic
│   ├── moodController.js              # Mood tracking logic
│   ├── peerSupportController.js       # Peer support logic
│   └── reminderController.js          # Reminder management logic
├── middleware/
│   ├── auth.js                        # JWT authentication middleware
│   └── validators.js                  # Input validation middleware
├── models/
│   ├── User.js                        # User schema
│   ├── MoodEntry.js                   # Mood entry schema
│   ├── Goal.js                        # Goal schema
│   ├── PeerMessage.js                 # Peer message schema
│   └── Reminder.js                    # Reminder schema
├── routes/
│   ├── authRoutes.js                  # Authentication routes
│   ├── mindfulnessRoutes.js           # Mindfulness exercise routes
│   ├── moodRoutes.js                  # Mood tracking routes
│   ├── peerSupportRoutes.js           # Peer support routes
│   └── reminderRoutes.js              # Reminder routes
├── .env                               # Environment variables
├── .env.example                       # Environment template
├── .gitignore                         # Backend ignore rules
├── package.json                       # Backend dependencies
└── server.js                          # Express server entry point
```

## Frontend Structure

```
frontend/
├── public/
│   ├── index.html                     # HTML template
│   └── manifest.json                  # PWA manifest
├── src/
│   ├── components/
│   │   └── Layout/
│   │       └── Layout.js              # Main layout with sidebar
│   ├── context/
│   │   └── AuthContext.js             # Authentication context
│   ├── pages/
│   │   ├── Auth/
│   │   │   ├── Login.js               # Login page
│   │   │   ├── Signup.js              # Signup page
│   │   │   └── AuthSuccess.js         # OAuth success handler
│   │   ├── Dashboard/
│   │   │   └── Dashboard.js           # Dashboard page
│   │   ├── Mindfulness/
│   │   │   ├── MindfulnessExercises.js  # Exercise list
│   │   │   └── ExerciseDetail.js        # Exercise details
│   │   ├── Mood/
│   │   │   ├── MoodTracking.js        # Mood tracking form
│   │   │   ├── MoodHistory.js         # Mood history with charts
│   │   │   └── Goals.js               # Goal management
│   │   ├── PeerSupport/
│   │   │   └── PeerSupport.js         # Peer support community
│   │   └── Reminders/
│   │       └── Reminders.js           # Reminder management
│   ├── utils/
│   │   └── api.js                     # Axios configuration
│   ├── App.js                         # Main app component
│   ├── theme.js                       # Material-UI theme
│   ├── index.js                       # React entry point
│   ├── index.css                      # Global styles
│   └── styles.css                     # Custom CSS variables
├── .gitignore                         # Frontend ignore rules
└── package.json                       # Frontend dependencies
```

## Key Files Explanation

### Backend

#### `server.js`
- Express application setup
- MongoDB connection
- Middleware configuration
- Route mounting
- Error handling

#### `models/User.js`
- User schema with email/password
- OAuth integration (Google/Facebook)
- Password hashing
- Password comparison method

#### `middleware/auth.js`
- JWT token verification
- Protected route middleware
- Token generation utility

#### `controllers/authController.js`
- Signup logic
- Login logic
- OAuth callbacks
- User profile retrieval

#### `controllers/mindfulnessController.js`
- 8 pre-loaded mindfulness exercises
- Exercise filtering
- Exercise details

#### `controllers/moodController.js`
- Mood entry creation
- Mood history retrieval
- Statistics calculation
- Goal CRUD operations

#### `controllers/peerSupportController.js`
- Anonymous message posting
- Message retrieval with pagination
- Response functionality
- Like functionality

#### `controllers/reminderController.js`
- Reminder CRUD operations
- Frequency management
- Active/inactive toggling

### Frontend

#### `App.js`
- React Router setup
- Protected routes
- Public routes
- Authentication checks

#### `context/AuthContext.js`
- Authentication state management
- Login/logout functions
- User state persistence
- Token management

#### `components/Layout/Layout.js`
- Responsive sidebar navigation
- Mobile drawer
- User menu
- Main content area

#### `pages/Dashboard/Dashboard.js`
- Statistics cards
- Quick action buttons
- Motivational content

#### `pages/Mindfulness/MindfulnessExercises.js`
- Exercise cards grid
- Category/difficulty filters
- Exercise navigation

#### `pages/Mood/MoodTracking.js`
- Mood selection interface
- Intensity slider
- Trigger selection
- Notes input

#### `pages/Mood/MoodHistory.js`
- Line chart (Recharts)
- Pie chart for distribution
- Statistics display
- Mood entry list

#### `pages/PeerSupport/PeerSupport.js`
- Anonymous messaging
- Message filtering
- Reply functionality
- Like functionality

#### `pages/Reminders/Reminders.js`
- Reminder cards
- Frequency selection
- Custom day picker
- Toggle active status

## Technology Stack Details

### Backend Dependencies
```json
{
  "express": "Web framework",
  "mongoose": "MongoDB ODM",
  "bcryptjs": "Password hashing",
  "jsonwebtoken": "JWT authentication",
  "passport": "OAuth authentication",
  "passport-google-oauth20": "Google OAuth",
  "passport-facebook": "Facebook OAuth",
  "express-validator": "Input validation",
  "cors": "CORS middleware",
  "dotenv": "Environment variables",
  "node-cron": "Scheduled tasks"
}
```

### Frontend Dependencies
```json
{
  "react": "UI library",
  "react-router-dom": "Routing",
  "@mui/material": "Material-UI components",
  "@mui/icons-material": "Material icons",
  "@emotion/react": "CSS-in-JS",
  "axios": "HTTP client",
  "recharts": "Charts library",
  "date-fns": "Date utilities",
  "react-hook-form": "Form handling"
}
```

## Database Schema

### Collections

1. **users**
   - email, password, googleId, facebookId
   - name, profilePicture
   - timestamps

2. **moodentries**
   - userId, mood, intensity
   - notes, triggers, date
   - timestamps

3. **goals**
   - userId, title, description
   - targetDate, status, progress
   - timestamps

4. **peermessages**
   - senderId, anonymousName, message
   - category, likes, responses
   - timestamps

5. **reminders**
   - userId, exercise, frequency
   - time, customDays, isActive
   - timestamps

## API Endpoints Summary

### Authentication (5 endpoints)
- POST /auth/signup
- POST /auth/login
- GET /auth/me
- GET /auth/google
- GET /auth/facebook

### Mindfulness (2 endpoints)
- GET /mindfulness-exercises
- GET /mindfulness-exercises/:id

### Mood Tracking (5 endpoints)
- POST /mood-tracking
- GET /mood-history
- DELETE /mood-tracking/:id
- GET /goals
- POST /goals

### Peer Support (6 endpoints)
- POST /peer-support/connect
- GET /peer-support/messages
- GET /peer-support/messages/:id
- POST /peer-support/messages/:id/respond
- PUT /peer-support/messages/:id/like
- GET /peer-support/my-messages

### Reminders (6 endpoints)
- POST /reminders
- GET /reminders
- GET /reminders/:id
- PUT /reminders/:id
- DELETE /reminders/:id
- PATCH /reminders/:id/toggle

## Design System

### Colors
- **Primary:** #6366f1 (Indigo)
- **Secondary:** #10b981 (Green)
- **Warning:** #f59e0b (Amber)
- **Error:** #ef4444 (Red)
- **Background:** #f5f7fa
- **Surface:** #ffffff

### Typography
- **Font:** Inter, system fonts
- **Heading:** 700 weight
- **Body:** 400 weight

### Spacing
- xs: 0.25rem
- sm: 0.5rem
- md: 1rem
- lg: 1.5rem
- xl: 2rem

### Breakpoints
- xs: 0px
- sm: 600px
- md: 900px
- lg: 1200px
- xl: 1536px

## Security Features

1. **Password Security**
   - bcrypt hashing with salt rounds
   - Minimum 6 characters
   - Complexity requirements

2. **JWT Authentication**
   - Token expiration (7 days)
   - Secure token storage
   - Token validation on protected routes

3. **Input Validation**
   - Email format validation
   - Field length restrictions
   - XSS prevention
   - SQL injection prevention (via Mongoose)

4. **OAuth Security**
   - State parameter
   - PKCE support
   - Secure callback URLs

## Performance Optimizations

1. **Frontend**
   - Code splitting with React.lazy
   - Memoization where appropriate
   - Debounced search inputs
   - Optimized re-renders

2. **Backend**
   - Database indexing
   - Query optimization
   - Response pagination
   - Efficient data structures

3. **Assets**
   - Compressed images
   - Minified CSS/JS
   - Font optimization

## Accessibility Features

1. **Semantic HTML**
   - Proper heading hierarchy
   - Landmark regions
   - Lists and nav elements

2. **ARIA Labels**
   - Button descriptions
   - Input labels
   - Status messages

3. **Keyboard Navigation**
   - Tab order
   - Focus indicators
   - Keyboard shortcuts

4. **Screen Reader Support**
   - Alt text
   - ARIA live regions
   - Skip links
---




