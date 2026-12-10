<h1 align="center">RogueLike RPG</h1>

<p align="center">
 <img src = "Documentation/Icon.png" height  = "250"> 
</p>

A cross-platform roguelike RPG built with **Unity and C#**. This project is an independently developed playable prototype featuring procedural level generation, ability-based combat, character progression, enemy AI, and integrated online services.

The project focuses on gameplay systems, scalable architecture, procedural content generation, and performance optimization.

-----------------

> Made by Kirill Zhuravlev

### Project Overview

- **Genre:** Roguelike RPG
- **Engine:** Unity
- **Language:** C#
- **Development:** Solo development
- **Status:** Playable Prototype

### Stack

Zenject, R3, UniTask, Addressables, DOTween, Unity Job System, Burst Compiler, Firebase, Unity Cloud Save, Unity LevelPlay, FMOD.

### Platforms

Windows :house: | Linux :penguin: | Android :robot:

-----------------
## Download & Play

[Latest release — Windows / Linux / Android](https://github.com/Kirill-Zhu/RougeLikeRPG/releases/latest)

## Gameplay Features

- Multiple playable character classes.
- Ability-based combat and skill systems.
- Enemy AI with different behaviours.
- Character health, damage, and death systems.
- Character progression and gameplay statistics.
- Items, collectible resources, bombs, and useful drops.
- Randomized environment props and interior objects.
- Procedurally assembled levels built from handcrafted room modules.

-----------------

## Procedural Level Generation

The level generator assembles environments from a collection of predefined room modules.

### Generation Process

1. Creates an initial room and selects an entry point.
2. Determines the required number of rooms based on the selected difficulty.
3. Each room provides four connection points.
4. Randomly selects available connection points to attach new rooms.
5. Checks room geometry to prevent mesh intersections and overlapping.
6. Closes all unused connection points with walls.

Additional randomization is applied to room contents, including interior props, bombs, and useful gameplay drops.

This approach combines handcrafted environment design with procedural level layouts and randomized content.

-----------------

## Technical Architecture

### Dependency Injection — Zenject

Implemented dependency injection using Zenject to manage application-wide services and scene-specific dependencies.

Long-lived systems remain available across scene transitions, while newly loaded scene objects receive references to the required services through dependency injection.

### Reactive Programming — R3

Used R3 for reactive state management and event-driven communication.

The main goals were to reduce boilerplate code, simplify data flow, and make gameplay logic easier to understand and maintain.

### Gameplay Architecture

- Component-based entity architecture.
- **Strategy Pattern** for character abilities and combat behaviour.
- **Visitor Pattern** for damage handling.
- Event-driven communication between gameplay systems.
- ScriptableObjects for configurable gameplay data.

### Asynchronous Operations

Used UniTask and CancellationToken for asynchronous gameplay operations, delays, and cancellation-aware workflows.

-----------------

## Performance Optimization

### Vertex Animation Texture (VAT)

Implemented Vertex Animation Texture baking for selected enemies.

Instead of relying on Unity's Animator component for these enemies, animation data is baked into textures and evaluated through the rendering pipeline.

This reduces CPU-side animation processing and removes the need for individual Animator components on the affected enemies.

### Unity Job System and Burst

Implemented parallel transform processing using:

- Unity Job System
- IJobParallelForTransform
- TransformAccessArray
- Burst Compiler

This approach moves suitable transform calculations into parallel jobs and uses Burst compilation to optimize compatible code.

-----------------

## Online Services and Monetization

- **Firebase Authentication** — user authentication and account management.
- **Unity Cloud Save** — cloud-based storage and synchronization of player progress.
- **Unity LevelPlay** — in-game advertising integration.
- **FMOD** — audio system integration.

-----------------

## Screenshots and Gameplay

![Gameplay Overview](Documentation//Gameplay.gif)
- RougeLikeRPG is a roguelike action RPG focused on procedural dungeon exploration, real-time combat, and character progression.

Each run takes place in a procedurally generated dungeon. The layout and number of rooms depend on the selected difficulty, creating different exploration paths and encounters.

Players explore interconnected rooms, fight enemies using character abilities, and develop their characters through stat upgrades and progression systems. Different damage types and resistances add depth to combat and character building.

The game combines several core systems:

Procedural Generation — dynamically generated dungeons with interconnected rooms.

Combat System — real-time battles using character abilities and different damage types.

Character Progression — stat upgrades and character development.

Items & Economy — item collection, shop interactions, and resource management.

Enemy AI & Animation — enemy behaviours and VAT-based character animations.


- Procedurally generated level examples.

![Room generation](Documentation//RoomGenerator.gif)
Room Generation

Each chapter and difficulty level has its own set of room prefabs and configurable room count range (Min/Max). Higher difficulty levels generate larger dungeons with more rooms.

Every run generates a new dungeon layout along with randomly placed room props, including explosive barrels and interior objects. Props can have individual drop chances for inventory items and collectibles such as mana, health, coins, and items.

## Character and Enemy Combat

### Character Combat
![Fight room](Documentation//Fight.gif)
Implemented a component-based combat system supporting multiple playable character classes with different abilities and combat characteristics.

Character state machine for managing gameplay states.

Configurable character statistics and progression.

Three damage types with corresponding resistances and vulnerabilities.

Ability-based combat with resource management.

### Ability System

### Foxy 
<img src = "Documentation/Hero/Foxy.jpg" height  = "150"> <img src = "Documentation/Skills/FoxySkills.jpg" height  = "150"> 

<img src = "Documentation/FoxySword.gif" height  = "300"> <img src = "Documentation/FoxyShield.gif" height  = "300"> <img src = "Documentation/FoxyFireball.gif" height  = "300">
### Forzen Mage 
<img src = "Documentation/Hero/Mage.jpg" height  = "150"> <img src = "Documentation/Skills/MageSkills.jpg" height  = "150"> 

<img src = "Documentation/MageShards.gif" height  = "300"> <img src = "Documentation/MageShield.gif" height  = "300"> <img src = "Documentation/MageBlizzard.gif" height  = "300">

### Autocast abilities
<img src = "Documentation/Skills/AutoSkills.jpg" height  = "200"> 

 <img src = "Documentation/GreenBlow.gif" height  = "300"> <img src = "Documentation/SatanMark.gif" height  = "300"> <img src = "Documentation/Explosion.gif" height  = "300">



Designed a modular ability system using ScriptableObjects and the Strategy Pattern.

Abilities are configured through reusable ScriptableObject templates.

Strategy Pattern allows different ability implementations without modifying the core combat logic.

Mana costs and ability durations are handled by the ability system.

Separate initialization and execution stages in the combat controller.

### Damage and Health System

Implemented a component-based health and damage handling system.

Visitor Pattern for processing different damage interactions.

Damage buffering for handling incoming damage.

Event-driven communication between combat components.

CancellationTokenSource for managing interruptible damage and death animations.

### Enemy AI

Implemented enemy AI with different behaviours and combat interactions.

Modular entity architecture combining health, combat, movement, loot, and audio components.

Configurable enemy statistics and damage tracking.

Optimized handling of large numbers of enemies using Unity Job System and Burst where applicable.
## VAT-Animated Enemies

Used Vertex Animation Textures (VAT) to animate selected enemy types as an alternative to Unity Animator.

Baked animation data into textures.

Animation playback is evaluated through the rendering pipeline.

Reduced CPU overhead by eliminating individual Animator components and their animation processing.

Applied selectively to enemy types where animation optimization was beneficial.

-----------------

## Development

The project was developed independently, covering gameplay programming, architecture, procedural generation, performance optimization, and third-party service integration.

The current build is a playable prototype rather than a finished commercial release.
