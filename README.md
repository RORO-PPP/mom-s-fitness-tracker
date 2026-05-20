# Wellness Quest ⚡ — Deployment Guide

A Pokemon-themed family health tracker. Your wife logs sleep, exercise, and meals; you and Jaden see her progress live and send "cheers" to encourage her.

This guide takes you from zero to a working URL like `https://yourname.github.io/wellness-quest/` in **about 10 minutes**. No coding knowledge needed.

---

## What you'll set up

1. **Firebase** — a free Google service that stores your family's data and syncs it across phones (~5 min)
2. **GitHub Pages** — a free Microsoft service that hosts the website at a real URL (~5 min)

Everything is free forever for your use case. No credit card needed.

---

## Step 1 — Set up Firebase (5 min)

Firebase is what makes the app sync across your phones in real time.

1. Go to **https://console.firebase.google.com** and sign in with your Google account.
2. Click **"Add project"** (or "Create a project").
3. Name it something like `wellness-quest`. Click Continue.
4. **Turn OFF Google Analytics** when prompted (you don't need it). Click "Create project".
5. Wait ~30 seconds, then click **"Continue"** when ready.

### Create the database

6. In the left sidebar, click **"Build"** → **"Realtime Database"**.
7. Click **"Create Database"**.
8. Pick the location closest to you (any works), click Next.
9. Choose **"Start in test mode"**, click "Enable".

### Set permanent database rules

By default, "test mode" expires in 30 days. Let's set permanent rules so the app keeps working.

10. In the Realtime Database screen, click the **"Rules"** tab at the top.
11. Replace whatever's there with this:

    ```json
    {
      "rules": {
        "tracker": {
          ".read": true,
          ".write": true
        }
      }
    }
    ```

12. Click **"Publish"**. Confirm.

### Get your Firebase config

13. Click the **gear icon ⚙️** (top left, next to "Project Overview") → **"Project settings"**.
14. Scroll down to **"Your apps"** section.
15. Click the web icon **`</>`**.
16. Give it a nickname like `wellness-quest-web`. **Don't** check "Set up Firebase Hosting". Click "Register app".
17. You'll see a code block that looks like this:

    ```javascript
    const firebaseConfig = {
      apiKey: "AIzaSy...",
      authDomain: "wellness-quest.firebaseapp.com",
      databaseURL: "https://wellness-quest-default-rtdb.firebaseio.com",
      projectId: "wellness-quest",
      storageBucket: "wellness-quest.appspot.com",
      messagingSenderId: "1234567890",
      appId: "1:1234567890:web:abcdef123456"
    };
    ```

    **Copy this whole config object.** Keep it handy for the next step. Click "Continue to console".

---

## Step 2 — Paste config into the app (1 min)

1. Open `index.html` in any text editor (Notepad, TextEdit, VS Code — anything).
2. Find the section near the top that says:

    ```javascript
    // 🔧 PASTE YOUR FIREBASE CONFIG HERE
    ```

3. Replace the placeholder `firebaseConfig = { ... }` block with the one you copied from Firebase.
4. Save the file.

> **Tip:** if your `databaseURL` looks different (e.g. ends in `firebaseio.com` without `-default-rtdb`), use whatever Firebase gives you — that's correct for your region.

---

## Step 3 — Push to GitHub (3 min)

1. Go to **https://github.com** and sign in (or create a free account).
2. Click the **"+"** icon (top right) → **"New repository"**.
3. Repository name: `wellness-quest` (or whatever you like — just no spaces).
4. Make it **Public**. (Required for free GitHub Pages.)
5. Check **"Add a README file"** — wait, actually skip that, you'll upload yours.
6. Click **"Create repository"**.

### Upload the files

7. On the new repo page, click the link **"uploading an existing file"** (or click "Add file" → "Upload files").
8. Drag both files into the upload area:
   - `index.html` (the one with your Firebase config pasted in)
   - `README.md` (this file — optional but nice to have)
9. Scroll down, click **"Commit changes"**.

---

## Step 4 — Turn on GitHub Pages (1 min)

1. In your repo, click the **"Settings"** tab (top right of the repo).
2. In the left sidebar, click **"Pages"**.
3. Under **"Source"**, pick:
   - Branch: **`main`**
   - Folder: **`/ (root)`**
4. Click **"Save"**.
5. Wait about **1–2 minutes**. Refresh the Pages settings page until you see a green checkmark and a URL like:

    ```
    https://YOUR-USERNAME.github.io/wellness-quest/
    ```

That's your app's live URL. 🎉

---

## Step 5 — Share with your family

1. Open the URL on **your wife's phone**. She picks "I'm setting my own goals" and sets up the quest.
2. Open the same URL on **your phone** and **Jaden's phone**. Each picks "I'm an accountability buddy" and types their name.
3. Everyone should **add it to the home screen** so it feels like a real app:
   - **iPhone (Safari):** tap the Share button → "Add to Home Screen"
   - **Android (Chrome):** tap the menu (⋮) → "Add to Home screen"

When your wife logs her day, your phones see it instantly (look for the green "live" dot). When you tap "Send a cheer", she sees it on her main screen with a sparkle burst.

---

## Updating the app later

If you want to change something (like adding a new goal type), edit `index.html`, then upload the new version to GitHub:

1. In your repo, click `index.html`.
2. Click the pencil icon ✏️ (top right) to edit, or the upload button to replace.
3. Commit changes.
4. GitHub Pages updates within ~1 minute.

---

## Privacy & security

- Your data lives in **your** Firebase database, owned by your Google account.
- Anyone with the GitHub Pages URL **and** Firebase database URL can read/write data. Don't post the URLs publicly.
- For a small family app, this is fine. If you want stronger security later (passwords, accounts), you can add Firebase Authentication — happy to walk through that separately.

---

## Troubleshooting

**The app shows "Setup needed"**
→ You haven't pasted your Firebase config into `index.html`. See Step 2.

**The app loads but data doesn't sync between phones**
→ Check your Firebase rules (Step 1, item 11). They must allow read/write for the `tracker` path.

**Cheers don't appear instantly**
→ Make sure all three of you are using the **same URL** (your GitHub Pages link).

**I want to start over / reset all data**
→ Go to your Firebase console → Realtime Database → click the three dots next to "tracker" → Delete. Next time the app opens, it'll be fresh.

**Mascot looks broken / fonts didn't load**
→ Hard refresh: on phone, close and reopen the app. On desktop, Ctrl/Cmd+Shift+R.

---

Have fun on the quest! ⚡💛
