# Deadlock Companion

A Windows app for [Deadlock](https://store.steampowered.com/app/1422450/Deadlock/) that sits on your second
monitor and helps before, during and after a match. It reads your game screen, uses public match data from
[deadlock-api.com](https://deadlock-api.com) and learns from your own games.

No Overwolf, no mods, no memory reading. It never touches the game files or the game process: it only looks
at screenshots of the game window, on your PC.

**[Download the latest version](https://github.com/eLeoN0ra13/deadlock-companion-releases/releases/latest)**
(`Deadlock Companion_x.y.z_x64-setup.exe`)

## What it does

**Before you queue**
- Suggests a hero roster and priorities from your own record and the current hero strengths.
- Reads your roster and ban vote straight from Deadlock's roster screen.
- Suggests a ban.

**During a match**
- Recognizes your hero, both teams, your items, souls and abilities from the screen.
- Shows the next item to buy, with what to sell when your slots are full, and an ability order.
- Laning tips against your lane opponents, timers for objectives and the Mid-Boss.
- Watches the enemy team's items and warns about dangerous builds.
- With live match data: each player's record on their hero ("230 matches, 58% won") and the strongest enemy.
- With a trained model: your team's win chance, with how reliable the model is at that point of a match.

**After a match**
- A review of the match: items, timings, deaths and what to try next time.

**Build editor**
- A best build per hero, planned item by item from what wins at your rank.
- Builds players published, sortable by win rate, matches and players, loadable into the editor.
- Rates any build you make and suggests better items where there are some.

**Your own model (optional)**
- Train a model on up to a million recent matches on your own PC. It learns what wins from the match state:
  souls, items, heroes, buildings, how good each player is on their hero, and how strong each hero is right
  now. The app then uses it for item tips and the win chance.
- The Model tab shows how good it is, how reliable at each minute of a match, what it relies on most, and
  whether following the tips has helped you.

## Install

1. Download the `-setup.exe` from the [latest release](https://github.com/eLeoN0ra13/deadlock-companion-releases/releases/latest)
   and run it.
2. Windows may warn that the app is unknown (it isn't code-signed): click "More info", then "Run anyway".
3. On first start, paste your Statlocker profile link (that's how the app finds your matches).

The app moves itself to your second monitor the first time and remembers where you leave it.

**Needs:** Windows 10 or 11 (64-bit) and Deadlock. A second monitor is recommended. Training your own model
works best with 16 GB of RAM or more.

## Updates

The app updates itself: it checks at start and every few hours and offers "Install now" when a new version is
out (never in the middle of a match). Updates are signed, so it only installs versions built for it. Your
settings and data stay through updates.

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Your data

Everything stays on your PC (in `%APPDATA%\com.elli.deadlockcompanion`). The app downloads public match
statistics from deadlock-api.com and your public match history. It doesn't upload screenshots or anything
else about you.

## Credits

Match data and statistics: [deadlock-api.com](https://deadlock-api.com).
Deadlock Companion is a fan project and isn't affiliated with or endorsed by Valve.

This repository only holds the releases. The source code is private.
