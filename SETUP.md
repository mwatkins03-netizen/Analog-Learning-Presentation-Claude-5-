# Analog Learning Deck — Live Sync & Hosting Setup

## What live sync enables

When configured, two slides become real-time audience-response tools:

- **Slide 3 "Where We Stand"** — every attendee on their own device clicks the line; dots appear on the presenter's screen (and everyone's) instantly.
- **Slide 13 "What's Already in the Room"** — the presenter taps + on behalf of the room and the tally syncs across all open browsers.

Commitment cards and the course-sorting activity remain personal — they stay in each person's browser only.

A small indicator (●  Live sync on) appears on both slides when the connection is active.

---

## Step 1 · Create a Firebase project (free, ~5 minutes)

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project**
3. Name it anything — "Analog Workshop" works fine
4. Disable Google Analytics (not needed) → **Create project**

---

## Step 2 · Enable Realtime Database

1. In your project sidebar, go to **Build → Realtime Database**
2. Click **Create Database**
3. Choose any server location → **Next**
4. Select **Start in test mode** → **Enable**

> Test mode allows open read/write for 30 days — plenty for any workshop.
> After your session, go to Realtime Database → Data and delete the session node.

---

## Step 3 · Get your config object

1. Click the **gear icon** (⚙) → **Project settings**
2. Scroll to **Your apps** → click **Add app** → choose **Web** (</>)
3. Give it a nickname (e.g. "Workshop Deck") → **Register app**
4. Copy the `firebaseConfig` object that appears

---

## Step 4 · Fill in firebase-config.js

Open `firebase-config.js` in this folder and replace the placeholder values:

```js
window.FIREBASE_CONFIG = {
  apiKey:            "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain:        "my-workshop.firebaseapp.com",
  databaseURL:       "https://my-workshop-default-rtdb.firebaseio.com",
  projectId:         "my-workshop",
  storageBucket:     "my-workshop.appspot.com",
  messagingSenderId: "123456789012",
  appId:             "1:123456789012:web:abcdef1234567890"
};

window.WORKSHOP_SESSION = "oxford-june-2026";
```

Change `WORKSHOP_SESSION` to a unique string before each new workshop so
you start with clean data.

> **Important:** Make sure `databaseURL` is present — it only appears after
> you've enabled Realtime Database. If it's missing, go back to Step 2.

---

## Step 5 · Host on GitHub Pages

1. Push this entire project folder to a **GitHub repository**
   (the folder should contain `Analog Learning Deck.dc.html`, `support.js`,
   `firebase-config.js`, `deck-stage.js`, and any asset files)

2. Go to your repo → **Settings → Pages**

3. Under **Source**, choose:
   - **Deploy from a branch**
   - Branch: `main` (or `master`)
   - Folder: `/ (root)`
   → **Save**

4. GitHub will give you a URL like:
   `https://your-username.github.io/your-repo-name/`

5. Your deck is live at:
   `https://your-username.github.io/your-repo-name/Analog%20Learning%20Deck.dc.html`

---

## Step 6 · Run your workshop

**Presenter:**
- Open the deck URL on your computer and connect it to the room display
- The sync indicator on slides 3 and 13 shows a green dot when live

**Attendees:**
- Share the same URL in the chat or on a slide
- Each person opens it on their phone or laptop
- When they click on the "Where We Stand" line, their dot appears on your screen instantly

**Reset between sessions:**
- Use the **clear the line** button on Slide 3
- Use the **reset the tally** button on Slide 13
- Or change `WORKSHOP_SESSION` in `firebase-config.js` and redeploy for a completely clean slate

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Sync indicator stays grey ("Local only") | Check that `apiKey` in `firebase-config.js` isn't still `"YOUR_API_KEY"` |
| Sync indicator shows red ("Sync offline") | Check the browser console for a Firebase error; most common cause is a missing or wrong `databaseURL` |
| Dots/tally from a previous session are visible | Change `WORKSHOP_SESSION` and redeploy, or delete the session data in the Firebase Console |
| GitHub Pages shows a 404 | Make sure the file names in the repo match exactly, including spaces (`%20` in the URL is normal) |
