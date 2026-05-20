# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Project Overview

Unreal Engine 5.7 challenge/obstacle-course game. Currently a Blueprints-only project with no C++ source code.

## Project Structure

- `Content/ChallengeGame/` — Main game content (environment, level, materials, meshes, textures)
  - `Maps/Level_Scene_01.umap` — Primary game level
  - `Materials/` — Base materials, water, decals, balloon, plant, landscape, metallic materials
  - `Meshes/` — Static meshes (balloons, planks, stones, plants, trees, decals)
  - `Textures/` — Texture assets
- `Content/RPG_Character/` — Character assets from marketplace
  - `Demo/Blueprints/` — `BP_Adventurer` (character), `BP_ThirdPersonGameMode`
  - `Demo/Input/` — Enhanced Input setup: `IMC_Default`, actions for Move/Jump/Look
  - `Demo/Animations/`, `Demo/Maps/` — Animation and demo map assets
  - `Assets/` — Cloth, Groom, Materials, Meshes, Rigs, Textures
- `Config/` — Engine, game, input, and editor configuration
- `ChallengeGame.uproject` — UE 5.7 project file

## Key Systems in Use

- **Enhanced Input** — Character movement uses UE's Enhanced Input system with Input Mapping Contexts and Actions
- **Modeling Tools Editor Mode** — Enabled via plugin for in-editor mesh editing
- **Git LFS** — All `.uasset` and `.umap` files tracked via Git LFS

## Build & Run

This project currently has **no C++ source code**. To open and work with it:

1. Right-click `ChallengeGame.uproject` → **Generate Visual Studio project files** (if you need to add C++ later)
2. Double-click `ChallengeGame.uproject` to open in UE 5.7 Editor

If C++ classes are added in the future, standard UE build commands will apply:
- **Compile from Editor**: Tools → Build → Compile (Ctrl+Alt+F11)
- **Live Coding**: Enabled by default in editor sessions
- **Command-line build**: `"C:\Program Files\Epic Games\UE_5.7\Engine\Build\BatchFiles\Build.bat" ChallengeGameEditor Win64 Development`
