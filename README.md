# Genius – color sequence memory game

Desktop memory game in which the player repeats an ever-growing sequence of colors (similar to the classic "Simon"). Built with Python, PyQt5 and pygame.

> **Context:** group project developed at UFRGS in 2018/1.

## Features
- Power button, four colored buttons with light and sound feedback, and a random sequence that grows each round.
- Six selectable sound sets (settings button) and a mute button.
- Local top-10 ranking stored in `src/ranking/top10.txt`.

## Running
Originally developed with Python 3.5/3.6. The commands below were not re-tested after the migration from the original Miniconda/Windows instructions.

```sh
pip install PyQt5 pygame
python genius.py
```

Run from the repository root, since assets are loaded with relative paths such as `src/sounds/...`.

## Known limitations
- Not re-tested since 2018; there are no automated tests. The code passes a Python 3.11 syntax check, but a full run has not been verified.
- Assets and the ranking file are loaded with relative paths, so the game must be started from the repository root.
- The ranking file is rewritten by the game when a score enters the top 10.
- Code identifiers, comments and commit messages are in Portuguese; the original history was kept unchanged.
