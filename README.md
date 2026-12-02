# TwinPurse: setup guide

One website plus an Android app, built the same way as DreamLifts Ops.
Your data syncs through Firebase (free plan is enough).

## Step 1. Firebase (about 10 minutes)
1. Go to console.firebase.google.com and click **Add project**. Name it "twinpurse". Turn Google Analytics off.
2. **Build > Authentication > Get started**. Turn on **Email/Password**.
3. In Authentication > **Settings > Authorized domains**, add `gammashaji-art.github.io` (your GitHub user name, lowercase).
4. **Build > Firestore Database > Create database**. Pick production mode. Region: `me-central1` (or any near you).
5. Open the **Rules** tab. Delete everything, paste the contents of `firestore.rules`, click **Publish**.
6. **Project settings (gear icon) > Your apps > Web (</>)**. Register an app called "TwinPurse". Copy the `firebaseConfig` values.
7. Open `firebase-config.js` and replace each `PASTE_...` value with your values. Save.

## Step 2. GitHub
1. Create a new **public** repository, named `TwinPurse`.
2. Upload every file from this folder (drag them in, then Commit).
   The hidden folder `.github` may not upload by drag and drop. If it is missing, use **Add file > Create new file**, type the name `.github/workflows/build.yml`, paste the contents of that file, and commit.
3. **Settings > Pages > Build and deployment > Source: GitHub Actions**.
4. Open the **Actions** tab. The run "Build website and APK" starts by itself (or click **Run workflow**). Wait for both jobs to turn green (about 6 to 10 minutes).

## Step 3. Install
- Website: `https://gammashaji-art.github.io/TwinPurse/`. On Android Chrome you can also use Add to Home screen.
- Android app: repo page > **Releases > TwinPurse (latest) > twinpurse.apk**. Open it on your phone and allow "install unknown apps" when asked.
- Open the app, tap **Create account**, then set your opening balances in **Settings**.

## Updating later
Replace `index.html` in the repo and commit. The app loads the website, so every phone gets the change the next time it opens. You only reinstall the APK if the Android part changes.

## Good to know
- The app needs internet to open, because it loads the website.
- Keep the `android-signing` folder. A new APK installs over the old one only if it is signed with the same key.
- The repo is public, so the signing key is public too. This is fine for a personal app. Never put secrets in the repo.
- Firebase keys in `firebase-config.js` are not secrets. Your data is protected by sign-in and `firestore.rules`.
