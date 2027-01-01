# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.1.6] - 2027-01-01

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Mill, Dice poker and Missile defence,
  with their accent colours and the new Dice tag.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-four games.

## [1.1.5] - 2026-12-27

### Fixed

- Vendored kit (`src/arcade/`) updated: on phones (up to 640 px) a long stat label wraps to two lines and its column widens to
  fit it, instead of being cut off with an ellipsis; the German “best” label is “Rekord” (“Bestwert” was cut off at 375 px).
- Enter did not confirm “Abandon this board?” when it was opened with the keyboard from a mode or level button: the focused
  button stayed active and kept the key, so Enter only clicked it again. The mode and level buttons are now locked while the
  card waits, like the New game button, and a disabled button passes the key on to the card.

## [1.1.4] - 2026-12-26

### Changed

- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Reversi, Mahjong solitaire and Word guess,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all twenty-one games.

## [1.1.3] - 2026-12-22

### Fixed
- A button that already had keyboard focus and is then clicked counts as clicked: the card takes Space / Enter.

## [1.1.2] - 2026-12-21

### Fixed
- The overlay shortcuts (Start with Space, the confirm card with Enter) work after a mouse click on a setup button (a
  level or the cell shape): the card takes the key instead of the clicked control. A control reached with the keyboard,
  or one inside the card, still answers the key itself.

## [1.1.1] - 2026-12-19

### Changed
- Vendored kit (`src/arcade/`) updated: the registry knows the three new arcade games, Checkers (Dáma), Sudoku and Nonogram,
  with their accent colours.
- README (English, German, Hungarian): the Zoltan's Arcade family table lists all eighteen games.

## [1.1.0] - 2026-11-14

### Added
- **Rules** dialog (kit `RulesButton`): goal with a diagram of a „2” and its two neighbouring mines (follows dental mode),
  how to play (mouse and keys, or touch on a touch screen), the rules with every board size, scoring with every number
  computed from the scoring helpers, dental mode and, on touch screens, an *On mobile* section. Opening it pauses a live run.
  **R** stays *New game*, so the dialog opens with its button only.
- **Finish early** (kit `FinishButton`) once a run has started: an in-page confirm shows the Score value; a classic or hexagonal
  board ranks 0, a time attack ranks its points so far (`onGameOver(score, { finished: true })`, outcome `finished`); the result
  card says *Finished early* and the save is dropped. The clocks stand still while the confirm is open.
- Touch controls: tap opens (or chords a satisfied number), a long press (kit `useLongPress`, 400 ms) flags, a drag pans; a
  visible **Flag** / „Zászló” / „Fahne” toggle above the board makes a tap flag and a long press open. Touch help in the
  Controls panel.
- Full screen (kit `FullscreenButton` / `useImmersive`); in the CSS full-screen mode Escape may pause but never resumes.
- The board sizes itself from its frame (at most 40 px per cell); the frame takes the screen height left below it when nothing
  is scrolled (page, portal or full screen), so the Flag toggle and the whole frame are on screen together. On touch screens a
  cell stays at least 32 px wide and a bigger board pans inside its frame, never the page. On short landscape screens the Flag
  toggle stands beside the frame.
- `README.de.md` and `README.hu.md`: full German and Hungarian translations; the family table lists Snapszer.

### Changed
- Long press is 400 ms (was 500 ms) and comes from the kit: it vibrates, swallows the click after the release and gives up
  when the finger drifts. A held mouse button stays a plain click.
- The time-attack hints take the clock and the penalty from the game constants instead of fixed text.
- `index.html` viewport has `viewport-fit=cover` for the iPhone safe areas.

## [1.0.0] - 2026-11-11

### Added
- Engine: square (8 neighbours) and hexagonal (odd-r offset rows, 6 neighbours) boards, seeded mine placement on the first open
  that avoids the clicked cell and its neighbours, flood fill, flags and chording.
- Modes: Classic (Beginner 9×9 / 10, Intermediate 16×16 / 40, Expert 30×16 / 99), Hexagonal (9×9 / 10, 14×14 / 36, 24×14 / 80)
  and Time attack (3 minutes of beginner boards, 150 points per cleared board, capped at 12 000, a mine costs 15 seconds and brings a new board).
- Scoring: `round(base × clamp(par / max(seconds, 1), 0.1, 1))` with base / par 1000 / 30 s, 3000 / 120 s, 6000 / 300 s; a loss
  scores 0. Runs are recorded once through the arcade kit (`win`, `loss`, or `over` for time attack).
- SVG board for both topologies: digits for numbers (colour only as a bonus), raised closed cells, a burst on the opened mine,
  every mine revealed and wrong flags crossed on a loss, remaining mines flagged on a win.
- Input: click opens, right-click / long-press (500 ms) / **F** flags, a click or double-click on a satisfied number chords;
  arrow keys move a focus ring in both topologies, **Space** / **Enter** open, **P** / **Esc** pause, **R** new game.
- Expert boards turn to portrait on a portrait phone (layout only; the focus keys follow the screen).
- Time attack feedback: a mine flashes the frame and shows “−15 s”, a cleared board shows “+150”.
- Mode switches and new games during a run ask first with an in-page card; the last mode (`minesweeper.mode`) and the
  last Classic / Hexagonal level (`minesweeper.level`) are remembered.
- Autosave & resume (`arcade.session.minesweeper`) with a strict validator (dimensions, numbers, mine count, exploded marker;
  time attack saves need time left and a board that has not exploded); a finished board is never restored.
- English, Hungarian (Aknakereső) and German, following the shared arcade language; numbers use the locale's grouping.
- Dental mode (shared `arcade.dental`, off by default, toggle in Settings): mines are decayed teeth and flags are toothbrushes;
  numbers are unchanged. Presentation only.
- `MinesweeperDemo` attract mode: a logic autopilot (sure moves from single numbers and number pairs, else the lowest-risk guess)
  on square and hex beginner boards; it writes nothing to storage.
- Vitest + Testing Library suite, `npm run check`, GitHub Actions CI, community files and a mine-and-flag favicon.
