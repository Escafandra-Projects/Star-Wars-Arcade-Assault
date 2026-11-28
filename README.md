# Star Wars Arcade Assault

A top-down arcade shoot 'em up with a retro pixel-art style, made in Unity. Pick a side, the Empire or the Rebellion, and survive waves of enemy ships.

> **Fan project.** This is a non-commercial fan game made for learning. It is not affiliated with, endorsed by, or sponsored by Lucasfilm, Disney or Electronic Arts. *Star Wars* and all related names, characters and imagery are trademarks of their respective owners. The bundled fonts, sound effects and music are the property of their creators and are included here only for this non-commercial project; they are **not** covered by the project's license.

## About

Made in 2023 as a learning project with **Unity 2020.3.26f1**. You fly a ship, move with the arrow keys or WASD, fire with Space, and rack up points while dodging and destroying waves of enemies. A menu lets you join the Rebellion or the Empire, which changes the ships you face.

## Running it

This is a Unity project, not a prebuilt game. To play it:

1. Install **Unity 2020.3.26f1** (via Unity Hub).
2. Clone the repository and open the folder as a project in Unity Hub.
3. Open the `Menu` scene (`Assets/Scenes/`) and press Play, or build it for your platform from **File → Build Settings**.

## Controls

| Input | Action |
|---|---|
| Arrow keys / WASD | Move |
| Space | Fire |

## Project layout

| Path | What it contains |
|---|---|
| `Assets/Scripts/` | The game's C# scripts (player, enemies, spawning, menu, score) |
| `Assets/Scenes/` | The `Menu` and `Game` scenes |
| `Assets/` | Sprites, animations, prefabs, fonts and audio |
| `ProjectSettings/`, `Packages/` | Unity project configuration |

## Credits and assets

The code is original. The project also bundles third-party assets whose rights belong to their creators, used here for a non-commercial fan project:

- **Fonts:** Star Jedi, SF Distant Galaxy, and others, by their respective authors.
- **Sound effects and music:** sourced from *Star Wars* media and fan collections.

If you are a rights holder and want an asset removed, please open an issue.

## License

The **source code** (the C# scripts under `Assets/Scripts/`) is released under the [MIT License](LICENSE). The bundled assets and any *Star Wars* intellectual property are **not** covered by it and remain the property of their owners.
