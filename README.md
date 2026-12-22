# Incant

A voice-cast fantasy adventure in your browser. Speak invented incantations to cast spells in an endless 3D world that is different every time you start.

**Play:** https://adra19.github.io/Incant/

The whole game is one file, `index.html`. There is nothing to install and it runs offline once loaded.

## Features

- **Spoken spells.** Hold V and say a spell's incantation (or its plain name, like "fire bolt"). You can also press Enter and type it.
- **A new world every time.** Terrain, regions, biomes, villages, dungeons and around 100 spells are generated from a seed.
- **Spells you earn.** You start with only a sword. Your first slime drops a fire spell book. After that, defeated monsters have a 35% chance to drop books, and stronger monsters drop stronger spells. To learn a book, read both of its words aloud.
- **Spells that change the land.** Fire burns forests, frost freezes water, earth cracks rock, life regrows ash.
- **10 regions with danger levels.** Higher danger brings tougher monsters and more elites.
- **Day, night and seasons.** By day only slimes and wolves roam. At night everything comes out. Winter nights are long.
- **Monsters and bosses.** Slimes, wisps, brutes, wolves, skeleton archers and bats, plus a boss guarding each dungeon.
- **Villages.** Quests, ingredient stalls that buy and sell crafting goods, houses you can enter, horses to ride, and waystones for fast travel.
- **Player houses.** Built houses can gain a 30-log second story with loft pet space and separate coin/potion storage. Village houses can randomly appear with second floors.
- **Progression.** Levels, training points, potions, coins and spell ranks.
- **Customization.** Wizard looks, graphics presets down to "Ultra potato" (everything is plain blocks), pixel mode, render distance and fog.
- **Touch controls** on phones and tablets.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Mouse | Look and aim (click to lock the mouse) |
| V (hold) | Speak a spell |
| Enter | Type a spell |
| 1 / 2 | Wand (spells) / sword |
| 3-6 | Hold a potion |
| 7 | Hold a spell book |
| Click | Use what you hold (swing, drink, read) |
| Space | Jump |
| Shift | Dodge (uses stamina) |
| T | Talk, use, enter a house; walk up to your companion to cycle follow / attack / stay |
| R | Ride a horse |
| Tab | Spellbook |
| I | Inventory and training |
| M | World map (click a waystone to travel) |
| F | Switch view (shoulder, first person, top-down) |
| H / Esc | Menu |
| B / 9 | Broomstick (cannot take off while enemies are nearby; the combat timer alone does not block it) |

## Voice

- Voice casting uses the browser's speech recognition, so it works in **Chrome** and **Edge**. Other browsers can type spells with Enter.
- Your browser asks for microphone access the first time. On GitHub Pages (https) the permission is remembered.
- Chrome's speech recognition is an online service, so voice needs an internet connection even though the game itself runs offline.

## Saving

- Progress saves automatically in your browser.
- Settings > Save code gives you one code with your world, progress and wizard, to keep or move to another browser.

## Running locally

Open `index.html` in Chrome or Edge. For the best voice experience, serve the folder over `localhost`, for example `python -m http.server`, then open `http://localhost:8000`.

## Credits

- Built with [three.js](https://threejs.org/) (MIT), bundled into the page.
- Fonts: [Source Serif 4](https://github.com/adobe-fonts/source-serif) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) (SIL Open Font License), embedded.
- All spell names, art and models are original and generated in code.

