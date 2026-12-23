# UnrealExamPlatformer

*An arena platformer made with Unreal Engine 5, entirely in Blueprints.*

![Unreal Engine 5](https://img.shields.io/badge/Unreal%20Engine-5-0E1128?logo=unrealengine&logoColor=white)
![Blueprints](https://img.shields.io/badge/Scripting-Blueprints%20only-4C4CFF)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

![Gameplay preview 1](https://github.com/user-attachments/assets/241a2726-b873-4f69-b39e-a712192dffb5)

![Gameplay preview 2](https://github.com/user-attachments/assets/51e72adf-a803-4a3a-899e-96cf7e465caf)

## 🔎 overview/

UnrealExamPlatformer is a Super Mario–inspired arena platformer that I built solo in **10 days**, as the second-year Unreal Engine exam for the "Video Game Programming" course at AIV.

To clear a level, players collect all the coins, defeat all the enemies and then reach the end-of-level flag. Along the way they can pick up powerups dropped by dead enemies or smashed question blocks.

- **Why:** The brief was simple on paper: prove you can use the engine end to end with *only* Blueprints and no C++.
- **Engineering focus:** The platformer was the excuse for a broad pass across the engine in a short window: general engine literacy, more advanced Blueprint scripting, animation via graphs, medium-complexity AI and basic UI, all under a hard deadline.
- **What I learned:** How to build a complete, playable game in Unreal Engine in a tight timeframe, touching every major development discipline (animation, AI, UI, gameplay systems).
- **Status:** Feature-complete and fully playable in the editor. The packaged build does not behave correctly (see [Known limitations](#known-limitations)).

## 🕹️ functional/

### Quick start

The recommended way to try the game is **"Launch Game" from within the Unreal Editor**, because the exam was tested and validated only there. No playable build is available.

> ⚠️ **Known issue:** The packaged/standalone build produces unexpected results and hasn't been fixed. Some mechanics may not behave correctly outside the editor. See [Known limitations](#known-limitations) for details.

### Usage

| Input | Action |
|---|---|
| `W` `A` `S` `D` | Movement |
| `Spacebar` | Jump |

### Tech stack

- **Engine:** Unreal Engine 5
- **Scripting:** Blueprints only (no C++), a design constraint of the exam
- **Systems covered:** Animation Blueprints/graphs, AI (enemy behavior logic), UMG-based UI

## ⚙️ technical/

### Architecture

Everything is implemented in Blueprints and structured around the core gameplay loop of a linear platformer level:

- a player character with movement and jump
- enemy AI actors
- collectible coins
- destructible "question blocks" that spawn powerups
- an end-of-level flag trigger that advances or completes the level

Animation Blueprints handle the animation state and drive movement and combat/hit reactions. Enemy behavior sits at a "medium" level of AI complexity: enemies patrol, react and pose a real threat, without a full utility-AI setup.

### Design decisions

**Blueprints only**

- **Options:** Go all-in on Blueprints, or add even minimal C++ helper classes.
- **Choice:** I went all-in on Blueprints. It was the toughest call, but the right one given the exam's explicit goal of proving Blueprint fluency.
- **Cost:** I knew some systems (enemy AI state handling, powerup spawning logic) would become more verbose and harder to debug visually. Staying true to the assignment meant slower iteration and messier node graphs.

### Testing

I validated the game manually through iterative in-editor playtesting across all levels (coin collection, enemy kills, powerup drops, block destruction, flag trigger). I did no build-level testing because of the packaging issue below.

### Known limitations

The standalone build produces unexpected or incorrect results compared to running the project in the editor. I haven't identified the root cause yet and the issue is still open, so correct behavior is only guaranteed in the editor for now.

## License & credits

Released under the [MIT License](LICENSE).
