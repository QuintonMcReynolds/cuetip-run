# CueTip Run — CueTipLLC 🏃

A pixel-art endless runner built around the actual CueTip sprite artwork — a different genre again from the other demos in this account: a side-scrolling jump-and-dodge instead of an arena brawler, a texting sim, or a season-long agent sim.

## Play it
Open `index.html` in any browser, desktop or phone.

## How it plays
- **Jump** by tapping the screen, clicking, or pressing Space / ↑.
- Obstacles (rubble blocks and spikes) come from the right — clear them or it's game over.
- The pace **speeds up the further you run**, and obstacles get more frequent.
- Grab the floating **gold orbs** mid-air for bonus score.
- Score is based on distance plus orb bonuses. High score saves locally in the browser.

## Deploying to GitHub Pages
Same pattern as the other builds — **use a fresh, separate folder** for this one so it doesn't get mixed into another game's git repo:
```
git init
git add .
git commit -m "Initial commit: CueTip Run demo"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
Then in the repo: **Settings → Pages → Source → Deploy from a branch → main / (root) → Save**. Live in about a minute at `https://<your-username>.github.io/<repo-name>/`.

## Tech
Vanilla HTML/CSS/JS with an HTML5 Canvas game loop. The CueTip sprite is embedded directly in `index.html` as a base64 image, so the whole game is still a single self-contained file — no separate asset folder needed.
