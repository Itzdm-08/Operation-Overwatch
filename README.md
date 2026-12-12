# 🏹 Operation: Overwatch

**A top-down tower defense game inspired by mythological military combat, built with Python and Pygame.**

Deploy automated archers across the Moonlit Ridge, unleash devastating killstreaks, and hold the perimeter against escalating waves of enemy combatants. Manage your tactical funds carefully, upgrade your defenses, and make sure your sector survives the relentless siege.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.x-green)
![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey)

---

## 📸 Screenshots

> _Add your screenshots here, for example:_
>
> `![Main menu](assets/images/menu.png)`
> `![Gameplay](assets/images/gameplay.png)`

---

## ✨ Features

- **Automated archers**: place them on elevated perches, the bridge deck, or the valley road. Each archer auto-targets the nearest enemy in range.
- **Perch bonuses**: high-ground positions give extra range, and the Fortress Wall gives the biggest bonus (+145% range).
- **Upgrade system**: archers can be upgraded up to level 5, gaining damage, range, and fire rate.
- **Escalating waves**: enemy health, speed, damage, and rewards all scale with each wave, and new enemy types unlock as you progress.
- **Boss fight**: a massive **Titan** arrives on wave 5, with its own dark atmosphere (fog, blood moon, lightning, ash).
- **Divine Volley**: every 10 kills charges a killstreak ability that damages every enemy on the field at once.
- **Two enemy lanes**: cover both with smart placement of the Ramp Watchtower and Arch Scaffolds.
- **Atmospheric presentation**: animated menu, procedurally generated sprites and scenery, fog, torches, bats, shooting stars, screen shake, and sound effects with intro music.

---

## 🎮 How to Play

| Action | Control |
| --- | --- |
| Deploy an archer (50 funds) | **Left-click** a perch, the bridge, or the valley road |
| Select an archer | **Left-click** it |
| Upgrade selected archer | **U** |
| Call the next wave early | **N** |
| Divine Volley (needs 10-kill streak) | **Space** |
| Pause / resume | **P** |
| Restart | **R** |
| Mute / unmute | **M** |
| Back to menu | **Esc** |

**Goal:** stop enemies from reaching your fortress. Your base starts with 150 HP, and each enemy that gets through damages it. You start with 200 funds. Earn more by killing enemies and clearing waves.

---

## 👾 Enemies

| Enemy | Health | Speed | Damage | Reward | Appears |
| --- | --- | --- | --- | --- | --- |
| **Shadows** | 35 | 65 | 15 | 5 | Wave 1+ |
| **Konni** (fast scout) | 28 | 115 | 25 | 8 | Wave 2+ |
| **Kortac** (armored) | 105 | 34 | 35 | 18 | Wave 3+ |
| **Titan** (boss) | 600 | 24 | 60 | 150 | Wave 5 |

_Base stats shown. Health scales by +20% per wave, speed by +2.5% per wave, and damage and reward grow each wave._

---

## 🚀 Getting Started

### Requirements

- Python 3.8 or newer
- [Pygame](https://www.pygame.org/)

### Install and run

```bash
# 1. Clone the repository
git clone https://github.com/dhairyamishra70-hash/Operation-Overwatch.git
cd Operation-Overwatch

# 2. Install dependencies
pip install pygame

# 3. Run the game
python main.py
```

> The game launches in **fullscreen at 1920×1080** (scaled to your display). Press **Esc** to return to the menu and use the menu's **Exit** option to quit.

---

## 🗂️ Project Structure

```
Operation-Overwatch/
├── main.py                 # Complete, runnable game (menu, map, enemies, archers, game loop)
├── Game Attributes/        # Alternate modular versions of the game components
│   ├── Arrow.py
│   ├── archer.py
│   ├── base.py
│   ├── Enemy.py
│   ├── Game_systems.py
│   ├── Game window.py
│   └── Map.py
├── assets/
│   ├── arrow.mp3.mp3       # Arrow shot sound
│   ├── click.mp3           # Menu click sound
│   ├── explosion.mp3.mp3   # Enemy death sound
│   ├── intro.mp3           # Intro music
│   └── images/
│       └── architecture.webp
├── LICENSE
└── README.md
```

`main.py` is the version to run. The `Game Attributes/` folder holds the same game logic split into separate files, which is useful for reading and understanding each part on its own.

---

## 🧩 Architecture

![Architecture diagram](assets/images/architecture.webp)

---

## 🛠️ Built With

- **Python**
- **Pygame**: rendering, input, and audio. Most sprites, effects, and sounds are generated procedurally in code.

---

## 📄 License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">⭐ If you enjoyed the game, consider giving the repo a star!</p>