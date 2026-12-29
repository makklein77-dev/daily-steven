# Daily Steven

A free, fan-made Pokémon battle game that runs in the browser. You get six random level 100 Pokémon and take on one of five champions: Steven, Red, Blue, Lance or Cynthia. Battles use Gen 3 rules, except Cynthia's, which use Gen 4.

Play it at **https://makklein77-dev.github.io/daily-steven/**

- One daily battle against each opponent, plus unlimited practice and random teams
- Standard, Tough and Hard levels, plus a Classic level for everyone but Steven
- Stats, weaknesses, move coverage and matchups on one page, with optional damage estimates in battle
- Choose which of the 89 Pokémon can show up
- Win–loss record and streaks, saved in your browser

## Files

- `index.html`: the game
- `engine.js`: the battle engine, bundled from [@pkmn/sim](https://github.com/pkmn/ps) (Pokémon Showdown's simulator) and [@smogon/calc](https://github.com/smogon/damage-calc), both MIT licensed. See `THIRD-PARTY-LICENSES.txt`.

There is no build step. To run it yourself, serve this folder with any static file server.

## Credits

The format and most Pokémon sets are modelled on [daily-red.com](https://daily-red.com). Sprites load from [PokeAPI](https://github.com/PokeAPI/sprites) and are not included here.

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Nintendo, Creatures Inc., GAME FREAK inc. or The Pokémon Company, who own Pokémon and its characters.
