# Stardust Deck Voyage

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/lluohuabi/stardust-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/lluohuabi/stardust-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

A roguelike deckbuilder about climbing a star chart with a deck you forge
as you go, chaining cards into Stardust Resonance bursts. One self-contained HTML file, no build step, no network
requests: open `game/index.html` in a desktop browser and play, or serve
it locally with `node serve.ts` and open http://localhost:8080.
English by default, one click switches the whole game to Chinese.

## How to play

- Pick one of three heroes — **Stardust Knight**, **Venom Witch** or
  **Meteor Rogue** — each with its own card pool and play style.
- Climb a three-act star-chart map: battles, elites, shops, campfires,
  mystery events and a boss at the top of every act.
- In combat you draw a hand, spend energy on attack / skill / power
  cards, and read the enemy's telegraphed intent before you commit.
  Block, poison, strength, vulnerable and weak all interact.
- Win fights to draft one of three new cards, collect relics, buy and
  remove cards at shops, heal or upgrade at campfires, and build a deck
  that can kill the final boss.

## The systems

- **Stardust Resonance** — the signature system: every card you play
  charges a five-pip resonance meter; at five pips it bursts for damage
  and a card draw, with a full-screen flash and banner. Resonance cards
  and the Starheart relic bend the burst into a build of its own, so
  cheap-card decks and combo turns are rewarded, not just big attacks.
- **Archetype card pools** — 31 cards tagged by archetype (Might,
  Poison, Aegis, Agility, Resonance, Arcana) and hero pool. Drafts favour
  your hero's pool, so Knight strength decks, Witch poison decks and
  Rogue tempo decks each come together differently run to run.
- **14 enemies, 3 elites, 3 bosses** — hand-drawn SVG silhouettes (no
  emoji, no image assets), intent previews, status effects, and bosses
  that enrage below half health.
- **9 relics, shops, campfires, 5 events** — the full run structure:
  gold economy, card removal, upgrades, risk/reward events and a
  win/lose summary screen.
- **Presentation** — starfield gradient arena, fanned hand with
  holographic sheen, rarity frames (gold rare, blue uncommon), floating
  damage numbers, screen shake on resonance bursts, and sound effects
  synthesised with WebAudio. Balance was tuned with hundreds of
  simulated auto-played fights.

## Repository layout

- `game/index.html` — the whole game (HTML/CSS/JS, offline).
- `main.ts` — Node 22 entry that hands the game in: copies `game/` and
  `screenshots/` to `/output` and writes `dossier.json` via
  `vendor/makefun-game.ts` (the make.fun kit library, copied unchanged).
- `screenshots/` — real browser renders of the game; first by name is cover.
- `serve.ts` — tiny static server for local play.

## License

MIT — see `LICENSE`.
