# Poo counter
One phone at the table holds the whole game. A single static HTML page runs on GitHub Pages with no server or account. Players enter 3–10 names, with numbered defaults for fast starts. Each row has a nonnegative poo count and an independent skip toggle. Tap again after the missed turn. Manual clearing lets the table handle changes in play order.

New game asks for confirmation before clearing all scores and skips, with the current names ready to reuse or change. Keep the active game in local storage when available. No game data leaves the browser or syncs between devices.

## Golden Bananas
Start with one shared banana for 3–4 players and two for 5–10. At 15, spend a banana immediately and return to 8. The same player can use both, as in the [printed rules](https://www.rulespal.com/poo-the-card-game/rulebook). If none remain, mark the player out, clear their skip, and declare the last player standing the winner. Undo restores the previous action, including any banana.

Older saves lack a history of banana use. Keep the scores and skips, treating scores at or above 15 as out, and let the table adjust the shared supply during play. The counter does not resolve card effects or track turns.

## Compact scoreboard
Measure the regular layout when play starts or the viewport changes. If it overflows, remove the large header and fit each player's name, skip state and score controls on one line. Keep tap targets at least 44 pixels, allow long names to wrap and permit scrolling when needed. Use two columns on wide, short screens. Setup and game data stay independent of screen size.
