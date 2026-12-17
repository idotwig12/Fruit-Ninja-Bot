# Fruit Ninja Bot

A real-time computer-vision bot that plays Fruit Ninja on its own. A custom-trained YOLO11s model detects fruit and bombs on screen, an A* path planner builds a slicing route that avoids bombs, and the mouse performs the slice automatically.

📄 **Full project report (Hebrew, PDF):** [עבודת גמר יב.pdf](עבודת%20גמר%20יב.pdf) — the complete 30-page project book covering the research, dataset, model architecture, training experiments, implementation, and reflection.

## Background

Most simple game-automation tools rely on fixed scripts or matching pixels of a specific colour. The goal of this project was a bot that behaves more like a human player: it actually *sees* the screen, understands what is on it, and makes decisions in real time.

Reinforcement learning was considered first, but training an agent that way takes a long time and a lot of compute for an environment like Fruit Ninja. Object detection with **YOLO** ("You Only Look Once") turned out to be the practical route: one forward pass per frame, fast enough for real-time play.

## How it works

1. **Capture** — [BetterCam](https://github.com/RootKit-Org/BetterCam) captures only the game region of the screen at a high frame rate.
2. **Detect** — a YOLO11s model (`use/my_model.pt`), trained to recognise two classes, `Fruit` and `Bomb`, processes each frame. Detections below 50% confidence are ignored.
3. **Plan** — detected fruit are sorted left to right. A horizontal slice line is defined through each fruit, and A* search connects consecutive fruit with a path that keeps at least 100 pixels away from bomb centres.
4. **Slice** — [PyAutoGUI](https://pyautogui.readthedocs.io/) drags the mouse along the planned path in a separate thread, so screen capture keeps running during a slice.

The bot also shows a live annotated view ("Ninja Bot Vision") with detection boxes, the planned path, and the current FPS. Pressing **ESC** stops it at any time.

### Components

| File | Role |
| --- | --- |
| `use/run_model.py` | System controller: loads the model, captures the game region, runs the main loop, and performs slices with the mouse |
| `use/process_frame.py` | Bridge between vision and game logic: runs detection, filters by confidence, and builds one combo path through all fruit |
| `use/path_searching.py` | A* path planner with a Manhattan-distance heuristic and bomb avoidance |

## Dataset

No suitable public dataset existed for this game environment, so the dataset was built from scratch:

- Screenshots were captured at 1 frame per second while playing Fruit Ninja on the Yoyo games site — the exact environment the bot plays in.
- Frames with no fruit or bombs were removed manually, and every remaining frame was cropped automatically to just the game window, removing the browser UI, ads, and site background.
- The final **955 images** were labelled by hand in [Roboflow](https://roboflow.com/), producing roughly **1,300 fruit instances** and **500 bomb instances** across the two classes.
- The data was split **90% training / 10% validation**, so the validation set could check performance on unseen images and guard against overfitting.

## Model and training

- **Architecture:** YOLO11s (Backbone–Neck–Head CNN with C3k2, SPPF, and C2PSA blocks), pre-trained and fine-tuned on the custom dataset.
- **Hyperparameters:** 40 epochs, batch size 16, image size 640×640, AdamW optimizer (chosen automatically) with an initial learning rate of about 0.00167.
- **Loss:** the standard YOLO11 combination of classification loss (binary cross-entropy), bounding-box loss (CIoU), and distribution focal loss.

Epoch count was tuned experimentally. Performance climbed sharply up to 30 epochs and then levelled off; at 40 epochs mAP50 dipped slightly, an early sign of overfitting on a relatively small dataset, so training stopped there:

| Epochs | Precision | Recall | mAP50 | mAP50–95 |
| --- | --- | --- | --- | --- |
| 10 | 0.961 | 0.931 | 0.958 | 0.808 |
| 20 | 0.956 | 0.970 | 0.970 | 0.847 |
| 30 | 0.965 | 0.975 | 0.980 | 0.852 |
| 40 | 0.966 | 0.975 | 0.977 | 0.857 |

On the validation set, the normalised confusion matrix shows **perfect bomb detection (1.00)** — no bomb was missed and no fruit was mistaken for a bomb — and **0.93 for fruit**, with the only errors being fruit classified as background.

Training curves, confusion matrices, and sample batches are in [`use/train/`](use/train/). The training process is documented in [`Fruit Ninja YOLO Image Recognition.ipynb`](Fruit%20Ninja%20YOLO%20Image%20Recognition.ipynb).

## Requirements

- Windows (the capture and mouse-control libraries are Windows-oriented)
- Python 3.10+
- Fruit Ninja open in the browser, scrolled to the top of the page

Install the dependencies:

```bash
pip install -r requirements.txt
```

## Usage

1. Open Fruit Ninja on the Yoyo site and stay at the top of the page, so the whole game window is visible. The capture region is defined in `use/run_model.py` relative to a 1920×1080 screen — from (553, 200) to (1352, 780) — and scaled to your resolution. Adjust `GAME_LEFT`, `GAME_TOP`, `GAME_RIGHT`, and `GAME_BOTTOM` if your window sits elsewhere.
2. Run the bot from the `use` directory, so it can find the model file:

```bash
cd use
python run_model.py
```

3. Switch to the game window during the two-second countdown. The bot starts slicing on its own.
4. Press **ESC** (or **Q** while the vision window is focused) to stop.

## Project structure

```text
├── README.md
├── requirements.txt
├── Fruit Ninja YOLO Image Recognition.ipynb   # Model training notebook
├── עבודת גמר יב.pdf                            # Full project report (Hebrew)
└── use/
    ├── run_model.py        # Entry point: capture, slicing, main loop
    ├── process_frame.py    # Detection handling and combo-path building
    ├── path_searching.py   # A* path planner with bomb avoidance
    ├── my_model.pt         # Trained YOLO11s weights
    ├── test.jpg            # Sample frames for testing
    └── train/              # Training metrics, curves, and sample batches
```

## Lessons learned

- **Mouse speed calibration matters.** Early on, detection and path planning were perfect but no slices registered in the game — the mouse was moving too fast for the browser game engine to track. Slowing the drag down just enough, without hurting reaction time, took careful tuning.
- **Threading keeps the bot responsive.** Separating screen capture and frame processing from the physical mouse movement was essential for a high reaction rate.
- **Invest in the model first.** In hindsight, a larger and more diverse dataset and more training refinement up front would have saved handling edge cases later in the bot logic.

## Limitations

- The capture region assumes a specific game-window position; other layouts need the coordinates in `run_model.py` adjusted.
- The bot reacts to where fruit are now, without tracking or predicting their motion, so very fast fruit can be missed.
- Bomb avoidance uses a fixed 100-pixel radius around each bomb centre, regardless of bomb size or speed.

## Disclaimer

This project was built for learning computer vision and path planning. Use it responsibly and check the terms of service of any game you run it on.
