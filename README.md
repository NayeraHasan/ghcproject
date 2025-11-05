# GHC Conference Sessions Web App

A modern web application for viewing conference sessions, searching them, and submitting notes (text or photo) with an admin review flow before public visibility.

## 🎯 Features

- **Session List Page**: Browse all conference sessions with search functionality
- **Session Detail Page**: View session information and approved notes
- **Note Submission**: Submit text notes with optional photo attachments
- **Admin Dashboard**: Review and moderate pending notes (approve/reject)
- **Search Functionality**: Fast client-side search using Fuse.js
- **Responsive Design**: Works seamlessly on mobile and desktop
- **Firebase Integration**: Firestore for data, Storage for images, Auth for admin access

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React + Vite + MUI | Dynamic, responsive user interface |
| Backend | Firebase Firestore + Storage | Store session data, notes, and photos |
| Auth | Firebase Authentication | Secure Google Sign-In for admins |
| Hosting | Firebase Hosting | Free, global hosting |
| Search | Fuse.js | Fast fuzzy search for sessions |

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Firebase account (for deployment)

## 🚀 Getting Started

### 1. Installation

```bash
cd conference-app
npm install
```

### 2. Firebase Configuration

#### Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable the following services:
   - **Firestore Database**
   - **Storage**
   - **Authentication** (enable Google Sign-In)

#### Update Firebase Config

Edit `src/services/firebase.js` and replace the placeholder values with your Firebase project configuration:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

You can find these values in Firebase Console → Project Settings → General → Your apps → SDK setup and configuration.

#### Deploy Firestore Rules

```bash
firebase deploy --only firestore:rules
firebase deploy --only storage:rules
```

#### Seed Session Data (Optional)

If you want to use Firestore instead of the local JSON file, you can manually add the sessions from `src/data/sessions.json` to your Firestore `sessions` collection via the Firebase Console.

### 3. Run Development Server

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

## 📁 Project Structure

```
conference-app/
├── src/
│   ├── components/
│   │   ├── Navbar.jsx              # Top navigation with search
│   │   ├── SessionCard.jsx         # Session card component
│   │   ├── SessionList.jsx         # List of all sessions
│   │   ├── SessionDetail.jsx       # Session detail page
│   │   ├── NoteForm.jsx            # Note submission form
│   │   └── AdminDashboard.jsx      # Admin moderation panel
│   ├── services/
│   │   └── firebase.js             # Firebase configuration and API
│   ├── context/
│   │   └── AuthContext.jsx         # Authentication context
│   ├── data/
│   │   └── sessions.json           # Mock session data
│   ├── App.jsx                     # Main app component
│   ├── main.jsx                    # Entry point
│   └── index.css                   # Global styles
├── public/
├── firebase.json                   # Firebase hosting config
├── firestore.rules                 # Firestore security rules
├── firestore.indexes.json          # Firestore indexes
├── storage.rules                   # Storage security rules
├── .firebaserc                     # Firebase project config
├── package.json
└── README.md
```

## 🎨 Key Components

### Session List
- Displays all conference sessions in a grid layout
- Real-time search filtering using Fuse.js
- Responsive cards with session details

### Session Detail
- Shows complete session information
- Displays all approved notes
- Includes note submission form

### Note Submission
- Text input with optional image upload
- Image preview before submission
- Validation and error handling
- All notes go to `pending_notes` collection

### Admin Dashboard
- Protected route (requires Google Sign-In)
- Lists all pending notes with session context
- Approve button → moves note to `notes` collection
- Reject button → deletes note from `pending_notes`
- Confirmation dialogs for all actions

## 🔐 Security

### Firestore Rules

The app implements the following security rules:

- **Sessions**: Read-only for all users
- **Notes (Approved)**: Readable by all, writable only by admins
- **Pending Notes**: 
  - Anyone can create (with `approved: false`)
  - Only authenticated users can read/update/delete

### Storage Rules

- Images must be under 5MB
- Only image file types are allowed
- Anyone can read uploaded images

## 🚢 Deployment

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `dist/` directory.

### Deploy to Firebase Hosting

1. Install Firebase CLI (if not already installed):
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase in your project (if not done):
```bash
firebase init
```
Select:
- Hosting
- Firestore
- Storage

4. Update `.firebaserc` with your project ID:
```json
{
  "projects": {
    "default": "your-project-id"
  }
}
```

5. Deploy everything:
```bash
npm run build
firebase deploy
```

Or deploy only hosting:
```bash
firebase deploy --only hosting
```

Your app will be live at: `https://your-project-id.web.app`

## 🧪 Testing the App

### Without Firebase (Local Mode)
The app will automatically fall back to local session data from `sessions.json` if Firebase is not configured. Note submission and admin features require Firebase.

### With Firebase
1. Configure Firebase as described above
2. Sign in with Google (click the account icon in navbar)
3. Submit a note on any session
4. Go to Admin Dashboard to approve/reject notes
5. Approved notes will appear on the session detail page

## 🎯 Usage Guide

### For Users
1. **Browse Sessions**: View all sessions on the home page
2. **Search**: Use the search bar to find specific sessions
3. **View Details**: Click "View Session & Notes" to see session details
4. **Submit Notes**: Fill out the form at the bottom of session detail page
5. **Wait for Approval**: Your note will be reviewed by an admin

### For Admins
1. **Sign In**: Click the account icon and select "Login with Google"
2. **Access Dashboard**: Click "Admin Dashboard" from the account menu
3. **Review Notes**: See all pending submissions with full context
4. **Moderate**: Click "Approve" to publish or "Reject" to delete
5. **Confirm**: Confirm your action in the dialog

## 🔧 Configuration Options

### Customizing Sessions
Edit `src/data/sessions.json` to add/modify sessions. Each session should have:
- `id`: Unique identifier
- `title`: Session title
- `speaker`: Speaker name
- `time`: Time slot
- `date`: Date
- `room`: Room location
- `description`: Full description
- `tags`: Array of tags

### Styling
The app uses Material UI theming. Customize the theme in `src/App.jsx`:

```javascript
const theme = createTheme({
  palette: {
    primary: {
      main: '#1976d2', // Change primary color
    },
    secondary: {
      main: '#dc004e', // Change secondary color
    },
  },
  // ... more theme options
});
```

## 📝 Environment Variables (Optional)

For better security, you can use environment variables for Firebase config:

1. Create `.env` file:
```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

2. Update `src/services/firebase.js`:
```javascript
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  // ... etc
};
```

## 🐛 Troubleshooting

### Firebase Not Configured Error
- Make sure you've updated the Firebase config in `src/services/firebase.js`
- Check that Firestore, Storage, and Authentication are enabled in Firebase Console

### Notes Not Appearing
- Check that notes are approved in the Admin Dashboard
- Verify Firestore rules are deployed correctly

### Image Upload Fails
- Ensure Storage is enabled in Firebase Console
- Check that storage rules are deployed
- Verify image is under 5MB

### Admin Dashboard Not Accessible
- Make sure you're signed in with Google
- Check that Authentication is enabled in Firebase Console

## 📚 Additional Resources

- [React Documentation](https://react.dev/)
- [Material UI Documentation](https://mui.com/)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Vite Documentation](https://vitejs.dev/)
- [Fuse.js Documentation](https://fusejs.io/)

## 📄 License

MIT License - feel free to use this project for your conference!

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues or pull requests.

## 📧 Support

For questions or issues, please open an issue on GitHub or contact the development team.

---

Built with ❤️ for GHC Conference
