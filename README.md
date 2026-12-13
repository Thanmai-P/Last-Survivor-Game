```markdown
# Last Survivor

**Last Survivor** is a 2D top-down pixel-art survival action game developed using **Unity 6** and **C#**. Set on an isolated island, players must survive against escalating waves of enemies, gain experience, and strategically upgrade their abilities to stay alive as long as possible.

## Overview & Gameplay

Inspired by classic reverse bullet-hell survival games, *Last Survivor* focuses on movement, positioning, and real-time progression:

* **Wave-Based Survival & Boss Fights:** Players face repeating waves of distinct enemy types followed by boss encounters. With every completed cycle, enemy spawn intervals tighten to create a steady difficulty curve.
* **Automated AoE Combat & Knockback:** The player periodically unleashes an expanding energy field that damages enemies inside its radius over time and applies knockback to create breathing room against crowds.
* **XP & Weapon Progression System:** Defeating enemies grants experience points across a scaling 30-level progression curve. Leveling up pauses the action and opens an upgrade interface to boost weapon damage, attack speed, cooldown, and area range.
* **Complete Game Loop & UI:** Includes an animated main menu, live survival timer, health and experience bars, floating damage numbers, pause functionality, and a game-over screen with instant replay.

## Development Process

The game was built from the ground up in Unity using a modular, component-driven workflow:

1. **World Design & 2D Rendering**
   * Constructed a multi-layered island map using Unity's **2D Rectangular Tilemaps** for water, sandy terrain, decorative ground details, and an invisible perimeter collision boundary.
   * Packed terrain sprites into a **Sprite Atlas** to prevent tile edge tearing and configured custom **Y-axis transparency sorting** with bottom-center sprite pivots so the player and enemies render dynamically in front of or behind one another based on vertical position.

2. **Player Movement & Animation**
   * Sliced custom 64×64 pixel sprite sheets and built a **2D Simple Directional Blend Tree** in Unity's Animator to smoothly transition between idle and 4-directional walking states.
   * Implemented normalized `Rigidbody2D` movement inside `FixedUpdate` for consistent frame-rate-independent physics, paired with a **Cinemachine 2D Follow Camera**.

3. **Enemy AI & Dynamic Wave Spawning**
   * Created multiple enemy prefabs and a boss prefab driven by a shared `Enemy` controller that tracks player coordinates, flips sprites dynamically, and handles collision damage and knockback timers.
   * Configured Unity's **Layer Collision Matrix** so airborne enemies pass freely over island water boundaries while still colliding with the player and weapons.
   * Built an `EnemySpawner` that spawns waves just outside the moving camera viewport and reduces spawn intervals on each subsequent loop.

4. **Combat, Leveling & Upgrade Architecture**
   * Designed a reusable `Weapon` base class with serializable `WeaponStats` tiers to manage cooldown, duration, damage, range, and tick speed across upgrades.
   * Built an automated AoE weapon prefab with smooth scale-up/scale-down animations and trigger-based enemy tracking (`OnTriggerEnter2D` / `OnTriggerExit2D`).
   * Connected enemy defeats to an exponential XP leveling formula that triggers a time-paused upgrade selection UI.

5. **UI, Audio & Final Build**
   * Designed pixel-styled UI elements with **TextMeshPro**, including world-space floating damage pop-ups, health/XP sliders, a formatted survival timer (`MM:SS`), and animated menu buttons.
   * Integrated looping retro background music and pitch-randomized sound effects routed through a **Unity Audio Mixer** with separate Music and Effects channels.
   * Configured scenes and scalable UI layouts for standalone desktop and WebGL builds.

## Controls

| Action | Input |
| :--- | :--- |
| **Move** | `W` `A` `S` `D` or `Arrow Keys` |
| **Pause / Resume** | `Esc` or `P` |
| **Select Upgrade / Menu** | `Left Mouse Click` |

## Tech Stack

* **Game Engine:** Unity 6 (Universal Render Pipeline 2D)
* **Programming Language:** C#
* **Core Systems & Packages:** Unity 2D Tilemap, Sprite Atlas, Cinemachine, TextMeshPro, Unity Audio Mixer

```
