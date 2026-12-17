<p align="center">
  <img src="docs/cover.jpg" alt="Card Groove – rhythm card game made in Unity" width="100%">
</p>

<h1 align="center">Card Groove</h1>
<p align="center"><b>A rhythm card game made in Unity and C#: play dance cards and hit every move on the beat</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Unity-6000.1-000000?logo=unity&logoColor=white" alt="Unity 6">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Genre-Rhythm%20%2B%20Cards-E0245E" alt="Rhythm card game">
  <img src="https://img.shields.io/badge/Architecture-Interfaces%20%26%20SOLID-5865F2" alt="Clean architecture">
</p>

---

## About the game

Pick dance cards, then perform them in a rhythm round. Notes come down four lanes and you press the matching arrow key on the beat. The closer you are to the beat, the better your hit and the more points you get.

## Features

- **Beat timing judge** – every hit is graded **Perfect** (within 50 ms), **Good** (within 120 ms) or **Miss**
- **Four-lane input** – Left, Down, Up and Right arrow keys, one per lane
- **Audio sync** – notes are timed against the music clock, not the frame rate
- **Card deck** – dance cards set up as ScriptableObject assets
- **Score and multiplier** – a running score with a multiplier and a target score
- **Full flow** – Boot, Mode Select and Game scenes
- **Safe area UI** – the UI adapts to phone notches and screen cut-outs

## Clean code structure

The project is split into small parts that talk through interfaces, so each part is easy to test, change or replace.

| Folder | What is inside |
|---|---|
| `Scripts/Core` | `GameBootstrap`, `GameDirector` and menu base classes that run the game flow |
| `Scripts/Rhythm/Contracts` | Interfaces: `IJudge`, `IBeatmap`, `IAudioSync`, `IInputManager`, `IHUD`, `ICharacterAnimator` |
| `Scripts/Rhythm/Impl` | `Judge`, `BeatmapStatic`, `AudioSync`, `KeyboardInputManager`, `RhythmGameController` |
| `Scripts/Rhythm/Data` | `NoteData`, `GameCard`, enums such as `HitQuality` |
| `Scripts/UI` | Card list, card view, mode select, play screen, safe area |

## Built with

- Unity 6 (6000.1.3f1)
- C#
- Unity Input System and TextMeshPro

## How to run

1. Clone the repository
   ```bash
   git clone https://github.com/iamakbarJahangir/Card-Groove.git
   ```
2. Open the folder in **Unity Hub** with Unity **6000.1.3f1** or newer.
3. Open `Assets/Scenes/Boot.unity` and press **Play**.
4. Use the **arrow keys** to hit the notes.

## Author

**Akbar Jahangir** – Unity Mobile Game Developer
[LinkedIn](https://www.linkedin.com/in/akbarjahangir) · [YouTube](https://www.youtube.com/@akbarjahangirdev) · [Portfolio](https://claude.ai/artifact/E46KJeiCwfFj1VmHad8PPD) · jahangirakbar015@gmail.com
