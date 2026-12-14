# Rhythm Game

A 3D Unity rhythm-adventure game. Explore a city, talk to NPCs, solve puzzles to obtain traditional Malaysian instruments (Gambus, Gendang, Angklung), then play rhythm levels with them.

## Features

- Three progressive levels, each with a level-selection screen, a puzzle stage, and a rhythm stage
- Rhythm gameplay: scrolling notes, hit-lane buttons, hit effects and scoring (`BeatScroller`, `NoteObject`, `ButtonController`, `GameManager*`)
- Third-person exploration with player movement, camera follow and footsteps
- NPC dialogue and interaction system with animated characters
- Instrument reward scenes, loading screen, menu and credits

## Scenes

`Menu` → `LevelSelection` → `PuzzleLevel1` → `ObtainedGambus` → `Level1` → `LevelSelection2` → `PuzzleLevel2` → `ObtainedGendang` → `Level2` → `LevelSelection3` → `PuzzleLevel3` → `ObtainedAngklung` → `Level3` → `Credit`

## Requirements

- Unity **2022.3.10f1** (LTS)

## Getting Started

1. Clone the repository.
2. Open the project folder in Unity Hub with Unity 2022.3.10f1.
3. Open `Assets/Scenes/Menu.unity` and press **Play**, or build via **File → Build Settings**.

## Project Structure

| Path | Contents |
| --- | --- |
| `Assets/Script` | Gameplay, UI, NPC and scene-management C# scripts |
| `Assets/Scenes` | Menu, level selection, puzzle, level and credit scenes |
| `Assets/Audio` | Music tracks |
| `Assets/Animation` | Animation clips and controllers (player, NPCs, UI) |
| `Assets/Player`, `Assets/PlayerGameplay`, `Assets/NPC` | Character assets |
| `Assets/City`, `Assets/Detailing`, `Assets/Ground textures pack` | Environment assets |
| `Assets/Prefab`, `Assets/Material`, `Assets/Textures`, `Assets/Graphics` | Prefabs and visual assets |

## Credits

See the in-game Credit scene. Audio and third-party assets belong to their respective owners.
