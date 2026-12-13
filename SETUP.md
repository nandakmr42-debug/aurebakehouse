# Aure Orders - synced version setup

1. console.firebase.google.com > Add project (turn Analytics off).
2. Build > Authentication > Get started > enable Email/Password.
3. Build > Firestore Database > Create (production mode, region asia-south1).
4. Firestore > Rules, paste and Publish:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}

5. Project settings > Your apps > Web (</>) > copy firebaseConfig into firebase-config.js
   (replace null with the { apiKey: ..., ... } object, keep "window.FIREBASE_CONFIG =").
6. Authentication > Settings > Authorized domains > add nandakmr42-debug.github.io
7. Upload ALL files in this folder to the GitHub repo aure-orders (replace old ones).
8. iPhone Safari > open the site > Create account > Share > Add to Home Screen > open it and sign in again.
9. Settings > Import backup > choose aure-orders-backup.json (once).
10. Mac: open the same site, sign in with the same email.
