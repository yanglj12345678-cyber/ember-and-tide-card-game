# Ember & Tide

An original offline card duel for the make.fun "Make the best card game" bounty
(https://make.fun/bounty/best-card-game-20261218-0000).

You face the Tide Warden across the table. Both sides start at 30 life; energy
refills and grows each turn. Play strike, shield, heal and draw cards from four
suits (ember, tide, stone, gale), read the Warden's hand size and shield, and
bring its life to zero before the tide brings yours down.

- Play: open `game/index.html` in a desktop browser (no network needed), or
  `node serve.ts` and visit http://localhost:8080.
- Controls: click a card or press 1–7; Enter ends the turn.
- Hand in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies
  `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

Single static file, no libraries, no network requests. MIT licensed.
Screenshots in `screenshots/` show the title, table, victory and defeat screens.
