# 🧠 Memory Monitor

A personal memory journal app for patients with memory-related illnesses (Dementia/Alzheimer's) and their families.

## Features

- 🔐 **Secure Auth** — Email/password signup & login via Firebase Authentication
- ☁️ **Cloud Storage** — All memories synced to Firebase Firestore (no data loss on logout)
- ✏️ **Add Memories** — Write what happened today in your own words
- 📷 **Attach Photos** — Attach and store photos with each memory
- ✨ **AI Enhancement** — Enhance memories using Google Gemini API
- 🔍 **Search** — Search through all saved memories
- 📱 **Responsive** — Works on desktop and mobile

## Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (no frameworks)
- **Backend:** Firebase Authentication + Firestore (Google Cloud)
- **Hosting:** Firebase Hosting
- **AI:** Google Gemini 1.5 Flash API

## Live App

🌐 [memory-monitor.web.app](https://memory-monitor.web.app)

## Local Development

```bash
# Serve locally
python3 -m http.server 5500

# Then open
open http://localhost:5500
```

## Deploy to Firebase Hosting

```bash
# Install Firebase CLI (once)
npm install -g firebase-tools

# Login
firebase login

# Deploy
firebase deploy
```

## Firebase Setup (required)

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Enable **Authentication → Email/Password**
3. Create **Firestore Database** (test mode)

## Firestore Security Rules (recommended for production)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```
