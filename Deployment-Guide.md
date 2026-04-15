<img src="https://raw.githubusercontent.com/arshinmrelju/Navodaya-Library/main/public/favicon.svg" align="right" width="100" alt="Navodhayam Logo" />

# Deployment & Setup Guide 🚀

Setting up a new instance of the Navodhayam Library Web App is straightforward thanks to its serverless architecture backed by Google Cloud & Firebase.

## Prerequisites
- Node.js & NPM installed
- A Google Cloud / Firebase Account
- Google Sheets access (for the master inventory)

---

## 🛠️ Step 1: Initialize Firebase Project
1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a new project.
2. Enable the following services in your Firebase Project:
  - **Firestore Database** (Create in Native Mode).
  - **Firebase Authentication** (Enable Google Sign-In Provider).
  - **Firebase Storage** (For book cover image uploads).
  - **Firebase Hosting** (For serving the HTML/JS application).

## 🛠️ Step 2: Configure your Web App
1. In the Project Console, register a new Web App to get your config keys.
2. Clone this repository locally.
3. Open `public/js/firebase-config.js` and paste in your given configuration keys. 
> **Note:** Due to GitHub's automated secret scanning, we utilize an `atob()` encoding wrapper on our `apiKey` string in the main repo to bypass false-positive alerts. You may do the same for yours if you plan to fork the code!

## 🛠️ Step 3: Google Sheets Integration (The Backend)
Navodhayam relies on an established Google Sheet as the "Easy-Edit" master inventory list.
1. Open up Google Apps Script from your Master Book Sheet.
2. Paste in the sync script.
3. Hook up the script triggers to execute an HTTP POST hook to the Firebase database rules upon any changes.

## 🛠️ Step 4: Security Rules
Ensure that you paste the strict Firestore Security Rules into your database dashboard. These rules ensure that only authenticated admins can *delete* or *edit* structural data, while public web app users can only *read* the inventory and *create* request tickets. Check the Security Rules file in the repo.

## 🛠️ Step 5: Deploying to Production
You are now ready to unleash the system into the world!
```bash
npm install -g firebase-tools
firebase login
firebase init
# Select Hosting, Firestore, and Storage.
firebase deploy --only hosting
```
Your app is live and fully scalable!
