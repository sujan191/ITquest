# Cyber Fortress

Cyber Fortress is a senior capstone project focused on creating an educational video game that teaches networking, information technology, and cybersecurity concepts through interactive scenarios.

Players explore an office environment, interact with employees and computer systems, troubleshoot technical problems, and apply networking and cybersecurity concepts to progress through the game.

The project is being developed in **Godot 4**.

## Current Prototype

The current project contains a playable Level 1 prototype demonstrating the basic gameplay loop.

In Level 1, the player:

1. Explores an office environment.
2. Talks to an employee experiencing a network problem.
3. Interacts with the employee's computer.
4. Examines its network configuration.
5. Corrects an improperly configured IP address.
6. Tests the connection to complete the task.

The purpose of this level is primarily to demonstrate what future educational levels can look and feel like.

## Controls

- **WASD / Arrow Keys** — Move
- **E** — Interact / close dialogue or computer interfaces

## Project Structure

```text
assets/
```

Contains shared game assets such as character sprites and office environment artwork.

```text
shared/
```

Contains scenes, scripts, and systems intended to be reused between multiple levels, including things such as:

- Player movement and animation
- NPCs
- Dialogue
- Shared UI systems

```text
levels/
```

Contains level-specific scenes and scripts.

Each level should generally have its own folder, for example:

```text
levels/
├── level_01/
├── level_02/
├── level_03/
└── ...
```

Whenever possible, files that are only used by one level should remain inside that level's folder.

## Working on a New Level

Before beginning work:

1. Open GitHub Desktop.
2. Fetch/pull the newest version of the repository.
3. Create your own branch from `master`.
4. Name the branch something descriptive, such as:

```text
yourname-level-2
```

5. Do your work on your branch rather than directly on `master`.
6. Save and test your changes in Godot.
7. Commit your work regularly using GitHub Desktop.
8. Push your branch to GitHub.

When the level is ready to be added to the shared project, it can be reviewed and merged into `master`.

## Collaboration Guidelines

To reduce merge conflicts:

- Do not work directly on `master` unless the group agrees to it.
- Keep level-specific files inside your own level folder whenever possible.
- Avoid modifying another person's level files.
- Ask the group before making major changes to shared systems.
- Be especially careful when editing shared scenes, scripts, TileSets, or UI.
- Pull the latest changes before beginning a new work session.
- Test the project before committing changes.

## Using the Existing Systems

Future levels should reuse the existing systems whenever practical instead of rebuilding them from scratch.

The project currently includes systems for:

- 8-direction player movement
- Player animations
- Collision
- Y-sorting
- Interaction detection
- `[E] Interact` prompts
- NPC interaction
- Dialogue
- Interactable computers
- Computer interfaces

Level 1 can be used as a reference when learning how these systems work.

## Level Design Goal

Each level should teach one or more networking, IT, or cybersecurity concepts through player interaction.

Whenever possible, the player should **perform an action to solve a problem** rather than simply answer a multiple-choice question.

For example:

```text
Employee reports a problem
        ↓
Player investigates
        ↓
Player interacts with a system or tool
        ↓
Player applies the relevant technical concept
        ↓
Game provides feedback
        ↓
Problem is resolved
```

Levels should initially be kept small and focused. A complete, understandable educational interaction is more valuable than a large unfinished level.

## Assets and Credits

Character sprites:

**Small 8-Direction Characters**  
Created by AxulArt  
https://axulart.itch.io/small-8-direction-characters

Office environment:

**Modern Office**  
Created by LimeZu  
https://limezu.itch.io/modernoffice

Please preserve any required attribution and licensing information when adding additional third-party assets.

## Capstone Team

This project is being developed as a senior capstone project by students in Cyber Security, Information Technology, and Computer Science-related programs.
