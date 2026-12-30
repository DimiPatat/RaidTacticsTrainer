# Midnight Raid Tactics Trainer

A small, free browser game for practising **World of Warcraft: Midnight** raid boss mechanics. You play a dps in a top-down arena and learn each fight by dodging, soaking, kiting and interrupting, the same things you do in a real raid, only solo and with no wipes on the guild.

It covers **16 bosses** from two raids, each with a **Mythic mode** that adds extra mechanics.

> Fan-made training toy, inspired by TacticalAirHorse's boss-mechanics games. Not affiliated with or endorsed by Blizzard Entertainment.

## Play it
## Controls

| Key / mouse | Action |
|---|---|
| `W` `A` `S` `D` / arrow keys | Move |
| Mouse | Aim |
| Left click (hold) | Shoot |
| `Space` | Dash (short invulnerability, 6 s cooldown) |
| `Q` | Heal (10 s cooldown) |
| `E` | Interact: load cannons, break Matrices, dispel debuffs, feed fish, interrupt casts |
| `P` / `Esc` | Pause |
| `R` | Retry after a fight |
| `M` | Sound on/off |

The speaker button in the top-right corner also toggles sound, and the slider next to it sets the volume.

## Bosses

Pick a boss on the select screen and read its short briefing, then start the fight. Tick **Mythic mode** before choosing a boss to add the harder mechanics.

### The Worldcore (PTR, Patch 12.2 "Eclipse")

| # | Boss | What the fight teaches |
|---|---|---|
| 1 | Azhemoth | Crystal barrages, the air phase with adds, Bonecrumble Slam |
| 2 | Keth'rezar | Madness Orb soaks, the Abyssal Domain boundary, Boundary Smash |
| 3 | Forgewatcher Eccutus | Breaking Matrices with his own weapons, Lens Flare |
| 4 | Vixilath | Loading and firing the Titanstrike cannons, synchronized volleys |
| 5 | Gemellus Prime | Proliferate and Constellations: positioning decides what spawns |
| 6 | The Oracle | Void Rifts, Ravenous Shades, interrupting Devour Soul, Future Sight |
| 7 | Echo of Archaedas | The eclipse, the Lockdown Network beam puzzle, the Meltdown intermission |
| 8 | Xal'atath | Psychic Torment, five Memories, Twilight's Vengeance, Devour the Worldsoul |

### The Venomous Abyss (Patch 12.1)

| # | Boss | What the fight teaches |
|---|---|---|
| 1 | Nek'zali the Soulcoiler | Restless Amani and the Soulcoil Well, Essence Rend, the Ritual of Awakening |
| 2 | Entombed Sentinels | Keeping two golems' health even, marks, Helical Toxins |
| 3 | Vashnik the Malignant | Imbibe, living venoms heading for the Cavity, Plague Froth |
| 4 | The Lost Explorers | Nema, Epu and Gebbo, feeding fish to reset Mor'zahi's energy |
| 5 | Sszorak | The Apex Predator combo, Viscous Cysts, the Howling Maelstrom winds |
| 6 | The Twin Fangs | Eternal Venom stacks, Ravenous Feast soaks, Submerge |
| 7 | The Coiled Altar | Zul'jan and Malacrass, venom orbs, ghosts that freeze when you aim at them |
| 8 | Ula'tek | Eggs and coils, the Doomscale Cauldron, collapsing platforms |

## Features

- 16 boss fights with phases, intermissions and add waves
- Mythic mode with extra mechanics and harder hits
- Red telegraphs and green soak circles, so you can learn each mechanic
- After a wipe the game tells you what killed you and how to handle it
- Best kill times saved per boss and difficulty, in your browser
- A chibi sprite for every boss and add
- Sound effects generated live in the browser, with an on/off button and a volume slider; both settings are remembered

## Please note

- **Simplified.** Every fight is a solo-sized version of a 20-player encounter. The signature mechanics are in, but numbers, timings and many smaller abilities are simplified or invented.
- **Worldcore data is not final.** The Worldcore bosses are based on public PTR guides from December 2026, and values were still being tuned. Xal'atath was never tested on the PTR, so her fight is built from the encounter journal only.
- **Not a strategy guide.** Use it to get a feel for the mechanics, not as a source for exact raid strategies.

## Technical notes

- A single `index.html` file with plain HTML, CSS and JavaScript. No build step, no dependencies, no network requests.
- Drawn on an HTML canvas; sound uses the Web Audio API (no audio files).
- The sprites are embedded in the HTML as base64 WebP images, which is why the file is around 0.9 MB.
- Settings and best times use `localStorage`, so they are stored per browser and device.

## Credits and legal

- Inspired by TacticalAirHorse's boss-mechanics games.
- *World of Warcraft* and all related names, characters and lore are the property of Blizzard Entertainment, Inc. This is an unofficial, non-commercial fan project.
- The boss and add sprites are AI-generated fan art.
- Boss mechanics are paraphrased from public guides (for example Wowhead) and are not copied from them.
