# Presidents scorekeeper
One of 13 card game apps that open on their own or from Card Night (porkupine0/card-night). The whole app is `index.html`: no build step. Live at https://porkupine0.github.io/P-A/, served from `main`.

## Shared code: don't edit it here
- **Claude helper** (between `ai:css:start` / `ai:js:start` and their `end` markers) is generated. Edit `source/claude/` in card-night, then run `node source/claude/ai-inject.js ../P-A source/claude/adapters/presidents.js` from there. This game's part is that adapter file. The model is set once, in `ai-module.js`.
- **Paused games** (between `pause:css:start` / `pause:js:start` and their `end` markers) is generated. Edit `source/pause/` in card-night, then run `node source/pause/inject.js ../P-A source/pause/adapters/presidents.js` from there. This game's part is that adapter: anything new kept in memory outside `state` must be reset in its `clear()`.
- **Game history** (the `game history (shared module…)` block) is the same code in 12 games. This game's part is the `HX` object just above it. A fix to the shared block goes into every game.

## House rules (scoring is in finishing order; the rule deck is `pool`, `drawRule`, `enact` and `pickForMe`)
- Played as a drinking game, as Presidents & Assholes or Village Idiot (a style switch that renames the ranks). Sips, not chugs, and water always counts.
- The big rule deck is the point: favorites come up more often, house rules are saved and starred, and draws skip active and recent rules.
- `presidents-prefs-v1` holds favorites and house rules. A new game, a pause or a resume must never change it.
- The core rules are the common ones; the group hasn't confirmed every detail.

## Rules that must hold
- Saved data: `presidents-game-v1` and `presidents-prefs-v1` for the game in progress, the History key, and `presidents-paused-v1` for paused games (whole saved games, not in backups). Old saves and backups must keep loading, so new fields are optional.
- Every key is shared with other apps on the same site. The Claude key lives in `cards-claude-key` and never goes into a backup.
- Card Night reads this game's History and saved game directly. Changing either format means changing card-night too.
- How to play is also what the Claude helper answers from. When a rule changes, change the guide with it.
- `sw.js` loads the page from the network first, so editing `index.html` needs no cache bump.

## What the group likes in every game
Fast entry with big taps, a dealer tracker, edit and undo, gaps to the leader and the next player up, fun stats and awards, and the screen staying on.

## Checking a change
There are no test files here. For pausing or saving, run `NODE_PATH=$(npm root -g) node source/pause/check.js ../P-A presidents` from card-night. For anything else, play a full game in Playwright at 390 px wide (`NODE_PATH=$(npm root -g)`, Chromium is preinstalled), check the score by hand, and check for page errors. Then push to `main`.
