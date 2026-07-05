# ☀️ Summer Quest — הרפתקת הקיץ

A tiny, gamified summer **day-planner for kids** (Hebrew, right-to-left). Plan the day on a
calendar, drag tasks around, check them off to earn **XP + coins**, level up with
confetti/fireworks 🎉, and spend coins on **rewards** you define. Parents manage the whole
thing (activities, rewards) from a ⚙️ settings screen — no coding needed.

It's a **single self-contained `index.html`** — no build step, no frameworks, no dependencies.
Works offline. This copy ships with a set of example activities and rewards you can change to
whatever fits your family.

## Try it in 10 seconds
- **Double-click `index.html`** — it opens in your browser and just works (data is saved on that
  browser via `localStorage`).
- Or serve it locally: `cd summer-quest-share && python3 -m http.server 8080` → open
  http://localhost:8080

## Make it your own (no code)
Open the **⚙️ button** (top corner) → you can add/edit/delete:
- **Activities** — name, emoji, minutes, points (XP), category (chore/fun), a default start
  time, and whether it repeats every day 🔁.
- **Rewards** — name, emoji, coin cost, and whether it can be claimed repeatedly.

Everything you change is saved automatically on the device.

### The calendar
- Tap the **＋** to add an activity or a plain event (e.g. "dentist", "library" — no points).
- **Drag the side grip (⠿)** to move a task to another time; **drag the bottom edge** to make it
  longer/shorter. Overlapping tasks show side by side.
- Tap the round check to complete a task → earn its points. Untimed tasks sit in a strip up top;
  drag them onto the calendar to give them a time.
- Tap the top bar to open **level + coins + the rewards to collect**.

## Optional: sync across devices (phone + tablet + laptop)
By default this copy stores data **per device** (no account, nothing leaves the browser).
To share ONE plan across devices (e.g. a parent's phone and a kid's tablet), give it your own
free cloud database — **no logins/users needed**:

1. Go to https://console.firebase.google.com → **Add project** (name it anything; you can turn
   off Analytics).
2. **Build → Realtime Database → Create Database** → pick a location → **Start in test mode** →
   Enable.
3. Open the **Rules** tab, set them to open and **Publish**:
   ```json
   { "rules": { ".read": true, ".write": true } }
   ```
4. Copy the database URL (looks like `https://your-project-default-rtdb.firebaseio.com` or
   `…europe-west1.firebasedatabase.app`).
5. In `index.html`, find this line near the top of the `<script>` and paste your URL:
   ```js
   let CLOUD_URL = "";   // ← put your Firebase Realtime DB URL here
   ```

Now every device that opens the app shares the same plan, and it auto-backs-up daily.
(Note: an open database means anyone who knows that obscure URL could read/write it — fine for a
family chore board; you can add a shared password later if you want.)

## Optional: put it online (a real URL / add to home screen)
- Drag this folder onto **https://app.netlify.com/drop** → you get a permanent `https://…` link.
- On a phone/tablet, open that link and use **"Add to Home Screen"** — it installs like an app
  with the sun icon (manifest + icons are included).

## Customize the look
It's one HTML file. The example activities/rewards are the `DEFAULT_ACTIVITIES` /
`DEFAULT_REWARDS` arrays near the top of the `<script>` — but you don't need to touch code; the
⚙️ settings screen does it all. Colors/gradient live in the `:root` CSS variables at the top.

---
Made with ☀️ & 🎈 — fork it, tweak it, and build your own version.
