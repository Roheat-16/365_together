# 365 Together — Firebase + GitHub Pages

This version uses GitHub Pages for the static website and Firebase Authentication + Cloud Firestore for accounts, shared savings data, and live updates.

## 1. Create the Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a **Web app** from Project settings → Your apps.
3. The website is already preconfigured with the web app values you shared.
4. In Authentication → Sign-in method, enable **Email/Password**.
5. In Firestore Database, create a database (choose a nearby region; the region cannot be changed later).

## 2. Secure the database
1. Open Firestore Database → Rules.
2. Replace the rules with the complete contents of `firestore.rules`.
3. Publish the rules.

Do not use public/test rules such as `allow read, write: if true`.

## 3. Run the app
1. Open `index.html` in a browser.
2. Paste the four Firebase web config values into the setup screen.
3. Create your account and create the couple space.
4. Copy the invite code and send it to your partner.
5. Your partner opens the same app URL, creates their own account, and joins with the invite code.

The Firebase web config is intended to be used in a browser. Do not put service-account credentials or private Admin SDK keys in this file.

## 4. Publish on GitHub Pages
1. Create a GitHub repository (for example `365-together`).
2. Upload `365_together_firebase.html` and rename it to `index.html`.
3. Upload `firestore.rules` as a reference file (the rules themselves are published in Firebase Console, not hosted by Pages).
4. In the repository, open Settings → Pages and publish from the `main` branch / root folder.
5. Open the generated GitHub Pages URL on both phones.

## Free-tier notes
Firebase's Spark plan currently does not require a payment method for eligible no-cost services and includes daily Firestore quotas. If a quota is exceeded, the affected service can be paused until the quota resets. This small two-person tracker should use very little database traffic, but free-tier availability and quotas can change. Avoid enabling paid products or upgrading to Blaze unless you intentionally choose to do so.

## Important behavior
- Each account can complete milestones for itself only.
- The partner can see both profiles and combined progress.
- Milestones can be completed in any order; each person's day can be completed only once.
- The app listens for Firestore changes so the other phone updates live.
- The calendar is a visual 365-day milestone map; the amount is tied to the milestone number, not the calendar date.


## Before you share the live link
The app and rules files are a starter implementation. After creating your Firebase project and publishing the rules, test the complete flow with two separate email accounts and two browser sessions: create the couple space, join using the invite code, complete a milestone on one side, and confirm it appears on the other. Keep the project on Spark; do not enable billing just to test this app.
