# Dumb Fantasy League – Best Ball Leaderboard

A single web page (`index.html`) that reads the league straight from the Sleeper API and scores it as best ball:

- Each week, every team gets its **best possible lineup** (2 QB, 1 RB, 1 WR, 1 TE, 10 FLEX) from its 20 players, using the league's PPR scoring.
- Scoring weeks: **Week 14 → Week 18, then Wild Card, Divisional, Conference, Super Bowl.** Highest total wins.
- The CPU-drafted 6th roster (no manager) is ignored.
- **Roster locks:** a player's points for a week go to whichever team had him when his game kicked off. The page replays the draft plus every Sleeper add/drop/trade in time order, and gets kickoff times from ESPN's public scoreboard. (Sleeper doesn't lock anything itself because the league is set up as a 2027-season league.)
- **No double dipping:** dropping a player whose game has already kicked off doesn't free his roster spot until that week's games are over. A pickup that needs the spot starts counting the following week (the team page lists it as "held").
- **Projections** (Sleeper's, scored with league settings) for this week and next: in the team detail dropdown, in the points-by-week grid, and in an **available players** table (last week's points, this week's and next week's projections, with search, position filter and sorting). Current and upcoming weeks use today's roster; past weeks use the roster at each kickoff.
- Refreshes every 3 minutes while the page is open (projections every 15).

There is no server or database: friends' browsers call Sleeper directly, so any static host works.

## Run locally

```powershell
python -m http.server 8765
```

Then open http://localhost:8765. (Double-clicking `index.html` also works.)

## Change settings

Edit the `CONFIG` block near the top of the `<script>` in `index.html` (league ID, season, which weeks count).

## Host it for free

**GitHub Pages:** push this folder to a GitHub repo → Settings → Pages → Deploy from branch `main` / root. URL: `https://<user>.github.io/<repo>/`.

**Netlify Drop:** drag this folder onto https://app.netlify.com/drop.

**Cloudflare Pages:** connect the repo, no build command, output directory `/`.
