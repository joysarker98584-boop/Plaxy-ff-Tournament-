# ARENAX Real Website Starter

This is a new frontend + Firebase Cloud Functions starter, not a deployed production site. Firebase config placeholders must be filled before it runs.

## 1. Firebase setup
1. In Firebase Console for project `arenax-free-fire-tournament`, add/confirm a Web App.
2. Copy its web config values into `app.js` (`firebaseConfig`).
3. Enable Email/Password under Authentication > Sign-in method.
4. Create Firestore database. Deploy `firestore.rules`.
5. Install Firebase CLI and sign in (`npm install -g firebase-tools`, `firebase login`).
6. In this folder run `firebase use arenax-free-fire-tournament` if the project is accessible to you.
7. Deploy rules/functions/hosting: `firebase deploy --only firestore:rules,functions,hosting`.

## 2. Admin privileges
Admin is NOT assigned by website signup. Set admin custom claim using a trusted Admin SDK script or Firebase Admin console environment; never let client-side code grant admin. Functions check `request.auth.token.admin === true`. After setting claims, user must sign out/in to refresh token.

## 3. Important safety notes
- Functions included: tournament creation, tournament join with entry-fee debit, wallet deposit/withdraw request, admin transaction approval/rejection, admin room publication.
- The current UI does not yet include a fully operational admin transaction queue, result publishing/prize payout UI, or live Room ID/password display. These backend functions/UI require further implementation and testing.
- Wallet balance is server-side controlled. Rules prohibit client edits to wallet, XP, wins, matches, registrations and transactions.
- Payment is manual review only; no gateway integration is configured.
- Before real-money launch: test in a separate Firebase project, review Firestore rules/functions, deploy App Check, add abuse prevention, indexes, logging, backup/monitoring, and obtain legal review for tournament/prize/payment compliance.

## Files
- `index.html`, `styles.css`, `app.js`
- `firestore.rules`
- `functions/index.js`
