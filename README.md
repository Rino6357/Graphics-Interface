# Graphics Interface & 2D Game Engine (C++ / SFML 3)

A lightweight **C++ and SFML 3** UI framework that grew organically from a single button class into a **scene-stack 2D game engine**, built to learn graphical programming from first principles and put to work powering a pixel-art **Extreme Tic-Tac-Toe** game (with custom sprites drawn by Rami Farran, on the [`Extreme-Tic-Tac-Toe`](https://github.com/Rino6357/Graphics-Interface/tree/Extreme-Tic-Tac-Toe) branch).

| Start Menu | 9×9 Play Scene | Zoomed Sub-Grid Scene |
| :---: | :---: | :---: |
| ![Start Menu](docs/images/start-menu.png) | ![Play Scene](docs/images/play-scene.png) | ![Small Grid Scene](docs/images/small-grid-scene.png) |

---

## Architecture Overview

Built without an external game engine or UI template, every layer of the architecture evolved out of real structural constraints encountered while adding multi-screen navigation, responsive layouts, and gameplay state:

```
  [ Game ]  (SFML 3 Event Loop, Dynamic Resize, F11 Fullscreen, Mouse Mapping)
     │
     ▼  Scene Stack: pushScene() / popScene() / switchScene()
  ┌────────────────┐     ┌────────────────┐     ┌──────────────────┐
  │   StartMenu    │ ──▶ │   PlayScene    │ ──▶ │  SmallGridScene  │
  └────────────────┘     └────────────────┘     └──────────────────┘
           │                     │                       │
           └─────────────────────┴───────────────────────┘
                                 ▼
            std::vector<std::unique_ptr<Button>> (Polymorphic Widgets)
               • Button    (textures, GPU hover/press tint, drag, audio, callbacks)
               • TextBox   (centered TTF text over textured buttons)
```

### Key Features
- **Stack-Based Scene Manager (`Game` / `Scene`):** Supports layered screens (`pushScene`, `popScene`, `switchScene`) that automatically disable underlying scene interactivity while preserving state in memory, plus dynamic window resize repositioning and `F11` fullscreen toggling.
- **Polymorphic UI Widgets (`Button` / `TextBox`):** Managed via `std::vector<std::unique_ptr<Button>>` with virtual `draw()` and `move()` hooks to avoid object slicing, supporting `std::function<void()>` lambda callbacks, `sf::Sound` click audio, buffered click-inside bounds, and GPU-tinted hover/press shading (`sf::Sprite::setColor`).
- **Extreme Tic-Tac-Toe (`Extreme-Tic-Tac-Toe` branch):** Implements a nested 9×9 Ultimate Tic-Tac-Toe board (`BigGrid` / `SmallGrid`) with custom pixel art, proportional pixel-ratio layout scaling, sub-grid hover highlighting, and `SmallGridScene` zoom-in/zoom-out navigation synced back to the parent board.

---

## Building (Visual Studio / Windows)

1. Open `SFML Template.sln` in Visual Studio (`x64`).
2. Ensure SFML 3 headers (`include/SFML`) and libraries are configured (included in the repository) and select the `master` branch for the core engine sandbox or `Extreme-Tic-Tac-Toe` for the full game build.
3. Build and run (`F11` toggles fullscreen; `Esc` pops the active scene).
