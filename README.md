# Spinlike

A turn-based game built around roulette-based decisions, procedural map generation, and strategic progression.

**Co-created by Gabriel Arráez, Ángel Martínez, and Sergio Martínez.**

Developed collaboratively by a three-person team during [The Very Serious Juniper Dev Game Jam](https://itch.io/jam/theveryseriousjuniperdevgamejam).

## About the Project

Spinlike is a turn-based game where the roulette mechanic plays a central role in the player's progression.

Players explore a procedurally generated branching map, face different encounters, and decide how to progress through the available routes.

At the beginning of each run, the entire map is generated as a branching tree with configurable width and depth limits. As players descend through the tree, the roulette mechanic determines their next destination.

## Screenshots & Gameplay

<!-- Replace these filenames with the actual GIF names in the Screenshots folder. -->

### Main Menu
![Main Menu](Screenshots/main-menu.gif)

### Gameplay
![Gameplay](Screenshots/gameplay.gif)

### Procedural Map
![Procedural Map](Screenshots/procedural-map.gif)

## Gameplay Features

- **Roulette-Based Decisions:** A roulette mechanic determines the player's next destination and influences progression.
- **Procedural Map Generation:** A complete branching map is generated at the beginning of each run.
- **Turn-Based Combat:** Encounters are handled through turn-based gameplay.
- **Enemies and Bosses:** Different enemy behaviours and encounters.
- **Items and Buffs:** Collectible items and effects that influence gameplay.
- **Strategic Progression:** Navigate the generated map and face different encounters along the way.

## My Contributions

As one of the three creators, my main contributions included:

- **Procedural Map Generation:** Independently designed and implemented the branching, tree-based map generation system. The entire map is generated at the beginning of each run, with configurable width and depth limits. Players descend through the generated tree, using the roulette mechanic to randomly determine their next destination.
- **Game Art:** Focused on creating and contributing to the game's visual assets.
- **Roulette Mechanic:** Proposed the roulette mechanic and developed its initial implementation.
- **Bug Fixing:** Helped identify and fix bugs throughout development.
- **Gameplay Design:** Contributed ideas and decisions that shaped the gameplay experience.

## Technologies

- **Game Engine:** Unity 6 (6000.3.17f1)
- **Programming Language:** C#
- **Input:** Unity Input System 1.19.0
- **Rendering:** Universal Render Pipeline (URP 17.3.0)

## Project Architecture

The project includes several systems working together to handle gameplay:

- **Map Service:** Procedural map generation and route management.
- **Roulette Service:** Roulette mechanics and destination selection.
- **Turn Service:** Turn-based gameplay management.
- **Enemy Service:** Enemy behaviour and encounter management.
- **Inventory Service:** Inventory-related gameplay systems.
- **Buff Service:** Buff and gameplay effect management.
- **Audio Service:** Audio management.
- **Scene Service:** Scene management and transitions.
- **Event Service:** Gameplay event handling.

## Team

**Co-created by:**

- **Gabriel Arráez** — [GitHub](https://github.com/Hox117)
- **Ángel Martínez** — [GitHub](https://github.com/Arfeos)
- **Sergio Martínez** — [GitHub](https://github.com/SergiMaMo)

## Repository

[View the source code on GitHub](https://github.com/Hox117/spinlike)
