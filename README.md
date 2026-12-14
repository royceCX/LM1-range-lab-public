# LM1 Range Lab

**A range-session visualiser for Shot Scope LM1 owners.** Paste your sessions in, and see your bag, your strike and your progress.

**Live app:** https://roycecx.github.io/LM1-range-lab-public/

It opens with fictional demo data so you can look around first. When you are ready, clear the demo and add your own shots.

## Screenshots

*All screenshots use the built-in demo data.*

| | |
|---|---|
| ![Bird's-eye range view](docs/range-birds-eye.jpg) | ![Bag evolution](docs/bag-evolution.png) |
| **Range** — every shot on a bird's-eye range, with per-club ellipses and gaps | **Bag evolution** — carry per club on a distance ladder, session by session |
| ![Strike quality over time](docs/strike-quality.png) | ![What to work on](docs/what-to-work-on.png) |
| **Strike quality** — poor, OK and good strikes across sessions | **What to work on** — plain-language suggestions from your own numbers |

## Features

- **Range** — bird's-eye and estimated flight views, club gapping, carry and roll, smash factor gauges.
- **Performance** — bag evolution, strike quality over time, speed and strike trends, consistency heat map, then-vs-now comparison, and a "what to work on" list.
- **Sessions** — table of every shot, per-club averages, flags for misreads and mishits, edit and exclude shots.
- **Yards or metres**, phone and desktop layouts.
- **Backup and restore** — export all sessions to a JSON file; restore it later with a merge or replace confirmation.

## Getting your data in

1. Open your LM1 range session at [dashboard.shotscope.com](https://dashboard.shotscope.com).
2. Select the shot table and copy it. You can also use .tsv / .csv files.
3. Open the **Import** tab, paste, set a name and date, preview, then save.

Use **Clear demo & add my shots** in the demo bar to remove the sample sessions.

## Privacy

Everything runs locally in your browser. There are no servers, no accounts and no tracking. Your sessions are stored in your browser's local storage on your device, and the fonts are bundled so the page makes no third-party requests. Use **Backup JSON** now and then, because clearing browser data removes your sessions.

## Disclaimer

LM1 Range Lab is an independent tool. It is not affiliated with or endorsed by Shot Scope. Shot Scope and LM1 are trademarks of their owner. The LM1 does not record launch, spin or direction, so flight paths, heights and ellipse width are estimates.

## Licence

Copyright (c) 2026 Jennifer Royce Magno. All rights reserved.

Personal, non-commercial use of the hosted app is welcome. Copying, modifying, redistributing, rehosting or commercial use of the code, design or assets needs prior written permission. Provided as is, without warranty. See [LICENSE](LICENSE). Chart.js (MIT) and the embedded fonts (SIL OFL 1.1) keep their own licences.

<!-- Support link goes here once it is set up, e.g.: If this is useful, you can [support this project](LINK). -->
