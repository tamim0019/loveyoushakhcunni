# Firebase setup

This page uses Firebase Authentication and Cloud Firestore. Firebase's web app
configuration is public client configuration; do not put the shared account
password in this file or in any JavaScript file.

1. Create a Firebase project on the Spark plan and add a Web app.
2. In Authentication, enable the Email/Password provider and create the single
   shared account with the email in `firebase-config.js`. Set its password to
   `her wishes`; this is the code entered on the Wishes page. The page checks
   this code with Firebase Authentication; do not put it in JavaScript or
   enable account creation from the website.
3. Create a Cloud Firestore database. The repository's `firestore.rules` lets
   visitors create wish records, and lets only the shared account read
   or delete them. There is no update or automatic expiration rule.
4. Copy the Web app configuration values from Firebase Console into
   `firebase-config.js`. Keep `wishesAdminEmail` aligned with the email used
   in `firestore.rules`.
5. Install Node.js if needed, then from the repository root install and sign in
   to the Firebase CLI, select your project, and deploy the rules and Hosting:

   ```text
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules,hosting
   ```

The page is served at `/Surprise/shakhcunni.htm`; Hosting redirects its root
URL to that page so relative GIF and Firebase config paths resolve correctly.
Wishes use Firestore server timestamps and are not auto-deleted.
