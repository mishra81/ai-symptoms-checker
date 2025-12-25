# MongoDB Integration - Complete Setup Guide

## Step 1: Install MongoDB Locally

### Windows:
1. Download from: https://www.mongodb.com/try/download/community
2. Run installer, choose "Complete" installation
3. Install as a service
4. MongoDB runs on `mongodb://localhost:27017`

### Mac:
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

### Linux (Ubuntu):
```bash
sudo apt-get install -y mongodb
sudo systemctl start mongodb
sudo systemctl enable mongodb
```

## Step 2: Install MongoDB Driver

In your project terminal:
```bash
npm install mongodb
```

## Step 3: Update Environment Variables

Create or update `.env.local` in your project root:
```
GEMINI_API_KEY=your_gemini_api_key_here
MONGODB_URI=mongodb://localhost:27017
```

## Step 4: All Files Are Already Updated!

Your project already has MongoDB integration in place. Here's what was updated:

### Database Connection
- ✅ `lib/mongodb.js` - MongoDB connection utility

### API Routes (Backend)
- ✅ `app/api/auth/signup/route.js` - User registration with MongoDB
- ✅ `app/api/auth/login/route.js` - User login with MongoDB
- ✅ `app/api/check-symptoms/route.js` - Saves consultations to MongoDB
- ✅ `app/api/history/route.js` - Fetches user history from MongoDB
- ✅ `app/api/admin/consultations/route.js` - Admin dashboard data from MongoDB

### Client Pages (Frontend)
- ✅ `app/login/page.jsx` - Calls login API
- ✅ `app/signup/page.jsx` - Calls signup API
- ✅ `app/checker/page.jsx` - Saves symptoms to MongoDB via API
- ✅ `app/history/page.jsx` - Fetches history from MongoDB via API
- ✅ `app/admin/page.jsx` - Fetches all consultations from MongoDB

## Step 5: Run Your Application

```bash
npm run dev
```

Open browser: `http://localhost:3000`

## MongoDB Collections Created Automatically

When you use the app, these collections will be created:

1. **users** - Stores user accounts (email, password, name)
2. **consultations** - Stores all symptom checks and AI responses

## How It Works

1. User signs up → Saved to MongoDB `users` collection
2. User logs in → Verified against MongoDB `users` collection
3. User checks symptoms → Gemini API analyzes → Saved to MongoDB `consultations` collection
4. User views history → Fetched from MongoDB `consultations` collection filtered by user email
5. Admin logs in → Fetches all consultations from MongoDB `consultations` collection

## Admin Credentials

- Username: `admin`
- Password: `admin123`

## Verify MongoDB is Working

Open MongoDB Compass (GUI) or use MongoDB shell:

```bash
mongosh
use ai_symptoms_checker
db.users.find()
db.consultations.find()
```

You should see your data stored there!

## That's It!

Your application is now fully integrated with MongoDB. All data persists even after server restarts.
