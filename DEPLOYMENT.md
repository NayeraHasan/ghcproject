# 🚀 Deployment Guide - GHC 2025 Conference App

## Prerequisites

Before deploying, make sure you have:
- Node.js installed (you already have this ✅)
- A Google account for Firebase
- Terminal/Command Line access

---

## 📦 Step 1: Install Firebase CLI

Run this command in your terminal:

```bash
npm install -g firebase-tools
```

This installs the Firebase command-line tools globally on your computer.

---

## 🔐 Step 2: Login to Firebase

```bash
firebase login
```

This will open your browser and ask you to sign in with your Google account. Use the same Google account associated with your Firebase project.

---

## 🏗️ Step 3: Build Your App

Navigate to your project folder and build the production version:

```bash
cd /Users/nayerahasan/Documents/GHC/conference-app
npm run build
```

This creates an optimized production build in the `dist/` folder.

---

## 🚀 Step 4: Deploy to Firebase

Deploy your app with one command:

```bash
npm run deploy
```

Or use the Firebase CLI directly:

```bash
firebase deploy --only hosting
```

---

## ✅ Step 5: Access Your Live Site

After deployment completes, you'll see output like:

```
✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/ghc-conference/overview
Hosting URL: https://conference-note.web.app
```

Your app is now live at: **https://conference-note.web.app** 🎉

---

## 🔄 Updating Your Site (Future Deployments)

Whenever you make changes:

1. **Test locally first:**
   ```bash
   npm run dev
   ```

2. **Build and deploy:**
   ```bash
   npm run deploy
   ```

That's it! Your changes will be live in ~30 seconds.

---

## 🛠️ Useful Commands

| Command | Description |
|---------|-------------|
| `npm run dev` | Run locally at http://localhost:5173 |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run deploy` | Build + Deploy to Firebase |
| `firebase deploy --only hosting` | Deploy hosting only |
| `firebase hosting:channel:deploy preview` | Deploy to preview channel |

---

## 🌐 Your Live URLs

- **Production Site:** https://conference-note.web.app
- **Firebase Console:** https://console.firebase.google.com/project/ghc-conference
- **Alternative URL:** https://ghc-conference.firebaseapp.com

---

## 📊 Monitoring Your Site

After deployment, you can:

1. **View Analytics:** Firebase Console → Analytics
2. **Check Performance:** Firebase Console → Performance
3. **Monitor Hosting:** Firebase Console → Hosting

---

## 🐛 Troubleshooting

### Issue: "Firebase command not found"
**Solution:** Install Firebase CLI globally:
```bash
npm install -g firebase-tools
```

### Issue: "Permission denied"
**Solution:** Login again:
```bash
firebase login --reauth
```

### Issue: "Build fails"
**Solution:** Clear cache and rebuild:
```bash
rm -rf node_modules dist
npm install
npm run build
```

### Issue: "Wrong project"
**Solution:** Initialize Firebase in your project:
```bash
firebase use ghc-conference
```

---

## 🎯 Quick Deploy Checklist

- [ ] Install Firebase CLI: `npm install -g firebase-tools`
- [ ] Login to Firebase: `firebase login`
- [ ] Build the app: `npm run build`
- [ ] Deploy: `npm run deploy`
- [ ] Visit your live site: https://conference-note.web.app

---

## 💡 Pro Tips

1. **Preview before deploying:** Use `npm run preview` to test your build locally
2. **Use preview channels:** Deploy to a preview URL first to test changes
3. **Check the build:** Make sure `dist/` folder is created before deploying
4. **Environment variables:** Keep sensitive data in `.env` files (not committed to git)

---

## 📱 Sharing Your Site

Once deployed, share your conference app with:
- **Direct Link:** https://conference-note.web.app
- **QR Code:** Generate at https://www.qr-code-generator.com/
- **Custom Domain:** Configure in Firebase Console → Hosting → Add custom domain

---

**Need help?** Check the [Firebase Hosting Documentation](https://firebase.google.com/docs/hosting)

