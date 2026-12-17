# Fruit Ninja Bot

A real-time computer-vision bot that plays Fruit Ninja. A custom-trained YOLO11s model detects fruit and bombs on screen, an A* path planner builds a slicing route that avoids bombs, and the mouse performs the slice automatically.

## How it works

1. **Capture** — [BetterCam](https://github.com/RootKit-Org/BetterCam) captures only the game region of the screen.
2. **Detect** — a YOLO11s model (`use/my_model.pt`), trained to recognise two classes, `Fruit` and `Bomb`, processes each frame. Detections below 50% confidence are ignored.
3. **Plan** — detected fruit are sorted left to right. A horizontal slice line is defined through each fruit, and A* search connects consecutive fruit with a path that keeps at least 100 pixels away from bomb centres.
4. **Slice** — [PyAutoGUI](https://pyautogui.readthedocs.io/) drags the mouse along the planned path in a separate thread, so screen capture keeps running during a slice.

The bot also shows a live annotated view ("Ninja Bot Vision") with detection boxes, the planned path, and the current FPS.

## Model performance

The model was trained for 40 epochs (batch size 16, image size 640). Final validation results:

| Metric | Score |
| --- | --- |
| Precision | 0.976 |
| Recall | 0.955 |
| mAP50 | 0.978 |
| mAP50–95 | 0.848 |

Training curves, confusion matrices, and sample batches are in [`use/train/`](use/train/). The training process is documented in [`Fruit Ninja YOLO Image Recognition.ipynb`](Fruit%20Ninja%20YOLO%20Image%20Recognition.ipynb).

## Requirements

- Windows (the capture and mouse-control libraries are Windows-oriented)
- Python 3.10+
- A copy of Fruit Ninja running in a window positioned as described below

Install the dependencies:

```bash
pip install ultralytics opencv-python pyautogui bettercam keyboard matplotlib
```

## Usage

1. Open Fruit Ninja and position the game window so the play area matches the region the bot expects. The capture region is defined in `use/run_model.py` relative to a 1920×1080 screen — from (553, 200) to (1352, 780) — and scaled to your resolution. Adjust `GAME_LEFT`, `GAME_TOP`, `GAME_RIGHT`, and `GAME_BOTTOM` if your window sits elsewhere.
2. Run the bot from the `use` directory, so it can find the model file:

```bash
cd use
python run_model.py
```

3. Switch to the game window during the two-second countdown. The bot starts slicing on its own.
4. Press **ESC** (or **Q** while the vision window is focused) to stop.

## Project structure

```text
├── Fruit Ninja YOLO Image Recognition.ipynb   # Model training notebook
├── עבודת גמר יב.pdf                            # Final project report (Hebrew)
└── use/
    ├── run_model.py        # Entry point: capture, slicing, main loop
    ├── process_frame.py    # Detection handling and combo-path building
    ├── path_searching.py   # A* path planner with bomb avoidance
    ├── my_model.pt         # Trained YOLO11s weights
    ├── test.jpg            # Sample frames for testing
    └── train/              # Training metrics, curves, and sample batches
```

## Limitations

- The capture region assumes a specific game-window position; other layouts need the coordinates in `run_model.py` adjusted.
- The bot reacts to where fruit are now, without tracking or predicting their motion, so very fast fruit can be missed.
- Bomb avoidance uses a fixed 100-pixel radius around each bomb centre, regardless of bomb size or speed.

## Disclaimer

This project was built for learning computer vision and path planning. Use it responsibly and check the terms of service of any game you run it on.
