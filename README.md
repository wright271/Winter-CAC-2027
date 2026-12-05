# Winter CAC 2027 — Scoring

One file. `index.html` is the whole app: open it and it runs. No build, no install.

ChampionsGate Golf Club – National (black tees, par 72). Everything is scored
**net Stableford** using each player's handicap.

## Points (per hole, on net score)

| Net result | Points |
| --- | :---: |
| Albatross or better | 5 |
| Eagle | 4 |
| Birdie | 3 |
| Par | 2 |
| Bogey | 1 |
| Double bogey or worse | 0 |

**Handicap strokes** follow the card's hole handicap: a 4 gets one stroke on
holes rated 1–4; a 20 gets one on every hole plus a second on holes rated 1–2.
Plus handicaps are entered as negative numbers (+2 → −2) and give strokes back
on the easiest holes.

## The contests

16 players, every score entered once per player per day. Those scores feed
everything.

- **Team Day 1:** 8 two-man teams, set on the Teams tab. Team score is the two
  players' points added together on every hole.
- **Team Day 2:** same format. Teams are paired from the Day 1 individual
  standings: 1st with 16th, 2nd with 15th, and so on. Ties split on back 9, last
  6, last 3, then the 18th. The pairings follow the standings live until
  **Lock Day 2 pairings** is pressed on the Teams tab.
- **Individual:** Day 1 points, Day 2 points, and **Super Ball**, which takes
  the player's better points score on each hole across both days.

## Running the event

1. Open the site, go to **Teams**, enter the admin password.
2. Enter the 8 Day 1 pairs with each player's handicap.
3. **Enter scores:** pick the day and team, then +/− hole by hole. Scores
   update live on every phone.
4. After Day 1, press **Lock Day 2 pairings** on the Teams tab.
5. **Clear all scores** (bottom of Teams, needs two taps) wipes both days and
   keeps players and handicaps.

Anyone with the link can watch and enter scores; the admin password gates the
Teams tab.

## Setup

Constants at the top of the first inline `<script>` in `index.html`:

```js
const firebaseConfig = { ... };        // from the Firebase console
const DB_PATH = "wintercac2027";       // the key in the database
const ADMIN_PASSWORD = "captain";      // unlocks the Teams tab
```

Until `firebaseConfig` is filled in the app runs in **local mode**: everything
works but saves only on that device.

### Firebase

Uses the **winter-cac-2027** Realtime Database (`https://winter-cac-2027-default-rtdb.firebaseio.com`). The config is already in the file. To set up a fresh project instead:

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project**.
2. **Build → Realtime Database → Create database** (test or locked mode, either is fine).
3. **Realtime Database → Rules**: paste `database.rules.json`, then **Publish**.
4. **Project settings → Your apps → Web (`</>`)**: register an app and copy the
   `firebaseConfig` into `index.html`. Make sure it includes `databaseURL`.

The Firebase web config is not a secret: it identifies the project, and the
rules decide what can be written. The rules allow writes without a login (like
the earlier CAC apps) but check the shape of everything: a score must be a whole
number from 1 to 29 on a real hole of a real card.

Data lives under one key:

```
wintercac2027/
  setup/
    players/0..15   { n: name, h: handicap }
    lock/0..7       [playerIndex, playerIndex]   (absent = Day 2 pairings live)
  scores/
    d1-p0 … d2-p15/ h0..h17: gross strokes
```

Players 0–1 are Day 1 Team 1, 2–3 Team 2, and so on. Scores are written one
hole at a time, so two phones scoring at once never overwrite each other.

## Hosting

GitHub Pages serves the site straight from `main`:
**Settings → Pages → Build and deployment → Source: Deploy from a branch →
Branch: `main` / `(root)` → Save.**

**Live:** https://wright271.github.io/Winter-CAC-2027/

## Publishing changes

Edit `index.html`, commit, push to `main`. GitHub Pages redeploys within a
minute or two. No build, no install, no deploy step.
