# Changelog

What changed in each version of Deadlock Companion. The app installs updates by itself.

## 0.15.17

- Roster suggestion: heroes you've played at least 5 times and win at least half on come first. Heroes with only
  2 to 4 games are shown as "maybe" and get no priority.
- Roster screen: your picks show up within a second or two, and a priority only counts after three matching
  readings, so fewer wrong ones.
- Stats: hero win rates, matchups and ban rates now come from all matches, ranked and unranked. Before, only
  ranked matches counted. Item, ability order and lane stats use your rank when there are enough matches there.

## 0.15.16

- Selling: an item you bought in the last 5 minutes is never the one to sell, and a cheap item is sold before an
  expensive one of similar value (selling loses half the price).
- Model: knows how strong each hero is right now (all players' win rate on each hero before the match), so a
  balance patch counts right away without training again.
- Model: also learns the start of a match and long matches (minutes 3, 42 and 48), and that live data is 1 to 2
  minutes behind.
- Model: trains until it stops improving, with no fixed limit on rounds.
- Model: its quality is now checked on the newest matches, which gives a more honest number.
- Model: a small game update no longer marks it as old. Only a big balance patch does.
- Training: the players' history is kept between trainings, so later trainings are faster. It also has its own
  progress bar.
- New in the Model tab: "Do the tips help you?" compares your matches where you followed the tips with the others.

## 0.15.15

- In a match: your team's win chance from your trained model, with how reliable it is at that minute.
- In a match: each player's record on their hero, and the strongest enemy.
- Model tab: reliability per minute of a match, and whether its percentages hold up.
- Model: learns how good each player is on their hero (their matches in the 30 days before).
- Fixed: the app sometimes lost your hero mid-match.

## 0.15.14

- Build editor: plans all 12 item slots (3 open with enemy walkers) for long matches, and buys big upgrades
  whole when the slots are full.
- Build editor: your trained model can suggest items players rarely buy at that point.

## 0.15.13

- Build editor: builds players published, with win rate, matches and players, loadable into the editor.
- Build editor: the best build no longer gets "better here" suggestions in its own rating.
- In a match: a few sentences per hero on what the hero does and how to play it.

## Earlier versions

See the [list of releases](https://github.com/eLeoN0ra13/deadlock-companion-releases/releases).
