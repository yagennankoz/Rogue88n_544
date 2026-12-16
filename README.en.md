# Rogue88n_544 — Rogue 5.4.4 for the PC-8801

A port of Rogue (5.4.4 lineage) to the NEC PC-8801, based on
Fio Cattaneo's fiorenzo1963/rogue (its 5.4.4 mode), reworked for the PC-8801.

Port by YagenNankoz.

This is a summary. The Japanese `README.md` is the authoritative document.

## Requirements

- PC-8801 (V1 mode; targeted at V1S, also runs on SR models)
- Boots standalone from a single floppy disk image; PC-8801 emulators also work

## How to play

- Insert the disk and reset. On a cold boot, "Rogue 5.4.4 PC-88 -- loading..."
  is shown while loading (not on a warm restart after death or quitting;
  the first ~6.4 seconds of boot remain blank). If a saved game exists, you
  are asked "Restore the saved game? (y/n)" — declining keeps the save for
  the next boot. For a new game, enter your name at "Who are you?".
- Goal: retrieve the Amulet of Yendor from the bottom level (level 26)
  and return to the surface alive.
- Movement: vi keys (`h` `j` `k` `l` `y` `u` `b` `n`), the numeric keypad
  (`5` rests), or the cursor keys. Uppercase (or SHIFT+movement) runs;
  CTRL+movement runs carefully, stopping at doors and junctions.
  Pressing another key during a run stops the run and executes that key
  as a normal command (holding the starting key does not stop it; a very
  short tap between turns may be missed, and `F` fight-to-death and
  count repeats cannot be cancelled this way).
- Main commands: `,` pick up, `i` inventory, `r` read scroll, `q` quaff potion,
  `e` eat, `z` zap wand, `t` throw, `w` wield, `W` wear armor, `P`/`R` put on /
  remove a ring, `s` search, `.` rest, `>` / `<` stairs, `D` discovered items,
  `o` options, `S` save, `Q` quit, `?` help. See the Japanese README for the
  full table.
- Saving: `S` writes to the game disk itself. A save is single-use — restoring
  deletes it (as in the original). Declining the restore prompt at boot keeps it.

## Differences from the original

- An options screen on `o` (added by this port): five toggles
  (terse / jump / see_floor / passgo / tombstone) plus the default name and
  fruit for the next game, stored on the game disk. A registered default name
  or fruit cannot be cleared with empty input.
- Rookie mode: a name starting with `R_` or `r_` starts an easier game
  (a port of fiorenzo's rookie mode). You start with better gear and
  8–11 extra random items; all starting items are identified and uncursed,
  and their kinds stay identified for items you find later.
- Identify scrolls: with no item of the requested category, the port prints
  "you have no … to identify" and returns, instead of trapping you in the
  prompt as the original does. The scroll is still consumed.
- Wand names: the swapped "lightning" / "invisibility" names in fiorenzo's
  version are fixed to match their effects (as in the original 5.4.4);
  generation chances and values remain fiorenzo's.
- The status line has no suffix for Warrior and shows ` R` for Rookie.
  Top Ten headings carry no version tag.
- `v` reports version "5.3-4.4.2020.1" (fiorenzo's version string, unchanged).
- A fix for the original bug where a monster kept chasing gold the player
  had already picked up.
- The year on the tombstone is read from the machine's calendar clock
  (including on Sundays); if the clock cannot be read it may show 1970.
- Performance is much improved over earlier builds: walking, wandering
  monsters, and close combat have no noticeable wait, pickup and the
  inventory list are quicker, and throwing no longer costs time in
  proportion to the flight distance. Quiet turns dropped from ~0.23s to
  ~0.09s, a turn with one wandering monster from ~0.30s to ~0.14s, and
  the median wandering-monster spawn turn from ~0.72s to ~0.51s.
  Monsters no longer appear ahead of
  the turn when you enter a room; they show after that turn's processing.
  A slight wait can still occur on the turn a monster reaches the item it
  was heading for, in some save-related processing, on CTRL+`P` (repeat
  last message), occasionally when descending stairs, zapping a wand, or
  when a timed effect expires, and when a thrown item vanishes because
  its landing spot is blocked.

## Build

- Current build sp51: `Rogue88n_544.d88`, MD5 `7264e9ed2c30250320a4413151f1d2ac`

## License

The game itself is under the BSD 3-clause license. `LICENSE` holds the
copyright notice and license for the PC-8801 port work only (the code and
changes added by this port). Copyright notices and license terms for the
original game, the base sources, and the libraries used are collected in
`THIRD_PARTY_NOTICES`.
