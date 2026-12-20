# snakegame

## TL;DR
The classic Snake game built with Python's `turtle` module, with a high score that is saved between runs.

## What
Steer the snake with the arrow keys to eat food. Each piece of food adds a segment and a point. Hitting a wall or your own tail ends the game. The best score is saved to `high_score.txt`.

## Why
A learning project built while following Angela Yu's *100 Days of Code: The Complete Python Pro Bootcamp*, to practise object-oriented design, game loops and file-based persistence with `turtle`.

## How

### Data
- `high_score.txt` stores the best score. It is read on start and updated on game over if you beat it.

### Approach
- `snake.py`: `Snake` starts as 3 square segments. It moves 20 px per tick, with each segment following the one in front, and blocks 180° turns.
- `food.py`: `Food` places a small yellow dot at a random spot in ±250 px.
- `score.py`: `Score` shows the score and high score, writes the new high score and draws `GAME OVER`.
- `main.py`: 600×600 screen, a tick every 0.08 s. Food is eaten within 15 px. Collisions are checked against the walls and the body.

### Tech stack
Python 3.11 (from the PyCharm project config and the committed `__pycache__`), `turtle` (standard library). `main.spec` is a PyInstaller build spec.

## Results
The committed `high_score.txt` has a high score of **15**.

## How to run
No third-party dependencies are needed.

```bash
python main.py   # run from the repo root so high_score.txt is found
```

Controls: arrow keys (`↑ ↓ ← →`).

To build a standalone executable with PyInstaller:

```bash
pip install pyinstaller
pyinstaller main.spec
```

Note: `main.spec` has `datas=[]`, so `high_score.txt` isn't bundled into the build. The executable needs the file in its working directory.

## Links
- Repo: https://github.com/AchintyaShah25/snakegame
