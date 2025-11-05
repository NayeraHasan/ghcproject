# Quick Start Guide

Get the GHC Conference App running in 5 minutes!

## Option 1: Run Locally (Without Firebase)

Perfect for testing the UI and basic functionality.

```bash
cd conference-app
npm install
npm run dev
```

Open http://localhost:5173

**What works without Firebase:**
- ✅ View all sessions
- ✅ Search sessions
- ✅ View session details
- ✅ Browse UI

**What requires Firebase:**
- ❌ Submit notes
- ❌ Admin dashboard
- ❌ Google sign-in

## Option 2: Full Setup (With Firebase)

### 1. Quick Firebase Setup (10 minutes)

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login
```

### 2. Create Firebase Project

1. Go to https://console.firebase.google.com/
2. Click "Add project"
3. Name it "ghc-conference-app"
4. Create project

### 3. Enable Services

In Firebase Console:
- **Firestore**: Click "Create database" → Production mode
- **Storage**: Click "Get started"
- **Authentication**: Enable Google sign-in

### 4. Get Config

1. Project Settings (gear icon)
2. Scroll to "Your apps"
3. Click web icon `</>`
4. Copy the `firebaseConfig` object

### 5. Update Code

Edit `src/services/firebase.js`:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 6. Deploy Rules

```bash
cd conference-app
firebase init  # Select Firestore, Storage, Hosting
firebase deploy --only firestore:rules
firebase deploy --only storage:rules
```

### 7. Run the App

```bash
npm run dev
```

Open http://localhost:5173

## Test the Full Flow

1. **View Sessions** → Browse the home page
2. **Search** → Try searching for "web" or "machine learning"
3. **View Details** → Click any session
4. **Submit Note** → Fill the form and submit
5. **Sign In** → Click account icon → Login with Google
6. **Admin Dashboard** → Click account icon → Admin Dashboard
7. **Moderate** → Approve or reject the note
8. **Verify** → Go back to session to see approved note

## Deploy to Production

```bash
npm run deploy
```

Your app will be live at: `https://YOUR_PROJECT_ID.web.app`

## Need More Help?

- **Detailed Setup**: See [FIREBASE_SETUP.md](FIREBASE_SETUP.md)
- **Full Documentation**: See [README.md](README.md)
- **Features**: See [FEATURES.md](FEATURES.md)

## Troubleshooting

### Build fails
```bash
rm -rf node_modules package-lock.json
npm install
```

### Firebase errors
Check that you've:
1. Updated `firebaseConfig` in `src/services/firebase.js`
2. Enabled Firestore, Storage, and Authentication
3. Deployed the security rules

### Can't sign in
Make sure Google Authentication is enabled in Firebase Console.

---

**That's it!** You're ready to go! 🚀

