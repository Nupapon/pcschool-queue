# PC School Queue — Firebase + Vercel

## Architecture
- Vercel or Firebase Hosting: serves the static web app.
- Cloud Firestore: central queue database.
- Firebase Anonymous Auth: authenticates browser sessions.
- Firestore onSnapshot: real-time queue updates.
- QRCode.js: generates the shop's customer QR inside Admin.

## Before deploy
1. Create a Firebase project.
2. Register a Web app and copy its Firebase config into config.js.
3. Enable Authentication -> Sign-in method -> Anonymous.
4. Create Firestore Database.
5. Publish firestore.rules.

## Vercel
Upload/connect the folder containing index.html and config.js. Build command: none. Output directory: .

## Firebase Hosting
Install Firebase CLI, login, run firebase init, choose Hosting + Firestore, then firebase deploy.

## Important security note
The Admin PIN in this demo is client-side and is not a real security boundary. For production, use Firebase Authentication for Admin and Firestore rules/custom claims so customers cannot update queue status.
