[![Farewell, Tide · 再见潮汐 — Josh looks across a flower-lined bay toward the lighthouse](docs/images/farewell-tide.webp)](https://k-02-b.itch.io/farewell-tide)

<p align="center">
  <strong><a href="https://k-02-b.itch.io/farewell-tide#download">Download</a></strong>
  ·
  <a href="https://itch.io/jam/game-off-2026/rate/5443570">Game Off 2026</a>
  ·
  <a href="docs/README.zh-CN.md">中文</a>
</p>

> “Josh, do you remember these flowers?” —&nbsp;Wanna

The flowers by the window, the meal on the table, the photo on the mantel. Each brings back the same unfinished sentence.

**Farewell, Tide** is a story-driven 2D puzzle platformer made for GitHub Game Off 2026. Switch between Josh and the system administrator to piece together a promise he made to Wanna. **Six acts** and **ten trials** lead to **two possible endings**.

**Windows x64 · Simplified Chinese**<br>Download the [ZIP from itch.io](https://k-02-b.itch.io/farewell-tide#download), extract the entire archive and run `再见潮汐.exe`.

## Switch roles with Shift

In a trial, collect a yellow orb as Josh. Press <kbd>Shift</kbd> to slow time and enter administrator mode. Drag a platform from the panel on the left. Press <kbd>Shift</kbd> again to return to Josh, then jump onto the platform.

![Platform guide. Red gives you footing, green boosts your jump and purple lets you dash.](docs/images/platforms.svg)

<p align="center">
  <strong>Stand</strong> · <strong>High jump</strong> <kbd>Space</kbd> · <strong>Dash</strong> <kbd>V</kbd>
</p>

Red platforms give you a foothold, green ones boost your jump and purple ones let you dash. Each orb powers one platform. Match its color to a marker to extend it, or choose your own route.

<details>
<summary><strong>Controls</strong></summary>

| Action | Input |
| --- | --- |
| Move | <kbd>A</kbd> / <kbd>D</kbd> or <kbd>←</kbd> / <kbd>→</kbd> |
| Jump | <kbd>Space</kbd>, <kbd>W</kbd> or <kbd>↑</kbd>. Jump higher on green platforms |
| Fall faster | Hold <kbd>S</kbd> or <kbd>↓</kbd> in player mode |
| Dash | Press <kbd>V</kbd> on a purple platform |
| Interact | <kbd>E</kbd> or <kbd>Enter</kbd> near an object, a character or the backup terminal |
| Dialogue | <kbd>Space</kbd> to advance. Hold for two seconds to fast-forward |
| Build | <kbd>Shift</kbd> to switch views. Drag with the left mouse button. Right-click to cancel |
| Journals | <kbd>Tab</kbd> to browse collected journals, <kbd>Space</kbd> to turn the page, <kbd>Esc</kbd> to close |
| Restart | <kbd>R</kbd> to restart the current trial from the beginning |
| Pause | <kbd>Esc</kbd> to select a stage, adjust settings or quit |

</details>

<details>
<summary><strong>Route hints, checkpoints and replays</strong></summary>

- **Hints** — After three failed attempts in a trial, press <kbd>H</kbd> to see a suggested route. Revisit unlocked diagrams from the stage selection screen in the pause menu.
- **Respawning** — Stand near the center of a safe, fixed brick platform to set a checkpoint. Falls and spikes send Josh back to the last recorded landing.
- **Platforms and energy** — After picking up an orb, stand firmly on fixed bricks to confirm the pickup. Respawning restores the platforms, orbs and energy you had at the last confirmed pickup.
- **Continuing a run** — The title screen resumes the last story scene or trial checkpoint. Select an unlocked act or trial from the <kbd>Esc</kbd> menu to replay it from the beginning.

<details>
<summary>Jump hint for trial 4</summary>

Jump straight from the first green platform over the spiked ledge. The November 26, 2026 Game Off build skips the third platform from the old route.

</details>
</details>

## Unity source

This repository contains C# scripts, serialized scenes, map data, configuration, journal text and the Noto Sans CJK SC font. Artwork, animation frames, tiles, music and sound effects are distributed separately. The Windows build includes everything needed to play.

1. Follow the [asset checklist](ASSETS_REQUIRED.md) to restore the team-approved assets and their original Unity `.meta` files.
2. Open the repository root in **Unity 2022.3.62f3c1**, load [`00_Title.unity`](Assets/Scenes/Tide/00_Title.unity) and press Play.

[View switching](Assets/Tide/Scripts/TideShiftView.cs) · [Platforms and trials](Assets/Tide/Scripts/TideTrial.cs) · [Campaign progress](Assets/Tide/Scripts/TideCampaignProgress.cs) · [Scene order](ProjectSettings/EditorBuildSettings.asset)

## Credits

**Design** Shi&nbsp;Chenhao · **Code** [K-02-b](https://github.com/K-02-b)<br>**Art** Hua&nbsp;Mengran, Xue&nbsp;Huiyu · **Animation** Qi&nbsp;Yaxuan

AI tools assisted with programming, debugging, art iteration and testing. The AI-generated cover and the platform diagram were created for this guide. Neither is a screenshot of the game.

Contributors retain their respective rights. The [Noto font license (SIL OFL)](Assets/Tide/LICENSE-NotoSansSC-OFL.txt) and [Kenney UI license (CC0)](Assets/Tide/License-Kenney.txt) apply only to their respective assets.
