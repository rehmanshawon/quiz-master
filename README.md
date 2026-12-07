# Quiz Master

A timed 2D C-programming trivia game built with Unity (`6000.5.1f1`) and deployed to WebGL.

**Play Live:** https://games.industriallogicmagic.com/quiz-master/  
**Games Portal:** https://games.industriallogicmagic.com/

## Features
- **Timed Trivia Gameplay** (`Assets/Scripts/Quiz.cs`, `Assets/Scripts/Timer.cs`):
  - Randomized questions from ScriptableObject assets (`Assets/Questions/*.asset`) with a 15-second countdown timer and 3-second answer reveal.
  - Instant visual feedback highlighting the correct answer, live score percentage tracking (`Assets/Scripts/ScoreKeeper.cs`), and a progress bar.
- **End Screen & Replay** (`Assets/Scripts/EndScreen.cs`, `Assets/Scripts/GameManager.cs`):
  - Final percentage summary screen with one-click level replay.
- **Responsive WebGL Shell**:
  - `Scale With Screen Size` (`1920×1080`) UI scaling, full-viewport `100vw × 100vh` WebGL canvas, Gzip compression with decompression fallback, and mobile landscape prompt.
