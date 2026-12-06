# Omaha Bound ⚾

A retro pixel-art college baseball game. Run a program, recruit, and play your way to Omaha. You bat with timing, pitch with a meter, and field with throw timing.

**Play it:** https://trentwasserman51.github.io/omaha-bound/
**Style Lab** (pitching mechanics and player sketches): https://trentwasserman51.github.io/omaha-bound/style-lab.html

| Batting | Pitching | Fielding |
|---|---|---|
| ![Batting](screenshots/batting.png) | ![Pitching](screenshots/pitching.png) | ![Fielding](screenshots/fielding.png) |

## How to play
- **Batting:** tap the field as the pitch reaches the zone. Early swings pull the ball and late swings go the other way. Steal on the leg kick, or square around to bunt.
- **Pitching:** pick a pitch, tap the zone to aim, **hold** to fill the arc meter, release on the teal line, then **tap** the teal line again for accuracy.
- **Fielding:** when your fielder picks up a grounder, tap in the green on the throw meter.
- **Program:** 16-game seasons across 11 conferences and 134 teams. Train players, upgrade facilities, sign recruits and transfers, and win your conference or an at-large bid to make the NCAA Tournament.
- **Tuning tab:** see and adjust the timing windows, the contact zone and the hit rates.

Best played with your phone turned sideways. Saves stay in the browser on each device.

## Tech
- A single `index.html` file with no build step and no dependencies. Fonts load from Google Fonts.
- Pixel renderer with shading and outlines, a 3D pitching rig, real pitch physics (drag, gravity, spin), and one shared timeline for every ball in play.

## Publish with GitHub Pages
1. Create a new **public** repository named `omaha-bound`.
2. Upload every file in this folder, including `.nojekyll` and the `screenshots` folder.
3. Go to **Settings → Pages → Build and deployment**, set **Source: Deploy from a branch** and **Branch: `main` / `(root)`**, then click **Save**.
4. After about a minute, the game is live at `https://trentwasserman51.github.io/omaha-bound/`.

To update it later, replace `index.html` and commit. Pages redeploys automatically.

---
© Trent Wasserman. All rights reserved.
