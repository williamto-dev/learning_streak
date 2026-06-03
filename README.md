# Learning Streak

A shared learning tracker for four people — **Kate** (pink), **William** (blue), **Tvisha** (green), and **Yuna** (purple). Log what you learn each day, see who's on top, and browse everyone's progress on a calendar.

## Pages

- **Welcome** — an animated podium ranking everyone by number of entries, plus quick stats.
- **Calendar** — month and year views. Each day shows colored dots for who advanced their learning. Click any day to read what was shared or add an entry for someone who hasn't logged yet.
- **Submit** — pick who you are, choose a day, and post a note and/or a picture. One entry per person per day.
- **Showcase** — a randomly chosen accomplishment from today.

## How it's built

A single self-contained `public/index.html` (HTML, CSS, JS — no build step). Data is stored in **Cloud Firestore** and access is gated behind **Firebase Email/Password authentication**. Images are compressed in the browser and stored inline with each entry.

## Project structure

```
William's Learning Streak/
├── public/
│   └── index.html      ← the app (the only file that gets deployed)
├── firebase.json       ← hosting + Firestore config
├── .firebaserc         ← pins the Firebase project (streak-learner)
├── firestore.rules     ← security rules (signed-in users only)
└── README.md           ← this file
```

Only the `public/` folder is published. Config and docs in the root are never deployed.

## First-time setup

1. **Install the Firebase CLI** (needs Node.js from nodejs.org):
   ```
   npm install -g firebase-tools
   ```
2. **Log in to Google:**
   ```
   firebase login
   ```
3. **Enable sign-in:** Firebase console → Build → Authentication → Sign-in method → enable **Email/Password**.

## Deploying

From the project root:

```
cd "/Users/williamto/Documents/Claude/Projects/William's Learning Streak"
firebase deploy
```

This uploads the site **and** publishes the Firestore rules in one step. When it finishes it prints the live URL:

```
https://streak-learner.web.app
```

Share that link with everyone. The sign-in screen is **sign-in only** — all four accounts already exist. To add a new person later, create their account in the Firebase console (Authentication → Users → Add user).

## Making changes later

Edit `public/index.html`, then run `firebase deploy` again to push the update.

## Security rules

`firestore.rules` allows reads and writes only to signed-in users:

```
allow read, write: if request.auth != null;
```

Anyone without a valid login is blocked at the server level.

## Firebase project

- **Project ID:** `streak-learner`
- **Hosting URL:** https://streak-learner.web.app
- **Console:** https://console.firebase.google.com/project/streak-learner

## Troubleshooting

- **"unauthorized domain" on sign-in** — use the live `.web.app` URL, not a local `file://` path. The hosted domain is authorized automatically.
- **Sign-in fails for everyone** — confirm Email/Password is enabled in Authentication → Sign-in method.
- **Writes rejected** — make sure `firebase deploy` published the Firestore rules (or set them manually in the console).
- **npm deprecation / funding messages during install** — harmless, safe to ignore.
