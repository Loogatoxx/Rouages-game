# ⚙️ Rouages

**A clockwork tower defense on a wooden model village.**
At the centre of a toy model sits the Mother Clock. Its gears wind up workshops that churn out swarms of wind-up toys, while swarms of mechanical beetles march towards it at every chime. You are the invisible hand that places the pieces.

![Godot](https://img.shields.io/badge/Godot-4.7-478CBF?style=flat-square&logo=godotengine&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows-2ea043?style=flat-square)
![Version](https://img.shields.io/badge/version-1.0-D97757?style=flat-square)
![Multi-agent](https://img.shields.io/badge/built%20by-Claude%20%2B%20Codex%20%2B%20Gemini-D97757?style=flat-square)

<p align="center">
  <a href="https://github.com/Loogatoxx/Rouages-game/releases/latest"><b>⬇️ Download Rouages 1.0 (macOS / Windows)</b></a>
</p>

<p align="center">
  <img src="images/partie_meandres_v9_tenir_la_ligne.png" alt="A run in progress: gear chains carry energy from the clock to the workshops" width="100%">
</p>

<p align="center">
  <img src="images/menu_titre.png" alt="Title screen: the model sits on a table in a living room" width="49%">
  <img src="images/pont_jouets_dessus.png" alt="Wind-up toys holding a bridge" width="49%">
</p>
<p align="center">
  <img src="images/tutoriel_pas_a_pas.png" alt="The step-by-step tutorial: a gloved hand shows which piece to rotate so the gear teeth touch" width="100%">
</p>
<p align="center">
  <img src="images/carte_le_manege.png" alt="The Merry-go-round map" width="32%">
  <img src="images/carte_le_rail_train.png" alt="The Rail map: the toy locomotive and its two wagons, close-up" width="32%">
  <img src="images/carte_la_serre.png" alt="The Greenhouse map" width="32%">
</p>

## The game

- **Learn by doing.** A step-by-step tutorial shows one action at a time, with a spotlight and an animated hand: take a workshop, place it next to the Clock, link it with a gear, upgrade it.
- **A board that grows.** Between waves, draft 1 lot out of 3 and place tiles. Each tile has gear ports on its sides, and rotating it rotates the ports.
- **Energy flows from the clock** through gear chains. Only powered workshops produce toys, so every placement is a small puzzle.
- **Swarm against swarm.** Hundreds of wind-up toys against hundreds of beetles, on screen at the same time.
- **10-wave runs (~15 min),** a six-chapter story campaign with comic-strip intros (the first chapter is a short 5-wave introduction), several maps, free play, a daily challenge, meta-progression, chests with rare turrets and boss waves.
- **Eleven languages:** French, English, Portuguese, Spanish, Italian, German, Russian, Arabic, Simplified Chinese, Japanese and Korean. French is the original; the others are machine translations, and corrections are welcome in the issues.

## Install

1. Download the `.zip` for your system from the [latest release](https://github.com/Loogatoxx/Rouages-game/releases/latest) and unzip it.
2. **macOS:** the app is not signed by Apple yet. The first time, **right-click `Rouages.app` → Open → Open**.
3. **Windows:** the game is not code-signed yet, so Windows SmartScreen may show a blue "Windows protected your PC" screen. Click **More info → Run anyway**. Keep `Rouages.exe` and `Rouages.pck` in the same folder.

The game caps itself at 60 FPS with V-Sync and drops to 30 FPS while you plan without moving, outside waves. If your computer still runs hot, pick the "Economy" graphics preset in the options.

## How it's built: one project lead, several AI agents

Rouages is my experiment in **running a software project with a team of AI agents**. I'm the product owner: I play, test, validate and decide.

| Role | Who |
|---|---|
| Product owner, playtests, validation | **Me** |
| Project lead: architecture, game design, balancing, reviews | **Claude Code** |
| Delegated code, from one-page task briefs | **Codex** |
| Art direction, UI, Blender, icons | **Gemini** (Antigravity, through an MCP bridge) |
| 3D models | **Hyper3D**, only from images I approved, on a tracked credit budget |

**The reviewer is never the producer**, every brief has a contract, allowed files and a definition of done, and the game logic is covered by headless tests. The bridge scripts behind this workflow are public in [claude-code-workflows](https://github.com/Loogatoxx/claude-code-workflows).

## Source code

Rouages is a commercial project, so **its source code is private**. Recruiters and schools can ask me for a guided tour of the code: see [my profile](https://github.com/Loogatoxx).

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Loogatoxx/Rouages-game/issues).

## License

© 2026 Carlos Gameiro. All rights reserved. The builds are free to download and play; they may not be redistributed, modified or sold. See [LICENSE](LICENSE).
