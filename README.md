# PyBag Endless Shooter

A small endless top-down shooter written in Python with pygame, set up to build for the browser with pygbag.

## What it does

Your ship sits in the middle of the screen and turns to face the mouse or your finger. Hold the left mouse button (or touch) to fire. Enemies spawn away from you and close in; each hit scores 10 points, and the game ends when one reaches you.

- `main.py`: the browser-ready version (async game loop for pygbag).
- `before_pyBag.py`: the earlier version from before the pygbag changes.
- `build_wasm.py`: builds the web version with pygbag and serves it on localhost port 8000.

## Requirements

- Python 3
- `pip install -r requirements.txt` (pygame and pygbag 0.6.6)

## Run

Desktop:

```
python before_pyBag.py
```

Browser build:

```
python build_wasm.py
```

Note: in `main.py` as committed, the window is created before the screen size constants are defined, so it may stop with a NameError until those lines are moved up.

## Status

Archived on GitHub.

## License

MIT. Copyright (c) Robert Floyd Dugger (RFD IT Services). See `LICENSE`.
