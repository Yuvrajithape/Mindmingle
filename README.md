# Mindmingle - Mental Wellness Platform

A comprehensive mental wellness web application built with the MERN stack (MongoDB, Express, React, Node.js) that provides mindfulness exercises, mood tracking, anonymous peer support, and reminder management.

## Features

### 🔐 User Authentication
- **Email & Password Authentication** with secure JWT tokens
- **OAuth Integration** with Google and Facebook
- Password validation with complexity requirements
- Secure password hashing with bcrypt

### 🧘 Mindfulness Exercises
- 8+ pre-loaded mindfulness exercises
- Categorized by type (Breathing, Meditation, Movement, Relaxation, Visualization)
- Difficulty levels (Beginner, Intermediate, Advanced)
- Detailed instructions and benefits for each exercise
- Filter exercises by category and difficulty

### 😊 Mood Tracking
- Track daily moods with 9 different mood options
- Intensity scale (1-10) for each mood entry
- Add triggers and notes to mood entries
- View mood history with interactive charts
- Mood statistics and patterns visualization
- Export mood data for analysis

### 🎯 Goal Management
- Create and track wellness goals
- Set target dates for goals
- Progress tracking (0-100%)
- Goal status management (In Progress, Completed, Paused)
- Visual progress indicators

### 💬 Anonymous Peer Support
- Share experiences anonymously
- Categorized messages (Anxiety, Depression, Stress, etc.)
- Like and respond to messages
- Safe and supportive community environment
- View your own messages separately

### ⏰ Reminder Management
- Set reminders for mindfulness exercises
- Flexible frequency options (Daily, Weekly, Weekdays, Weekends, Custom)
- Custom day selection
- Toggle reminders on/off
- Time-based notifications

## Technology Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - Secure authentication
- **Passport.js** - OAuth authentication (Google, Facebook)
- **bcrypt** - Password hashing
- **express-validator** - Input validation

### Frontend
- **React 18** - UI library
- **Material-UI (MUI)** - Component library
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **Recharts** - Data visualization
- **date-fns** - Date formatting

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn package manager

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

4. Configure environment variables in `.env`:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/mindmingle
JWT_SECRET=your_jwt_secret_key_here_change_in_production
JWT_EXPIRE=7d
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
FACEBOOK_APP_ID=your_facebook_app_id
FACEBOOK_APP_SECRET=your_facebook_app_secret
CLIENT_URL=http://localhost:3001
NODE_ENV=development
```

5. Start MongoDB:
```bash
mongod
```

6. Start the backend server:
```bash
npm start
# or for development with auto-reload
npm run dev
```

The backend server will run on http://localhost:3000

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The frontend will run on http://localhost:3001

## API Documentation

### Base URL
```
http://localhost:3000/api/v1
```

### Authentication Endpoints

#### Sign Up
- **POST** `/auth/signup`
- Body: `{ email, password, name }`
- Response: `{ message, token, user }`

#### Log In
- **POST** `/auth/login`
- Body: `{ email, password }`
- Response: `{ token, user }`

#### Get Current User
- **GET** `/auth/me`
- Headers: `Authorization: Bearer <token>`
- Response: `{ user }`

### Mindfulness Exercise Endpoints

#### Get All Exercises
- **GET** `/mindfulness-exercises`
- Query: `category`, `difficulty`
- Headers: `Authorization: Bearer <token>`
- Response: `{ count, mindfulnessExercises }`

#### Get Single Exercise
- **GET** `/mindfulness-exercises/:id`
- Headers: `Authorization: Bearer <token>`
- Response: `{ exercise }`

### Mood Tracking Endpoints

#### Track Mood
- **POST** `/mood-tracking`
- Headers: `Authorization: Bearer <token>`
- Body: `{ mood, intensity, notes, triggers }`
- Response: `{ message, moodEntry }`

#### Get Mood History
- **GET** `/mood-history`
- Headers: `Authorization: Bearer <token>`
- Query: `startDate`, `endDate`, `limit`
- Response: `{ count, moodHistory, statistics }`

#### Delete Mood Entry
- **DELETE** `/mood-tracking/:id`
- Headers: `Authorization: Bearer <token>`
- Response: `{ message }`

### Goal Endpoints

#### Create Goal
- **POST** `/goals`
- Headers: `Authorization: Bearer <token>`
- Body: `{ title, description, targetDate }`
- Response: `{ message, goal }`

#### Get Goals
- **GET** `/goals`
- Headers: `Authorization: Bearer <token>`
- Query: `status`
- Response: `{ count, goals }`

#### Update Goal
- **PUT** `/goals/:id`
- Headers: `Authorization: Bearer <token>`
- Body: `{ title, description, targetDate, status, progress }`
- Response: `{ message, goal }`

#### Delete Goal
- **DELETE** `/goals/:id`
- Headers: `Authorization: Bearer <token>`
- Response: `{ message }`

### Peer Support Endpoints

#### Send Message
- **POST** `/peer-support/connect`
- Headers: `Authorization: Bearer <token>`
- Body: `{ message, category }`
- Response: `{ message, messageData }`

#### Get Messages
- **GET** `/peer-support/messages`
- Headers: `Authorization: Bearer <token>`
- Query: `category`, `limit`, `page`
- Response: `{ count, totalCount, currentPage, totalPages, messages }`

#### Respond to Message
- **POST** `/peer-support/messages/:id/respond`
- Headers: `Authorization: Bearer <token>`
- Body: `{ message }`
- Response: `{ message, response }`

#### Like Message
- **PUT** `/peer-support/messages/:id/like`
- Headers: `Authorization: Bearer <token>`
- Response: `{ message, likes }`

### Reminder Endpoints

#### Set Reminder
- **POST** `/reminders`
- Headers: `Authorization: Bearer <token>`
- Body: `{ exercise, frequency, time, customDays }`
- Response: `{ message, reminder }`

#### Get Reminders
- **GET** `/reminders`
- Headers: `Authorization: Bearer <token>`
- Query: `isActive`
- Response: `{ count, reminders }`

#### Update Reminder
- **PUT** `/reminders/:id`
- Headers: `Authorization: Bearer <token>`
- Body: `{ exercise, frequency, time, customDays, isActive }`
- Response: `{ message, reminder }`

#### Toggle Reminder
- **PATCH** `/reminders/:id/toggle`
- Headers: `Authorization: Bearer <token>`
- Response: `{ message, isActive }`

#### Delete Reminder
- **DELETE** `/reminders/:id`
- Headers: `Authorization: Bearer <token>`
- Response: `{ message }`

## Web Accessibility Features

- Semantic HTML elements
- ARIA labels and roles
- Keyboard navigation support
- Focus indicators
- Screen reader compatibility
- Alt text for images
- Color contrast compliance
- Skip to main content link

## Validation & Error Handling

### Input Validation
- Email format validation
- Password complexity requirements
- Field length restrictions
- Date validation (no past dates for targets)
- Character limits for text inputs

### Error Messages
- Descriptive error messages
- User-friendly error alerts
- Field-specific validation errors
- Network error handling
- Authentication error handling

## Design & UX

### Color Theme
- Primary: Indigo (#6366f1)
- Secondary: Green (#10b981)
- Warning: Amber (#f59e0b)
- Error: Red (#ef4444)
- Consistent color usage throughout the app

### Responsive Design
- Mobile-first approach
- Breakpoints for tablets and desktops
- Touch-friendly interfaces
- Responsive navigation
- Adaptive layouts

### Material Design
- Material-UI components
- Elevation and shadows
- Typography hierarchy
- Spacing consistency
- Smooth transitions

## Git Workflow

The project uses Git for version control:

```bash
# Initialize repository
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit: Complete Mindmingle application"

# Add remote (if pushing to GitHub)
git remote add origin <your-repo-url>

# Push to remote
git push -u origin main
```

## Testing

### Manual Testing Checklist
- [ ] User can sign up with email/password
- [ ] User can log in with valid credentials
- [ ] User cannot log in with invalid credentials
- [ ] User can view mindfulness exercises
- [ ] User can filter exercises by category/difficulty
- [ ] User can view exercise details
- [ ] User can track mood with all required fields
- [ ] User can view mood history with charts
- [ ] User can create goals
- [ ] User can update goal progress
- [ ] User can send anonymous peer support messages
- [ ] User can respond to messages
- [ ] User can like messages
- [ ] User can set reminders
- [ ] User can toggle reminders on/off
- [ ] App is responsive on mobile devices
- [ ] All forms have proper validation
- [ ] Error messages are displayed appropriately

## Security Features

- Password hashing with bcrypt
- JWT token authentication
- Environment variable protection
- Input sanitization
- SQL injection prevention (via Mongoose)
- XSS protection
- CORS configuration
- Secure HTTP headers

## Future Enhancements

- Email notifications for reminders
- Push notifications
- Data export functionality
- Advanced analytics dashboard
- Therapist connection feature
- Meditation timer
- Breathing exercise animations
- Journal entry feature
- Weekly progress reports
- Community groups
- Video meditation guides

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Support

For support, please contact the development team or open an issue in the repository.

## Acknowledgments

- Material-UI for the component library
- Recharts for data visualization
- MongoDB for the database
- Express.js for the backend framework
- React for the frontend library

---

Built with ❤️ for mental wellness




