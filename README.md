# 🎮 Last Survivor – 2D Survival Action Game

**Last Survivor** is a 2D top-down pixel-art survival action game developed using **Unity 6 and C#**. Set on an isolated island, the game challenges players to survive increasingly difficult enemy waves, defeat powerful bosses, collect experience points, and upgrade their abilities to achieve the longest possible survival time.

Inspired by reverse bullet-hell survival games, Last Survivor combines dynamic enemy spawning, automated area-of-effect combat, progressive difficulty, and strategic weapon upgrades into an engaging survival experience.

---

## 📌 Table of Contents

- [Game Overview](#-game-overview)
- [Key Features](#-key-features)
- [Gameplay Systems](#-gameplay-systems)
- [Development Details](#-development-details)
- [Controls](#-controls)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)

---

## 🎯 Game Overview

The objective is simple: **survive as long as possible!**

Players navigate an isolated island while enemies spawn in increasingly challenging waves. Defeating enemies rewards experience points, allowing players to level up and enhance their weapons through strategic upgrades.

Each completed wave cycle increases the difficulty, introducing faster enemy spawns and challenging boss encounters.

## 🎬 Gameplay Demo

Watch the gameplay demonstration of **Last Survivor**, showcasing the island environment, player movement, enemy AI, combat mechanics, wave-based survival, and weapon upgrade system.

📹 **[Watch Last Survivor – Gameplay Demo]([PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE](https://drive.google.com/file/d/1mA3MhH-NywdmWIN5h6SJA3FZsNFy6ayU/view?usp=sharing))**

## ✨ Key Features

- **Wave-Based Enemy System:** Face repeating waves of different enemy types with progressively increasing difficulty.
- **Boss Battles:** Encounter powerful boss enemies after regular wave cycles.
- **Automated AoE Combat:** Release expanding energy attacks that damage nearby enemies and apply knockback.
- **Experience & Leveling System:** Earn XP by defeating enemies and progress through a 30-level system.
- **Weapon Upgrade System:** Enhance damage, attack speed, cooldown, and attack range.
- **Dynamic Enemy AI:** Enemies track and pursue the player with collision-based damage mechanics.
- **Complete Game Loop:** Includes an animated main menu, survival timer, health and XP bars, pause functionality, and game-over screen.
- **Audio Integration:** Retro background music and randomized sound effects.

## ⚔️ Gameplay Systems

### 1. World Design & 2D Rendering
- Designed a multi-layered island environment using Unity 2D Tilemaps.
- Created separate tilemap layers for water, sand, and decorative ground elements.
- Implemented perimeter collision boundaries to restrict player movement.
- Used Sprite Atlas to optimize sprite rendering and prevent tile-edge artifacts.
- Configured Y-axis transparency sorting with bottom-center sprite pivots for accurate character and enemy rendering.

### 2. Player Movement & Animation
- Implemented responsive 2D player movement using C# and `Rigidbody2D`.
- Used normalized movement calculations inside `FixedUpdate()` for consistent physics behavior.
- Created directional idle and walking animations using Unity Animator.
- Configured a 2D Simple Directional Blend Tree for smooth animation transitions.
- Integrated Cinemachine 2D Follow Camera for dynamic camera tracking.

### 3. Enemy AI & Wave Spawning
- Developed reusable enemy prefabs and a boss prefab using a shared `Enemy` controller.
- Implemented player tracking, dynamic sprite flipping, collision damage, and knockback mechanics.
- Configured Unity's Layer Collision Matrix to manage interactions between enemies, the player, water boundaries, and weapons.
- Developed an `EnemySpawner` system to generate enemies outside the camera viewport.
- Implemented progressive difficulty by reducing enemy spawn intervals across successive wave cycles.

### 4. Combat, Leveling & Weapon Upgrades
- Designed a reusable `Weapon` base class with configurable `WeaponStats`.
- Implemented an automated Area-of-Effect (AoE) weapon with expanding and contracting attack animations.
- Used `OnTriggerEnter2D()` and `OnTriggerExit2D()` to detect and track enemies within the attack radius.
- Developed a scalable XP progression system with an exponential experience requirement.
- Implemented a 30-level progression system that triggers an upgrade selection interface.
- Paused gameplay during level-up events, allowing players to select weapon enhancements.

### 5. User Interface & Audio
- Designed pixel-art-inspired UI components using TextMeshPro.
- Implemented health and experience bars, a survival timer (`MM:SS`), and floating damage indicators.
- Created an animated main menu with interactive buttons.
- Added pause/resume functionality and a game-over screen with instant replay.
- Integrated background music and randomized sound effects using Unity Audio Mixer.
- Configured separate Music and Effects audio channels.

---

## 🎮 Controls

| Action | Key / Input |
|---|---|
| Move | `W`, `A`, `S`, `D` / Arrow Keys |
| Pause / Resume | `Esc` / `P` |
| Select Upgrade | Left Mouse Click |
| Menu Navigation | Left Mouse Click |

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Game Engine | Unity 6 |
| Programming Language | C |
| Rendering Pipeline | Universal Render Pipeline (2D) |
| 2D Environment | Unity 2D Tilemap |
| Sprite Optimization | Sprite Atlas |
| Camera System | Cinemachine |
| Animation | Unity Animator, Blend Trees |
| UI Development | TextMeshPro |
| Physics & Collision | Rigidbody2D, Colliders, Triggers |
| Audio | Unity Audio Mixer |

---

## 🚀 Getting Started

### Prerequisites
- Unity Hub
- Unity 6
- Visual Studio or another compatible C# IDE

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Thanmai-P/Last-Survivor-game.git
   ```

2. **Open Unity Hub.**

3. Select **Add Project from Disk** and choose the cloned project folder.

4. Open the project using Unity 6.

5. Open the Main Menu scene from the `Scenes` folder.

6. Click **Play** in the Unity Editor to start the game.

## 👨‍💻 Development

Developed using a modular, component-driven architecture in Unity, with reusable C# scripts, prefabs, and configurable weapon statistics to support scalable gameplay systems.

**Project:** Last Survivor  
**Engine:** Unity 6  
**Language:** C
**Category:** 2D Survival Action Game

